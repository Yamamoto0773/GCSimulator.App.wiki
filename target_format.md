### **ver 0.2.x**

# targetセクションの記述方法

このページではtargetセクションの記述方法について説明します．

## ターゲットの一括設定
[解説ページ](target_settings)

## midiファイルからターゲット配置を生成する
[解説ページ](gen_notes_from_midi)

## ターゲット記述のオプション
ターゲット記述に関する設定ができます．
```json
{
    "target": {
        "reader_settings": {
            "use_hit2_in_animation": true,
            "force_apply_hit2_color_to_animated_hit": false,
            "permit_free_direction_in_slide_animation": false
        },
    }
}
```
### use_hit2_in_animation
移動アニメーションをつけたHITターゲットを自動でHIT2として扱うかの設定．デフォルトはtrue

### force_apply_hit2_color_to_animated_hit
`use_hit2_in_animation`で見た目をHIT2にした後に，色もHIT2と同じものを使うかの設定．デフォルトはfalse

### permit_free_direction_in_slide_animation
Slideの方向と関係ない方向から飛来させたいときに使うオプション．デフォルトはfalse．

ちなみに本家はSlideの方向とコース外からやって来る方向を一致させています．


## ターゲット配置のフォーマット
以下のように，notesの中に時系列に書いていきます．
```json
{
    "targets": {
        "notes": [
            {
                "type": "hold",
                "at": "2:1/1",
                "end_at": "3:1/1"
            },
            {
                "type": "hit",
                "at": "4:2/8",
                "color": "#ff0000"
            },
            {
                "type": "slide",
                "at": "4:3/8",
                "direction": "up_left",
                "appear_at": "-5s",
                "color": "rgb(0, 1.0, 0)"
            },
            {
                "type": "dualslide",
                "at": "4:3/8",
                "direction": "up_left",
                "direction2": "up_right"
            }
        ]
    }
}
```

### type
ノーツの種類．hit,hit2,critical,hold,slide,scratch,beat,dualhold,slidehold,dualslide,adlibのいずれか
### at
タイミング．`"a:b/c"`みたいな感じで記述．a小節目のc分音符b個目 みたいな意味\
たとえば，10小節目の4分音符3つ目だったら，"10:3/4"みたいな感じになります．
### end_at
[ロングターゲットのみ]\
終点のタイミング
### direction
[スライド系ターゲットのみ]\
スライドの方向．0〜360の範囲でdegreesで指定したり，upみたいな表記も使えます．使えるキーワードとその対応は以下の通り．
|キーワード|degrees|
| ---- | ---- |
|  right  |  0  |
|  up_right  |  45  |
|  up  |  90  |
| up_left  |  135  |
| left  |  180  |
| down_left  |  225  |
|  down  |  270  |
|  down_right  |  315  |

加えて，同じ方向のdualslideのように微妙に角度をずらしたいときは以下のキーワードが使用できます．\
lcw, lccwは斜めdualslude用の角度幅です．
|キーワード|degrees|
| ---- | ---- |
|lcw|-6|
|lccw|+6|
|cw|-10|
|ccw|+10|

使うときは"up_left_cw"のように，アンダーラインで区切って指定します．

### direction2
[dualslideのみ]\
もう片方のスライドの向き

### color [オプション]
ノーツの色．
rgbで指定する場合は，"rgb(1,1,1)"のように各要素を0～1の範囲で指定．\
HTMLカラーコードで指定する場合は，"#ffffff"のように指定．

### appear_at [オプション]
ターゲットの出現タイミング．0以下の秒数指定．"-5s"とすると5秒前にターゲットが出現する．

### animation [オプション]
ターゲットの移動アニメーション．[解説ページ](target_animation)
