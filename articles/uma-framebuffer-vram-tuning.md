---
title: "Ryzen AI 9 HX 370でローカルLLMのメモリを取り戻す ― UMA Frame Buffer最小設定でシステムが落ちた話"
emoji: "🧠"
type: "tech"
topics: ["llm", "linux", "fedora", "amd", "localllm"]
published: false
---

## 背景

Framework Laptop 13(Ryzen AI 9 HX 370 / Radeon 890M / 32GB)で、ローカルLLM(Gemma4 26B QAT)をllama.cppのVulkanバックエンドで常駐させて使っている。

ある日ふと `free -h` を叩いたら、`total` が **15Gi** しか出てこないことに気づいた。物理搭載は32GBのはずである。

## 原因調査

まず疑ったのはBIOS側のiGPU用VRAM固定割り当てだった。

```bash
free -h
```

```
 total used free shared buff/cache available
Mem: 15Gi 9.9Gi 616Mi 293Mi 5.0Gi 5.5Gi
```

BIOSを確認すると、UMA Frame Buffer Size(統合メモリのうちGPU用に固定確保するサイズ)が**最大段階**になっていた。32GB - 16GB(VRAM固定) ≒ 15Gi で、数字の辻褄が合う。

このノートPCはBIOS側で固定値を段階選択する方式で、Windowsの「可変グラフィックスメモリ」のようなGUIツールでの動的調整はできない(そもそもLinuxにはAMD Adrenalinに相当するツールが存在しない)。

## GTTという逃げ道

AMDのamdgpuドライバには、VRAM固定枠を超えて**システムメモリをGPU用に動的に使えるGTT(Graphics Translation Table)**という仕組みがある。`radeontop`で確認すると次の通りだった。

```
16258M / 16232M VRAM 100.16%
1581M / 7852M GTT 20.13%
```

固定VRAMはほぼ100%埋まっている一方、GTTは80%が未使用。これを見て「VRAM固定枠を減らしても、GTT側に自動的に振り替わるだろう」と判断した。

## 罠: 最小設定(0.5GB)でシステムクラッシュ

3段階あるUMA Frame Buffer Sizeのうち、まず最小(0.5GB)を試した。結果、Gemma4に推論をかけた直後、**ログイン画面に強制的に戻された**。

ログを調査したが、手がかりが極端に少なかった。

```bash
journalctl -b -1 -p err --no-pager | tail -50
```

dbus・NetworkManager・polkitが軒並み `Name owner lost` で落ち、直後に次の行が出ていた。

```
kernel: watchdog: watchdog0: watchdog did not stop!
```

ハードウェアウォッチドッグのタイムアウトである。てっきりGPUドライバのハングかOOMだろうと当たりを付けて調べたが、両方とも空振りだった。

```bash
journalctl -b -1 -k --no-pager | grep -i amdgpu
# → GPUリセットやハングの痕跡なし。起動時ログのみ

journalctl -b -1 -k --no-pager | grep -iE "oom|out of memory|killed process"
# → OOM killerの有効/無効ログのみ。実際のkillは無し
```

**GPUドライバもOOM killerも「正常に動作したログ」しか残していない。** システムが応答不能になった瞬間にはログを吐く余裕すら無く、ハードウェアウォッチドッグだけが検知して強制リセットした、という状態だったと考えられる。

BIOSで選択可能な値だからといって、そのプラットフォームで実際に安全に動作するとは限らない。0.5GBはこの機体では**選べるが使えない値**だった。

## 中間設定(8GB)で安定

3段階の中間値(8GB)に変更したところ、問題なく起動した。

```bash
free -h
```

```
 total used free shared buff/cache available
Mem: 23Gi 14Gi 580Mi 102Mi 7.8Gi 8.5Gi
```

32GB中23GBがシステム側に戻ってきた。`radeontop`ではVRAM・GTT両方を使っている様子が見える。

```
8171M / 8040M VRAM 101.63%
9005M / 11872M GTT 75.85%
```

## 速度への影響

Gemma4のAPIに直接リクエストを投げて、`predicted_per_second`を比較した。

| 設定 | システムRAM(total) | 生成速度 |
|---|---|---|
| VRAM最大(16GB) | 15Gi | 31.87 tok/s |
| VRAM中間(8GB) | 23Gi | 28.56 tok/s |
| VRAM最小(0.5GB) | ― | クラッシュ |

速度低下は約10%。GTT経由のメモリアクセスがVRAM直アクセスよりわずかに遅いことが原因と考えられる。

## まとめ

- Ryzen AI 9 HX 370のようなUMA構成機では、BIOS固定VRAMがシステムメモリを継続的に奪っている
- amdgpuのGTTにより、VRAM固定枠を減らしてもGPU側は動くが、**下げすぎるとハードウェアウォッチドッグ発火という形でシステムごと落ちる**
- クラッシュ時、amdgpu・OOM killerいずれのログにも実質的な手がかりは残らなかった。原因特定より「安全に動く値を実測で探す」方が早い
- 今回の環境では、VRAM固定8GB(総メモリの1/4)が「システムメモリの回復」と「速度低下10%」の妥協点として機能した

BIOSの選択肢が3段階しか無い機体だったため、今回は総当たりで済んだ。より細かく設定できる環境であれば、8GB前後を起点に調整すると良さそうである。

## 環境

- Framework Laptop 13 (Ryzen AI 9 HX 370 / Radeon 890M / 32GB RAM)
- Fedora
- llama.cpp (Vulkanバックエンド) / Gemma4 26B QAT