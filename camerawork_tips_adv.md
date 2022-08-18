# カメラワークtips集(応用編)


## rollを使う
<img src="images/cam-tips-roll1.gif" width="300">

sin波をunfollowしながら，カメラの姿勢を変化させてみましょう．
この例ではrollを変化させながらカメラを一回転させています．

rotation_keysのrel_rot内にrollを設定することで，カメラの回転ができます．

コードでは，以下のように設定しています．
- 5小節目: roll 0
- 7小節目: roll 90
- 9小節目: roll 180
- 9.5小節目: roll 270
- 10小節目: roll 360 (0)

一度に180度以上の回転は正しく補間できないので，回転を分割しています．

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
            // 5-9小節でsin波
            {
                "type": "sin_wave",
                "start_at": "5",
                "end_at": "9",
                "forward": "vec(0,0,1)",
                "up": "vec(1,0,0)",
                "amp_scale": 0.3,
                "interval": "1/2",
                "direction": "vec(-1, 0, -1)"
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
                    "rel_pos": "sph(-170, -20, 5)"
                },
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-170, -20, 5)",
                    "blend_type": "linear"
                },
                // 5-9小節目でunfollow
                {
                    "at": "9",
                    "type": "unfollow_avatar",
                    "rel_pos": "sph(-170, -20, 5)",
                    "blend_type": "spherical"
                },
                {
                    "at": "30",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-170, -20, 5)",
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
                // roll: 0 -> 90
                {
                    "at": "7",
                    "type": "unfollow_avatar",
                    "rel_rot": {
                        "roll": 90
                    }
                },
                // roll: 90 -> 180
                {
                    "at": "9",
                    "type": "unfollow_avatar",
                    "rel_rot": {
                        "roll": 180
                    }
                },
                // roll: 180 -> 270
                {
                    "at": "9:3/4",
                    "type": "unfollow_avatar",
                    "rel_rot": {
                        "roll": 270
                    }
                },
                // roll: 270 -> 0
                {
                    "at": "10",
                    "type": "unfollow_avatar",
                    "rel_rot": {
                        "roll": 0
                    }
                },
                {
                    "at": "30",
                    "type": "follow_avatar",
                    "rel_rot": {
                        "roll": 0
                    }
                }
            ]
        }
    }
}
```

</div></details>


# 回転を組み合わせる

<img src="images/cam-tips-roll2.gif" width="300">

カメラの姿勢はpan,tilt,rollの3要素で表現できます．
- pan: カメラの左右の向き
- tilt: カメラの上下の向き
- roll: カメラの回転

しかし，rollを90度に設定中に，カメラを右に向かせようとpanを調整しても，上に動いてしまいます．
これは，pan→tilt→rollの順で回転が合成されるため，panを適用した後にroll回転が行われるためです．

このような場合には，product_ofキーワードを使って回転の合成の順番を指定します．
例えば，roll:90度を適用した後にpan:5度で右に向かせたい場合は，以下のようになります．
```json
"rel_rot": {
    "product_of": [
        { "roll": 90 },
        { "tilt": 5 }
    ]
}
```

先程の [rollを使う](#rollを使う)の例のrotation_keysにpan,tiltを追加で設定しました．
コードは以下のようになっています．

|at|roll|pan|tilt|
|-|-|-|-|
|5小節目||||
|7小節目|90|5||
|9小節目|180|-5||
|9.5小節目|270||-3|
|10小節目|360||-1|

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
            // 5-9小節までsin波
            {
                "type": "sin_wave",
                "start_at": "5",
                "end_at": "9",
                "forward": "vec(0,0,1)",
                "up": "vec(1,0,0)",
                "amp_scale": 0.3,
                "interval": "1/2",
                "direction": "vec(-1, 0, -1)"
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
                    "rel_pos": "sph(-170, -20, 5)"
                },
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-170, -20, 5)",
                    "blend_type": "linear"
                },
                // 5-9小節目でunfollow
                {
                    "at": "9",
                    "type": "unfollow_avatar",
                    "rel_pos": "sph(-170, -20, 5)",
                    "blend_type": "spherical"
                },
                {
                    "at": "30",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-170, -20, 5)",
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
                // roll: 0→90,  pan:0→5
                {
                    "at": "7",
                    "type": "unfollow_avatar",
                    "rel_rot": {
                        "product_of": [
                            { "roll": 90 },
                            { "pan": 5 }
                        ]
                    }
                },
                // roll: 90→180,  pan:5→-5
                {
                    "at": "9",
                    "type": "unfollow_avatar",
                    "rel_rot": {
                        "product_of": [
                            { "roll": 180 },
                            { "pan": -5 }
                        ]
                    }
                },
                // roll: 180→270,  pan:-5→0,  tilt: 0→-3
                {
                    "at": "9:3/4",
                    "type": "unfollow_avatar",
                    "rel_rot": {
                        "product_of": [
                            { "roll": 270 },
                            { "tilt": -3 }
                        ]
                    }
                },
                // roll: 270→0,  tilt: -3→-1
                {
                    "at": "10",
                    "type": "unfollow_avatar",
                    "rel_rot": {
                        "product_of": [
                            { "roll": 0 },
                            { "tilt": -1 }
                        ]
                    }
                },
                {
                    "at": "30",
                    "type": "follow_avatar",
                    "rel_rot": {
                        "roll": 0
                    }
                }
            ]
        }
    }
}
```

</div></details>


# 広角と望遠を切り替える

<img src="images/cam-tips-rate.gif" width="300">

[螺旋の中心を進む](camerawork_tips_unfollow#螺旋コースラインの中心を進むカメラワーク)
で紹介したカメラワークにカメラの広角/望遠を変化させてみましょう．

projection_keysはカメラの広角/望遠の割合を変化させるために使います．
1.0で通常の3D描画(広角), 0.0で奥行き感がない2D描画(望遠)になります．
コードでは以下のように設定しています．
- 1小節目: 1.0
- 6小節目: 1.0
- 7小節目: 0.0
- 8小節目: 0.0
- 9小節目: 1.0

**projection_keysはscore.jsonc側に書かないと動作しません！
気をつけてください．**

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
            // 5-9小節目まで三角波
            {
                "type": "arc_spiral",
                "start_at": "5",
                "end_at": "9",
                "start_angle": 45,
                "end_angle": 1485,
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
                // 9小節目で，螺旋の軸(終点側)の後ろに配置
                {
                    "at": "9",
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
                // 9小節目まで，螺旋中心を向かせる
                {
                    "at": "9",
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

カメラprojection_keys側 **score.jsonc側に置かないと動作しません!**
```json
{
    "camera": {
        "animation": {
            "projection_keys": [
                { 
                    "at": "1",
                    "rate": 1
                },
                {
                    "at": "6",
                    "rate": 1,
                },
                {
                    "at": "7",
                    "rate": 0,
                },
                {
                    "at": "8",
                    "rate": 0,
                },
                {
                    "at": "9",
                    "rate": 1,
                },
            ]
        }
    }
}
```


</div></details>

