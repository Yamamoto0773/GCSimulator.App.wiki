### **ver 0.2.x**

# cameraセクションの記述方法

このページでは，cameraセクションの記述方法を説明します．

# 注意
ver 0.2.xでは，180度以上の回転の補間ができません．1回の回転が180度未満になるように，回転を分割してください．

# カメラワークの基本的な考え方
とりあえず読めばなんとなく分かると思います．

[解説ページ](camerawork)

# カメラワークTips集

カメラワークの書き方は以下のリンクを参照してください．
上から順番に読むことをおすすめします．

[Tips集(follow編)](camerawork_tips_follow)

[Tips集(unfollow編)](camerawork_tips_unfollow)

[Tips集(応用編)](camerawork_tips_adv)

# 細かい書き方はこちら

Tips集がなんとなく理解できるようになって，更に細かい仕様が知りたくなったら

[カメラの位置制御](camera_position_key)

[カメラの姿勢制御](camera_rotation_key)

[広角望遠切り替え](camera_projection_key)


# 別ファイルへの記述

position_keysとrotation_keysは別ファイルに書くこともできます．

score.json側を以下のようにすることで，
```json
{
    "camera": {
        "animation": {
            "position_keys_file_name": "position_keys.json",
            "rotation_keys_file_name": "rotation_keys.json",
        }
    }
}
```

position_keys.jsonでカメラの移動制御を，rotation_keys.jsonでカメラの姿勢制御を書くことができます．

