**v0.2.3 or later**

# 背景色の制御

## 概要

背景色の設定は，`background.animation.color_keys`の中に記述することで行います．\
また，カメラやコースラインの時と同様に，`backgournd.animation.color_keys_file_name`にファイル名を指定すれば，
別ファイルに書くことも可能です．

### score.jsonに書く場合
```json
{
    "background": {
        "animation": {
            "color_keys": [
                {
                    "since": 1,
                    "map": {
                        "123": "rgbf(0,0,1)",
                        "789": "rgbf(1,1,1)"
                    }
                },
                {
                    "start_at": 3,
                    "keep_at": 4,
                    "map": {
                        "123": "rgbf(1,0,1)",
                        "789": "rgbf(0,0,0)"
                    }
                }
            ]
        }
    }
}
```

### 別ファイルに書く場合
score.json側
```json
{
    "background": {
        "animation": {
            "color_keys_file_name": "color_keys.jsonc"
        }
    }
}
```

color_keys.jsonc側
```json
{
    "background": {
        "animation": {
            "color_keys": [
                // ここに書いていく
            ]
        }
    }
}
```

背景色は下の図のように9箇所の色を指定して作成します．
あるタイミングでの背景色を時系列に記述していけば，背景色をなめらかに変化させることもできます．

<img src="images/color_board.png" height="400">


背景の記述には，記述量を減らす目的で以下のプリセットが用意されています．
- あるタイミングを指定して背景色を設定 (at)
- フェードインする背景色を設定 (start_at, keep_at)
- 点滅する背景色を設定 (start_at, keep_at, fade_at, end_at)
- 固定背景色を設定 (since)


## 共通キーワード
### map
背景色の設定は，`map`中に，場所と色の対応を記述することで行います．
下の場合だと，1,2,3(画面上側)を青色に，7,8,9(画面下側)を白に設定しています．\
コロンの左側が画面の位置を表した番号，右側が [Color](keyword#Color) で色を指定します．
設定されない場所の色は，黒色になります．

```json
{
    "since": 1,
    "inherit": true,
    "map": {
        "123": "rgbf(0,0,1)",
        "789": "rgbf(1,1,1)"
    }
},
```

### inherit [option]
前回の要素の背景色をそのまま引き継ぐときに`true`にします．
そのまま`map`で色を指定すれば，特定の箇所だけ色を上書きすることができます．

省略すると 背景色は引き継がれません.



## あるタイミングを指定して背景色を設定

<img src="images/color_key_at.png" width="500">

一番基本的なパターンです．

```json
{
    "at": "2",
    "inherit": true,
    "map": {},
    "keep_until": "3",
}
```

### at
背景色を設定するタイミング．[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### keep_until [option]
背景色を維持するタイミング．[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．



## フェードインする背景色を設定
<img src="images/color_key_in.png" width="500">

前回の要素の色からフェードインする背景を作ります．

start_atのときの色は，前回の要素の色が使われます．

```json
{
    "start_at": "2",
    "keep_at": "+1/1",
    "inherit": true,
    "map": {},
}
```

### start_at
フェードインを開始するタイミング．[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### keep_at [option]
フェードインを終了するタイミング．[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

省略すると，start_atと同じタイミングになります．




## フェードイン/アウトする背景色を設定
<img src="images/color_key_inout.png" width="500">

前回の要素の色からフェードインし，黒色へフェードアウトする背景を作ります．
主に，一瞬だけ光るフラッシュ演出に使われます．

start_atは前回の要素の色，keep_atとfade_atに今回の要素の色，end_atは黒色が使われます．

```json
{
    "start_at": "2",
    "keep_at": "+1/1",
    "fade_at": "+1/1",
    "end_at": "+1/1",
    "inherit": true,
    "map": {},
}
```

### start_at
フェードインを開始するタイミング．[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### keep_at [option]
フェードインを終了するタイミング．[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

省略すると，start_atと同じタイミングになります．

### fade_at
フェードアウトを開始するタイミング．[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### end_at 
フェードアウトを終了するタイミング．[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### 備考
fade_atとend_atのうち，どちらかのキーワードがないとこのプリセットになりません．
fade_atを省略した場合は，keep_atと同じタイミングになり，
end_atを省略した場合は，fade_atと同じタイミングになります．



## 固定背景色を設定
<img src="images/color_key_since.png" width="500">

次の要素のタイミングまで，設定した背景色を維持します．

```json
{
    "since": "2",
    "inherit": true,
    "map": {},
}
```

### since
背景色を設定するタイミング．[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

