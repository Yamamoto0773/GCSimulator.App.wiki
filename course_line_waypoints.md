### **ver 0.2.x**

## コースラインの形状
このページでは，コースラインの形を制御する方法を解説します．

コードが長くなりがちなので，別ファイルに記述することをおすすめします．

ver0.2.0では，以下の形状をサポートしています．
- [直線](#直線)
- [円弧](#円弧)
- [正多角形](#正多角形)
- [螺旋円弧](#螺旋円弧,螺旋正多角形)
- [螺旋正多角形](#螺旋円弧,螺旋正多角形)
- [sin波](#sin波)
- [triangle波](#triangle波)
- [square波](#square波)


コースラインは以下のようにwaypointsの中に書いていきます．
```json
{
    "course_line": {
        "waypoints": [
            {
                "type": "linear",
                "start_at": "1:1/1",
                "direction": "vec(0, 0, 1)"
            },
            {
                "type": "arc_spiral",
                "start_at": "18:1/4",
                "end_at": "21:1/4",
                "end_angle": -720,
                "height": 1,
                "axis": "vec(0, 1, 0)"
            }
        ]
    }
}
```

## 全ての形状に共通のキーワード
### type
線の形状．line, arc, polygon, arc_spiral, polygon_spiral, sin_wave, triangle_wave, square_waveのいずれか

### start_at
線の始点のタイミング．[ScorePosition](api_keyword#ScorePosition)か，`+ 1/4`のように相対指定も可能．

### name
**v0.2.6** 以降で利用可能．
形状に名前をつけられます．つけた名前は [CourseLineAPI](api_keyword#CourseLine) で利用できます．

## 直線以外の形状に共通のキーワード
### end_direction [オプション]
終点の方向．省略すると前回の頂点の方向が適用されます．

> note \
> 1つの形状を描いた後に，すぐ別の方向に線を伸ばしたいときにこのキーワードを使用します．\
> 下図の1番がend_directionを使用しなかった場合の線の向き，2番がend_directionを使って向きを指定したときの例です．\
> ![end_directionについて](images/end_direction_demo.png)

# 直線
```json
{
    "type": "linear",
    "start_at": "1:1/1",
    "direction": "vec(0, 0, 1)"
}
```
### direction
線の方向．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定

# 円弧
```json
{
    "type": "arc",
    "start_at": "18:1/4",
    "end_at": "+ 3/1",
    "start_angle": 90,
    "end_angle": -720,
    "axis": "vec(0, 1, 0)"
}
```
![](images/polygon_axis.png)

### axis
円の軸．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定．省略すると"vec(0,1,0)"が適用されます．

### start_angle [オプション]
始点の角度．省略すると0が適用されます．

### 終了条件
以下のキーワードのうち，2つが必要です
### end_at 
終点のタイミング．[ScorePosition](keyword#ScorePosition)か+[Fraction](keyword#Fraction)で指定．
### end_angle
終点の角度
### angle_diff [end_angleが指定されていない場合に利用可能]
始点と終点の角度の差
### radius
円の半径

# 正多角形
```json
{
    "type": "polygon",
    "start_at": "18:1/4",
    "side_interval": "1/4",
    "start_angle": 90,
    "end_angle": -720,
    "axis": "vec(0, 1, 0)",
    "vertex": 4
}
```
### axis
多角形の軸．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定．

### vertex
頂点数．省略すると4が適用されます．

### start_angle [オプション]
始点の角度．省略すると0が適用されます．

### 終了条件
radius, end_angle, end_at, side_intervalのうち，2つが必要です．
### radius
正多角形の中心から，頂点までの距離
### end_angle
終点の角度．start_angleとend_angleの差が多角形の頂点で表現できない角度の場合，切り捨てられます．\
たとえば，四角形で400度を指定すると，内部的に360度として扱われます．
### end_at
終点のタイミング．[ScorePosition](keyword#ScorePosition)か+[Fraction](keyword#Fraction)で指定．
### side_interval [end_angleが指定されている かつ end_atが指定されていない場合に利用可能]
1辺の時間的長さ．"1/4"とすると，アバターが1辺あたり4分音符1つ分の間隔で進む．

### cw [オプション，end_angleを指定しない場合に利用可能]
どちら向きに回るかの指定．trueにすると時計回りに，falseにすると反時計回りに回る．
省略するとtrueが適用される．


# 螺旋円弧,螺旋正多角形
```json
{
    "type": "arc_spiral",
    "start_at": "30:1/4",
    "end_at": "+ 3/1",
    "start_angle": 0,
    "end_angle": -360,
    "height_scale": 0.1,
    "axis": "vec(0.3, -1, 0)"
}
```
螺旋なしバージョンに加えて，次のキーワードが必要
### height_scale
1周あたりの高さの比率．
大きいほど螺旋の高さが大きくなります．\
値の範囲に制限はありませんが，だいたい0.1～2の範囲になると思います．


# sin波
```json
{
    "type": "sin_wave",
    "start_at": "34:1/4",
    "end_at": "+ 3/1",
    "start_angle": 90,
    "interval": "1/4",
    "amp_scale": 0.5,
    "forward": "vec(0, 0, 1)",
    "up": "vec(0, 1, 0)"
}
```
![](images/sin_wave.png)

**v0.2.9 or later**\
90度刻み制限は廃止され，自由な角度のsin波が描けるようになりました

### start_angle [オプション]
始点の角度．

### interval
sin(t) [0 <= t <= π/2] の軌跡にかかる時間．分数で指定．\
"1/4"とすると，4分音符1つ分の時間をかけてアバターがsin(0)からsin(π/2)までの区間を動くようになる．\
省略すると"1/4"が適用される．

### amp_scale
sin(π/2) と π/2の長さの比．大きいほど縦に長い波形になる．省略すると1.0が適用される．

### forward
波形が進む方向．一般的な2次元のグラフの右方向に相当．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定．省略すると，vec(0,0,1)が適用される．

### up
波形の上方向．一般的な2次元のグラフの上方向に相当．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定．省略すると，vec(0,1,0)が適用される．

### 終了条件
次の2つのキーワードのうち，1つが必要です．
### end_angle
終点の角度．

### end_at
終点のタイミング．[ScorePosition](keyword#ScorePosition)か+[Fraction](keyword#Fraction)で指定．

# triangle波
sin波と同じ
```json
{
    "type": "triangle_wave",
    "start_at": "34:1/4",
    "end_at": "37:1/4",
    "start_angle": 90,
    "interval": "4/1",
    "amp_scale": 0.5,
    "forward": "vec(0, 0, 1)",
    "up": "vec(0, 1, 0)"
}
```

# square波
```json
{
    "type": "square_wave",
    "start_at": "10:3/4",
    "start_vertex": 0,
    "amplitude": "1/4",
    "width": "2/4",
    "forward": "vec(0, 0, 1)",
    "up": "vec(0, 1, 0)",
    "end_at": "12:3/4"
}
```

![](images/square_wave.png)

### start_vertex [オプション]
始点の頂点番号．
### amplitude
振幅．分数で指定．省略すると"1/4"が適用されます．
### width
周期の1/2．分数で指定．省略すると"1/4"が適用されます．
### forward
波形の進行方向．一般的な2次元のグラフの右方向に相当．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定．省略すると，vec(0,0,1)が適用される．
### up
波形の上方向．一般的な2次元のグラフの上方向に相当．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定．省略すると，vec(0,1,0)が適用される．
### 終了条件
以下の2つキーワードのうち，1つが必要
### end_vertex
終点の頂点番号
### end_at
終点のタイミング．[ScorePosition](keyword#ScorePosition)か+[Fraction](keyword#Fraction)で指定．
