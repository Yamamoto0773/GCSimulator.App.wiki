# 譜面データの作り方

ここでは，譜面づくりの進め方について軽く説明します．

## JSONについて
譜面データはすべてJSONというフォーマットでテキスト形式で記述していきます．

JSONは以下のような感じで構成されています．
```json
{
    "class": "japanese",
    "teacher": "keiko",
    "students": [
        {
            "name": "taro",
            "age": 10
        },
        {
            "name": "hanoko",
            "age": 8
        }
    ]
}
```
JSONの特徴は主に以下のとおりです．
- すべて， `"データの名前": "データの値"`という形式である
- 中括弧{}でデータをグループ化して表す
- 大括弧[]でデータを並列化して表す
- 中括弧{}の中のデータの順番は関係ない．入れ替えても問題なし
- 二重引用符""で囲まれていない部分のスペースや改行は関係ない．消しても問題なし．つまり以下のようにしてもOK．
    > ```json
    > {"class":"japanese","teacher":"keiko","students":[{"name":"taro","age": 10},{"name":"hanoko","age": 8}]}
    > ```


## 必要なもの
必須
- jsonを書くためのエディタ (ぼくのおすすめはVSCodeというエディタ)\
  ※メモ帳は絶対オススメしません
- やる気

あるとうれしい
- midi書き出しができるDAW

## 譜面データテンプレート

<details><summary>テンプレート (これ単体で動きます)</summary><div>

```json
{
    "header": {
        "version": "0.1.0",
        "time_signature": [
            {
                "at": "1:1/1",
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
            "play_start_at": 0.0
        },
        "high_speed": 1.0,
        "designers": [
        ]
    },
    "target": {
        "reader_settings": {
            "use_hit2_in_animation": true
        },
        "common_settings": {
            "appear_at": "-5s"
        },
        "type_settings": [
            {
                "type": "hit",
                "color": "rgb(1, 1, 1)"
            },
            {
                "type": "hit2",
                "color": "rgb(0, 1, 1)"
            },
            {
                "type": "critical",
                "color": "rgb(0, 0, 1)"
            },
            {
                "type": "hold",
                "color": "rgb(1, 1, 0)"
            },
            {
                "type": "dualhold",
                "color": "rgb(1, 0.5, 0)"
            },
            {
                "type": "slide",
                "color": "rgb(1, 0, 1)"
            },
            {
                "type": "beat",
                "color": "rgb(0, 1, 1)"
            },
            {
                "type": "scratch",
                "color": "rgb(0, 1, 0)"
            },
            {
                "type": "dualslide",
                "color": "rgb(0, 1, 1)"
            },
            {
                "type": "slidehold",
                "color": "rgb(1, 0, 1)"
            }
        ],
        "notes": [
            {
                "type": "hit",
                "at": "2"
            }
        ],
        "animations": [            
        ]
    },
    "course_line": {      
        "waypoints": [
            {
                "type": "linear",
                "start_at": "1",
                "direction": "vec(0, 0, 1)"
            },
            {
                "type": "linear",
                "start_at": "200",
                "direction": "vec(0, 0, 1)"
            }
        ]
    },
    "camera": {
        "animation": {
            "position_keys": [
                {
                    "parent": "avatar",
                    "position": "sph(-140, -30, 5)",
                    "follow": true
                },
                {
                    "end_at": "200",
                    "option": "use_prev"
                }
            ],
            "rotation_keys": [
                {
                    "look_at": "avatar"
                },
                {
                    "end_at": "200",
                    "option":"use_prev"
                }
            ]
        }
    }
}
```


</div></details>


## 作り方

あくまで，僕が一番作りやすいと思っている順番です．人によっては，手順を入れ替えたほうがやりやすいかもしれません．

主な流れとしては，
1. ターゲットのタイミング配置考える
2. コースライン考える
3. カメラワークつくる
4. ターゲットの移動アニメーションつける

です．2,3,4はシミュレータで確認しながら作るのがいいと思います．

### ターゲットのタイミング配置
[解説ページ](target_format)

### コースラインの描き方
[解説ページ](course_line_format)

### カメラワークの付け方
[解説ページ](camera_format)

### ターゲットの移動アニメーションの付け方
[解説ページ](target_animation)

## 譜面ディレクトリの配置
シミュレータを起動する前に，譜面データのディレクトリを指定の場所に配置する必要があります．\
ディレクトリの名前に日本語は使えません．
譜面データのディレクトリが1つもない場合は，アプリが起動しません．


### Windowsの場合
パスは，GCSimulator.exeがあるディレクトリから `GCSimulator_Data/StreamingAssets/Scores`です．
```
Root Directory 
|- GCSimulator.exe
|- GCSimulator_Data
    |- StreamingAssets
        |- Scores
```

### Macの場合
Finder上で，GCSimulator.appを右クリックし，"パッケージの内容を表示"をクリック．\
そこから，`Contents/Resources/Data/StreamingAssets/Scores`です．
