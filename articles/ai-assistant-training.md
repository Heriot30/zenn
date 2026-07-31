# ZennとGitHubを連携して、ローカルで記事を書いて公開するまで（Fedora）

## はじめに

Zennで記事を書きたいと思ったんだけど、Webエディタよりローカルのエディタで書きたいタイプ。
あと最近になってようやく「git練習しないとやばい」と気づいたので、Zenn×GitHub連携は一石二鳥だなと。

この記事では、

- Zennアカウントを作ってGitHubリポジトリと連携する
- FedoraにNode.js + zenn-cliを入れる
- ローカルで記事を書いてpushする

までをやります。私みたいに「gitよくわかってないけどやりたい」人向け。

## システム構成と理由

```
ローカル（Fedora）
  ↓  Markdown書く
zenn-cli（Node.js）
  ↓  git push
GitHubリポジトリ（Heriot30/zenn）
  ↓ 自動デプロイ
Zenn公開
```

最初は「全部Webでいいじゃん」と思ったんだけど、

- 好きなエディタ（VS Codeとかnvimとか）で書きたい
- gitの練習台として丁度いい
- 記事のバージョン管理ができる

という理由でこの構成にした。gitの練習っていうのが実はメインかもしれない。

## セットアップ手順

### 1. Zennアカウント作成

Zennにアクセスして、Google連携でサクッと作った。
GitHub連携とは別の話だから、Google連携で問題なし。

### 2. GitHubリポジトリ作成 → 連携設定

GitHubで `Heriot30/zenn` というリポジトリを作った。
公開設定はPublicでもPrivateでもどっちでもいいらしい。私はPublicにした。

次にZennのダッシュボードから「GitHubからのデプロイ」を開いて、
「リポジトリを連携」ボタン押す → GitHubの認証画面が出る → 連携したいリポジトリだけ選んでインストール。

これで「GitHubの指定ブランチにpushするとZennに自動公開される」状態になった。

ちなみに同期ブランチはデフォルトのままだと `main` だった。
あとで変更できるので、自分の運用に合わせて変えるといい。

### 3. Node.js + zenn-cli 導入（Fedora）

まずNode.jsを入れる。

```bash
sudo dnf install nodejs
```

バージョン確認しておく。

```bash
node --version  # v22系だった。14以上なら大丈夫
npm --version
```

次にzenn用のディレクトリを作ってCLIを入れる。

```bash
mkdir zenn-content
cd zenn-content
npm init --yes          # package.jsonを作る（プロジェクトの初期化）
npm install zenn-cli    # zenn-cliをダウンロード
npx zenn init           # articles/ とか books/ ができる
```

これで準備完了。 `articles/` に.mdを入れていくことになる。

ちなみに `npm init --yes` って何？って感じだったけど、
「このフォルダでNode.jsのツール使います」って宣言みたいなもの。package.jsonができる。詳しくはよくわかってない。

### 4. git初期化 → push

作った `zenn-content/` をgit管理下に置く。
ここで「リポジトリ作ったからcloneするの？」と一瞬迷ったんだけど、
今回はすでにローカルでフォルダ作ってたので、既存のフォルダをリポジトリに紐付ける方法にした。

```bash
cd ~/zenn-content
git init
git remote add origin https://github.com/Heriot30/zenn.git
git branch -M main
git add .
git commit -m "Initial zenn setup"
git push -u origin main
```

#### 認証で詰まった

ここでハマった。

```
remote: Invalid username or token.
Password authentication is not supported for Git operations.
fatal: Authentication failed for 'https://github.com/Heriot30/zenn.git/'
```

そう、GitHubはもうパスワード認証使えない。
代わりに**Personal Access Token（PAT）**が必要。

**対処：**
1. GitHubのSettings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token (classic) で repo 権限をつけて発行
3. 画面閉じると二度と見れないのでコピーしておく
4. もう一度 `git push` → ユーザー名はGitHubのID、パスワード欄にコピーしたトークンを貼り付け

これでpush成功。

ついでに毎回トークン入れるのが面倒なので認証情報を保存しておいた。

```bash
git config --global credential.helper store
```

これで次からは聞かれなくなる。（平文保存なのでセキュリティ的に気になる人は `cache` モードの方がいいかも）

### 5. 記事を書いて公開する

ここまでできたらあとは簡単。

```bash
cd ~/zenn-content
npx zenn new:article
```

を実行すると `articles/なんたら.md` ができる。
中身はこんな感じ。

```
---
title: "記事のタイトル"
emoji: "📝"
type: "tech" # tech or idea
topics: ["zenn", "github"]
published: true # trueで公開、falseで下書き
---
```

編集が終わったらgit pushするだけ。

```bash
git add .
git commit -m "初投稿"
git push
```

数分待つとZennに公開されてるはず。
プレビューしたければ `npx zenn preview` でローカルで見れる（http://localhost:8000）。

## 終わりに

やってみると意外と簡単だった。
しかもgit pushするたびにZennに自動反映されるのは気持ちいい。

次はもっとちゃんとした技術記事を書くぞ…（書くとは言ってない）

---

**書いた人：** herio（@herio_）