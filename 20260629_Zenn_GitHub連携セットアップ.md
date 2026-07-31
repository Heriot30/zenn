---
title: "Zenn × GitHub連携セットアップ"
date: 2026-06-29
tags: [zenn, github, git, fedora, nodejs]
---

# Zenn × GitHub連携セットアップ（2026-06-29）

## 目的
ローカルのMarkdownをgit pushするとZennに自動公開される環境を作る。ついでにgitの練習。

## セットアップ内容

### 1. Zennアカウント作成
- Google連携で作成

### 2. GitHubリポジトリ作成
- `Heriot30/zenn`（Public）

### 3. Zennダッシュボードでリポジトリ連携
- 「GitHubからのデプロイ」→ リポジトリ連携済み

### 4. zenn-cliセットアップ（Fedora）
```bash
sudo dnf install nodejs
mkdir zenn-content && cd zenn-content
npm init --yes
npm install zenn-cli
npx zenn init
```

### 5. git初期化 → push
```bash
git init
git remote add origin https://github.com/Heriot30/zenn.git
git branch -M main
git add . && git commit -m "Initial zenn setup"
```

### 6. 認証トラブル
- GitHubがパスワード認証廃止済み → PAT（Personal Access Token）を発行
- `git config --global credential.helper store` でトークン保存

## 記事構成草案
1. はじめに
2. システム構成と理由
3. セットアップ手順（5ステップ）
4. 記事を書いて公開するまで
5. 終わりに

## 決定事項
- 今回の記事は一旦自分で書く（Claudeは草案作成まで）
- mem0整理は会話中逐次更新方式で運用
