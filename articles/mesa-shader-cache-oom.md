---
title: "Mesaシェーダキャッシュが数十GBに膨らんでFirefoxが起動しなくなった話"
emoji: "🔥"
type: "tech"
topics: ["linux", "fedora", "mesa", "amd", "troubleshooting"]
published: false
---

## 症状

ある日Fedora 44のアップデート後、Firefoxを起動したらシステムメモリを100%まで消費して強制終了するようになった。

32GBのRAMを搭載しているにもかかわらず、**ブラウザを1つ立ち上げただけでOOM**。最初はFirefoxが悪いと思ったが、同じ症状がターミナルエミュレータのGhosttyでも発生した。

**複数の無関係なアプリで共通の症状 → 共通の下位レイヤの問題**。これが今回の調査のスタート地点だった。

## 調査

### 環境

- **マシン**: Framework Laptop 13 (Ryzen AI 9 HX 370 / Radeon 890M / 32GB RAM)
- **OS**: Fedora 44, Kernel 7.1.7
- **Mesa**: 26.1.6 (radeonsi, ACO)
- **GPU**: AMD Radeon 890M (Strix Point / strix1)

### 切り分け

| # | 手順 | 結果 | 判定 |
|---|------|------|------|
| 1 | `systemd-run` でFirefoxにメモリ制限(6GB)をかけて起動 | 強制終了 | システムを巻き込まず観測可能に |
| 2 | Ghosttyでも再現確認 | 再現 | **Firefox固有ではない** → グラフィックスタックを疑う |
| 3 | `glxinfo -B` | **正常終了** | GLコンテキスト生成は健全。radeonsi初期化は無罪 |
| 4 | ACOコンパイラ使用確認 | ACO | ROCm由来のLLVM汚染仮説は棄却 |
| 5 | `dmesg` 確認 | GPU reset / ring timeoutなし | カーネル・amdgpu本体は健全 |
| 6 | バックグラウンドのLLMサーバー確認 | RSS 307MB (sleep中) | メモリ自体は十分空いていた。無罪 |
| 7 | シェーダキャッシュ削除 + キャッシュ無効化 | **正常** | キャッシュ系で確定（ただし2操作同時のため切り分け不足） |
| 8 | 環境変数なしで再起動 | **再発** | キャッシュDB破損ではなく実装側の問題 |
| 9 | `MESA_SHADER_CACHE_MAX_SIZE=1G` を設定 | **解決** | サイズ管理起因と特定 |

`glxinfo -B` が通ることは強力な分水嶺だった。これでGL初期化は無罪となり、探索範囲が「サーフェス確保」と「シェーダコンパイル」に絞られる。

## 原因

Mesaのシェーダキャッシュのデフォルト上限は **空きディスク容量の一定割合** で決まる。大容量ストレージ環境では実質数十GB規模まで肥大化しうる。

今回の環境（Framework Laptop 13）では、ROCmビルドや日常のWaylandアプリ利用で長期間シェーダキャッシュが蓄積。Mesa 26.1.6 / strix1（Radeon 890M）において、肥大化したキャッシュのインデックス処理がGLコンテキスト生成時に暴走し、プロセスが起動と同時にメモリを食い尽くしていた。

キャッシュを利用する **すべてのGLアプリ** が対象で、GTK3とGTK4を問わない汎用的な問題だった。

## 解決策

```bash
mkdir -p ~/.config/environment.d
cat > ~/.config/environment.d/mesa.conf <<'EOF'
MESA_SHADER_CACHE_MAX_SIZE=1G
EOF
```

適用後に再ログインすれば完了。副次効果として、キャッシュサイズが適正になったことで**アプリの起動が発生前より高速化**した。

:::message
`.bashrc` ではなく `~/.config/environment.d/*.conf` に書くのがポイント。GNOMEから起動したGUIアプリにはシェルの環境変数が伝播しないが、`environment.d` に置けばセッション全体に効く。
:::

### 調整の目安

| 用途 | 推奨値 |
|------|--------|
| ブラウザ・端末中心 | `512M` 〜 `1G` |
| Proton / Bottles でゲーム | `2G` 〜 `4G` |

### 代替案（非推奨）

```bash
MESA_SHADER_CACHE_DISABLE=true
```

動作はするが、毎回シェーダの再コンパイルが走るため起動が遅くなる。上限指定で十分解決するので使う必要はない。

## 診断に役立ったコマンド集

再発したときや他の環境で同様の症状が出たときのために、診断コマンドをまとめておく。

```bash
# キャッシュサイズ確認
du -sh ~/.cache/mesa_shader_cache*

# GLスタックの健全性確認（これが通ればGL初期化は無罪）
glxinfo -B
vulkaninfo --summary          # dnf install vulkan-tools

# メモリの内訳（RSSで説明がつかない異常消費はカーネル側を見る）
grep -E 'MemAvailable|Shmem|SUnreclaim' /proc/meminfo
grep -E 'Rss|Pss|Anon' /proc/$(pgrep firefox | head -1)/smaps_rollup

# 更新内容の確認・ロールバック
sudo dnf history list | head -20
sudo dnf history info <ID> | grep -iE 'mesa|llvm|kernel|libdrm|amdgpu|firmware'
sudo dnf history undo <ID>
```

## 暴走時の安全網

Mesaの問題に限らず、メモリを食い潰すプロセスの調査には `systemd-run` が便利。暴走してもシステム全体を巻き込まずに観察できる。

```bash
systemd-run --user --scope -p MemoryMax=6G -p MemorySwapMax=0 firefox
```

## 誤読しやすいログ

```text
amdgpu 0000:c1:00.0: VM memory stats for proc firefox(11876) task firefox:cs0(11686) is non-zero when fini
```

これはプロセスが **SIGKILLされた結果** として必ず出るメッセージで、原因の証拠ではない。`dmesg` で見るべきは **GPU reset / ring timeout / page fault** の有無。殺されたあとのログに惑わされないこと。

同様に `restorecon: SELinux: Could not get canonical path for .../gmp-widevinecdm/*` も無関係なノイズ。

## 教訓

### 複数の無関係アプリで同じ症状 → 共通の下位レイヤを疑う

FirefoxとGhosttyはGTK3/GTK4で別物。共通項は **Mesa / EGL / amdgpu** しかなかった。アプリを個別に責める前に、グラフィックスタック全体を俯瞰する視点が重要。

### glxinfo が通るかどうかは強力な分水嶺

`glxinfo -B` が正常に終了すればGL初期化は無罪。探索空間が「サーフェス確保」と「シェーダコンパイル」に絞られる。最初にやる価値がある。

### 切り分けテストでは1度に1つの操作だけ

手順7でキャッシュ削除とキャッシュ無効化を同時にやってしまったため、再発させるまで真因を取り違えていた。1回のテストで確かめられる仮説は1つ。

### dmesgの読み方

`dmesg` のGPU関連メッセージには「殺された結果」が多数含まれる。**GPU reset / ring timeout / page fault** の有無が本物の判定基準。それ以外はノイズと割り切る。

## 宿題

Mesa 26.2 が安定版に降りてきたら上限指定を外して再検証する予定。本件はMesaの実装起因である可能性が高いため、再発するようならGitLabに報告するつもり。