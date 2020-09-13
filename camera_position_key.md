### **ver 0.2.x**

# カメラの位置制御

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

動きの種類(follow/unfollow)とavatarあるなしの組み合わせ+初期位置で5種類のtypeがあります．

- [initial](#初期位置設定)
- [follow](#任意のオブジェクトを追尾しながら移動)
- [unfollow](#追尾せずに移動)
- [follow_avatar](#アバターを追尾しつつ移動) 
- [unfollow_avatar](#アバターを追尾せずに移動)


follow_avatar/unfollow_avatarはfollowとunfollowをavatar用にカスタムしたものなので本質的には同じです．


# 共通キーワード

### type
カメラワークのタイプ．initial, follow_avatar, unfollow_avatar, follow, unfollowのいずれか．

### at
タイミング．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### rel_pos [相対指定で必要]
基準点からの相対位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定．

**重要**

**rel_posですが，`sph(0,90,5)`やvec`(0,10,0)`のように対象の真上に配置すると，**\
**姿勢の計算がうまくいかなくなるので気をつけて下さい**


### abs_pos [絶対指定で必要]
[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で絶対座標で記述．
また，`+ vec(0,0,1)`のように+をつけると前回の位置からの相対指定になります．


### blend_type
位置の補間方法．カメラが次の位置までどのように動くのかを指定します．

- linear (線形補間)\
直線的に動かす．
- spherical (球面補間)\
球面を滑るように動かす．アバターとの距離を一定に保って移動する
- cylindrical (円柱補間)\
円柱側面を滑るように動かす．高さ(y軸方向)の移動が等速度になる．

アバターの左横から右横に移動する場合の比較gif

**linear**

<img src="images/linear.gif" height="500">

**spherical**

<img src="images/spherical.gif" height="500">


cylindricalはsphericalとlinearをいい感じにミックスさせた動きになります．(雑)

### keep_until [option]
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．
今のカメラワークを指定時間まで維持する．

キーフレームアニメーションなので，カメラワークを維持するためには次の要素に同じものが必要です．\
keep_untilキーワードを使うと維持したい時間を記述するだけで勝手にやってくれます．


# 初期位置設定
カメラの初期位置を設定するための要素．**position_keysの最初に必要です**

```json
{
    "type": "initial",
    "origin": "avatar",
    "rel_pos": "sph(40, -30, 5)",
},
```
相対位置か絶対位置で指定

### origin [相対指定の時必要]
基準となる位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で位置を指定するか，avatarキーワードが使えます．

**v0.2.2 or later**\
[特殊キーワード](api_keyword)が使えるようになりました．

### rel_pos [相対指定の時必要]
originからの相対的な位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定．

### abs_pos [絶対指定の時必要]
[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で絶対座標で記述．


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
相対指定で入力．

### target
追尾するオブジェクト名．今の所"avatar"しか対応してません．

### rel_pos
targetからの相対的な位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で記述．

# 追尾せずに移動
```json
{
    "type": "unfollow",
    "at": "2:1/4",    
    "abs_pos": "+ vec(0, 0, 0)",
    "keep_until": "+ 1/4"
}
```

相対指定か絶対指定どっちか
### origin [相対指定の時必要]
基準となる位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で位置を指定するか，avatarキーワードが使えます．

### rel_pos [相対指定の時必要]
originからの相対的な位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で記述．

### abs_pos [絶対指定の時必要]
[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で絶対座標で記述．
また，`+ vec(0, 0, 1)`のように+をつけると前回の位置からの相対指定になります．

### blend_type [相対指定した場合のみ利用可能]
絶対指定の場合は，自動でlinearが選択されます.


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

type: followをavatar用にカスタムしたもの．targetキーワードが自動でavatarになるため入力を省略できます．\
相対指定のみ利用可能

### rel_pos
avatarからの相対的な位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で記述．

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

type: unfollowをavatar用にカスタムしたもの．originキーワードが自動でavatarになるため入力を省略できます．

アバターがコースラインの形状によらず直線移動すると仮定して，カメラワークが作成されます．(図の破線部)\
この仮想の直線運動の始まりは前の要素のタイミング，終わりは現在の要素のタイミングです．\
この直線に動くアバターに対してfollowカメラを使っていると考えることもできます．

<img src="images/unfollow.png" width="600">

相対指定のみ利用可能
### rel_pos 
avatarからの相対的な位置．[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で記述．

