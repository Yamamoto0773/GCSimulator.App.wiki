### **ver 0.2.x**

# カメラの姿勢制御
camera.animation.rotation_keysの中に書いていきます．

コードが長くなりがちなので，別ファイルに記述することをおすすめします．

```json
{
    "camera": {
        "animation": {
            "rotation_keys": [
                {
                    "type": "initial",
                    "look_at": "avatar",
                    "rel_rot": {}
                },
                {
                    "type": "follow_avatar",
                    "at": "6",
                    "look_at": "avatar",
                    "rel_rot": {
                        "roll": 100
                    },
                    "keep_until": "7"
                }
            ]
        }
    }
}
```

動きの種類(follow/unfollow)とavatarあるなしの組み合わせ+初期位置で5種類のtypeがあります．

- [initial](#初期位置設定)
- [follow](#任意のオブジェクトを追尾しながら移動)
- [unfollow](#追尾せずに移動)
- [follow_avatar](#アバターを追尾しつつ移動) 
- [unfollow_avatar](#アバターを追尾せずに移動)


follow_avatar/unfollow_avatarはfollowとunfollowをavatar用にカスタムしたものなので本質的には同じです．

## 姿勢の考え方
カメラの姿勢は，基準となる姿勢 + 追加で行う回転 を足し合わせることで計算されます．

基準となる姿勢は，目標物(たとえばアバター)を画面の中央におさめたときの姿勢です．\
追加で行う回転は，目標物を画面の端に映るようにするために姿勢をずらすような回転です．


# 共通キーワード
### type
カメラワークのタイプ．initial, follow_avatar, unfollow_avatar, follow, unfollowのいずれか．

### at
タイミング．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### rel_rot [相対指定の時必要]
追加で行う回転を指定します．必要ない場合は `"rel_rot": {}` のように空にします．\
[rel_rotの解説](#rel_rotabs_rotの解説)

### abs_rot [絶対指定の時必要]
基準となる姿勢や追加で行う回転を指定せずに，カメラの最終的な姿勢を直接指定します．\
[abs_rotの解説](#rel_rotabs_rotの解説)

### keep_until [option]
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．
今のカメラワークを指定時間まで維持する．

キーフレームアニメーションなので，カメラワークを維持するためには次の要素に同じものが必要です．\
keep_untilキーワードを使うと維持したい時間を記述するだけで勝手にやってくれます．


# 初期姿勢設定
カメラの初期姿勢を設定するための要素．**rotation_keysの最初に必要です**

```json
{
    "type": "initial",
    "look_at": "avatar",
    "rel_rot": {
        "pan": -3
    }
},
```
相対指定か絶対指定のどちらかで記述

### look_at [相対指定の時必要]
基準となるカメラの姿勢．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で位置を指定するか，avatarキーワードが使えます．\
`avatar`にすると，avatarが画面の中央に収まるようにカメラを回転します．\
具体的な位置を書くと，その位置が画面の中央に収まるようにカメラを回転します．

### rel_rot [相対指定の時必要]
目標物を画面の端にするために，追加で行う回転を指定します．
[rel_rotの解説](#rel_rotabs_rotの解説)

### abs_rot [絶対指定の時必要]
姿勢を絶対指定します．
[abs_rotの解説](#rel_rotabs_rotの解説)

# 任意のオブジェクトを追尾しながら回転
```json
{
    "type": "follow",
    "at": "2:1/4",
    "target": "avatar",
    "rel_rot": {
        "tilt": -3
    },
    "keep_until": "4"
}
```
相対指定のみ可能

### at
タイミング．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### target
追尾するオブジェクト名．今の所"avatar"しか対応してません．
targetが常に画面の中央に収まるようになります．

### rel_rot
追加で行う回転
[rel_rotの解説](#rel_rotabs_rotの解説)

# 追尾せずに回転
```json
{
    "type": "unfollow",
    "at": "2:1/4",
    "look_at": "vec(10,20,-5)",
    "rel_rot": {
        "pan": 3
    },
    "keep_until": "4"
}
```
相対指定か絶対指定どちらかで記述します．

### look_at [相対指定の時必要]
基準となる注視点．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で位置を指定するか，avatarキーワードが使えます．

**v0.2.2 or later**\
[特殊キーワード](api_keyword)が使えるようになりました．

### rel_rot [相対指定の時必要]
look_atした後に，追加で行う回転．
[rel_rotの解説](#rel_rotabs_rotの解説)

### abs_rot [絶対指定の時必要]
絶対指定．
[abs_rotの解説](#rel_rotabs_rotの解説)

# アバターを追尾しながら回転
```json
{
    "type": "follow_avatar",
    "at": "2:1/4",
    "rel_rot": {
        "pan": -4
    },
    "keep_until": "+ 2/4"
}
```
type: followをavatar用にカスタムしたもの．targetが自動でavatarになるので入力を省略できます．

相対指定のみ可能
### rel_rot
アバターを画面中央に収めた後に追加で行う回転
[rel_rotの解説](#rel_rotabs_rotの解説)


# アバターを追尾せずに回転
```json
{
    "type": "unfollow_avatar",
    "at": "2:1/4",
    "rel_rot": {
        "rotation": "attd(3, 0, 40)"
    },
    "keep_until": "+ 1/4"
}
```
type: unfollowをavatar用にカスタムしたもの．look_atが自動でavatarになるので入力を省略できます．

相対指定のみ可能
### rel_rot
追加で行う回転
[rel_rotの解説](#rel_rotabs_rotの解説)


# rel_rot,abs_rotの解説
rel_rot,abs_rot内では，3パターンの方法で姿勢を表現します．

**v0.2.9 or later**\
`product_of` キーワードを使うことで，複数回転の組み合わせで姿勢を表現できるようになりました．\
[解説](#回転の組み合わせで姿勢を表現する)

## pan,tilt,rollを一括で指定
```json
{
    "rel_rot": {
        "rotation": "attd(3, 0, 10)"
    }
}
```
### rotation
pan,tilt,rollを[Attitude](keyword#Attitude)で一括で指定.

**v0.2.2 or later**\
+attd記法を使うことで，前回の姿勢からの相対指定ができるようになりました．
ただし，"rel_rot"では使えません．

```json
{
    "abs_rot": {
        "rotation": "+ attd(0,0,0)"
    }
}
```

## 2つの方向ベクトルで指定
```json
{
    "rel_rot": {
        "forward": "sph(20,0,1)",
        "upward": "sph(110,0,1)",
    }
}
```

### forward
カメラの前方向．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定．
省略した場合は，`vec(0,0,1)`になります．

### upward
カメラの上方向．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定．
省略した場合は，`vec(0,1,0)`になります．

## pan,tilt,rollを個別で指定
```json
{
    "rel_rot": {
        "pan": 2,
        "tilt": -3,
        "roll": 90
    }
}
```

### pan
カメラの左右方向の回転．
省略すると0になります．

### tilt
カメラの上下方向の回転．
省略すると0になります．

### roll
カメラ自体の回転．
省略すると0になります．

---
**v.0.2.9 or later**

## 回転の組み合わせで姿勢を表現する

`product_of` キーワードを使うことで，回転の合成ができます．

中括弧 {} 内の記述方法は上で説明しているものと同じです．
記述した順番で回転が合成されます．

```json
{
     "abs_rot": {
        "product_of": [
            { "forward": "sph(41,31,1)" },
            { "roll": 2 }
        ]
    }
}
```

