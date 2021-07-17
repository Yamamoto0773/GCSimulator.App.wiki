### **ver 0.2.9 or later**

# ターゲットエフェクト概要
このページではターゲットエフェクトの考え方について説明しています．

## 考え方
ターゲットエフェクトは，以下の要素を指定することで作成します．

- スキン (ステージ内で共通)\
  [header.default_skin_type](header_format#default_skin_type)で設定
- スキンのサブタイプ
- アニメーション
- [任意] アニメーションの制御パラメータ
- [任意] 色

## スキンサブタイプ一覧

スキンはターゲットエフェクトのテクスチャグループのことです．
1つのスキンには最大で5つのテクスチャが含まれています．

|skin_type|subtype a|subtype b|subtype c|subtype d|subtype e|
|:-:|:-:|:-:|:-:|:-:|:-:|
|brightness|<img src="images/effect/brightness_a.PNG" height="130">|<img src="images/effect/brightness_b.PNG" height="130">|<img src="images/effect/brightness_c.PNG" height="130">|<img src="images/effect/brightness_d.PNG" height="130">|なし|
|system_star|<img src="images/effect/systemstar_a.PNG" height="130">|<img src="images/effect/systemstar_b.PNG" height="130">|<img src="images/effect/systemstar_c.PNG" height="130">|なし|なし|



## アニメーション一覧

|name|parameter|duration support|preview|
|-|-|-|-|
|drop|-|no|<img src="images/effect/effect_drop.gif" height="200">|
|point|-|yes|<img src="images/effect/effect_point.gif" height="200">|
|spin|cw (回転の向き)|yes|<img src="images/effect/effect_spin.gif" height="200">|
|freeze|-|yes|<img src="images/effect/effect_freeze.gif" height="200">|
|bomb|-|yes|<img src="images/effect/effect_bomb.gif" height="200">|
|flick|direction (射出方向)|no|<img src="images/effect/effect_flick.gif" height="200">|
|flicks|direction (射出方向)|no|<img src="images/effect/effect_flicks.gif" height="200">|
|ring|-|yes|<img src="images/effect/effect_ring.gif" height="200">|
|turbine|cw (回転の向き)|yes|<img src="images/effect/effect_turbine.gif" height="200">|
|circle|cw (回転の向き)|no|<img src="images/effect/effect_circle.gif" height="200">|


## 設定テンプレート

エフェクト設定済みのテンプレート → [type_settings_template](type_settings_template)

