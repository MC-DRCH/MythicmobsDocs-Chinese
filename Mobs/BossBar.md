MythicMobs 拥有一个自定义的 Boss 血条系统，允许您为您制作的生物提供具有自定义属性的 Boss 血条。

[[_TOC_]]

## 属性 (Attributes)

| 属性 | 别名 | 描述 | 默认值 |
|---|---|---|---|
| Enabled | Enable | 开启或关闭 boss 血条 | false |
| Title | Name, Text | 设置 boss 血条的标题 (支持占位符) | 生物的显示名称 |
| Range | Radius | 设置 boss 血条的范围 | 20 |
| Color | Colour | 设置 boss 血条的颜色 | PINK |
| Style | Overlay | 设置 boss 血条的样式 | SOLID |
| CreateFog | Fog | 设置是否应创建雾 (需要颜色) | false |
| DarkenSky | Darken | 设置是否应使天空变暗 (需要颜色) | false |
| PlayMusic | Music | 设置是否应播放音乐 (需要颜色) | false |

> 注意：为了使 `CreateFog`, `DarkenSky` 和 `PlayMusic` 属性起作用，必须设置 `Color` 属性。

## 颜色 (Colors)
Boss 血条可以使用的颜色：
`PINK`, `BLUE`, `RED`, `GREEN`, `YELLOW`, `PURPLE`, `WHITE`

## 样式 (Styles)
Boss 血条可以使用的样式：
`SOLID`, `SEGMENTED_6`, `SEGMENTED_10`, `SEGMENTED_12`, `SEGMENTED_20`

## 示例 (Examples)
```yaml
BigBoss:
  Type: ZOMBIE
  BossBar:
    Enabled: true
    Title: 'Big Boss'
    Range: 50
    Color: RED
    Style: SOLID
```
```yaml
AnotherBoss:
  Type: SKELETON
  BossBar:
    Enabled: true
    Title: 'The Skeleton King'
    Range: 40
    Color: YELLOW
    Style: SEGMENTED_6
    CreateFog: true
    DarkenSky: true
    PlayMusic: true
```
