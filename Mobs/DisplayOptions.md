## 显示选项 (Display Options)
MythicMobs 拥有一个自定义的显示实体系统，允许您为您制作的生物提供具有自定义属性的显示选项。

**所有显示选项都直接放在生物配置中的 `DisplayOptions` 下**

[[_TOC_]]

## 物品显示 (Item Display)
| 属性 | 别名 | 描述 | 默认值 |
|---|---|---|---|
| Item | ItemDisplay, Material | 要显示的物品 | STONE |
| ItemTransform | Transform | [ItemDisplayTransform](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/ItemDisplay.ItemDisplayTransform.html) | NONE |

## 方块显示 (Block Display)
| 属性 | 别名 | 描述 | 默认值 |
|---|---|---|---|
| Block | BlockDisplay, Material | 要显示的方块 | STONE |

## 文本显示 (Text Display)
| 属性 | 别名 | 描述 | 默认值 |
|---|---|---|---|
| Text | TextDisplay | 要显示的文本 | |
| Alignment | Align | [TextAlignment](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/TextDisplay.TextAlignment.html) | CENTER |
| BackgroundColor | Background | 背景的 [颜色 (Color)](/Skills/Mechanics/Particle/Particle-Types#colors) | |
| LineWidth | Line | 文本的最大行宽 | 200 |
| Opacity | TextOpacity | 文本的 alpha 值 (0-255) | -1 |
| SeeThrough | See | 文本是否应透过方块可见 | false |
| Shadow | Shadowed | 文本是否应有阴影 | false |
| DefaultBackground | Default | 文本是否应使用默认背景 | false |

## 常见显示选项 (Common Display Options)
所有显示实体都支持这些选项

| 属性 | 别名 | 描述 | 默认值 |
|---|---|---|---|
| Billboard | Board | [Billboard](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Display.Billboard.html) | FIXED |
| Brightness | Bright | [Brightness](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Display.Brightness.html) | -1 |
| GlowColorOverride | GlowColor | 发光轮廓的 [颜色 (Color)](/Skills/Mechanics/Particle/Particle-Types#colors) | |
| Height | | 剔除框的高度 | 0.0 |
| Width | | 剔除框的宽度 | 0.0 |
| InterpolationDelay | Delay | 任何变换开始之前的 tick 数 | 0 |
| InterpolationDuration | Duration | 变换需要多少 tick | 0 |
| ShadowRadius | Radius | 阴影的半径 | 0.0 |
| ShadowStrength | Strength | 阴影的强度 | 1.0 |
| TeleportDuration | Teleport | 传送需要多少 tick | 0 |
| ViewRange | View | 此显示实体可见的半径 | 1.0 |
| Translation | Offset | 变换偏移量 (x,y,z) | 0,0,0 |
| Scale | Size | 变换缩放 (x,y,z) | 1,1,1 |
| Rotation | Rot | 左旋转变换 (x,y,z,w) | 0,0,0,1 |
| RightRotation | RightRot | 右旋转变换 (x,y,z,w) | 0,0,0,1 |

## 示例
```yaml
BigText:
  Type: TEXT_DISPLAY
  DisplayOptions:
    Text: 'Big Text'
    BackgroundColor: RED
    Shadow: true
    Alignment: LEFT
    Billboard: CENTER
```
```yaml
SpinningCube:
  Type: BLOCK_DISPLAY
  DisplayOptions:
    Block: DIAMOND_BLOCK
    Scale: 2,2,2
    Translation: 0,2,0
    InterpolationDuration: 20
    TeleportDuration: 5
    ViewRange: 50
    ShadowRadius: 2
    ShadowStrength: 5
  Skills:
  - setrotation{relative=true;rot=0,5,0;duration=1} @self ~onTimer:1
```
