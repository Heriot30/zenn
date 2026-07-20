---
title: "Fedora 44でsnapperのdnf連動スナップショットを設定する ― 古いプラグインとactionsの罠"
emoji: "📸"
type: "tech"
topics: ["fedora", "btrfs", "snapper", "dnf", "linux"]
published: false
---

## やりたいこと

Fedora(Btrfs)で、`dnf` の操作前後に自動でスナップショットを撮りたい。
更新でシステムが壊れても、そのトランザクションだけを巻き戻せるようにする。

やること自体は昔からある構成だが、**Fedora 44 では過去の記事通りにやると
2箇所でハマる**。その罠と回避策を残しておく。

## 前提確認

root が Btrfs であること。まずこれを確認する。

```bash
findmnt -no FSTYPE /
# → btrfs であればOK。ext4/xfs だとこの方式は使えない
```

Fedora Workstation の標準インストールなら Btrfs だが、Server や
カスタムパーティションだと ext4 になっていることがある。

## 罠1: 古いdnfプラグインはDNF5で動かない

多くの既存記事は `python3-dnf-plugin-snapper` を使えと書いている。
だが **Fedora 41 で dnf が DNF4 から DNF5 に移行した**ため、この
プラグインは現在**無効**。インストールしても何も起きない。

現在の正しい部品は `libdnf5-plugin-actions`。これは「DNF5のトランザクション
イベントに任意のコマンドをフックする」プラグインで、これを使って snapper を
呼ぶ。

```bash
sudo dnf install -y snapper libdnf5-plugin-actions btrfs-assistant
```

`btrfs-assistant` はスナップショット閲覧・復元のGUI。CLIが面倒な時の
保険として入れておくと楽。

## 基本設定

root サブボリュームの設定を作り、定期スナップショットと自動クリーンアップを
有効化する。

```bash
sudo snapper -c root create-config /
sudo systemctl enable --now snapper-timeline.timer
sudo systemctl enable --now snapper-cleanup.timer
```

確認:

```bash
sudo snapper list-configs
# 設定 │ サブボリューム
# root │ /
```

これで「毎時自動で撮る + 古いものは自動で消す」が回り始める。

## 罠2: .actionsファイルはシェルではない

ここが本題。`libdnf5-plugin-actions` の `.actions` 定義ファイルの中に、
シェルのコマンド置換 `$(...)` を書いても**展開されない**。

最初、次のように pre/post を1行で書こうとした。

```
pre_transaction::::/usr/bin/snapper -c root create --type pre ... --description "dnf $(cat /proc/self/cmdline | tr '\0' ' ')" > /var/tmp/snapper-pre-num
post_transaction::::/usr/bin/snapper -c root create --type post --pre-number "$(cat /var/tmp/snapper-pre-num)" ...
```

結果、こうなる。

```
'create' コマンドにはパラメータはありません。
スナップショットが正しくありません ('"$(cat')。
```

`$(...)` が文字列のまま snapper に渡されている。リダイレクト `>` も
シェルではないので効かない。**.actions はシェルスクリプトではなく、
限定的なフック定義フォーマット**だと理解する必要がある。

### 回避策: ラッパースクリプトに逃がす

シェル芸を `.actions` に書くのを諦め、実処理を別のシェルスクリプトに
追い出す。`.actions` からはそのスクリプトを呼ぶだけにする。

pre用:

```bash
sudo tee /usr/local/bin/snapper-dnf-pre > /dev/null << 'EOF'
#!/bin/bash
snapper -c root create --type pre --cleanup-algorithm number \
  --print-number --description "dnf transaction" > /var/tmp/snapper-pre-num
EOF
```

post用:

```bash
sudo tee /usr/local/bin/snapper-dnf-post > /dev/null << 'EOF'
#!/bin/bash
snapper -c root create --type post \
  --pre-number "$(cat /var/tmp/snapper-pre-num)" \
  --cleanup-algorithm number --description "dnf transaction"
EOF

sudo chmod +x /usr/local/bin/snapper-dnf-pre /usr/local/bin/snapper-dnf-post
```

`.actions` はスクリプトを呼ぶだけ:

```bash
sudo tee /etc/dnf/libdnf5-plugins/actions.d/snapper.actions > /dev/null << 'EOF'
pre_transaction::::/usr/local/bin/snapper-dnf-pre
post_transaction::::/usr/local/bin/snapper-dnf-post
EOF
```

シェルが必要な処理(コマンド置換・リダイレクト)は全部スクリプト側に
あるので、これなら正しく動く。

## 動作確認

適当なパッケージを再インストールしてフックが発火するか見る。

```bash
sudo dnf reinstall -y jq
sudo snapper -c root list
```

pre と post のペアが、post側の「前 #」で pre と紐付いて出れば成功。

```
# │ 種類   │ 前 # │ 日付            │ 説明
1 │ pre    │      │ ...42分33秒     │ dnf transaction
2 │ post   │  1   │ ...42分34秒     │ dnf transaction
```

## ロールバック

更新で壊れたら、そのトランザクションのpre/post番号を調べて巻き戻す。

```bash
sudo snapper -c root list
sudo snapper -c root undochange 1..2   # pre=1, post=2 の例
```

これは「その更新で変わったファイルだけ」を元に戻す操作。システムが
起動する状態であればこれで足りる。

## 補足: 起動不能時に備えるなら grub-btrfs

`undochange` はシステムが**起動する**前提の復旧。カーネル更新で
起動すらしなくなるケースに備えるなら、別途 `grub-btrfs` を入れて
GRUBメニューからスナップショットを選んで起動できるようにする。

ただし Fedora の標準Btrfsレイアウトだと、openSUSEのような完全な
「GRUBから丸ごとロールバック」にするには追加設定が要る。日常の更新事故は
本記事の `undochange` でほぼ対応できるので、grub-btrfs は必要になってから
でよい。

## まとめ

- Fedora 41+ で dnf は DNF5 に移行済み。`python3-dnf-plugin-snapper` は
  もう効かない。`libdnf5-plugin-actions` を使う
- `.actions` ファイルはシェルではない。`$(...)` やリダイレクトは
  効かないので、実処理はラッパースクリプトに逃がす
- pre/post が「前 #」で紐付けば成功。`undochange pre..post` で
  更新単位の巻き戻しができる

## 環境

- Fedora 44
- snapper 0.13.0 / libdnf5-plugin-actions 5.4.2.1
- root が Btrfs
