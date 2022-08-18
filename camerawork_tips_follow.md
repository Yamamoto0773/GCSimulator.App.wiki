# カメラワークtips集(follow編)

ここでは，カメラワークの書き方をtips集として紹介しています．
follow編では，アバターを画面内の同じ場所に収めるカメラワークを紹介します．

## アバターのまわりを旋回する
<img src="images/cam-tips1.gif" width="300">


アバターとの相対位置を変化させています．コードではposition_keysのrel_pos(relative position)で相対位置を設定します．
5小節目では真後(-180度)，7小節目では斜め後ろ(-110度)にカメラを移動します．
blend_typeでsphericalを指定しているので，アバターとの距離を一定に保ちながら旋回するようなカメラワークになります．

アバターの進行方向によって，アバター真後ろの角度が変わるので注意しましょう．デバッグ表示(F3)，vec/sph切り替え(Tab)で今の進行方向の角度が分かるので，活用しましょう．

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
                    "rel_pos": "sph(-180, -10, 5)"
                },
                // 旋回開始
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-180, -10, 5)",
                    "blend_type": "linear"
                },
                // 旋回終了 (-180 → -110に変更)
                {
                    "at": "7",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-110, -10, 5)",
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



## アバターのまわりを直線的に移動する
<img src="images/cam-tips2.gif" width="300">


blend_typeをlinearにすると，カメラは最短距離で移動します．
角度によってはアバターに急接近するので，トリッキーな演出に使えます．

5小節目で角度70(左前)，7小節目で角度-70(右前)に移動しています．

デバッグ表示内の Game Camera/position/rel posを確認すると分かりやすいです．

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
                    "rel_pos": "sph(70, -10, 5)"
                },
                // 旋回開始
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_pos": "sph(70, -10, 5)",
                    "blend_type": "linear"
                },
                // 旋回終了 (70 → -70に変更)
                {
                    "at": "7",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-70, -10, 5)",
                    "blend_type": "linear"
                },
                {
                    "at": "30",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-40, -10, 5)",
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



## アバターを画面端に置く
<img src="images/cam-tips3.gif" width="300">

アバターを横から見る場合など，カメラの位置によっては次のノーツが見えづらくなります．

アバターの進行方向がよく見えるように，カメラをずらしてみましょう．

コースライン，カメラposのコードは[アバターのまわりを旋回する](#アバターのまわりを旋回する)で使ったものと同じです．
camera.rotation_keysでカメラの向きを指定します(姿勢制御といいます)．

コードでは
5小節目でアバターが画面中央になるように，7小節目でpanを-8にしています．

panはカメラの左右方向のズレです．typeにfollow_avatarを指定すると，カメラはアバターの方向を向くので，アバターが画面中央に映るようになります．
rel_rot(relative rotation)を使うことで，その時のカメラの方向をずらすことができます．

rel_rot内は，いくつかのキーワードが使えます．詳しくは [こちら](camera_rotation_key#relrotabsrotの解説)を参照してください．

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
                    "rel_pos": "sph(-180, -10, 5)"
                },
                // 旋回開始
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-180, -10, 5)",
                    "blend_type": "linear"
                },
                // 旋回終了 (-180 → -110に変更)
                {
                    "at": "7",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-110, -10, 5)",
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
                // ずらし開始
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_rot": {}
                },
                // ずらし終了 (panを0 → -8)
                {
                    "at": "7",
                    "type": "follow_avatar",
                    "rel_rot": {
                        "pan": -8
                    }
                }
            ]
        }
    }
}
```

</div></details>

