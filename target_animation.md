### **ver 0.2.5 or earlier**

# ターゲットの移動アニメーション [v0.2.5 以前]

現在のTargetAnimation (**v0.2.6以降**) については [こちら](target_animation_v2)を御覧ください．

<br>
<br>


ターゲットに移動アニメーションをつける方法は2通りあります．

- ターゲット1つに対して個別につける
- 移動アニメーションを参照してつける

## ターゲット1つに対して個別につける
以下のように，note1要素の中にanimation要素を追加します．
```json
{
    "target": {
        "notes": [
            {
                "type": "hit",
                "at": "1:4/4",
                "animation": {
                    "type": "linear",
                    "speed": 0.5,
                    "direction": "left",
                    "start_at": "-2/4",
                    "end_at": "-1/4",
                    "draw_line": true
                }
            }
        ]
    }
}
```
animationの中のキーワードの意味は以下の通りです．
### type
アニメーションの種類．今のところlinearのみしか対応してないです．省略するとlinearが適用されます．

### speed
移動速度．アバターの移動速度に対する比率．省略すると1.0が適用されます

### direction
カメラから見たときのターゲットが来る方向．スライドの向きと同じように記述できます．
スライドターゲットの場合この値は無視され，スライドの向きが適用されます．
スライドターゲット以外の場合は，省略すると"up"が適用されます．

### start_at
アニメーションの開始タイミング．[ScorePosition](keyword#ScorePosition)か -[Fraction](keyword#Fraction)で指定．\
"-1/4"とすると，ターゲットのタイミングより4分音符1つ分前からアニメーションがスタートします．\
"3"とすると，3小節目からアニメーションがスタートします．
省略すると，ターゲットが出現するタイミングが適用されます．

### end_at
アニメーションの終了タイミング．start_atと同じように記述します．省略すると，アバターと重なるタイミングが適用されます．

### draw_line
ターゲットが移動する軌跡を描画するか．trueかfalseで指定します．省略するとtrueが適用されます．


## アニメーションを参照してつける
animationの要素にnameを使って名前をつけ，notesからそれを参照してアニメーションをつけます．
同じアニメーションを複数のノーツにつけたい場合はこちらがおすすめです．

```json
{
    "target": {
        "notes": [
            {                
                "type": "hit",
                "at": "17:6/32",
                "color": "rgb(0.4, 1, 0.7)",
                "animation_of": "32nd"
            },
            {
                "type": "hit",
                "at": "17:4/16",
                "color": "rgb(0.4, 1, 0.7)",
                "animation_of": "32nd"
            }
        ],
        "animations": [
            {
                "name": "32nd",
                "type": "linear",
                "speed": 0.5,
                "direction": "left",
                "draw_line": true
            }
        ]
    }
}
```
### name
アニメーションの名前

### animation_of
アニメーションを名前で参照してつける．

