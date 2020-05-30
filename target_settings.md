# ターゲットの一括設定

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