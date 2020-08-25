### **ver 0.2.x**

# cameraセクションの記述方法

このページでは，cameraセクションの記述方法を説明します．


# 注意
ver 0.2.xでは，180度以上の回転の補間ができません．1回の回転が180度未満になるように，回転を分割してください．

# カメラワークの基本的な考え方
キーフレームアニメーションのように，あるタイミングでのカメラの位置や姿勢を記述することで，それらの補間をとったカメラワークを作成します．

# カメラの移動制御

[解説ページ](camera_position_key)

# カメラの姿勢制御

[解説ページ](camera_rotation_key)

# 広角望遠切り替え

[解説ページ](camera_projection_key)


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

