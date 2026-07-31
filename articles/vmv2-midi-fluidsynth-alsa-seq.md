---
type: log
created: 2026-06-21
tags:
  - gaming/vmv2
  - tools/bottles
  - tech/midi
---
# Vantage Master V2 BGM復旧作業ログ

Opencodeによる作業

## 環境
- OS: Fedora Linux (Flatpak Bottles)
- ゲーム: ヴァンテージ・マスター V2 (VMV2) Windows版
- Bottles: com.usebottles.bottles, ボトル名 `DLsite_Games`
- Wine runner: ge-proton10-34, Windowsモード win7
- ゲームディレクトリ: `~/.var/app/com.usebottles.bottles/data/bottles/bottles/DLsite_Games/drive_c/Game/FALCOM/VMV2_WIN/`

## 問題
ゲーム内BGM（バックグラウンドミュージック）が再生されない。

## 解析

### PE解析
VMV2.exe はPE32実行ファイル。以下のDLLをインポート:
- `WINMM.DLL` → `mciSendCommandA`, `PlaySoundA`, `timeGetTime`
- `MSVFW32.DLL`

### MIDI再生方式
ゲームは `mciSendCommandA` 経由で **MCIシーケンサー**（midi sequencer）を使用:
```
MCI_Open devType="sequencer"
MCI_Open lpstrElementName="C:\...\MIDI\CR008GM.MID"
```
つまり **MIDI再生** であり、CD-DA再生ではない。

### サウンドファイル構成
- `MIDI/` → 19個のGM MIDIファイル（実際のBGMソース）
- `CDDA/` → 22個のMP3ファイル（ゲームでは未使用）

### INMM (Irogane MMLoader)
ゲームディレクトリにINMMファイルあり:
- `_inmm.dll`, `_inmmserv.exe`, `_inmmcnf.exe`, `_inmm238/`
- INMMはCD-DAのフック専用（MCI CDオーディオコマンドをMP3/WMAに置き換える）
- **MIDIシーケンサーはフックしない** → 本ゲームには不適合のため断念

### ALSAシーケンサーアクセス
- `/dev/snd/seq` のアクセス権: root:audio 0660、ただしACLで user:koh に rw- 許可
- PipeWire稼働中（PID 1739）

## 解決手順

### 1. FluidSynth ALSA seq ブリッジ
Python ctypes で FluidSynth を直接制御:
- `libfluidsynth.so.3` を `RTLD_GLOBAL` モードでロード
- データ型を明示（`argtypes`, `restype`）→ 64bit環境でのセグフォ防止
- `audio.driver=pulseaudio`, `midi.driver=alsa_seq`
- SoundFont: `/usr/share/soundfonts/FluidR3_GM.sf2` をロード
- ATLUSの`m_fluid_synth_handle_midi_event`をコールバックとしてMIDIドライバに渡す

### 2. Wine ALSA MIDI設定
レジストリ `user.reg` に `Audio=alsa,pulse` を追加。
これによりWineがALSA sequencer経由でMIDIを出力 → FluidSynthのポート「128:0」に自動接続。

### 3. MIDI自動接続確認
WINEDEBUG=+midi,+mci トレースで確認:
```
midi_out_open Output port :0 connected 128:0
```

### 4. レジストリ設定
ゲーム用レジストリキー:
- `SOFTWARE\FALCOM\VMV2_WIN` に `InstallPath`, `MIDIPath`, `CDDAPath` を設定
- `user.reg` に `Audio=alsa,pulse`

### 5. INMM自動起動削除
`_inmmserv.exe` が自動起動しないよう `user.reg` から `"_inmmserv"` 行を削除。

## 作成したファイル

### ランチャースクリプト: `~/.local/bin/vmv2`
- MIDIブリッジ（Python FluidSynth ALSA seq）を起動
- ゲームを `bottles-cli run` で起動
- 終了時にブリッジを停止
- 自動接続ウォッチャー付き

### デスクトップエントリ: `~/.local/share/applications/vmv2.desktop`
- アプリケーションメニューから起動可能
- アイコン: `~/.local/share/icons/vmv2.png`（EXEから抽出）

## 起動方法
1. **ターミナルから**: `~/.local/bin/vmv2`
2. **アプリケーションメニューから**: 「Vantage Master V2」を検索して起動

## 技術的備考
- **INMMは非対応**: CD-DAフック専用設計であり、MIDIシーケンサーを使う本ゲームのBGM復旧には使えない
- **FluidSynthバイナリが使えない**: `fluidsynth -m alsa_seq` は内部libasound呼び出しで即座に異常終了 → Python ctypesで回避
- **`signal.pause()` が不安定**: バックグラウンドプロセスでは `time.sleep()` ループを使用
- **bgm差し替え（MIDI→MP3）**: WINMMフックDLLを作成すれば理論上可能だが、現状のFluidSynth+FluidR3_GMでも高音質のため優先度低
