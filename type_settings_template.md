**v0.2.9 or later**

# ターゲット設定テンプレート

ターゲット種類ごとの色，エフェクト設定テンプレートです．


<details><summary>クリックして展開</summary><div>


```json
{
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
            "type": "hit2",
            "color": "rgbf(0, 1, 1)",
            "effect": {
                "use_system_skin": false,
                "animation_type": "flicks",
                "skin_subtype": "c",
                "color": "rgbf(1,1,1)",
                "duration": "+4/4",
                "direction": "-90",
                "cw": true
            }
        },
        {
            "type": "critical",
            "color": "rgbf(0, 0.5, 1)",
            "effect": {
                "use_system_skin": false ,
                "animation_type": "point",
                "skin_subtype": "a",
                "color": "rgbf(1,1,1)",
                "duration": "+4/4",
                "direction": "-90",
                "cw": true
            }
        },
        {
            "type": "hold",
            "color": "rgbf(1, 1, 0)",
            "effect": {
                "use_system_skin": true,
                "animation_type": "flicks",
                "skin_subtype": "a",
                "color": "rgbf(1,1,1)",
            },
            "long_effect": {
                "skin_subtype": "c",
                "color": "rgbf(1,1,1)",
            }
        },
        {
            "type": "dualhold",
            "color": "rgbf(1, 0.5, 0)",
            "effect": {
                "use_system_skin": true,
                "animation_type": "ring",
                "skin_subtype": "a",
                "color": "rgbf(1,1,1)",
            },
            "long_effect": {
                "skin_subtype": "c",
            }
        },
        {
            "type": "slide",
            "color": "rgbf(1, 0, 1)",
            "effect": {
                "animation_type": "circle",
                "skin_subtype": "b",
                "color": "rgbf(1,1,1)",
            }
        },
        {
            "type": "beat",
            "color": "rgbf(0, 1, 1)",
            "effect": {
                "use_system_skin": true,
                "animation_type": "circle",
                "skin_subtype": "a",
                "color": "rgbf(1,1,1)",
            },
            "long_effect": {
                "skin_subtype": "a",
            }
        },
        {
            "type": "scratch",
            "color": "rgbf(1, 1, 0.5)",
            "effect": {
                "use_system_skin": true,
                "animation_type": "ring",
                "skin_subtype": "b",
                "color": "rgbf(1,1,1)",
            },
            "long_effect": {
                "skin_subtype": "b",
                "color": "rgbf(1,1,1)"
            }
        },
        {
            "type": "dualslide",
            "color": "rgbf(0, 1, 1)",
            "effect": {
                "use_system_skin": false,
                "animation_type": "circle",
                "skin_subtype": "b",
                "color": "rgbf(1,1,1)",
            }
        },
        {
            "type": "slidehold",
            "color": "rgbf(0, 1, 1)",
            "effect": {
                "use_system_skin": true,
                "animation_type": "flick",
                "skin_subtype": "a",
                "color": "rgbf(1,1,1)",
            },
            "long_effect": {
                "skin_subtype": "c",
            }
        },
        {
            "type": "adlib",
            "effect": {
                "use_system_skin": false,
                "animation_type": "flicks",
                "skin_subtype": "d",
                "color": "rgbf(1,1,1)",
            }
        }
    ]
}
```



</div></details>

