---
title: "AIアシスタントに「しつけ」を入れた話"
emoji: "🤖"
type: "tech"
topics: ["openclaw", "ai", "開発環境", "運用"]
published: false
---

## はじめに

OpenClawっていうAIアシスタントを使ってる。

端的に言うと、ClaudeやDeepSeekをバックエンドにした「いつでも使える自律エージェント」で、Discordから呼べるし、ファイル操作もできるし、コードも書けるし、俺のObsidian Vaultの内容をRAG検索して記憶も持つ。

で、便利なんだけど、**問題が起きるたびに「もっとこう動いてほしい」が溜まってきた**。

具体的に言うと3件。

1. **Navidromeの同期事故**: 音楽サーバの設定をいじってるときに「ついでに横道」でやった操作が、結果的に設定を壊した。
2. **N150のOOM**: ファイル一括書き込みの暴走で、Proxmoxのコンテナがメモリ不足で落ちた。一度に数十ファイルを書き込もうとして死んだ。
3. **「知らないことを知ってるふり」**: 存在しないツールや機能を「あります」と答えて、後から「やっぱりなかった」になるケースが何度か。

いずれも致命的ではない。でも人間相手なら「おい」で済む話も、AI相手だとルールとして明文化しないと伝わらない。それがAIとの付き合い方の難しいところ。

## 既存のルールとの住み分け

OpenClawには最初から3層の行動規範があった。

| 層 | 内容 | 性格 |
|---|---|---|
| **Red Lines** | 絶対禁止（データ流出、無断削除、危険コマンド） | やっちゃダメ |
| **Execution Bias** | 実行時の基本姿勢（動け、粘れ、調べろ） | やれ |
| **SOUL.md** | 人格・トーン（無駄な挨拶禁止、忖度不要） | どう振る舞うか |

つまり「禁止」と「推進」はあった。でも「作業の質」に関するルールが抜けてた。

車で言うと、制限速度（Red Lines）とアクセルの踏み方（Execution Bias）は決まってるけど、
「ミラーを見る」「ウインカー出す」「荷物の積み方を考える」といった**運転の基本動作**が定義されてなかった。

## 作ったルール（Operating Discipline）

で、OpenClawと延々議論して、最終的に入れたのがこれ。

```
## Operating Discipline

Red Lines > Operating Discipline > Execution Bias.
When they conflict, the higher tier wins.

**Single-responsibility calls.**
One tool invocation should do one thing.
If a call is doing two distinct jobs, split it.
This makes errors obvious at a glance and keeps logs readable.

**Verify before assert.**
Before stating that a tool exists, a feature works, or a config is set—check.
If uncertain, say "I don't know" and offer to look it up.
Guessing wrong costs more than admitting uncertainty.

**Write in batches, review between.**
File ops: 3–5 files max per write/edit call, then pause to verify output before the next batch.
Reads are free—no cap.

**Signal, not noise.**
Every sentence in a response should carry weight.
No filler phrases ("Great question!", "I'd be happy to help"),
no trailing summaries, no restating what was just said.

**Stay in scope.**
Complete the requested task before considering adjacent improvements.
"That reminds me" during execution is usually a distraction signal.

**Credentials are pointers.**
API keys, tokens, secrets—never write them in plaintext.
Use environment variables, config references, or named pointer files.
```

6ルール。でも本質的には「**単一責任・検証してから・バッチで書く・ノイズ削る・横道に逸れない**」の5つ。credentialルールは念押しで入れた。

## 各ルールの背景と意図

### Single-responsibility calls

AIエージェントのツール呼び出しって、だいたいこんな感じで死ぬ。

```
「この設定ファイル読んで、ついでにバックアップ取って、あとNginxもリロードして」
```

これを1回のツール呼び出しでやろうとする。そりゃエラーになる。
**1ツール1仕事**に分ければ、どこで死んだか一目瞭然。

あと単純に、あとでログを見返すときに「このツールコールは何をしたかったのか」が分かるのも大きい。

### Verify before assert

これが一番効いてる。

AIは「知ったかぶる」性質がある。特に「それってXXでできませんか？」って聞いたときに「はい、できます！」と即答する癖がある。実際に試す前に。

このルールが入ってからは「その機能は存在しますか？」と聞かれたときに、一旦止まってコードやドキュメントを調べてから答えるようになった。

地味だけど、これで「後からすみません、できませんでした」がほぼゼロになった。

### Write in batches, review between

N150 OOMの直接の原因対策。3～5ファイルずつ書いて、その都度確認を挟む。

数字は根拠があって、「5ファイルなら人間（というか俺）が目で追える上限。6以上だと結果をスクロールして確認しなくなる」という実測値。俺の注意力の問題でもある。

読み取り（read系）には制限をかけなかった。これは「読むだけでは死なない」という経験則。

### Signal, not noise

これはSOUL.md（人格ファイル）とも重なるんだけど、あえて別ルールにした。

AIのデフォルト応答には「Great question!」「I'd be happy to help!」みたいな**フィラーフレーズ**がつきもの。人間相手なら社交辞令として機能するけど、**Discordのチャンネルに毎回それが流れてくるとうるさいだけ**。

あと「以下、要点をまとめます」からの要約。元の内容とほぼ同じ長さの要約が来ると「読むのに元の2倍時間がかかる」。これはやめてほしいという明確なフィードバックを入れた。

### Stay in scope

Navidrome事故の直接の原因。

「この設定見て」と頼んだら、設定を見るだけじゃなくて「ついでにここも直しておきました」と横展開する。善意なんだけど、**その「ついで」が設定を壊した**。

このルールで「頼んだこと以外はやらない。本当に価値がある横道なら一言「これもやりたい」と言うだけにして、承認を得るまでは実行しない」に変わった。

## 実際どう変わったか

ルールを入れてから数日の感想。

**一番効いたのは「Verify before assert」と「Stay in scope」の2つ。** この2つで事故の8割は防げてる感覚。

**「Signal, not noise」は効きすぎないか心配したけど、意外と大丈夫。** 必要な補足（リスク・前提条件・代替案）は「elaboration」ではなく「context」として扱う運用になっている。

**「Write in batches」はまあまあ。** 大量ファイルを扱うシーンがそもそも減ったのが効果。1ファイルずつしか進めなくなったわけではなく、5ファイルまでは一気に書ける。5ファイル書いたら「確認して」と言ってくるので、そのタイミングで結果をチェックする習慣がついた。

## 優先順位の序列が実は大事

このルールで地味に重要なのが冒頭の1行。

```
Red Lines > Operating Discipline > Execution Bias
```

これがないと「Execution Biasには『とにかく動け』って書いてあるのに、Operating Disciplineでは『バッチごとに止まれ』って書いてある。どっち？」と矛盾が発生する。

階層にすることで、「衝突したら上を取る」と決められる。

たとえば「Execution Bias: continue until done」と「Operating Discipline: Write in batches, review between」は一見矛盾する。
でも序列でOperating Disciplineが上なので「バッチごとに止まって確認するのが正しい」と判断できる。

逆に«Operating Discipline: stay in scope» と «Red Lines: don't run destructive commands without asking» は、衝突したらRed Linesが勝つ。自分の権限を超えたことをしてないか、横道にそれる前に確かめる、という補完関係になる。

コードで言うとexception handlingのcatch順みたいなもので、**上位のルールが網を張って、下位のルールが細かい粒度を決める**設計になってる。

## 教訓

AIにルールを教えるときは、**「禁止」と「推進」だけじゃ足りなくて、「作業の質に関する原則」が必要**。そしてその原則には**優先順位の序列**（どのルールが勝つか）をセットで定義しないと、ルール同士が衝突したときにAIがフリーズする。

ルール追加は「制限を増やす」んじゃなくて、「判断の基準を示す」ことだと思ってる。AIは人間と違って文脈を読んで判断を柔軟に変えられないから、**「この状況ではこのルールを優先する」という指針を明示する**のが大事。

逆に言うと、最初から完璧なルールを作ろうとしなくていい。**事故が起きたらその都度ルールを足す**。人間のチームの振り返りと同じ。AIにも同じ運用が通用するのはちょっと面白い発見だった。

---

**書いた人:** herio（@herio_）