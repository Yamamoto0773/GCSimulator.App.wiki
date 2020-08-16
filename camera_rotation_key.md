### **ver 0.2.x**

# カメラの姿勢制御
camera.animation.position_keysの中に書いていきます．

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

# 共通キーワード
## type
カメラワークのタイプ．initial, follow_avatar, unfollow_avatar, follow, unfollowのいずれか．


# 初期位置設定
カメラの初期姿勢を設定するための要素．rotation_keysの最初に必要です．

```json
{
    "type": "initial",
    "look_at": "avatar",
    "rel_rot": {
        "pan": -3
    }
},
```
次の相対指定か絶対指定のどちらかで記述

## 相対指定
### look_at
基準となるカメラの注視点．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で位置を指定するか，avatarキーワードが使えます．\
`avatar`にすると，avatarが画面の中央に収まるようにカメラを回転します．\
具体的な位置を書くと，その位置が画面の中央に収まるようにカメラを回転します．

### rel_rot
[rel_rotの解説](#rel_rotの解説)

## 絶対指定
### abs_rot
[abs_rotの解説](#abs_rotの解説)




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

### at
このキーのタイミング．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### rel_rot
[rel_rotの解説](#rel_rotの解説)

### keep_until [option] 
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．
今のカメラワークを指定タイミングまで維持する．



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
### at
タイミング．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### rel_rot
追加で行う回転

[rel_rotの解説](#rel_rotの解説)

### keep_until [option]
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．
今のカメラワークを指定タイミングまで維持する．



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

### at
タイミング．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### target
追尾するオブジェクト名．今の所"avatar"しか対応してません．

### rel_rot
追加で行う回転

[rel_rotの解説](#rel_rotの解説)

### keep_until [option]
今のカメラワークを指定タイミングまで維持する．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．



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
相対指定か絶対指定どっちかで記述します．

### at
タイミング．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

## 相対指定
### look_at
基準となる注視点．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で位置を指定するか，avatarキーワードが使えます．

### rel_rot
look_atした後に，追加で行う回転．
[rel_rotの解説](#rel_rotの解説)

## 絶対指定
### abs_rot
[abs_rotの解説](#abs_rotの解説)


### keep_until [option]
今のカメラワークを指定タイミングまで維持する．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．




# rel_rotの解説
look_atした後に追加で行う回転を表現します．注視点を画面の端にずらしたいときに使います．\
次の3パターンの入力ができます．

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


# abs_rotの解説
絶対指定でカメラの姿勢を制御できます．

記述の仕方は`rel_rot`と同じなので省略します．


