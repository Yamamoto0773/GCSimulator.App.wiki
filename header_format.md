### **ver 0.2.x**

# headerセクションの記述方法
このページではheaderセクションの記述方法について説明します．

```json
{
    "header": {
        "version": "0.1.0",
        "time_signature": [
            {
                "at": "1",
                "value": "4/4"
            }
        ],
        "tempo": [
            {
                "at": "1:1/1",
                "value": 120
            }
        ],
        "stage_start_at": 0,
        "stage_end_at": 105,
        "music": {
            "path": "music.wav",
            "volume": 0.5,
            "play_start_delay": 0.225
        },
        "high_speed": 1.0,
        "designers": [
            {
                "title": "Notes Designer",
                "name": "aaa"
            },
            {
                "title": "Cource Line Designer",
                "name": "bbb"
            }
        ]
    }
}
```

## version
この譜面データが作られたときのアプリのバージョン

## time_signature
拍子情報\
"at"に，小節番号を記述

## tempo
テンポ情報

## stage_start_at [オプション]
ステージの開始タイミング．秒指定

## stage_end_at [オプション]
ステージの終了タイミング．秒指定

## music
曲に関する情報
### path
音楽ファイルへのパス\
~~コーデックはwav, mp3, ogg, aiffをサポートしています．~~\
ぼくの確認ミスでした．とりあえずwavのみ対応です

### volume
音量

### play_start_delay [オプション]
曲の再生開始のオフセット．秒指定．
0.5とすると，ステージの時間が0.5秒になったときに再生開始されます．

## high_speed
曲のテンポに対するアバターの相対的な速度

## designers [オプション]
譜面制作者とか書けます