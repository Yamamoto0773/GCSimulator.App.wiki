DAWでターゲットのタイミングをノートとして打ち込みそれをmidiファイルに書き出すことで，簡単にターゲット配置ができます．

## 必要なもの
- midiファイルを書き出せるDAW

## 手順
1. 曲のタイミングに合わせてDAW上でノートを打ち込みます．このときターゲットの種類でノートの音階を分けるようにします．
1. **拍子とテンポを埋め込むフォーマット**で，midiファイルを書き出します
1. MIDItoGCScoreを起動し，アプリの指示に従って操作します．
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
6. notes.jsonをscore.jsonと同じディレクトリに配置すれば，シミュレーターから参照できるようになります．


