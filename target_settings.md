### **ver 0.2.x**

# ターゲットの一括設定

## ターゲット種類別の設定

ターゲットの色や出現するタイミングなど，すべてのターゲットに共通するものを一括で設定できます．\
設定できる項目は以下のとおりです．

- 出現タイミング
- 色
- アニメーション
- ターゲットエフェクト

色，エフェクト設定済みのテンプレート → [type_settings_template](type_settings_template)

```json
{
    "target": {
        "common_settings": {
            "appeat_at": "-5s"
        },
        "type_settings": [
            {
                "type": "hit",
                "color": "rgbf(1, 1, 1)",
                "effect": {
                    "animation_type": "point",
                    "skin_subtype": "b",
                    "color": "rgbf(1,1,1)",
                    "duration": "+4/4",
                },
            },
            {
                "type": "critical",
                "color": "rgbf(0, 0, 1)",
                "effect": {
                    "animation_type": "point",
                    "skin_subtype": "b",
                    "color": "rgbf(1,1,1)",
                    "duration": "+4/4",
                },
            }
        ]
    }
}
```
### common_settings
すべてのターゲットに共通する設定

### type_settings
ターゲットの種類別に共通する設定


## 区間を指定して設定
開始, 終了タイミングを指定し，その区間にあるターゲットを一括で設定します．\
`common_settings`, `type_settings` と同じように，出現タイミング，色，アニメーションを設定できます．

```json
{
    "target": {
        "ranged_settings": [
            {
                "since": "1",
                "until": "9:2/4",
                "animation": {
                    "direction": "up"
                },
                "color": "rgbf(0, 1, 0)"
            },
            {
                "since": "10",
                "until": "12",
                "type_mask": ["hold", "dualhold"],
                "color": "rgbf(0, 1, 0)",
                "appear_at": "-4/8",
                "animation_of": "hoge"
            }
        ],
    }
}
```

### since
開始タイミング．

### until
終了タイミング

### animation_of
target.animations内に記述したアニメーションの名前

### type_mask **[v0.2.9 or later]**
設定を反映するターゲットタイプ．省略すると全てのターゲットに反映されます．

`"type_mask": ["hit"]` でhitのみに設定を反映できます．

以下のキーワードが使用可能です．
|keyword||
|-|-|
|hit||
|hit2||
|critical||
|hold||
|dualhold||
|slide||
|slidehold||
|dualslide||
|beat||
|scratch||
|adlib||
|point|非ロングターゲット|
|long|ロングターゲット|
|all|全てのターゲット|


## 設定の優先順位
優先順位の高い順に

1. notesの要素に書いた設定
1. ranged_settings
1. type_settings
1. common_settings




