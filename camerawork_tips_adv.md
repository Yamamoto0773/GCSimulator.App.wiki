# カメラワークtips集(応用編)


## rollを使いこなす1
<img src="images/cam-tips1.gif" width="300">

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


