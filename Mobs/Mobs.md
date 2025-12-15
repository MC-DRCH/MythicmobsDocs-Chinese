MythicMobs 的核心在于自定义实体/生物 (mobs)，并且您可以利用大量的选项和属性。在下面，您将找到可以添加到自定义创作中的选项/属性的完整列表。

下面的大多数选项都是可选的，这意味着您不必每次创建新生物时都配置整个列表。真正需要的只有 `Internal_Name` (内部名称) 和 `Type` (类型)。

目录：

[[_TOC_]]

## 解析生物配置

#### Internal_Name (内部名称)
此字符串将是 MythicMobs 内部引用您的生物的方式，可以是您喜欢的任何名称。
必须是唯一名称，并且不与其他内部生物名称冲突，**不允许包含空格**。
```yml
example_name:
```

#### Type (类型)
此字段确定您的创作将基于哪种实体类型。
可以在 spigot javadocs 上找到可用 [实体类型 (entity types)] 的完整列表，而 [这里](/Mobs/Types) 您可以找到明确实现的类型列表。
> Minecraft 添加到基础游戏的某些新实体类型的几个生物选项在 Mythic 添加对这些实体类型的支持之前将无法运行。

> 某些实体类型可能具有负面的、难以发现的怪癖。建议您参考 [不稳定实体类型](/Mobs/Mobs/Unstable-Entity-Types) 页面，以便更好地了解当前应该使用什么实体。
```yml
example_mob:
  Type: zombie
```
```yml
another_mob:
  Type: ZOMBIE
```

#### Display (显示名称)
设置生物的显示名称。
此选项支持颜色代码和 [占位符 (placeholders)]。
**生物的名称不会自行更改或更新，您必须使用 [setname] 机制来更改或更新它。**
```yml
example_mob:
  Type: zombie
  Display: Example Mob
```
```yml
example_mob:
  Type: zombie
  Display: Example Mob <caster.hp> <red><&heart></red>
```

#### Health (生命值)
设置生物最大生命值属性的基础值。
Mythic 对最大生命值没有任何限制，但是 Spigot 将最大生命值限制为 `2048`。
这可以在 spigot 的配置文件 `server_root\spigot.yml` 中轻松更改。
无论何时，生物持有或穿戴具有属性修饰符的物品也会影响总最大生命值。
```yml
example_mob:
  Type: zombie
  Display: Example Mob
  Health: 30
```

#### Damage (伤害)
设置生物近战攻击伤害属性的基础值。
1 点伤害等于 0.5 颗心，因此 6 点伤害的生物将造成 3 颗完整之心的伤害。
此属性永远不会影响远程攻击造成的伤害，如箭矢或药水。
无论何时，生物持有或穿戴具有属性修饰符的物品也会影响生物的近战伤害。
```yml
example_mob:
  Type: zombie
  Display: Example Mob
  Damage: 20
```

#### Armor (护甲)
设置生物护甲属性的基础值。
Minecraft 将最大护甲值限制为 30。
无论何时，生物持有或穿戴具有属性修饰符的物品也会影响总护甲。
```yml
example_mob:
  Type: zombie
  Display: Tanker
  Armor: 25
```

#### HealthBar (血量条)
一旦生物受到伤害，就在生物上方创建一个基本的血量条全息图。
```yml
example_mob:
  Type: zombie
  Display: HealthyBoi
  Health: 1000
  HealthBar:
    Enabled: true
    Offset: 1.45
```

#### BossBar (Boss 血条)
定义和控制生物的 Boss 血条。
看起来像末影龙或凋灵的血条，但外观可配置。
参见 [BossBar](/Mobs/BossBar)
```yml
example_mob:
  Type: zombie
  Armor: 25
  BossBar:
    Enabled: true
    Title: Tanker
    Range: 20
    Color: RED
    Style: NOTCHED_6
    CreateFog: true
    DarkenSky: true
    PlayMusic: true
```

#### Faction (派系)
设置生物的派系，可用于高级 [自定义 AI (Custom AI)] 配置 or [目标选择器过滤 (targeter filtering)]。
派系区分大小写，因此在使用派系条件时要小心。
```yml
example_mob:
  Type: zombie
  Armor: 25
  Faction: Tank
```

#### Mount (坐骑)
设置生物的坐骑。
必须是另一个 MythicMob。
生物生成时会自动骑在定义的坐骑上。
```yml
another_example:
  Type: chicken
  Mount: example_mo
```

#### Display Options (显示选项)
设置显示实体选项。
可以在 [显示选项 (Display Options)](/Mobs/DisplayOptions) 页面找到可用显示选项的列表。
```yml
cool_display:
  Type: block_display
  DisplayOptions:
    Block: grass_block
```

#### Options (选项)
这是一个特殊字段，包含许多子选项，例如确定生物是否应该消失、设置击退抗性、跟随范围、移动速度等等。
可以在 [生物选项 (Mob Options)](/Mobs/Options) 页面找到可用生物选项的列表。
```yml
slow_persistent_mob:
  Type: husk
  Options:
    MovementSpeed: 0.025
    Despawn: PERSISTENT
```

#### Modules (模块)
此字段允许您启用或禁用模块，如 [仇恨列表 (Threat Tables)] 和/或 [免疫列表 (Immunity Tables)]
```yml
example_mob:
  Type: husk
  Modules:
    ThreatTable: false
    ImmunityTable: false
```

#### AIGoalSelectors (AI 目标选择器)
修改和自定义生物的 [AI 目标 (AI goals)]。
```yml
dummy_mob:
  Type: zombie
  AIGoalSelectors:
    - clear
```
```yml
passive_mob:
  Type: zombie
  AIGoalSelectors:
    - clear
    - randomstroll
    - randomlookaround
```

#### AITargetSelectors (AI 攻击目标选择器)
修改和自定义生物的 [AI 攻击目标 (AI targets)]。
```yml
neutral_mob:
  Type: zombie
  AIGoalSelectors:
    - clear
    - meleeattack
    - randomstroll
    - randomlookaround
  AITargetSelectors:
    - clear
    - attacker
```

#### Drops (掉落物)
添加或完全修改生物战利品掉落。
可以是原版物品、mythic 物品、经验点、跨插件物品（如果支持），甚至是有自己条件系统的自定义掉落表。
有关更多信息，请参见 [掉落物 & 掉落表 (Drops & DropTables)](/drops/Drops)。
```yml
example_mob:
  Type: zombie
  Options:
    PreventOtherDrops: true
  Drops:
    - diamond 32 1
    - netherite_ingot 12 0.5
```

#### DamageModifiers (伤害修正)
修改生物从不同伤害原因受到的伤害量。
例如，DamageModifiers 可用于使生物免疫近战攻击，但对远程攻击较弱。
有关更多信息，请参见 [伤害修正 (Damage Modifiers)](/Mobs/DamageModifiers)。
```yml
example_mob:
  Type: zombie
  DamageModifiers:
    - ENTITY_ATTACK 0
    - PROJECTILE 1.25
```

#### Equipment (装备)
在生物首次生成时为其装备原版物品或 mythic 物品。
有关更多信息，请参见 [装备 (Equipment)](/Mobs/Equipment)。
```yml
example_mob:
  Type: zombie
  Options:
    PreventRandomEquipment: true
  Equipment:
    - diamond_sword HAND
    - diamond_helmet{name=<green>COMMON</green> helmet} HEAD
```

#### KillMessages (击杀信息)
自定义当生物杀死玩家时出现的 [击杀信息 (kill messages)]。
```yml
example_mob:
  Type: zombie
  Display: Tanker
  KillMessages:
    - <caster.name> yeeted <target.name>!!
    - You're too weak <target.name>!!
```

#### LevelModifiers (等级修正)
MythicMobs 可以拥有 [等级 (levels)](/Mobs/Levels)，此字段用于确定当等级变化时它们应该获得哪种统计数据。
```yml
example_mob:
  Type: zombie
  Display: Dummy
  LevelModifiers:
    Damage: 2
    Health: 0.25
```

#### Disguise (伪装)
将生物的外观更改为像其他实体类型。
需要在您的服务器上安装并运行 [LibsDisguises](https://www.spigotmc.org/resources/libs-disguises-free.81/) 插件。
有关更多信息，请参见 [附带插件: 伪装 (Disguises)](/Mobs/Disguises)。
```yml
#This mob acts like a zombie but looks like a chicken
example_mob:
  Type: zombie
  Disguise: chicken
```

#### Skills (技能)
技能是 Mythic 的一项完整功能。所有生物都可以拥有各种类型的技能，这些技能可以在不同的情况下以不同的条件触发。
一旦您习惯了，Mythic 技能系统就非常直观，可用于创建从简单的生物到极其复杂的 Boss 的任何东西。
请参阅 [技能 (Skills)](/Skills/Skills) 开始制作您自己的技能。
```yml
#swaps locations with the player that right-clicked the mob
example_mob:
  Type: zombie
  Skills:
    - swap @trigger ~onInteract
```

#### Nameplate (名牌)
如果使用了 `Enabled: true` 选项，则强制在生物上使用 Mythic 名牌。
这使得像 `Display: "Hello\nWorld!"` 这样的显示名称显示在两行分开的行上。
```yaml
ExampleMob:
  Type: PIG
  Display: "Hello\nWorld!"
  Nameplate:
    Enabled: true

    # The Offset of the nameplate
    Offset: 1.8 
    
    # The Scale of the nameplate
    Scale: 1,1,1

    # If set, forces the nameplate to work with modeled entities from the ModelEngine plugin
    Mounted: true
```


#### Hearing (听力)
允许生物像监守者 (warden) 一样“听到”声音。
打开此选项将启用新的 [~onHear](/Skills/Triggers/onHear) 触发器。
```yaml
ICanHearYou:
  Type: ZOMBIE
  Hearing:
    Enabled: true
  Skills:
  - message{m="I can hear you <trigger.name>! <skill.var.volume>? Way too loud!"} @trigger ~onHear
```

#### Totem (图腾)
允许您配置一个自定义结构，一旦建成，就会召唤一个生物
```yaml
ExampleMob:
  Type: ZOMBIE
  Totem:

    # The block that once placed will prompt the plugin to check for a totem
    Head: player_head

    # A list of offset vectors and materials that define what the totem should look like
    Pattern:
    - 1,2,0 player_head
    - 0,2,0 player_head
    - -1,2,0 player_head
    - 1,1,0 NETHERITE_BLOCK
    - -1,1,0 NETHERITE_BLOCK
    - 0,1,0 NETHERITE_BLOCK
    - 0,0,0 NETHERITE_BLOCK

    # Optional list of replacements blocks for the pattern.
    # If a replacement for them is not set, every block in the pattern will be replaced with AIR
    Replacement:
    - 0,0,0 AIR
```

'Head' 的值是实际的方块类型，一旦放置在世界中，将提示插件检查是否构建了图腾结构。因此，建议不要为此使用常见的方块类型。

方块偏移量采用 x,y,z 语法，从面向 yaw=0 的角度配置，0,0,0 是图腾的最底部，即生物生成的地方。

<img src="https://i.imgur.com/yOc8Hnm.gif" alt="Mob Totem" width="50%">


#### Variables (变量)
您可以通过使用 Variables 生物字段使生物生成时已经设置了 [变量 (variables)](/Skills/Variables)，而不是使用大量的 `setvariable` 机制 `~onSpawn`。

```yaml
VariableZombie:
     Type: ZOMBIE
     Variables:
       SomeVariable: something
       AnIntVariable: int/2
       AFloatVariable: float/420.69
```
> 上面的示例将设置
> - 一个 `SomeVariable` 变量，类型为 `STRING`，值为 `something`
> - 一个 `AnIntVariable` 变量，类型为 `INTEGER`，值为 `2`
> - 一个 `AFloatVariable` 变量，类型为 `FLOAT`，值为 `420.69`

可能的前缀:
- `int/`
- `float/`
- `set/`
- `list/`
- `map/`

#### Trades (交易)
自定义村民交易。
村民必须有职业且职业等级为 2 才能保留其自定义交易。

```yml
MerchantTest:
  Type: VILLAGER
  Display: '&6Merchant Test'
  Options:
    Profession: CLERIC
    Type: DESERT
    Level: 2
  Trades:
    1:
      Item1: 5 EMERALD
      Item2: 5 DIAMOND
      Result: DIAMOND_SWORD
    2:
      Item1: 64 EMERALD
      Result: mmoitems.SWORD.CUTLASS
      MaxUses: 1
    3:
      Item1: 32 EMERALD
      Item2: 1 PAPER
      Result: 1 CUSTOM_ITEM
      MaxUses: 1
```
> 如果未设置 `MaxUses`，默认为 `10000`


## 示例

可以在 [示例 (Examples)](/examples/Common-Examples#mobs) 部分找到更多生物示例。
<!--  ONLY NEED TO LINK USERS TO EXAMPLES SECTION
Please keep in mind that you in no way have to use all of these mob
options and that this is an advanced example designed to show the
possibilities. All that you need to apply is whatever you want for you
mob. The only required options/attributes are the internal-mobname and a
mob-type. After that it's completely up to you.
```
    super_zombie:
     Type: zombie
     Display: '&lSuper Zombie&r'
     Health: 200
     Damage: 14
     Armor: 10
     Faction: superb_zombies
     Mount: super_zombie_undead_horse
     Options:
      PreventOtherDrops: true
      PreventItemPickup: true
      Despawn: false
      KnockbackResistance: 0.25
      MovementSpeed: 0.25
     Modules:
      ThreatTable: false
      ImmunityTable: true
     AIGoalSelectors:
     - clear
     - meleeattack
     - randomstroll
     AITargetSelectors:
     - clear
     - attacker
     - players
     Drops:
     - diamond 1-3 1
     - exp 50 1
     - super_zombie_sword 1 1
     DamageModifiers:
     - ENTITY_ATTACK 0
     - PROJECTILE 1.25
     - MAGIC 1.75
     Equipment:
     - super_zombie_helmet:4
     - super_zombie_sword:0
     KillMessages:
     - '<target.name> was superbly slain by a <mob.name>'
     LevelModifiers:
       MovementSpeed: 0.01
       KnockbackResistance: 0.05
       Health: 2
       Damage: 1
     Disguise: player ashijin setDisguiseName &6MythicMobs<&sq>s<&spGod
     Skills:
     - throw{v=5;vy=5} @rigger ~onAttack 0.5
     - sound{s=entity.zombie.hurt;v=1;p=0} ~onDamaged
     - e:particles{p=cloud;a=50;s=0.05} ~onDeath
```
-->
[entity types]: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html
[setname]: /Skills/mechanics/setname
[placeholders]: /Skills/Placeholders
[targeter filtering]: /Skills/Targeters#targeter-options
[Custom AI]: /Mobs/Custom-AI
[Threat Tables]: /Mobs/ThreatTables
[Immunity Tables]: /Mobs/ImmunityTables
[AI goals]: /Mobs/Custom-AI#ai-goal-selectors
[AI targets]: /Mobs/Custom-AI#ai-target-selectors
[kill messages]: /Mobs/KillMessages