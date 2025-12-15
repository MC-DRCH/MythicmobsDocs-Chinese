生物等级 (Mob levels) 是一项有用的功能，可以为您的生物添加等级，从而实现多项有用的功能。

例如，您可以让生物的伤害和生命值随着等级的提高而按比例增加，或者您可以根据等级让它们掉落更多物品（请参阅 [掉落表选项 (Droptable Options)](/drops/DropTables#droptable-options) 中的 _BonusLevelItems_）。

或者，对于更高级的配置，您可以根据它们的等级完全改变它们的掉落物，根据它们的等级赋予它们不同的技能，甚至根据它们的等级改变它们的生成位置/方式（使用刷怪笼和随机生成）。

生物等级也会受到世界缩放（见下文）、[随机刷怪笼 (Random Spawners)](/Random%20Spawns) 或 [SetLevel 机制](/skills/mechanics/setlevel) 的影响。

```yaml
Zombie:
  Type: zombie
  Health: 100
  Damage: 10
  Display: '&5Zombie Lvl - <caster.level>'
  Options:
    MovementSpeed: 0.3
  Drops:
  - myDroptable
  LevelModifiers:
    Health: 5
    Damage: 0.5
```

# 等级修正 (LevelModifiers)

将这些选项放在 LevelModifiers 部分下，将按等级将给定的数值增加到生物的相应统计数据中。这些统计数据将添加到它们的基础统计数据之上。

如果您未在生物配置中为受影响的属性指定基础值，则等级修正可能不起作用。
```yaml
  LevelModifiers:
    Health: [number]
    Damage: [number]
    KnockbackResistance: [number]
    Power: [number]
    Armor: [number]
    MovementSpeed: [number]
```

# 世界缩放 (World Scaling)

生物等级（对于随机生成的生物）可以通过指定位于 `/MythicMobs/config/config-mobs.yml` 中的世界缩放设置由插件自动设置。设置起来很简单。默认情况下，config-mobs.yml 中的缩放部分应如下所示：
```yaml
  MobLeveling:
    # 用于在升级时缩放生物的属性
    ScalingEquations:
      Health: V * ((1.05)^(L-1))
      Damage: V * ((1.05)^(L-1))
      Scale: V
    # 缩放生物属性的替代旧方法
    DefaultLevelModifiers:
      Health: 0.1
      Armor: 0
      Damage: 0
      KnockbackResistance: 0
      Power: 0
    # 每个世界的缩放选项
    WorldScaling:
      Default:
        Enabled: true
        ScaleVanillaMobs: true
        PerBlocksFromSpawn: 250
      world2:
        Enabled: true
        PerBlocksFromSpawn: 250
      world2_nether:
        Enabled: false
        PerBlocksFromSpawn: 100
```
上面的示例显示了具有不同缩放级别的不同世界。以 "world2" 为例，随机生成的生物的等级将如下所示：

-   白色区域 (距离出生点 0-249 个方块) 为 0 级。
-   棕褐色区域 (距离 250-499 个方块) 为 1 级。
-   黄色区域 (距离 500-749 个方块) 为 2 级。
-   橙色区域 (距离 750-999 个方块) 为 3 级。
-   红色区域 (距离 1000-1249 个方块) 为 4 级。
-   等等。

![](http://fs5.directupload.net/images/160317/ebnd74rs.jpg)

这些选项将自动应用于所有使用 MythicMobs [随机生成 (Random Spawning)](Random-Spawns) 召唤到游戏中的生物。您可以在随机生成配置中使用 **UseWorldScaling: \[true/false\]** 选项来控制生物是否应受到世界缩放的影响。

> 请注意，世界缩放选项永远不会影响 [原版覆盖 (Vanilla Overrides)](Vanilla-Overrides)，除非该世界的 `ScaleVanillaMobs` 选项设置为 `true`。
