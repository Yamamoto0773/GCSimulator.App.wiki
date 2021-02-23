### **ver 0.2.x**

# midiファイルからターゲット配置の生成

DAWでターゲットのタイミングをノートとして打ち込みそれをmidiファイルに書き出すことで，簡単にターゲット配置ができます．

## 変換アプリダウンロード

[MIDItoGCScore_2020_08_16](https://github.com/Yamamoto0773/GCSimulator.App/releases/tag/v0.2.0)


## 注意
今のところReaperで書き出したmidiファイルしか試してないので，最初に数ノーツだけ打ち込んで正しく変換できるか試してください．

## Macをお使いの方
`MIDItoGCScore.out`が変換に使うアプリですが，そのままだと実行できません．以下の手順で実行権限を与えてください．

1. ターミナルを開き以下のコマンドを入力する
```sh
chmod +x "MIDItoGCScore.outへのパス"
```
2. ターミナル上で以下のコマンドを入力すると実行できます
```sh
"MIDItoGCScore.outへのパス"
```

### 重要
MacだとMIDIファイルをMIDItoGCScoreにドラッグ&ドロップしたときに，末尾にスペースが入ってしまうみたいです．
取り除いてください．

---


## 必要なもの
- midiファイルを書き出せるDAW

## 手順
1. 曲のタイミングに合わせてDAW上でノートを打ち込みます．このときターゲットの種類で以下のようにノートの音階を分けるようにします．

- hit/hold
- critical/dualhold
- slide/slidehold
- dualslide
- beat
- scratch
- adlib

> **補足**\
> 単押しと長押しはノートの長さで区別されます．譜面変換時にその基準となる長さの入力が必要です\
> 誤差の関係上，基準と同じ長さのノーツはうまく長押しに変換できません\
> スライドの方向は，DAWの打ち込み操作で表現することができません．申し訳NASA

2. **拍子とテンポを埋め込むフォーマット**で，midiファイルを書き出します

    例としてReaper v6.23 の場合のExport MIDIウィンドウはこんな感じになっています．\
    ここで，`Multitrack MIDI file` を選択し，`Embed project tempo/time signature changes`にチェックをいれます\
    他のDAWも似たような感じで操作してください

    <img src="images/reaper6.2.3_ExportMidi.png" width="400">

1. MIDItoGCScoreを起動し，アプリの指示に従って操作します．
1. "譜面データを作成しました"と表示されれば変換成功です．
1. notes.jsonがmidiファイルと同じディレクトリに作成されます．
1. score.json内のtempo, time_signature, notesを削除し，以下のように置き換えます
```json
{
    "header": {
        "time_marker_file_name": "notes.json",
    },
    "target": {
        "notes_file_name": "notes.json",
    }
}
```
7. notes.jsonをscore.jsonと同じディレクトリに配置すれば，シミュレーターから参照できるようになります．


