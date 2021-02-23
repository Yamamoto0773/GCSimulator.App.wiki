### **ver 0.2.6 or later**

# ターゲットの移動アニメーション
このページではターゲットに移動アニメーションをつける方法について解説します．

旧TargetAnimation(**v0.2.5以前**)については [こちら](target_animation)を御覧ください．

<br>
<br>


## ターゲットアニメーションの付け方

ターゲットに移動アニメーションをつける方法は2通りあります．

- ターゲット1つに対して個別につける
- 移動アニメーションを参照してつける

### ターゲット1つに対して個別につける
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

### アニメーションを参照してつける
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



## ターゲットアニメーションの書き方

`animation` 要素の中身の書き方については，[解説記事](target_animation_v2_detail) を参照してください．

