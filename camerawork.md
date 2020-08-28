### **ver 0.2.x**

# カメラワークの考え方

ここでは，gcsimにおけるカメラワークの考え方を説明しています．


## キーフレームアニメーションとは
gcsimでは，キーフレームアニメーションと同じ方法でカメラを動かします．

ある時刻でのカメラの位置や姿勢(図中の点に相当)を記述することで，
それらをつないだ滑らかな動きを作ることができます．

<img src="images/keyframe.png" width="500">

実際の譜面データでは以下のように時系列で記述していきます．\
最初の要素はカメラの初期位置になります．


```json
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
                    "at": "3",
                    "type": "follow_avatar",
                    "rel_pos": "sph(-160, 10, 5)",
                    "blend_type": "spherical"
                },
                {
                    "at": "4",
                    "type": "follow_avatar",
                    "rel_pos": "sph(180, 10, 7)",
                    "blend_type": "spherical"
                },
                {
                    "at": "5",
                    "type": "follow_avatar",
                    "rel_pos": "sph(180, 10, 7)",
                    "blend_type": "spherical",
                },
                {
                    "at": "7",
                    "type": "follow_avatar",
                    "rel_pos": "sph(120, 10, 7)",
                    "blend_type": "spherical"
                }
            ]
        }
    }
}
```



## カメラワークの種類

アバターを常に追いかける(follow)と追いかけない(unfollow)の2パターンの動きがあります．\
カメラワークの要素の作成には，必ずどちらの動きにするのか決める必要があります．


follow

<img src="images/follow.gif" height="500">


unfollow

<img src="images/unfollow.gif" height="500">




