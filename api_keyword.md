### **ver 0.2.2 or later**

# 特殊キーワード 一覧
譜面データの一部の場所で使える特殊キーワードを紹介しています．


# Course Line

## axis_begin
spiral/arc/polygon系コースラインの軸の始点座標を取得します．\
polygonコースラインでは多角形の，arcコースラインでは円の中心座標になります．

### 使える場所
- camera.animation.position_keys.origin
- camera.animation.rotation_keys.look_at

### 使い方

以下のように記述することで，タイミング2:3/4を含むコースラインの軸の始点座標を取得できます．\
atの中は [ScorePosition](keyword#ScorePosition) で指定します．
```json
{
    "origin": "@course.at(2:3/4).axis_begin"
}
```

指定したタイミングを含むコースラインが軸を持たない形状(linearなど)の場合，エラーになります．


## axis_end
spiral/arc/polygon系コースラインの軸の終点座標を取得します．\
polygonコースラインでは多角形の，arcコースラインでは円の中心座標になります．

### 使える場所
- camera.animation.position_keys.origin
- camera.animation.rotation_keys.look_at

### 使い方

以下のように記述することで，タイミング2:3/4を含むコースラインの軸の終点座標を取得できます．\
atの中は [ScorePosition](keyword#ScorePosition) で指定します．
```json
{
    "origin": "@course.at(2:3/4).axis_begin"
}
```

指定したタイミングを含むコースラインが軸を持たない形状(linearなど)の場合，エラーになります．

