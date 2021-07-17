### **ver 0.2.9 or later**

# ターゲットエフェクト
このページではターゲットエフェクトの記述方法について解説しています．

ターゲットエフェクトの仕組みについては [こちら](targeteffect_summary)を参照して下さい.

# 一括で設定する場合
一括でエフェクトを指定する場合は，common_setting, type_setting, ranged_settingを利用して下さい．\
参照: [target_settings](target_settings)

# ターゲット1つに個別で設定する場合

ターゲットエフェクトは，以下のように `target.note.effect` 内に記述します．
また，ロングターゲット判定中のエフェクトは `target.note.long_effect` 内に記述します．

```json
{
    "target": {
        "notes": [
            {
                "type": "hit",
                "at": "6:1/1",
                "effect": {
                    "animation_type": "turbine",
                    "skin_subtype": "b",
                    "duration": "+4/4",
                    "color": "rgbf(1,0,0)",					
                    "direction": "-90",
                    "use_system_skin": false,
                    "cw": true
                }
            },
            {
                "type": "scratch",
                "at": "7",
                "end_at": "+1/1",
                "color": "rgbf(1, 1, 0.5)",
                "effect": {
                    "use_system_skin": true,
                    "animation_type": "ring",
                    "skin_subtype": "b",
                    "color": "rgbf(1,1,1)",
                },
                "long_effect": {
                    "skin_subtype": "b",
                    "color": "rgbf(1,0,0)"
                }
            },
            {
                "type": "critical",
                "at": "9",
                "effect": null
            },
        ]
    }
}
```

## effect
ターゲット判定時，ロングターゲット終点時のエフェクトを指定します．\
表示しない場合は，`null`にします．

### animation_type  
アニメーションの種類

drop, point, bomb, freeze, spin, flick, flicks, ring, circle, turbine のいずれか

### skin_subtype
テクスチャの種類

a, b, c, d, eのいずれか．テクスチャが存在しない場合は表示されません．

### duration [option]
エフェクトの表示時間． +[Fraction](keyword#Fraction)で記述．省略すると +4/4になります．
一部のアニメーションには反映されません．

### color [option]
テクスチャに乗算する色．[Color](keyword#Color)で指定．省略すると rgb(1,1,1)になります．

### direction [option]
アニメーションの制御パラメータ．animation_typeが flickかflicksの時のみ有効です．
エフェクトが射出する方向を角度かベクトルで指定します．省略すると90度になります．

**角度で指定する場合**\
小数値でdegressで指定します．90度のとき，コースライン(アバターの進行方向)と直角になります．

ターゲットの判定タイミングにおけるアバターの進行方向とカメラの姿勢から方向が計算されます．

**ベクトルで指定する場合**\
[Vector](keyword#Vector)か[Spherical](keyword#Spherical)で指定します．

### cw [option]
アニメーションの制御パラメータ．animation_typeが spin, turbine, circleの時のみ有効です．\
エフェクトの回転方向を true か false で指定します．
trueにすると時計回りになります．

省略するとfalseになります．

### use_system_skin [option]
trueかfalseで指定．
trueにすると強制的にスキンを system_star に変更します．


## long_effect
ロングターゲット判定中のエフェクトを指定します．\
表示しない場合は，`null`にします．

### skin_subtype
テクスチャの種類

a, b, c, d, eのいずれか．テクスチャが存在しない場合は表示されません．

### color [option]
テクスチャに乗算する色．[Color](keyword#Color)で指定．省略すると rgb(1,1,1)になります．
