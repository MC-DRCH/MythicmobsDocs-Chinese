所有可用的模特实体选项。所有这些选项都位于 `MannequinOptions` 部分下，如下所示：
```yml
cool_display:
  Type: MANNEQUIN
  MannequinOptions:
    Player: Herobrine
```

_[TOC]_

#### Immovable (不可移动)
模特是否应该不可移动
默认为 `false`
```yaml
  MannequinOptions:
    Immovable: true
```

#### Description (描述)
模特的描述。将出现在模特名称下方。
```yaml
  MannequinOptions:
    Description: "Hello World!"
```

#### HideDescription (隐藏描述)
是否隐藏模特的描述
默认为 `false`
```yaml
  MannequinOptions:
    HideDescription: true
```

#### MainHand (主手)
哪只手应该是主手。
可以是 LEFT (左) 或 RIGHT (右) (此 [MainHand Spigot 枚举](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/MainHand.html) 的可能值)
```yaml
  MannequinOptions:
    MainHand: LEFT
```

#### Pose (姿势)
模特的姿势。
可以是 [Pose Spigot 枚举](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Pose.html) 中可用的任何姿势
```yaml
  MannequinOptions:
    Pose: DYING
```

#### Player (玩家)
用于模特的玩家皮肤
默认为 `Ashijin`
```yaml
  MannequinOptions:
    Player: _xXSuperN00B67Xx_
```

#### Skin (皮肤)
用于模特皮肤的纹理
参考 [minecraft wiki](https://minecraft.wiki/w/Mannequin#Entity_data:~:text=%5BString%5D%C2%A0texture,a%20default%20skin.) 了解更多信息
```yaml
  MannequinOptions:
    Skin: namespace:directory/texturename
```

#### Cape (披风)
用于模特披风的纹理
参考 [minecraft wiki](https://minecraft.wiki/w/Mannequin#Entity_data:~:text=%5BString%5D%C2%A0cape,displaying%20no%20cape.) 了解更多信息
```yaml
  MannequinOptions:
    Cape: namespace:directory/texturename
```

#### Elytra (鞘翅)
用于模特鞘翅的纹理
参考 [minecraft wiki](https://minecraft.wiki/w/Mannequin#Entity_data:~:text=%5BString%5D%C2%A0elytra,the%20default%20elytra.) 了解更多信息
```yaml
  MannequinOptions:
    Elytra: namespace:directory/texturename
```

#### Model (模型)
模特的模型类型。
可以是 [SkinModel Spigot 枚举](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/profile/PlayerTextures.SkinModel.html) 中可用的任何模型
默认为 `CLASSIC`
```yaml
  MannequinOptions:
    Model: SLIM
```