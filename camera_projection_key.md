### **ver 0.2.1 or later**

# カメラの広角と望遠の切り替え

camera.animation.projection_keysの中に，あるタイミングでのカメラの状態を記述します．

```json
{
   "camera": {
        "animation": {
            "projection_keys": [
                { 
                    "at": "1",
                    "rate": 1.0
                },
                {
                    "at": "3",
                    "rate": 0.0,
                    "size": 5
                },
                {
                    "at": "+ 1/1",
                    "rate": 0.5,
                    "keep_until": "+ 1/1"
                },
            ]
        }
    }
}
```

**projection_keys自体は譜面データになくてもエラーになりません**\
**書く場合は，最低でも2つの要素が必要です**

### at
タイミング．[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

### rate
広角と望遠(厳密にはPerspectiveとOrthgraphics)の割合．

0.0で望遠(奥行き感なし)，1.0で広角(通常の3D描画)になります．

### size [option] 
**v0.2.2 or later**

描画範囲．orthographicで描画する際の描画範囲を指定できます．\

省略すると，現在のカメラとアバターの距離から自動で計算されます．

### keep_until [option]
現在の値を指定タイミングまで維持する．
[ScorePosition](keyword#ScorePosition)か，+[Fraction](keyword#Fraction)で指定．

