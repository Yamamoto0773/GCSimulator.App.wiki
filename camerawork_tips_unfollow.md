# カメラワークtips集(unfollow編)

ここでは，カメラワークの書き方をtips集として紹介しています．
unfollow編では，アバターの動きに連動しないカメラワークを紹介します．
follow編の内容を踏まえた内容になっているので，先にそちらをお読みください．

## triangle波を動くアバターを画面内に収める

unfollowタイプのカメラワークは，コースラインの形状に関係なく直線的になります．
followとunfollowの違いについては，[こちら](camerawork#カメラワークの種類)を参照してください．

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

<img src="images/cam-tips4.gif" width="300">

