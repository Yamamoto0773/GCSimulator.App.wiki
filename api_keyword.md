### **ver 0.2.2 or later**

# 特殊キーワード 一覧
譜面データの一部の場所で使える特殊キーワードを紹介しています．

### 使える場所
- camera.animation.position_keys.origin
- camera.animation.rotation_keys.look_at
- target.animation.direction  (linearAnimationのみ)
- target.animation.start_pos  (linearAnimationのみ)

# CourseLine
コースラインに関係する情報にアクセスできます

## Level 1 keyword
## at
データを取得したい形状を，時間で絞りこみます．
atの中は [ScorePosition](keyword#ScorePosition) で指定します．
```json
{
    "origin": "@course.at(2:3/4).<level2_keyword>"
}
```

## named
データを取得したい形状を，名前で絞りこみます．
namedの中は [courseline.waypoints.name](course_line_waypoints#name)で設定した名前を記述します．
```json
{
    "origin": "@course.named(aiueo).<level2_keyword>"
}
```

## Level 2 keyword

## axis_begin
spiral/arc/polygon系コースラインの軸の始点座標を取得します．\
polygonコースラインでは多角形の，arcコースラインでは円の中心座標になります．

<img src="images/axis_begin_end.png" width="300">

### 使い方
以下のように記述することで，タイミング2:3/4を含むコースラインの軸の始点座標を取得できます．\

```json
{
    "origin": "@course.at(2:3/4).axis_begin"
}
```

指定したタイミングを含むコースラインが軸を持たない形状(linearなど)の場合，エラーになります．

## axis_end
spiral/arc/polygon系コースラインの軸の終点座標を取得します．\
polygonコースラインでは多角形の，arcコースラインでは円の中心座標になります．

<img src="images/axis_begin_end.png" width="300">

### 使い方

以下のように記述することで，タイミング2:3/4を含むコースラインの軸の終点座標を取得できます．\
atの中は [ScorePosition](keyword#ScorePosition) で指定します．
```json
{
    "origin": "@course.at(2:3/4).axis_end"
}
```

指定したタイミングを含むコースラインが軸を持たない形状(linearなど)の場合，エラーになります．

## radius
spiral/arc/circle 形状の半径を取得します．
データを持たない形状の場合，エラーになります．

## axis
形状の軸を取得します．
データを持たない形状の場合，エラーになります．

## forward
sin/square/triangle 形状の 波の進行方向を取得します．
データを持たない形状の場合，エラーになります．

## up
sin/square/triangle 形状の 波の上方向を取得します．
データを持たない形状の場合，エラーになります．


# Avatar
アバターに関する情報にアクセスできます．

## pos
任意のタイミングでのアバターの位置を取得します．

### 使い方
以下のように記述することで，タイミング2:3/4時点でのアバターの位置を取得できます．

atの中は [ScorePosition](keyword#ScorePosition) で指定します．
```json
{
    "origin": "@avatar.at(2:3/4).pos"
}
```

## forward
任意のタイミングでのアバターの進行方向を取得します．

### 使い方
以下のように記述することで，タイミング2:3/4時点でのアバターの進行方向を取得できます．

atの中は [ScorePosition](keyword#ScorePosition) で指定します．
```json
{
    "origin": "@avatar.at(2:3/4).forward"
}
```



