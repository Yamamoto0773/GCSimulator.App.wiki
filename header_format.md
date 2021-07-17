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
        "title": "shining star",
        "artist": "ARTIST",
        "subtitles": [
            "Subtitle1",
            "Subtitle2",
        ],
        "difficulty_class": 2,
        "stage_name": {
            "text": "DEMO",
            "text_top_color": "rgbf(0, 1, 1)",
            "text_bottom_color": "rgbf(0, 1, 1)"
        },
        "level_num": 8,
        "music": {
            "path": "music.wav",
            "volume": 0.5,
            "play_start_delay": 0.225
        },
        "high_speed": 1.0,
        "default_skin_type": "brightness",
        "title_cutin": {
            "path": "title2.png",
            "width": 0.7,
        },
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

## stage_start_at [option]
ステージの開始タイミング．秒指定

## stage_end_at [option]
ステージの終了タイミング．秒指定


`stage_start_at`, `stage_end_at`, `music.play_start_delay` の関係性は次の図をご覧ください

<img src="images/gcsimTimeline.png" width="700">


## music
曲に関する情報
### path
音楽ファイルへのパス\
~~コーデックはwav, mp3, ogg, aiffをサポートしています．~~\
ぼくの確認ミスでした．とりあえずwavのみ対応です

### volume
音量

### play_start_delay [option]
曲の再生開始のオフセット．秒指定．
0.5とすると，ステージの時間が0.5秒になったときに再生開始されます．

## high_speed
曲のテンポに対するアバターの相対的な速度

## title_cutin [option]
ステージ開始時にタイトルロゴ演出を入れたい場合に必要．

### path
画像へのパス．pngとjpgは動作確認済み．

### width
画像の横幅．1.0 でゲーム画面の横幅と同じサイズになります．

### start_at [option]
演出開始のタイミング．秒指定

### end_at [option]
演出終了のタイミング．秒指定

### transition [option]
遷移時間．秒指定

### pos [option]
表示する位置．
`"pos": "(0.3, 0.5)"`のように指定．

(0.0, 0.0)で画面の左上，(1.0, 1.0)で画面の右下になります．

## designers [option]
譜面制作者とか書けます


---

### **v0.2.6 or later**

## title
曲名
## artist [option]
アーティスト
## subtitles [option]
サブタイトル
## difficulty_class
難易度区分．以下の表のように0～3の数値で指定．
この値に基づいてグルーヴゲージの増減量が決定されます．

|||
|-|-|
|easy|0|
|normal|1|
|hard|2|
|extra|3|

## stage_name [option]
難易度を表す名前をカスタムしたい場合に必要．
### text
UI用に表示される名前
### text_top_color
テキストの上側の色
### text_bottom_color
テキストの下側の色

> TIPS: \
> gcsimが内部で設定しているデフォルトの色は次のとおりです．
> |diffculty|text_top_color|text_bottom_color|
> |-|-|-|
> |simple|`rgbf(0.75, 1.00, 1.00)`|`rgbf(0.75, 1.00, 1.00)`|
> |normal|`rgbf(1.00, 1.00, 0.75)`|`rgbf(1.00, 1.00, 0.75)`|
> |hard|`rgbf(1.00, 0.75, 0.75)`|`rgbf(1.00, 0.75, 0.75)`|
> |extra|`rgbf(1.00, 1.00, 1.00)`|`rgbf(0.50, 0.50, 0.50)`|

## level_num [option]
レベルを表す数値．


---
### **v0.2.9 or later**

### default_skin_type
ターゲットエフェクトのデフォルトスキン．

brightnessかsystem_starのどれか．

参考: [targeteffect_summary](targeteffect_summary)