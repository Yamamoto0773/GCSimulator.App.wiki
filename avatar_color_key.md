### **ver 0.2.8 or later**

# Avatarの着色

このページでは，Avatarに着色する方法について解説しています．


```json
{
    "avatar": {
        "animation": {
            "color_keys": [
                {
                    "at": "1:1/1",
                    "color": "rgbf(1,0,0)",
                    "keep_until": "+6/1",
                },
                {
                    "at": "5:1/1",
                    "color": "rgbf(1,1,1)"
                }
            ]
        }
    }
}
```

**avatar.animation.color_keys自体は譜面データになくてもエラーになりません**\
**書く場合は，最低でも1つの要素が必要です**

### at
タイミング．[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### color
アバターの色．
[Color](keyword#Color) で色を指定します．

### keep_until [option]
現在の色を指定タイミングまで維持する．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．



## 別ファイルに書く場合

```json
{
    "avatar": {
        "animation": {
            "color_keys_file_name": "avatar_color_keys.jsonc",
        }
    }
}
```

color_keys_file_nameを使うと，Avatarの着色を別ファイルで記述できます．
上記の場合，`avatar_color_keys.jsonc`で書くことができます．


