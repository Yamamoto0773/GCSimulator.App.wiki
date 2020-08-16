### **ver 0.2.x**

# コースラインの表示区間制御

以下のように，任意のタイミングでの表示するコースラインの長さを指定することができます．

```json
{
    "course_line": {
        "cullings": [
            {
                "since": "1",
                "forward_length": "1/4",
                "backward_length": "1/4"                
            },
            {
                "since": "2:3/4",
                "forward_length": "0/1",
                "backward_length": "0/1"
            },
            {
                "since": "5",
                "forward_length": "4/1",
                "backward_length": "1/4",
                "smoothly": false
            }
        ]
    }
}
```
### since
設定を適用するタイミング．ターゲットのタイミングと同じように指定します．

### forward_length
アバターの前方向の長さ．音符の長さで指定します．たとえば"1/4"とすると，4分音符1つ分の長さだけ表示されます．

### backward_length
アバターの後ろ方向の長さ

### smoothly [オプション]
コースラインの長さを滑らかに変化させるかの設定．デフォルトはtrue．\
falseにすると，曲の拍に合わせて長さが変化します．

