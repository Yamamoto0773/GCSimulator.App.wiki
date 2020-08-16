### **ver 0.2.x**

# ターゲットの一括設定

## ターゲット種類別の設定

ターゲットの色や出現するタイミングなど，すべてのターゲットに共通するものを一括で設定できます．\
設定できる項目は以下のとおりです．

- 出現タイミング
- 色
- アニメーション

```json
{
    "target": {
        "common_settings": {
            "appeat_at": "-5s"
        },
        "type_settings": [
            {
                "type": "hit",
                "color": "rgb(1, 1, 1)"
            },
            {
                "type": "critical",
                "color": "rgb(0, 0, 1)"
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
        "ranged_overwrites": [
            {
                "since": "1",
                "until": "9:2/4",
                "animation": {
                    "direction": "up"
                },
                "color": "rgb(0, 1, 0)"
            },
            {
                "since": "10",
                "until": "12",
                "color": "rgb(0, 1, 0)",
                "appear_at": "-1s"
            }
        ],
    }
}
```

### since
開始タイミング．

### until
終了タイミング


## 設定が適用される順番

以下の順番で設定が上書きされます．

1. common_settings
1. type_settings
1. noteの要素に書いた設定
1. ranged_overwrites


