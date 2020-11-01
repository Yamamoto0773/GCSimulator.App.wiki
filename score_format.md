### **ver 0.2.x**

# 譜面データのフォーマット

譜面データのフォーマットのルートページです．このページでは，譜面データの基本的な構成について説明します．

# 譜面データのフォーマット
譜面データはjson形式で記述します．
以下のようにいくつかのセクションから構成されています．

```json
{
    "header": {
    },
    "target": {
    },
    "course_line": {
    },
    "camera": {
    },
    "background": {
    }
}
```
※2階層より下は省略しています．

**header**\
譜面のヘッダー情報(曲名とかテンポチェンジとか)\
**target**\
ターゲット(ノーツ)に関するデータ．たとえば，ターゲットのタイミング，種類，色とか\
**course_line**\
コースラインに関するデータ\
**camera**\
カメラに関するデータ．カメラワークとかを記述する
**background**\
背景に関するデータ．


# 各セクションの記述方法
[headerセクションの記述方法](header_format)\
[targetセクションの記述方法](target_format)\
[course_lineセクションの記述方法](course_line_format)\
[cameraセクションの記述方法](camera_format)\
[backgroundセクションの記述方法](background_format)

