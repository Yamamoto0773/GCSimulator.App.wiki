**v0.2.6 or later**

# ターゲットアニメーションの書き方．

ここでは，ターゲットアニメーションの具体的な書き方について解説しています．

ターゲットアニメーションのデモ譜面はこちらで公開しています．参考にどうぞ\
[v0.2.6AnimationDemo](https://github.com/Yamamoto0773/GCSimulator.App/releases/tag/v0.2.6)



## 共通キーワード
### type
アニメーションの種類．v0.2.6では，linear, course, wheelに対応しています．
省略するとlinearが適用されます．

### use_hit2
ターゲットの見た目をhit2にするか．省略するとtrueが適用されます．


# Linear Animation
直線で動くアニメーションを作成します．

```json
{
    "animation": {
        "type": "linear",
        "speed": 0.5,
        "direction": "left",
        "start_at": "-2/4",
        "end_at": "-1/4",
        "draw_line": true
    }
}
```

### draw_line
ターゲットが移動する軌跡を描画するか．trueかfalseで指定します．省略するとtrueが適用されます．

### start_at
アニメーションの開始タイミング．[ScorePosition](keyword#ScorePosition)か -[Fraction](keyword#Fraction)で指定．\
"-1/4"とすると，ターゲットのタイミングより4分音符1つ分前からアニメーションがスタートします．\
"3"とすると，3小節目からアニメーションがスタートします．
省略すると，ターゲットが出現するタイミングが適用されます．

### end_at
アニメーションの終了タイミング．start_atと同じように記述します．省略すると，アバターと重なるタイミングが適用されます．

### speed
移動速度．アバターの移動速度に対する比率．省略すると1.0が適用されます

### direction
アニメーションの方向．2パターンで指定できます．

**角度で指定する場合**\
カメラから見たときのターゲットが来る方向．スライドの向きと同じように記述します．
スライドターゲットの場合この値は無視され，スライドの向きが適用されます．
スライドターゲット以外の場合は省略すると"up"が適用されます．

> TIPS: 
> アニメーションが終了する時のカメラの姿勢に基づいて，方向が決定されます．\
> カメラの姿勢の影響を受けることに注意してください．

**ベクトルで指定する場合**\
ターゲットが来る方向を [Vector](keyword#Vector) か [Spherical](keyword#Spherical) で指定できます．

### start_pos
ターゲットアニメーションの開始地点．[Vector](keyword#Vector) か [Spherical](keyword#Spherical) で指定．任意の位置からAvatarに向かってターゲットを動かしたいときに使えます．

このキーワードを使うと，`direction`, `speed` キーワードは無視されます．


# Course Animation
animationの中にwaypointsキーワードを使うことで，コースラインを辿るターゲットアニメーションを作成します．

```json
{
   "animation": {
        "type": "course",
        "speed": 2.5,
        "start_at": "-12/4",
        "end_at": "-1/4",
        "waypoints": [
            {
                "type": "sin_wave",
                "start_at": "0/1",
                "end_at": "2/8",
                "forward": "sph(0,0,1)",
                "up": "sph(0, 90,1)",
                "interval":  "1/8",
                "amp_scale": 5,
            }
        ]
    }
}
```

### start_at
アニメーションの開始タイミング．[ScorePosition](keyword#ScorePosition)か -[Fraction](keyword#Fraction)で指定．\
"-1/4"とすると，ターゲットのタイミングより4分音符1つ分前からアニメーションがスタートします．\
"3"とすると，3小節目からアニメーションがスタートします．
省略すると，ターゲットが出現するタイミングが適用されます．

### end_at
アニメーションの終了タイミング．start_atと同じように記述します．省略すると，アバターと重なるタイミングが適用されます．

### speed
移動速度．アバターの移動速度に対する比率．省略すると1.0が適用されます

### waypoints
コースラインと同じように記述します．記述方法の詳細については [courseline.waypoints](course_line_waypoints) をご覧ください．

ターゲットアニメーションの場合，Targetの位置が原点になるため，形状の定義が逆時系列順になることに注意してください．また，waypoints内の `start_at`, `end_at` は アニメーションの終了タイミングからの相対的な時間になります．
そのため，[Fraction](keyword#Fraction)か +[Fraction](keyword#Fraction)で指定してください．

> TIPS:\
> CourseAnimationの線は， EDIT画面で `u`キーを押すことでon/offできます．

# Wheel Animation
観覧車アニメーションを作成します．

```json
{
    "animation": {
        "type": "wheel",
        "draw_line": true,
        "course_name": "arc2",
        "speed": 1.0,
        "start_at": "-10/1",
        "end_at": "+10/1",
    },
}
```

### draw_line
ターゲットが移動する軌跡を描画するか．trueかfalseで指定します．省略するとtrueが適用されます．

### course_name
観覧車の元になるコースラインの名前．
[courseline.waypoints.name](course_line_waypoints#name) で設定した名前を指定します．
形状が `arc` 以外の場合はエラーになります．

### speed
回転速度．アバターの移動速度に対する比率．省略すると1.0が適用されます

> TIPS:\
> コースラインの角度量，ターゲットの個数，`speed` 値で，ターゲットの並び方が
> 変化します．等間隔に並べるには これらの値を手動で調節してください．

> TIPS:\
> `arc` コースラインに位置しないターゲットは無視され，アニメーションがつきません


### start_at [option]
**[v0.2.8 or later]**\
観覧車の線の表示開始タイミング．
[ScorePosition](keyword#ScorePosition)か，-[Fraction](keyword#Fraction)で指定．
相対指定の場合，ノーツの判定タイミングからの時間になります．

省略した場合はノーツの表示タイミングが採用されます．


### end_at [option]
**[v0.2.8 or later]**\
観覧車の線の表示終了タイミング．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．
相対指定の場合，ノーツの判定タイミングからの時間になります．

省略した場合は，ノーツ判定時点のコースライン後方の長さが採用されます．

