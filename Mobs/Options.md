创建生物时可用的所有选项。大多数这些选项都位于 `Options` 部分，如下所示：
```yml
Dummy:
  Type: skeleton
  Options:
    MovementSpeed: 0.3
    PreventSunburn: true
```

##
- [通用选项 (Universal Options)](/Mobs/Options#universal-options)
- [组特定选项 (Group Specific Options)](/Mobs/Options#group-specific-options)
- [生物特定选项 (Mob Specific Options)](/Mobs/Options#mob-specific-options)
##

# 通用选项 (Universal options)

这些选项是通用的，无论生物类型如何，它们都会起作用。

#### AlwaysShowName (始终显示名称)
名称标签是否始终显示。
相当于 NBT 标签 `CustomNameVisible`。
默认为 `false`。
```yml
  Options:
    AlwaysShowName: false
```

#### AttackSpeed (攻击速度)
生物的攻击速度
默认为相应生物的原版攻击速度
```yaml
  Options:
    AttackSpeed: 1
```

#### VisibleByDefault (默认可见)
设置生物在生成或加载时是否默认可见。
默认为 `true`。
```yml
  Options:
    VisibleByDefault: true
```

#### Invisible (隐形)
设置生物的永久隐形效果；无需使用 `~onSpawn` 触发器应用隐形药水。
默认为 `false`。
```yml
  Options:
    Invisible: true
```

#### Collidable (可碰撞)
生物是否具有碰撞。Minecraft 中的碰撞是双向的，因此需要在两个实体碰撞器上都将此设置为 `false`，以确保不发生碰撞，但也会阻止玩家推动生物。默认为 `true`。
```yml
  Options:
    Collidable: true
```

#### DigOutOfGround (挖出地面)
如果生物受到 `SUFFOCATION` (窒息) 伤害，则将其向上移动两个方块。默认为 `false`。
```yml
  Options:
    DigOutOfGround: false
```

#### Despawn (消失)
决定生物如何消失。
如果您使用大量生物刷怪笼或实体会淹没您的服务器，或者您正在制作的实体需要关于其消失策略的一些特殊行为（NPC、Boss 等），则应打开此选项。
默认为 `true`。

| 模式            | 别名                | 描述                                                 |
|-----------------|------------------------|-------------------------------------------------------------|
| NORMAL          | TRUE, YES                                                                             | - 如果附近没有玩家则消失<br>- 如果服务器重启则消失<br>- 如果区块卸载则消失<br>- 被正常的 mythicmobs kill 命令杀死                                            |
| CHUNK           |                                                                                       | - 如果服务器重启则消失<br>- 如果区块卸载则消失<br>- 被正常的 mythicmobs kill 命令杀死                                                                                 |
| NEVER           | FALSE, NO                                                                             | - 被正常的 mythicmobs kill 命令杀死 |
| PERSISTENT      |                         |  - 一旦区块卸载，将生物保存在世界文件中。<br>- 跨服务器重启持久存在。<br>- 持久性生物不会在卸载的区块中触发技能。                                                         |
| NPC             |                                                                                       | - 如果服务器重启则消失<br>- 如果区块卸载则消失                           |

> 对于 PERSISTENT (持久) 消失模式：要移除持久性生物，您必须使用 kill 命令 (`/mm m kill <type>`) 或在 killall 命令后附加 `-p` 标志 (`/mm m killall -p`)。有关此主题的更多信息，请参见 [此处](/Commands-and-Permissions#mob-commands)。

```yml
  Options:
    Despawn: true
```

#### FollowRange (跟随范围)
生物攻击目标或追踪实体所处的方块范围。
默认为原版跟随范围 - `32`。
```yml
  Options:
    FollowRange: 32
```

#### Glowing (发光)
设置生物是否永久发光。默认为 `false`。
```yml
  Options:
    Glowing: false
```

#### HealOnReload (重载时治疗)
允许非消失生物在其所在的区块重新加载时进行治疗。默认为 `false`。
```yml
  Options:
    HealOnReload: false
```


#### Invincible (无敌)
使生物对所有类型的伤害完全无敌。此选项不能通过命令技能更改。
默认为 `false`。
```yml
  Options:
    Invincible: false
```

#### Interactable (可交互)
设置是否可以与生物交互。如果生物是盔甲架，它将拒绝与装备的任何交互。
默认为 `false`。
```yml
  Options:
    Interactable: false
```

#### LockPitch (锁定俯仰角)
防止生物的头部向上/向下看。
默认为 `false`。
```yml
  Options:
    LockPitch: false
```

#### KnockbackResistance (击退抗性)
抵抗攻击击退的百分比。此选项可以是 `0` 到 `1` 之间的任何值。
但是具有 100% 击退抗性的生物仍然可以被弓的附魔击退：`ARROW_KNOCKBACK` (冲击附魔)。
对于真正的击退抗性，请参阅 [velocity (速度)](/Skills/mechanics/velocity) 机制页面。默认为 `0`。
```yml
  Options:
    KnockbackResistance: 0.5
```

#### MaxCombatDistance (最大战斗距离)
防止一定距离外的玩家伤害生物。
将此选项设置为小于某个生物技能或攻击距离的数字将确保生物可以伤害玩家，并且不会那么容易被利用。
默认为 `256`。
```yml
  Options:
    MaxCombatDistance: 256 
```

#### MovementSpeed (移动速度)
生物的移动速度。
大多数生物的默认移动速度为 `0.2`，任何高于 `1` 的值往往会使生物难以或无法对抗。
```yml
  Options:
    MovementSpeed: 0.2
```

#### NoAI (无 AI)
生物是否应该有 AI。此选项会覆盖 [AIGoalSelectors](/Mobs/Mobs#aigoalselectors) 中指定的任何 AI 目标。
与 AIGoalSelectors 相反，这将在具有硬编码 AI 的实体上起作用。如果将其设置为 `true`，则生物将永远不会施放任何技能。
默认为 `false`。
```yml
  Options:
    NoAI: false
```

#### NoDamageTicks (无伤害 tick)
定义生物受到伤害后无敌的时间（以 tick 为单位）。
如果为生物启用了 [ImmunityTables (免疫列表)](/Mobs/ImmunityTables)，则 `NoDamageTicks` 将针对每个玩家而不是全局。
默认为 `10`。
```yml
  Options:
    NoDamageTicks: 20
```

#### NoGravity (无重力)
生物是否不应该有重力。如果设置为 `true`，则生物**不能**使用 [velocity (速度)](/Skills/mechanics/velocity) 机制。
默认为 `false`。
```yml
  Options:
    NoGravity: false
```

#### PassthroughDamage (传递伤害)
导致受到的所有伤害都被重定向到生物的父级（如果存在）。生物的父级是最初召唤该生物的实体。
默认为 `false`。
```yml
  Options:
    PassthroughDamage: false
```

#### PreventItemPickup (防止捡起物品)
防止生物捡起物品；
默认为 `true`。
```yml
  Options:
    PreventItemPickup: false
```

#### PreventLeashing (防止拴绳)
是否防止拴绳放置在生物上。
默认为 `true`。
```yml
  Options:
    PreventLeashing: false
```

#### PreventMobKillDrops (防止生物击杀掉落)
防止 MythicMob 的目标掉落战利品。
默认为 `false`。
```yml
  Options:
    PreventMobKillDrops: false
```

#### PreventOtherDrops (防止其他掉落)
防止生物掉落其原版战利品表。
默认为 `false`。
```yml
  Options:
    PreventOtherDrops: false
```

#### PreventRandomEquipment (防止随机装备)
防止生物生成时带有随机装备。
默认为 `false`。
```yml
  Options:
    PreventRandomEquipment: false
```

#### PreventRenaming (防止重命名)
防止使用命名牌重命名生物。
默认为 `true`。
```yml
  Options:
    PreventRenaming: false
```

#### PreventSunburn (防止晒伤)
防止生物在阳光下燃烧。
默认为 `false`。
```yml
  Options:
    PreventSunburn: true
```

#### PreventTransformation (防止变形)
设置是否应防止生物变成其他实体。
默认为 `true`。
```yaml
  Options:
    PreventTransformation: false
```

#### PreventVanillaDamage (防止原版伤害)
取消生物造成的每次“常规”原版伤害，将其取消。
触发 onAttack 的技能仍将执行。
默认为 `false`。
```yml
  Options:
    PreventVanillaDamage: true
```

#### RepeatAllSkills (重复所有技能)
如果生物恢复到生命值阈值以上，是否重复基于 HP 的技能。
默认为 `false`。
```yml
  Options:
    RepeatAllSkills: false
```

#### ReviveHealth (复活生命值)
当生物的死亡事件被取消时（通过 [Cancelevent](/skills/mechanics/cancelevent) 机制 [~onDeath](/Skills/Triggers/onDeath)），指定的数值是生物将被设置的生命值。如果值为 `-1`，生物将恢复到其自身的最大生命值。
```yaml
#每当死亡事件被取消时，此生物将始终恢复到 50 生命值
ExampleMob:
  Type: COW
  Health: 100
  Options:
    ReviveHealth: 50
  Skills:
  - cancelevent{sync=true} @self ~onDeath
```
```yaml
#每当死亡事件被取消时，此生物将始终恢复到其最大生命值 (100)
ExampleMob:
  Type: COW
  Health: 100  
  Options:
    ReviveHealth: -1
  Skills:
  - cancelevent{sync=true} @self ~onDeath
```

#### Scale (缩放)
生物的缩放比例。
如果设置为 -1，则忽略该选项。
默认为 `-1`。
```yaml
  Options:
    Scale: 2
```

#### ShowHealth (显示生命值)
通过在半径内广播消息来显示生物的生命值，格式分别由 `/plugins/MythicMobs/config.yml` 中的 `Mobs.ShowHealth.Radius` 和 `Mobs.ShowHealth.Formatting` 配置。
默认为 `false`。
```yml
  Options:
    ShowHealth: false
```

#### Silent (静音)
生物是否应该使用原版声音效果。
默认为 `false`。
```yml
  Options:
    Silent: false
```

#### UseThreatTable (使用仇恨列表)
生物是否应该启用 [仇恨列表 (Threat Tables)](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Mobs/ThreatTables)
```yaml
  Options:
    UseThreatTable: true
```

#### RandomizeProperties (随机化属性)
RandomizeProperties 是原版功能，负责在生物生成时为其提供变体，例如装备、僵尸领袖状态、动物变体、僵尸/蜘蛛骑士、生物大小、生成为婴儿的几率等。
如果您大量覆盖实体行为并且不想要自然随机化，这是理想的选择。
默认为 `true`
```yaml
  Options:
    RandomizeProperties: false
```


# 组特定选项 (Group specific options)

## 船 & 箱子船 (Boat & BoatChest)

#### Type (类型)
[船实体的类型](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Boat.Type.html)。
别名：`BoatType`。
默认为 `OAK`
```yaml
  Options:
    BoatType: MANGROVE
```

## 可繁殖生物 (Breedable mobs)

#### Age (年龄)
生物的年龄。使用 `-1` 表示婴儿，`1` 表示成年。
可用于任何可以衰老的生物。例如：绵羊、猪、牛...
当大于 0 时，表示此生物再次繁殖之前的 tick 数。
相当于 `Age` NBT。
使用非常低的负数来扰乱生物模型（不受支持）。
在某些情况下可能无法正常工作。
默认为 `1`。
```yml
  Options:
    Age: -1
```

#### AgeLock (年龄锁定)
是否应锁定生物的年龄。
用于防止幼年生物随着时间的推移长大。
如果您希望 Age 选项随时间推移起作用，则必须设置此项。
默认为 `false`。
```yml
  Options:
    AgeLock: true
```

#### Adult (成年)
设置生物的成年状态。
如果 `Age` 不起作用，请使用此项。
```yml
  Options:
    Adult: true
```

#### Baby (婴儿)
设置生物的婴儿/成年状态。
如果 `Age` 不起作用，请使用此项。
```yml
  Options:
    Baby: true
```

## 可染色生物 (Colorable Mobs)

用于马、羊驼、行商羊驼、鹦鹉、绵羊、潜影贝、热带鱼和狼
### Color (颜色)
设置生物的颜色（绵羊的羊毛颜色或狼的项圈颜色）
该值可以是任何 [颜色 (Colors)](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html)
默认为 `WHITE`。
```yml
  Options:
    Color: RED
```


## 中立实体 (Neutral Entities)

例如，用于狼和僵尸猪人。

#### Angry (愤怒)
生物生成时是否愤怒。
> 注意：由于 Bukkit/Spigot 错误，狼无法使用此选项生成为愤怒状态。
> 如果您想生成愤怒的狼，请使用 AIGoalSelectors 和 AITargetSelectors。
默认为 `false`。
```yaml
  Options:
    Angry: true
```

## 史莱姆 & 岩浆怪 (Slimes & Magma Cubes)

#### PreventSlimeSplit (防止史莱姆分裂)
防止史莱姆和岩浆怪分裂。
默认为 `false`。
```yaml
  Options:
    PreventSlimeSplit: true
```

## 具有可变大小的实体 (Entities with variable size)

#### Size (大小)
设置史莱姆、岩浆怪和幻翼的大小。
可能会变得非常大，并且每次增加都会成倍增大。
极高的大小会导致服务器滞后并可能崩溃。
默认为 `1to8`（幻翼为 `1`）
```yaml
  Options:
    Size: 10
```


## 袭击者 (Raiders)

#### CanJoinRaid (可加入袭击)
实体是否可以加入袭击。
默认为 `true`。
```yaml
  Options:
    CanJoinRaid: false
```

#### PatrolLeader (巡逻队队长)
实体是否是巡逻队的队长。
默认为 `false`。
```yaml
  Options:
    PatrolLeader: true
```

#### PatrolSpawnPoint (巡逻生成点)
默认为 `false`。
```yaml
  Options:
    PatrolSpawnPoint: true
```


## 可驯服生物 (Tameable Mobs)

#### Tameable (可驯服)
玩家是否能够驯服该生物。用于狼、猫和马。
默认为 `false`。
```yaml
  Options:
    Tameable: true
```


## 僵尸 (Zombies) (所有变体)

#### PreventJockeyMounts (防止骑士坐骑)
设置是否防止僵尸作为骑士生成。
仅适用于僵尸。
默认为 `false`。
```yaml
  Options:
    PreventJockeyMounts: true
```

#### PreventConversion (防止转换)
防止僵尸被转换为其他类型的僵尸。
默认为 `false`。
```yaml
  Options:
    PreventConversion: true
```


#### ReinforcementsChance (增援几率)
僵尸受到伤害时生成增援的几率。
应为 0 到 1 之间的数字（0% 和 100% 几率）。
仅适用于僵尸。
默认为 `0`。
```yaml
  Options:
    ReinforcementsChance: 0.38
```



# 生物特定选项 (Mob specific options)

这些是特定的生物选项，用于不同生物类型时将无效。

## 盔甲架 (Armor Stand)

#### CanMove (可移动)
设置盔甲架是否可以移动。默认为 `true` 并且需要 PaperSpigot
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    CanMove: true
```

#### CanTick (可 Tick)
设置盔甲架是否可以 tick。默认为 `true` 并且需要 PaperSpigot
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    CanTick: true
```

#### HasArms (有手臂)
设置盔甲架是否有手臂。默认为 `false`。
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    HasArms: true
```

#### HasBasePlate (有底座)
设置盔甲架是否有底座。默认为 `true`
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    HasBasePlate: false
```

#### HasGravity (有重力)
设置盔甲架是否受重力影响。默认为 `true`。
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    HasGravity: true
```

#### Invisible (隐形)
设置盔甲架是否隐形。默认为 `false`。
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    Invisible: true
```

#### ItemBody (身体物品)
指定应放入盔甲架身体/胸部插槽的 [Mythic 物品](/Items/Items)。
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    ItemBody: AN_EXAMPLE_CHESTPLATE
```

#### ItemFeet (脚部物品)
指定应放入盔甲架脚部插槽的 [Mythic 物品](/Items/Items)。
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    ItemFeet: AN_EXAMPLE_BOOTS
```

#### ItemHand (手部物品)
指定应放入盔甲架主手插槽的 [Mythic 物品](/Items/Items)。
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    ItemHand: AN_EXAMPLE_SWORD
```

#### ItemOffhand (副手物品)
指定应放入盔甲架副手插槽的 [Mythic 物品](/Items/Items)。
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    ItemOffhand: AN_EXAMPLE_STICK
```

#### ItemHead (头部物品)
指定应放入盔甲架头盔插槽的 [Mythic 物品](/Items/Items)。
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    ItemHead: AN_EXAMPLE_HELMET
```

#### ItemLegs (腿部物品)
指定应放入盔甲架护腿插槽的 [Mythic 物品](/Items/Items)。
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    ItemLegs: AN_EXAMPLE_PANTS
```

#### Marker (标记)
将盔甲架设置为标记。此选项可防止盔甲架在游戏中被破坏，
使其完全不可交互。默认为 `false`。
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    Marker: false
```

#### Small (小)
将盔甲架设置为小变体。默认为 `false`。
```yml
Dummy:
  Type: ARMOR_STAND
  Options:
    Small: true
```

#### Pose (姿势)
设置身体部位的当前姿势。
默认值为 `0,0,0` 并接受像 `#to#` 这样的范围。
这些将位于 `Pose` 部分而不是 `Options` 部分。
###### Head (头)
```yml
Mob:
  Type: armor_stand
  Pose:
    Head: 0,50,0
```
###### Body (身体)
```yml
Mob:
  Type: armor_stand
  Pose:
    Body: 0,10,10
```
###### LeftArm (左臂)
```yml
Mob:
  Type: armor_stand
  Pose:
    LeftArm: 0to360,0,0
```
###### RightArm (右臂)
```yml
Mob:
  Type: armor_stand
  Pose:
    RightArm: 0to90,0,0
```
###### LeftLeg (左腿)
```yml
Mob:
  Type: armor_stand
  Pose:
    LegLeg: 0,0to80,0
```
###### RightLeg (右腿)
```yml
Mob:
  Type: armor_stand
  Pose:
    RightLeg: 20,25,0
```


## 蜜蜂 (Bee)

#### Anger (愤怒)
设置蜜蜂愤怒结束前的时间（以 tick 为单位）。
如果设置为 0，蜜蜂将不会愤怒。
默认为 `0`。
```yaml
  Options:
    Anger: 200
```

#### HasNectar (有花蜜)
蜜蜂是否携带花粉。
默认为 `false`。
```yaml
  Options:
    HasNectar: true
```


#### HasStung (已蜇人)
蜜蜂是否蜇过实体。
默认为 `false`。
```yaml
  Options:
    HasStung: true
```


#### PreventStingerLoss (防止毒刺丢失)
是否防止蜜蜂在击中实体后失去毒刺。
默认为 `false`。
```yaml
  Options:
    PreventStingerLoss: true
```


## 骆驼 (Camel)

#### Saddled (已鞍)
实体是否已装鞍。
默认为 `false`。
```yaml
  Options:
    Saddled: true
```

#### Tamed (已驯服)
实体是否已驯服。
默认为 `false`。
```yaml
  Options:
    Tamed: true
```


## 猫 (Cat)

#### CatType (猫类型)
设置猫的类型。
类型可以是 ALL_BLACK, BLACK, BRITISH_SHORTHAIR, CALICO, PERSIAN, JELLIE, RAGDOLL, RED, SIAMESE, TABBY 或 WHITE。
```yaml
  Options:
    CatType: BLACK
```

#### CollarColor (项圈颜色)
设置猫的项圈颜色。
可用颜色为：BLACK, BLUE, BROWN, CYAN, GRAY, GREEN, LIGHT_BLUE, LIGHT_GRAY, LIME, MAGENTA, ORANGE, PINK, PURPLE, RED, WHITE, 或 YELLOW。
```yaml
  Options:
    CollarColor: GREEN
```

#### Tamed (已驯服)
实体是否已驯服。
默认为 `false`。
```yaml
  Options:
    Tamed: true
```


## 牛 (Cow)

#### Variant (变体)
用于牛实体的变体。如果数据包添加了更多变体，则接受命名空间。在 Minecraft Wiki 上阅读有关该主题的更多信息 [这里](https://minecraft.wiki/w/Cow#Variants) 和 [这里](https://minecraft.wiki/w/Mob_variant_definitions#Cow)
```yaml
  Options:
    Variant: WARM
```

## 鸡 (Chicken)

#### Jockey (骑士)
鸡是否将 `IsChickenJockey` NBT 设置为 1。
如果为 true，鸡可以自然消失，死后掉落 10 点经验值而不是 1-3 点，并且不能下蛋。
默认为 `false`。
```yaml
  Options:
    Jockey: true
```

#### Variant (变体)
用于鸡实体的变体。如果数据包添加了更多变体，则接受命名空间。在 Minecraft Wiki 上阅读有关该主题的更多信息 [这里](https://minecraft.wiki/w/Chicken#Variants) 和 [这里](https://minecraft.wiki/w/Mob_variant_definitions#Chicken)
```yaml
  Options:
    Variant: WARM
```


## 爬行者 (Creepers)

#### ExplosionRadius (爆炸半径)
设置爬行者爆炸的半径/威力。
忽略负值，爆炸半径保持爬行者的默认值。
默认为 `-1`。
```yaml
  Options:
    ExplosionRadius: 5
```

#### FuseTicks (引信 Tick)
设置爬行者爆炸所需的 tick 数。
忽略负值，所需时间保持爬行者的默认值。
默认为 `-1`。
```yaml
  Options:
    FuseTicks: 60
```

#### SuperCharged (超级充能)
爬行者是否应作为超级充能爬行者生成。
默认为 `false`。
```yaml
  Options:
    SuperCharged: true
```

#### PreventSuicide (防止自杀)
防止爬行者在爆炸时死亡。将 `mobGriefing` 游戏规则设置为 true 才能使此选项起作用。
默认为 `false`。
```yaml
  Options:
    PreventSuicide: true
```


## 铜傀儡 (Copper_Golem)

#### WeatheringState (风化状态)
傀儡的风化状态。可以是任何 [这些值](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/CopperGolem.CopperWeatherState.html)
```yaml
  Options:
    WeatheringState: OXIDIZED
```

#### Waxed (涂蜡)
铜傀儡是否涂蜡。
默认为 `true`。
```yaml
  Options:
    Waxed: false
```


## 末影人 (Enderman)

#### PreventTeleport (防止传送)
用于末影人，但也 //可能// 适用于其他生物。可能会破坏传送技能！
默认为 `false`。
```yaml
  Options:
    PreventTeleport: true
```


#### HeldBlock (持有方块)
设置末影人携带的方块。
默认为 `AIR`。
```yaml
  Options:
    HeldBlock: STONE
```


## 经验球 (Experience_orb)

#### Experience (经验)
设置经验球生物给予的经验量。
默认为 `1`。
```yaml
  Options:
    Experience: 10
```


## 下落方块 (Falling Blocks)

#### Block (方块)
确定 [方块的类型](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)。
默认为 `STONE`。
```yaml
  Options:
    Block: BIRCH_WOOD
```

#### BlockData (方块数据)
用于输入方块数据的附加字段。
默认为 `0`。

#### DropsItem (掉落物品)
实体是否应该能够掉落下方块的物品。
默认为 `true`。
```yaml
  Options:
    DropsItem: false
```

#### HurtsEntities (伤害实体)
撞击时伤害实体。
默认为 `true`。
```yaml
  Options:
    HurtsEntities: false
```

#### ReplaceSpawnLocationBlock (替换生成位置方块)
实体是否应替换其生成位置的方块。
默认为 `false`。
```yaml
  Options:
    ReplaceSpawnLocationBlock: true
```

#### UseSpawnLocationType (使用生成位置类型)
下方块的类型是否应为生成位置的类型。
默认为 `false`。
```yaml
  Options:
    UseSpawnLocationType: true
```


## 狐狸 (Fox)

#### FoxType (狐狸类型)
确定狐狸的类型。
可以是 `RED` 或 `SNOW`。
默认为 `RED`。
```yaml
  Options:
    FoxType: SNOW
```


## 青蛙 (Frog)

#### Type (类型)
确定青蛙的类型。
别名为 `Variant`。
可以是 `WARM` (暖色), `COLD` (冷色) 或 `TEMPERATE` (温带)。
默认为 `WARM`。
```yaml
  Options:
    Type: COLD
```


## 山羊 (Goat)

#### Screaming (尖叫)
设置这是否是尖叫山羊。尖叫山羊会发出尖叫声并更频繁地撞击。
默认为 `false`。
```yaml
  Options:
    Screaming: true
```


## 疣猪兽 (Hoglin)

#### ImmuneToZombification (免疫僵尸化)
疣猪兽是否免疫僵尸化。
默认为 `false`。
```yaml
  Options:
    ImmuneToZombification: true
```

#### Huntable (可被猎杀)
疣猪兽是否能被猪灵猎杀。
默认为 `true`。
```yaml
  Options:
    Huntable: true
```


## 马、驴和骡 (Horses, Donkeys, and Mules)

#### HorseArmor (马铠)
用于马，设置它们穿戴的盔甲类型。
可以是 `iron`, `gold`, 或 `diamond`
[armor_type] 必须是小写
```yaml
  Options:
    HorseArmor: gold
```

#### CarryingChest (携带箱子)
用于驴，设置它们是否携带箱子。
默认为 `false`。
```yaml
  Options:
    CarryingChest: true
```


#### HorseColor (马颜色)
设置马的颜色。
颜色必须是大写，可以是任何 [Spigot 马颜色](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Horse.Color.html)。
```yaml
  Options:
    HorseColor: CREAMY
```


#### Saddled (已鞍)
用于马，设置它们是否已装鞍。
如果设置了 [HorseArmor (马铠)](#horsearmor)，则默认为 `true`，否则为 `false`
```yaml
  Options:
    Saddled: true
```

#### HorseStyle (马样式)
设置马的样式。
样式可以是任何 [Spigot 马样式](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Horse.Style.html)
```yaml
  Options:
    HorseStyle: WHITE_DOTS
```


#### Tamed (已驯服)
用于马，设置它们是否已驯服。
默认为 `false`。
```yaml
  Options:
    Tamed: true
```

#### HorseType (马类型)
定义马的类型
可以是任何 [Spigot 马变体](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Horse.Variant.html)
默认为 `HORSE`
**在 MC 1.11+ 中已移除，请改用 [Type (类型)](/Mobs/Mobs#type)。**


## 交互 (Interaction)
#### Height (高度)
交互实体的高度。
默认为 `1`。
```yaml
  Options:
    Height: 2
```

#### Width (宽度)
交互实体的宽度。
默认为 `Height` 选项的值。
```yaml
  Options:
    Width: 3
```

#### Responsive (响应式)
交互实体是否响应。
默认为 `true`。
```yaml
  Options:
    Responsive: false
```


## 铁傀儡 (IronGolem)
#### PlayerCreated (玩家创建)
表现得像玩家建造了该生物。
默认为 `false`。
```yaml
  Options:
    PlayerCreated: true
```


## 物品 (Item)

#### Item (物品)
物品实体的材料。
默认为 `STONE`。
```yaml
  Options:
    Item: BRICK
```

#### Amount (数量)
物品堆中的物品数量。
默认为 `1`。
```yaml
  Options:
    Amount: 10
```

#### CanPickup (可拾取)
物品堆是否可以被拾取。
默认为 `true`。
```yaml
  Options:
    CanPickup: false
```


## 羊驼 (Llama)

#### CarryingChest (携带箱子)
设置实体是否携带箱子。
默认为 `false`。
```yaml
  Options:
    CarryingChest: true
```

#### Tamed (已驯服)
设置实体是否已驯服。
默认为 `false`。
```yaml
  Options:
    Tamed: true
```

#### Color (颜色)
设置羊驼的颜色。
颜色必须是大写，可以是任何 [Spigot 羊驼颜色](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Llama.Color.html)。
```yaml
  Options:
    Color: CREAMY
```


## 箱子矿车 (MinecartChest)

#### ChestContents (箱子内容)
将放入箱子中的 [droptable]。
```yaml
  Options:
    ChestContents: example_droptable
```


## 熊猫 (Panda)

#### MainGene (主要基因)
设置熊猫可以传给后代的 [主要基因](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Panda.Gene.html)。
可以是 NORMAL, AGGRESSIVE, LAZY, WORRIED, PLAYFUL, WEAK, BROWN。
默认为 `NORMAL`。
```yaml
  Options:
    MainGene: LAZY
```


#### HiddenGene (隐藏基因)
设置熊猫可以传给后代的 [隐藏基因](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Panda.Gene.html)。
可以是 NORMAL, AGGRESSIVE, LAZY, WORRIED, PLAYFUL, WEAK, BROWN。
默认为 `NORMAL`。
```yaml
  Options:
    HiddenGene: WORRIED
```


## 鹦鹉 (Parrot)

#### Variant (变体)
鹦鹉的 [变体](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Parrot.Variant.html)。
```yaml
  Options:
    Variant: GRAY
```

#### FlyingSpeed (飞行速度)
鹦鹉的飞行速度。
默认为 `-1`（不应用该选项）
```yml
  Options:
    FlyingSpeed: 0.2
```


## 猪 (Pig)

#### Saddled (已鞍)
猪是否已装鞍。
默认为 `false`。
```yaml
  Options:
    Saddled: true
```

#### Variant (变体)
用于猪实体的变体。如果数据包添加了更多变体，则接受命名空间。在 Minecraft Wiki 上阅读有关该主题的更多信息 [这里](https://minecraft.wiki/w/Pig#Variants) 和 [这里](https://minecraft.wiki/w/Mob_variant_definitions#Pig)
```yaml
  Options:
    Variant: WARM
```



## 猪灵 (Piglin)

#### AbleToHunt (能够狩猎)
猪灵是否能够狩猎。
默认为 `true`。
```yaml
  Options:
    AbleToHunt: false
```


#### ImmuneToZombification (免疫僵尸化)
猪灵是否免疫僵尸化。
默认为 `true`。
```yaml
  Options:
    ImmuneToZombification: false
```


## 猪灵蛮兵 (Piglin Brute)

#### ImmuneToZombification (免疫僵尸化)
猪灵蛮兵是否免疫僵尸化。
默认为 `true`。
```yaml
  Options:
    ImmuneToZombification: false
```


## 兔子 (Rabbit)

#### IsKillerBunny (是杀手兔)
别名：`Angry`。
将兔子设置为杀手兔。
默认为 `false`。
```yaml
  Options:
    IsKillerBunny: true
```


#### RabbitType (兔子类型)
设置兔子的 [类型](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Rabbit.Type.html)。
类型可以是 BLACK, BLACK_AND_WHITE, BROWN, GOLD, SALT_AND_PEPPER, THE_KILLER_BUNNY 或 WHITE
```yaml
  Options:
    RabbitType: SALT_AND_PEPPER
```


## 绵羊 (Sheep)

#### Sheared (已剪毛)
绵羊是否已被剪毛。
默认为 `false`。
```yaml
  Options:
    Sheared: true
```


## 蠹虫 (Silverfish)

#### PreventBlockInfection (防止方块感染)
防止蠹虫感染方块。
默认为 `false`。
```yaml
  Options:
    PreventBlockInfection: true
```


## 骷髅 (Skeleton)

#### PreventConversion (防止转换)
防止骷髅被转换为其他类型的骷髅。
默认为 `false`。
```yaml
  Options:
    PreventConversion: true
```


## 雪傀儡 (Snow Golem)

#### Derp (Derp)
雪傀儡的南瓜头是否已经被剪掉。
默认为 `false`。
```yaml
  Options:
    Derp: true
```


#### PreventSnowFormation (防止雪形成)
防止雪傀儡制造雪。
默认为 `false`。
```yaml
  Options:
    PreventSnowFormation: true
```


## TNT

#### FuseTicks (引信 Tick)
TNT 爆炸所需的时间。
默认为 `-1`（立即）。
```yaml
  Options:
    FuseTicks: 100
```


#### ExplosionYield (爆炸威力)
决定爆炸的强度。
默认为 `-1`（使用正常的 TNT 爆炸威力）。
```yaml
  Options:
    ExplosionYield: 2
```


#### Incendiary (燃烧)
爆炸是否能够引起火灾。
默认为 `false`。
```yaml
  Options:
    Incendiary: true
```


## 热带鱼 (Tropical Fish)

#### Pattern (图案)
设置鱼的 [形状/图案](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/TropicalFish.Pattern.html)。
```yaml
  Options:
    Pattern: GLITTER
```


#### BodyColor (身体颜色)
设置鱼的 [主要颜色](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html)。
```yaml
  Options:
    BodyColor: GRAY
```


## PatternColor (图案颜色)
设置鱼的 [次要颜色](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html)
```yaml
  Options:
    BodyColor: LIME
```


## 村民 (Villagers)

#### HasTrades (有交易)
村民是否可以进行交易。
默认为 `false`。
> 查看 [交易 (Trades)](/Mobs/Mobs#trades)
```yaml
  Options:
    HasTrades: true
```


#### Profession (职业)
指定村民的 [职业](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Villager.Profession.html)。
没有此选项的村民将在初始生成时随机选择一个职业。
```yaml
  Options:
    Profession: MASON
```


#### Type (类型)
代表 [村民类型](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Villager.Type.html)，通常对应于他们生成的生物群系。
默认为 PLAINS。
```yaml
  Options:
    Type: DESERT
```


#### Level (等级)
村民职业等级，等级 1 - 5。
1 级村民可能会转换职业。如果您希望村民保持其职业，请给他们 2 级或更高等级。
设置村民职业时为必填项。
```yaml
  Options:
    Level: 3
```


## 狼 (Wolfs)

#### Variant (变体)
设置 [狼变体](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Wolf.Variant.html)
```yaml
  Options:
    Variant: black
```

#### Color (颜色)
设置狼项圈的 [颜色](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/DyeColor.html)
```yaml
  Options:
    Color: RED
```

## 僵尸村民 (Zombie Villagers)

#### Profession (职业)
指定僵尸村民的 [职业](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Villager.Profession.html)。
此选项还将使僵尸在使用药水治愈时变成相应的村民类型。
默认为 `FARMER`。
```yaml
  Options:
    Profession: MASON
```


[droptable]: /drops/Drops#drop-tables