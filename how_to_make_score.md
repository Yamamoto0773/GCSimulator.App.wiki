### **ver 0.2.x**

# 譜面データの作り方

ここでは，譜面づくりの進め方について軽く説明します．

# 予備知識/JSONについて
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


# 必要なもの
必須
- jsonを書くためのエディタ (ぼくのおすすめはVSCodeというエディタ)\
  ※メモ帳は絶対オススメしません
- やる気

あるとうれしい
- midi書き出しができるDAW




# 譜面制作の流れ

あくまで，僕が一番作りやすいと思っている順番です．人によっては，手順を入れ替えたほうがやりやすいかもしれません．

主な流れとしては，

0. 譜面ディレクトリの作成
1. 初期設定
1. ターゲットのタイミング配置考える
1. コースライン考える
1. カメラワークつくる
1. ターゲットの移動アニメーションつける

です．2,3,4はシミュレータで確認しながら作るのがいいと思います．

## 0. 譜面ディレクトリの作成
1曲の譜面データ(音楽ファイルなど)は全て同じディレクトリの中に入れる必要があります．
ディレクトリの名前に日本語は使えません．

譜面ディレクトリを作成したら，以下の場所に配置します．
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


## 1. 初期設定
以下のテンプレートをコピペし，`score.json`という名前で譜面ディレクトリ内に保存します．

<details><summary>譜面データテンプレート (音楽ファイルの設定が正しければそのままで動きます)</summary><div>

```json
{
    "header": {
        "version": "0.1.6",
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
            "play_start_delay": 0.0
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
                "color": "rgb(0, 0.5, 1)"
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
                "color": "rgb(0.75, 0, 1)"
            }
        ],
        "notes": [
            {
                "at": "2",
                "type": "hit"
            }
        ],
        "animations": [
        ]
    },
    "course_line": {
        "forward_color": "rgb(0,1,1)",
        "backward_color": "rgb(1,1,1)",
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
        ],
        "cullings": [
            {
                "since": "1",
                "forward_length": "4/1",
                "backward_length": "4/1"
            }
        ]
    },
    "camera": {
        "animation": {
            "position_keys": [
                {
                    "parent": "avatar",
                    "position": "sph(-160, -30, 5)",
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

音楽ファイルは`music.wav`という名前に変更し，同じように譜面ディレクトリ内に保存します．\
曲のテンポや再生タイミングなどをいじりたい場合は，[headerセクションの記述方法](header_format)を参照してください．


## 2. ターゲットのタイミング配置
[解説ページ](target_format)

## 3. コースラインの描き方
[解説ページ](course_line_format)

## 4. カメラワークの付け方
[解説ページ](camera_format)

## 5. ターゲットの移動アニメーションの付け方
[解説ページ](target_animation)
