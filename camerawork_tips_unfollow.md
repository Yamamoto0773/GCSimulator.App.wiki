# カメラワークtips集(unfollow編)

ここでは，カメラワークの書き方をtips集として紹介しています．
unfollow編では，アバターの動きに連動しないカメラワークを紹介します．
follow編の内容を踏まえた内容になっているので，先にそちらをお読みください．

# triangle波を進むアバターを画面内に収める
<img src="images/cam-tips4.gif" width="300">

unfollowタイプのカメラ移動は，コースラインの形状に関係なく直線的になります．
followとunfollowの違いについては，[こちら](camerawork#カメラワークの種類)を参照してください．

triangle波は5～7小節目なので，5～7小節でunfollowが働くように記述しています．
position_keysを時系列に分解すると，

- 初期状態: アバターの右に配置
- 5小節: rel_posが初期状態と同じなので，アバターとの相対位置を変えずに追いかける
- 7小節: rel_posが前要素と同じなので，7小節目の相対位置は変わらない．typeがunfollowなので，前要素から7小節は直線的に移動する

となります．

<details><summary>コード</summary><div>

コースライン
```jsonc
{
    "course_line": {
        "waypoints": [
            {
                "type": "linear",
                "start_at": "1:1/1",
                "direction": "vec(0, 0, 1)"
            },
            // 5-7小節目まで三角波
            {
                "type": "triangle_wave",
                "start_at": "5",
                "end_at": "7",
                "interval": "1/8",
                "end_direction": "vec(0,0,1)"
            },
            {
                "type": "linear",
                "start_at": "10:1/1",
                "direction": "vec(0, 0, 1)"
            }
        ]
    }
}
```

カメラpos
```jsonc
{
   "camera": {
        "animation": {
            "position_keys": [
                {
                    "type": "initial",
                    "origin": "avatar",
                    "rel_pos": "sph(-90, -10, 5)"
                },
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-90, -10, 5)",
                    "blend_type": "linear"
                },
                // 5-7小節unfollow．前の要素のatから始まる
                {
                    "at": "7",
                    "type": "unfollow_avatar",
                    "rel_pos": "sph(-90, -10, 5)",
                    "blend_type": "spherical"
                },
                {
                    "at": "30",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-110, -10, 5)",
                    "blend_type": "spherical"
                }
            ],
        }
    }
}
```

カメラrot
```jsonc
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
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_rot": {}
                },
                // 5-7小節unfollow．前の要素のatから始まる
                {
                    "at": "7",
                    "type": "unfollow_avatar",
                    "rel_rot": {}
                },
                {
                    "at": "10",
                    "type": "follow_avatar",
                    "rel_rot": {}
                }
            ]
        }
    }
}
```

</div></details>



# unfollowしながら旋回する(失敗編)

<img src="images/cam-tips5.gif" width="300">


先程のカメラワークの応用編です．
が，rel_posの指定によっては失敗するので，失敗パターンから先に紹介します．

先程の例で，rel_posを変化させてみましょう．
ここでは，rel_posを5小節目でsph(-90, -10, 5), 7小節目でsph(90, -10, 5)にしてみます．
期待する挙動は，カメラがアバター進行方向左から右に移動するはずです．

<details><summary>コード</summary><div>

コースライン
```jsonc
{
    "course_line": {
        "waypoints": [
            {
                "type": "linear",
                "start_at": "1:1/1",
                "direction": "vec(0, 0, 1)"
            },
            // 5-7小節目まで三角波
            {
                "type": "triangle_wave",
                "start_at": "5",
                "end_at": "7",
                "interval": "1/8",
                "end_direction": "vec(0,0,1)"
            },
            {
                "type": "linear",
                "start_at": "10:1/1",
                "direction": "vec(0, 0, 1)"
            }
        ]
    }
}
```

カメラpos
```jsonc
{
    "camera": {
         "animation": {
             "position_keys": [
                 {
                     "type": "initial",
                     "origin": "avatar",
                     "rel_pos": "sph(-90, -10, 5)"
                 },
                 {
                     "at": "5",
                     "type": "follow_avatar",
                     "rel_pos": "sph(-90, -10, 5)",
                     "blend_type": "linear"
                 },
                 // 5-7小節unfollow．-90 → 90なので，左から右に移動するはず..?
                 {
                     "at": "7",
                     "type": "unfollow_avatar",
                     "rel_pos": "sph(90, -10, 5)",
                     "blend_type": "spherical"
                 },
                 {
                     "at": "30",
                     "type": "follow_avatar",
                     "rel_pos": "sph(-110, -10, 5)",
                     "blend_type": "spherical"
                 }
             ],
         }
     }
}
```

カメラrot
```jsonc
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
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_rot": {}
                },
                // 5-7小節unfollow．前の要素のatから始まる
                {
                    "at": "7",
                    "type": "unfollow_avatar",
                    "rel_rot": {}
                },
                {
                    "at": "10",
                    "type": "follow_avatar",
                    "rel_rot": {}
                }
            ]
        }
    }
}
```

</div></details>


sph(-90, -10, 5)とsph(90, -10, 5)は真反対の位置関係になるので，どちら向きに回転すればいいか分からずこのような挙動になります．

この場合，カメラは時計回りで旋回しようとしますが，反時計回りでカメラの向きが変わるので，アバターが画面外になります．

カメラの挙動がつかめない場合は，F5でデバッグカメラに切り替えてみましょう．
三人称視点でカメラの位置と向きを確認できます．
先程の失敗例を上から俯瞰すると，このようになります．

<img src="images/cam-tips5-2.gif" width="300">




# unfollowしながら旋回する(成功編)

<img src="images/cam-tips6.gif" width="300">


カメラの旋回の向きが分かるように，7小節目の相対位置を微調整しましょう．
sphericalはカメラの移動距離が短くなるように補間するので，時計回りに旋回する場合は
89.99にします．

<details><summary>コード</summary><div>

コースライン
```jsonc
{
    "course_line": {
        "waypoints": [
            {
                "type": "linear",
                "start_at": "1:1/1",
                "direction": "vec(0, 0, 1)"
            },
            // 5-7小節目まで三角波
            {
                "type": "triangle_wave",
                "start_at": "5",
                "end_at": "7",
                "interval": "1/8",
                "end_direction": "vec(0,0,1)"
            },
            {
                "type": "linear",
                "start_at": "10:1/1",
                "direction": "vec(0, 0, 1)"
            }
        ]
    }
}
```

カメラpos
```jsonc
{
    "camera": {
        "animation": {
            "position_keys": [
                {
                    "type": "initial",
                    "origin": "avatar",
                    "rel_pos": "sph(-90, -10, 5)"
                },
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-90, -10, 5)",
                    "blend_type": "linear"
                },
                // 5-7小節unfollow．-90 → 89.99なので，時計回りに旋回
                {
                    "at": "7",
                    "type": "unfollow_avatar",
                    "rel_pos": "sph(89.99, -10, 5)",
                    "blend_type": "spherical"
                },
                {
                    "at": "30",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-110, -10, 5)",
                    "blend_type": "spherical"
                }
            ],
        }
     }
}
```

カメラrot
```jsonc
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
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_rot": {}
                },
                // 5-7小節unfollow．前の要素のatから始まる
                {
                    "at": "7",
                    "type": "unfollow_avatar",
                    "rel_rot": {}
                },
                {
                    "at": "10",
                    "type": "follow_avatar",
                    "rel_rot": {}
                }
            ]
        }
    }
}
```

</div></details>

またposition_keys,rotation_keysに6小節目の要素を追加する方法もあります．
時計回りの場合は6小節目でアバター前方にカメラがいるはずなので，こうです．

position_keys
```json
{
    "at": "6",
    "type": "unfollow_avatar",
    "rel_pos": "sph(0, -10, 5)",
    "blend_type": "spherical"
},
```

rotation_keys
```json
{
    "at": "6",
    "type": "unfollow_avatar",
    "rel_rot": {}
},
```

# 多角形の螺旋を旋回する



<img src="images/cam-tips8.gif" width="300">

縦に螺旋を配置した場合の例です．
unfollowの開始と終了のrel_pos(相対位置)に変化をつけることで，ダイナミックなカメラワークになります．

コードでは，rel_posを5小節目でsph(-140, -30, 5), 9小節目でsph(139, 30, 7)にしています．

<details><summary>コード</summary><div>

コースライン
```jsonc
{
    "course_line": {
        "waypoints": [
            {
                "type": "linear",
                "start_at": "1:1/1",
                "direction": "vec(0, 0, 1)"
            },
            // 5-9小節目まで螺旋
            {
                "type": "polygon_spiral",
                "start_at": "5",
                "end_at": "9",
                "start_angle": 45,
                "end_angle": 1485,
                "height_scale": 0.4,
                "axis": "vec(0,1,0)",
                "end_direction": "vec(-1,0,0)"
            },
            {
                "type": "linear",
                "start_at": "10:1/1",
                "direction": "vec(0, 0, 1)"
            }
        ]
    }
}
```

カメラpos
```jsonc
{
    "camera": {
        "animation": {
            "position_keys": [
                {
                    "type": "initial",
                    "origin": "avatar",
                    "rel_pos": "sph(-140, -30, 5)"
                },
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-140, -30, 5)",
                    "blend_type": "linear"
                },
                // 5-9小節目でunfollow
                {
                    "at": "9",
                    "type": "unfollow_avatar",
                    "rel_pos": "sph(139, 30, 7)",
                    "blend_type": "spherical"
                },
                {
                    "at": "30",
                    "type": "follow_avatar",
                    "rel_pos": "sph(180, -10, 5)",
                    "blend_type": "spherical"
                }
            ],
        }
     }
}
```

カメラrot
```jsonc
{
    "camera": {
        "animation": {
            "rotation_keys": [
                {
                    "type": "initial",
                    "look_at": "avatar",
                    "rel_rot": {
                        "pan": -7
                    }
                },
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_rot": {
                        "pan": -7
                    }
                },
                // 5-9小節目までunfollow
                {
                    "at": "9",
                    "type": "unfollow_avatar",
                    "rel_rot": {}
                },
                {
                    "at": "10",
                    "type": "follow_avatar",
                    "rel_rot": {}
                }
            ]
        }
    }
}
```

</div></details>



# 螺旋コースラインの中心を進むカメラワーク


<img src="images/cam-tips7.gif" width="300">


今回の例は少し複雑です．以下のようにカメラワークを作ります．

- 初期状態: アバター後方に配置
- 4-5小節目: 螺旋の中心に移動
- 5-7小節目: アバターと同じ距離を保ったままゆっくり螺旋中心を進む

したがって，以下のタイミングにposition_keys,rotation_keysを追加しましょう．
- 初期状態: アバター後方に配置
- 4小節目: 初期状態と同じ相対位置
- 5小節目: 螺旋の軸(始点側)よりやや後方に配置
- 7小節目: 螺旋の軸(終点側)よりやや後方に配置

螺旋の軸は以下のようなイメージです．
螺旋の開始点側が螺旋の軸の始点側になります．(図のaxis_begin)

<img src="images/axis_begin_end.png" width="300">


コードの解説に入ります．

**コースライン側**\
5-7小節目で螺旋円弧を配置しました．もっとスピード感を出したければ，height_scaleの値を大きくしてみましょう．今回は0.6を設定しました．

**position_keys側**\
5,7小節目では，螺旋の軸を基準とした相対位置でカメラの位置を設定しています．
type:unfollowとoriginキーワードを使うことで，アバター以外のものを基準に座標指定できます．
originには，vec(10,30,15)のように直接座標を指定できますが，螺旋の軸の開始点と終了点の計算は大変なので，特殊キーワードを使います．

今回ほしいのは，5小節目の螺旋の軸の開始点と終了点の座標です．
`@course.at(5).axis_begin`
で，5小節目の螺旋の軸の開始点の座標という意味になります．
軸の終了点の座標も同様です．

そこからsph(180, 0, 5)だけ移動した場所なので，最終的なカメラの位置は軸の後方になります．もっと螺旋から離れたい場合はsph(180,0,10)のようにすればよいです．

さて，今回5小節目と7小節目で相対位置は同じなので，アバターの進むスピード(螺旋の移動量)に合わせてカメラが奥に進みます．もし，アバターより早いスピードで移動したい場合は，7小節目のrel_posを調整することになります．

特殊キーワードはこれ以外にもあるので，詳しくは[こちら](api_keyword)


**rotation_keys側**\
position_keysと考え方は同じです．
これまでunfollow_avatarを使っていましたが，ここでもtype:unfollowを使います．
look_atに書いた座標がカメラの注視点になります．

螺旋の軸の開始点，終了点をlook_atに指定することで，画面の中心に螺旋の中心が映るようになります．

<details><summary>コード</summary><div>

コースライン
```jsonc
{
    "course_line": {
        "waypoints": [
            {
                "type": "linear",
                "start_at": "1:1/1",
                "direction": "vec(0, 0, 1)"
            },
            // 5-7小節目まで三角波
            {
                "type": "arc_spiral",
                "start_at": "5",
                "end_at": "7",
                "start_angle": 45,
                "end_angle": 765,
                "height_scale": 0.6,
                "axis": "vec(0,0,1)",
                "end_direction": "vec(0,0,1)"
            },
            {
                "type": "linear",
                "start_at": "10:1/1",
                "direction": "vec(0, 0, 1)"
            }
        ]
    }
}
```

カメラpos
```jsonc
{
    "camera": {
        "animation": {
            "position_keys": [
                {
                    "type": "initial",
                    "origin": "avatar",
                    "rel_pos": "sph(180, -10, 5)"
                },
                // 4小節目までアバター後方に配置
                {
                    "at": "4",
                    "type": "follow_avatar",
                    "rel_pos": "sph(180, -10, 5)",
                    "blend_type": "linear"
                },
                // 5小節目で，螺旋の軸(始点側)の後ろに配置
                {
                    "at": "5",
                    "type": "unfollow",
                    "origin": "@course.at(5).axis_begin",
                    "rel_pos": "sph(180, 0, 5)",
                    "blend_type": "linear"
                },
                // 7小節目で，螺旋の軸(終点側)の後ろに配置
                {
                    "at": "7",
                    "type": "unfollow",
                    "origin": "@course.at(5).axis_end",
                    "rel_pos": "sph(180, 0, 5)",
                    "blend_type": "spherical"
                },
                {
                    "at": "30",
                    "type": "follow_avatar",
                    "rel_pos": "sph(180, -10, 5)",
                    "blend_type": "spherical"
                }
            ],
        }
     }
}
```

カメラrot
```jsonc
{
    "camera": {
        "animation": {
            "rotation_keys": [
                {
                    "type": "initial",
                    "look_at": "avatar",
                    "rel_rot": {}
                },
                // 4小節目までアバターの方を向く
                {
                    "at": "4",
                    "type": "follow_avatar",
                    "rel_rot": {}
                },
                // 5小節目で螺旋中心を向く
                {
                    "at": "5",
                    "type": "unfollow",
                    "look_at": "@course.at(5).axis_begin",
                    "rel_rot": {}
                },
                // 7小節目まで，螺旋中心を向かせる
                {
                    "at": "7",
                    "type": "unfollow",
                    "look_at": "@course.at(5).axis_end",
                    "rel_rot": {}
                },
                {
                    "at": "10",
                    "type": "follow_avatar",
                    "rel_rot": {}
                }
            ]
        }
    }
}
```

</div></details>



# カメラ完全停止

この例では以下のようなカメラワークになっています．
- 初期状態: アバターの斜め後ろに配置
- 5小節目～4分音符分だけカメラを固定
- 6小節目までに初期状態と同じ相対位置,姿勢に戻す

カメラを完全停止する場合は，type:unfollowで絶対指定のキーワードを使います．

**position_keys側**\
今までアバターや螺旋の軸を基準に位置を決めていましたが，完全停止の場合は絶対座標で指定した方が簡単なので，abs_pos(absolute position)キーワードを使います．
+vec(0,5,10)のように，+を前につけることで前回の絶対座標からの変化量で位置を設定できます．
今回は，+vec(0,0,0)なので，前回の座標を維持するとなるわけです．

**rotation_keys側**\
position_keysと同様にabs_rot(absolute rotation)キーワードを使います．

```json
"rotation": "+attd(0, 0, 0)"
```

のように+attdを使うことで，前回の姿勢からの変化量で姿勢を設定できます．

**補足**\
デバッグ表示(F3)のGameCamera/position/abs posでカメラの絶対位置を，attitude/pan,tilt,rollでカメラの姿勢を確認できます．
Tabキーでsphとvec座標系を切り替えできます．


<img src="images/cam-tips9.gif" width="300">

<details><summary>コード</summary><div>

コースライン
```jsonc
{
    "course_line": {
        "waypoints": [
            {
                "type": "linear",
                "start_at": "1:1/1",
                "direction": "vec(0, 0, 1)"
            },
            // 斜め後ろに方向転換
            {
                "type": "linear",
                "start_at": "5:1/4",
                "direction": "vec(-1, 0, -1)"
            },
            // 元の方向に戻す
            {
                "type": "linear",
                "start_at": "5:2/4",
                "direction": "vec(0, 0, 1)"
            },
            {
                "type": "linear",
                "start_at": "10:1/1",
                "direction": "vec(0, 0, 1)"
            }
        ]
    }
}
```

カメラpos
```jsonc
{
    "camera": {
        "animation": {
            "position_keys": [
                {
                    "type": "initial",
                    "origin": "avatar",
                    "rel_pos": "sph(-140, -30, 5)"
                },
                // 5小節目までfollow
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-140, -30, 5)",
                    "blend_type": "linear"
                },
                // 4分音符分だけ姿勢を固定
                {
                    "at": "5:2/4",
                    "type": "unfollow",
                    "abs_pos": "+vec(0,0,0)"
                },
                // 6小節目で相対位置をもとに戻す
                {
                    "at": "6",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-140, -30, 5)",
                    "blend_type": "spherical"
                },
                {
                    "at": "30",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-140, -30, 5)",
                    "blend_type": "spherical"
                }
            ],
        }
     }
}
```

カメラrot
```jsonc
{
    "camera": {
        "animation": {
            "rotation_keys": [
                {
                    "type": "initial",
                    "look_at": "avatar",
                    "rel_rot": {}
                },
                // 5小節目までfollow
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_rot": {}
                },
                // 4分音符分だけ姿勢を固定
                {
                    "at": "+1/4",
                    "type": "unfollow",
                    "abs_rot": {
                        "rotation": "+attd(0, 0, 0)"
                    }
                },
                // その後，6小節目でアバターが画面中心に映るようにする
                {
                    "at": "6",
                    "type": "follow_avatar",
                    "rel_rot": {}
                },
                {
                    "at": "10",
                    "type": "follow_avatar",
                    "rel_rot": {}
                }
            ]
        }
    }
}
```

</div></details>


