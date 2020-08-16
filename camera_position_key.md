### **ver 0.2.x**

# カメラの移動制御

以下のように，camera.animation.position_keysの中に書いていきます．

コードが長くなりがちなので，別ファイルに記述することをおすすめします．

```json
{
    "camera": {
        "animation": {
            "position_keys": [
                {
                    "type": "initial",
                    "origin": "avatar",
                    "rel_pos": "sph(40, -30, 5)",
                    "keep_until": "3"
                },
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_pos": "sph(130, -30, 5)",
                    "blend_type": "linear",
                    "keep_until": "3:2/4"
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
カメラの初期位置を設定するための要素．position_keysの最初に必要です．

```json
{
    "type": "initial",
    "origin": "avatar",
    "rel_pos": "sph(40, -30, 5)",
},
```
相対位置か絶対位置で指定

## 相対指定
### origin
基準となる位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で位置を指定するか，avatarキーワードが使えます．

### rel_pos
originからの相対的な位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で記述．

## 絶対指定
### abs_pos
[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で絶対座標で記述．
また，`+ vec(0, 0, 1)`のように+をつけると前回の位置からの相対指定になります．



# アバターを追尾しつつ移動
```json
{
    "type": "follow_avatar",
    "at": "2:1/4",
    "rel_pos": "sph(30, -50, 5)",
    "blend_type": "spherical",
    "keep_until": "+ 1/1"
}
```

### at
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．
このキーのタイミング

### rel_pos
アバターからの相対的な位置．
[Spherical](keyword#Spherical)か[Vector](keyword#Vector)で指定．

### blend_type
補間方法の指定．下記のいずれか．
- linear (線形補間)\
2点間を直線で結び，等速で動かす
- spherical (球面補間)\
球面を滑るように動かす．アバターとの距離を一定に保って移動する
- cylindrical (円柱補間)\
円柱側面を滑るように動かす．高さ(y軸方向)の移動が等速度になる．

### keep_until [option] 
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．
今のカメラワークを指定時間まで維持する．



# アバターを追尾せずに移動
```json
{
    "type": "unfollow_avatar",
    "at": "10:3/4",
    "rel_pos": "sph(30, -50, 5)",
    "blend_type": "spherical",
    "keep_until": "+ 1/4"
}
```

### at
タイミング．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### rel_pos
アバターからの相対的な位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で記述．

### blend_type
補間方法の指定．下記のいずれか．
- linear (線形補間)\
2点間を直線で結び，等速で動かす
- spherical (球面補間)\
球面を滑るように動かす．アバターとの距離を一定に保って移動する
- cylindrical (円柱補間)\
円柱側面を滑るように動かす．高さ(y軸方向)の移動が等速度になる．

### keep_until [option] 
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．
今のカメラワークを指定時間まで維持する．

# 任意のオブジェクトを追尾しながら移動
```json
{
    "type": "follow",
    "at": "2:1/4",
    "target": "avatar",
    "rel_pos": "sph(30, -50, 5)",
    "blend_type": "spherical",
    "keep_until": "+ 1/4"
}
```

### at
タイミング．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### target
追尾するオブジェクト名．今の所"avatar"しか対応してません．

### rel_pos
targetからの相対的な位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で記述．

### blend_type
補間方法の指定．下記のいずれか．
- linear (線形補間)\
2点間を直線で結び，等速で動かす
- spherical (球面補間)\
球面を滑るように動かす．アバターとの距離を一定に保って移動する
- cylindrical (円柱補間)\
円柱側面を滑るように動かす．高さ(y軸方向)の移動が等速度になる．

### keep_until [option] 
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．
今のカメラワークを指定時間まで維持する．


# 追尾せずに移動
```json
{
    "type": "unfollow",
    "at": "2:1/4",    
    "abs_pos": "+ vec(0, 0, 0)",
    "keep_until": "+ 1/4"
}
```

### at
タイミング
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

相対指定か絶対指定どっちか

## 相対指定
### origin
基準となる位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で位置を指定するか，avatarキーワードが使えます．

### rel_pos
originからの相対的な位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で記述．

## 絶対指定
### abs_pos
[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で絶対座標を記述．
また，`+ vec(0, 0, 1)`のように+をつけると前回の位置からの相対指定になります．

### blend_type
**相対指定した場合のみ利用可能**\
補間方法の指定．下記のいずれか．
- linear (線形補間)\
2点間を直線で結び，等速で動かす
- spherical (球面補間)\
球面を滑るように動かす．アバターとの距離を一定に保って移動する 
- cylindrical (円柱補間)\
円柱側面を滑るように動かす．高さ(y軸方向)の移動が等速度になる．


絶対指定の場合は，自動でlinearが選択されます.

### keep_until [option] 
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．
今のカメラワークを指定時間まで維持する．
