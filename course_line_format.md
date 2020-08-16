### **ver 0.2.x**

# cource_lineセクションの記述方法

このページでは，course_lineの記述方法を説明します

## コースラインの表示区間制御
[解説ページ](course_line_culling)


## コースラインの色
[解説ページ](course_line_color)

## コースラインの形状
[解説ページ](course_line_waypoints)

## 別ファイルへの記述

course_line.waypointsは別ファイルに書くこともできます．

score.json側を以下のようにすることで，
```json
{
    "course_line": {        
        "waypoints_file_name": "courseline.json",
    }
}
```

courseline.jsonでコースラインの形状を書くことができます．

