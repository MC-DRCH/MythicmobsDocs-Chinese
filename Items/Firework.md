此属性用于修改烟花或烟火之星物品的烟花效果。
每个烟花或烟火之星物品都需要此属性。

### 格式 (Format)
```yml
ItemName:
  Id: material
  Firework:
    Colors:
    FadeColors:
    Flicker:
    Trail:
```

解析烟花配置
---------------------------------------

### Colors (颜色)
要添加到烟花效果的主颜色列表。颜色必须使用 RGB(红,绿,蓝) 格式。
```yml
# adds red(255,0,0), green(0,255,0), and blue(0,0,255) colors
# to the firework effect
example_item:
  Id: firework_charge
  Firework:
    Colors:
      - 255,0,0
      - 0,255,0
      - 0,0,255
```
### FadeColors (淡出颜色)
类似于 [colors](/Items/Firework#Colors) 选项，但将颜色添加到淡出效果中。
```yml
example_item:
  Id: firework_charge
  Firework:
    Colors:
      - 255,0,0
      - 0,255,0
      - 0,0,255
    FadeColors:
      - 255,0,255
      - 0,255,0
```
### Flicker (闪烁)
烟花效果是否闪烁
```yml
example_item:
  Id: firework_charge
  Firework:
    Flicker: true
```
### Trail (踪迹)
烟花效果是否有踪迹
```yml
example_item:
  Id: firework_charge
  Firework:
    Trail: true
```