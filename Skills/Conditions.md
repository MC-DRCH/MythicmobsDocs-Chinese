条件 (Conditions) 用于确定技能是否应该执行。
如果条件不满足，技能将停止并且不会施放任何机制。
条件在您的技能 YAML 语法中直接跟在触发器（如果存在）之后，或者作为机制的一部分。

```yaml
- mechanic{option=value} @targeter ~onTrigger ?condition
```

[[_TOC_]]

## 实体条件 (Entity Conditions)
这些条件检查实体的属性。

| 条件 | 别名 | 描述 |
|---|---|---|
| [altitude](/Skills/Conditions/altitude) |  | 检查实体的高度 (y 轴) |
| [biome](/Skills/Conditions/biome) |  | 检查实体所在的生物群系 |
| [biometype](/Skills/Conditions/biometype) |  | 检查实体所在的生物群系类型 |
| [blocktype](/Skills/Conditions/blocktype) |  | 检查实体所在的方块类型 |
| [blocktypebelow](/Skills/Conditions/blocktypebelow) |  | 检查实体下方的方块类型 |
| [cuboid](/Skills/Conditions/cuboid) |  | 检查实体是否在长方体区域内 |
| [distance](/Skills/Conditions/distance) |  | 检查实体与施法者/原点/目标的距离 |
| [entitytype](/Skills/Conditions/entitytype) |  | 检查实体类型 |
| [fallingspeed](/Skills/Conditions/fallspeed) |  | 检查实体的下落速度 |
| [gliding](/Skills/Conditions/gliding) |  | 检查实体是否在滑翔（鞘翅） |
| [hasauras](/Skills/Conditions/hasauras) |  | 检查实体是否具有特定光环 |
| [hasgravity](/Skills/Conditions/hasgravity) |  | 检查实体是否具有重力 |
| [hasinventoryspace](/Skills/Conditions/HasFreeInventorySlot) |  | 检查实体是否有库存空间 |
| [hasowner](/Skills/Conditions/hasowner) |  | 检查实体是否有主人 |
| [hasparents](/Skills/Conditions/hasparent) |  | 检查实体是否有父母 |
| [haspassenger](/Skills/Conditions/hasPassenger) |  | 检查实体是否有乘客 |
| [haspermission](/Skills/Conditions/haspermission) |  | 检查实体是否有权限 |
| [haspotioneffect](/Skills/Conditions/haspotioneffect) |  | 检查实体是否具有药水效果 |
| [hastag](/Skills/Conditions/hastag) |  | 检查实体是否具有 Mythic 标签 |
| [health](/Skills/Conditions/health) | hp | 检查实体的生命值 |
| [height](/Skills/Conditions/height) |  | 检查实体的高度 |
| [holding](/Skills/Conditions/holding) |  | 检查实体持有的物品 |
| [inblock](/Skills/Conditions/inblock) |  | 检查实体是否在方块内 |
| [incombat](/Skills/Conditions/incombat) |  | 检查实体是否在战斗中 |
| [inside](/Skills/Conditions/inside) |  | 检查实体是否在室内 |
| [isbaby](/Skills/Conditions/isbaby) |  | 检查实体是否为幼年 |
| [isburning](/Skills/Conditions/burning) |  | 检查实体是否在燃烧 |
| [ischild](/Skills/Conditions/ischild) |  | 检查实体是否为子实体（Mythic 技能召唤） |
| [isgliding](/Skills/Conditions/gliding) |  | 检查实体是否在滑翔 |
| [isleashed](/Skills/Conditions/isleashed) |  | 检查实体是否被拴住 |
| [isliving](/Skills/Conditions/isliving) |  | 检查实体是否为活体实体 |
| [ismounted](/Skills/Conditions/mounted) |  | 检查实体是否骑乘 |
| [ismythicmob](/Skills/Conditions/isMythicMob) |  | 检查实体是否为 MythicMob |
| [isparent](/Skills/Conditions/isparent) |  | 检查实体是否为父实体 |
| [isplayer](/Skills/Conditions/isplayer) |  | 检查实体是否为玩家 |
| [ispowered](/Skills/Conditions/charged) |  | 检查实体是否被充能（苦力怕） |
| [issheared](/Skills/Conditions/sheared) |  | 检查实体是否被剪毛（绵羊） |
| [issprinting](/Skills/Conditions/Sprinting) |  | 检查实体是否在疾跑 |
| [istamed](/Skills/Conditions/IsTamed) |  | 检查实体是否被驯服 |
| [isvillager](/Skills/Conditions/isvillager) |  | 检查实体是否为村民 |
| [lastdamagecause](/Skills/Conditions/DamageCause) |  | 检查最后一次伤害的原因 |
| [level](/Skills/Conditions/level) |  | 检查实体的等级 |
| [lightlevel](/Skills/Conditions/lightlevel) |  | 检查实体位置的光照等级 |
| [lineofsight](/Skills/Conditions/lineofsight) | los | 检查是否在视线内 |
| [mobsinradius](/Skills/Conditions/mobsinradius) | mir | 检查半径内的生物数量 |
| [mounted](/Skills/Conditions/mounted) |  | 检查实体是否骑乘 |
| [mythicmobtype](/Skills/Conditions/mythicmobtype) |  | 检查 MythicMob 类型 |
| [name](/Skills/Conditions/name) |  | 检查实体的名称 |
| [nearclaim](/Skills/Conditions/nearClaim) |  | 检查是否在领地附近 |
| [offgcd](/Skills/Conditions/offgcd) |  | 检查是否脱离公共冷却 |
| [onblock](/Skills/Conditions/onblock) |  | 检查实体是否在方块上 |
| [onground](/Skills/Conditions/onground) |  | 检查实体是否在地面上 |
| [outside](/Skills/Conditions/outside) |  | 检查实体是否在室外 |
| [ownerisonline](/Skills/Conditions/ownerisonline) |  | 检查主人是否在线 |
| [pitch](/Skills/Conditions/pitch) |  | 检查实体的俯仰角 |
| [playerkills](/Skills/Conditions/playerkills) |  | 检查玩家的击杀数 |
| [playersinradius](/Skills/Conditions/playersinradius) | pir | 检查半径内的玩家数量 |
| [playerwithin](/Skills/Conditions/playerwithin) |  | 检查玩家是否在范围内 |
| [pose](/Skills/Conditions/pose) |  | 检查实体的姿势 |
| [region](/Skills/Conditions/region) |  | 检查实体所在的 WorldGuard 区域 |
| [score](/Skills/Conditions/score) |  | 检查实体的分数 |
| [stance](/Skills/Conditions/stance) |  | 检查实体的姿态 |
| [targetwithin](/Skills/Conditions/targetwithin) |  | 检查目标是否在范围内 |
| [tcbiome](/Skills/Conditions/biome) |  | 检查 TerrainControl 生物群系 |
| [variableequals](/Skills/Conditions/variableequals) |  | 检查变量是否等于某值 |
| [variableisset](/Skills/Conditions/variableisset) |  | 检查变量是否已设置 |
| [wearing](/Skills/Conditions/wearing) |  | 检查实体穿戴的物品 |
| [world](/Skills/Conditions/world) |  | 检查实体所在的世界 |
| [worldtime](/Skills/Conditions/worldtime) |  | 检查世界时间 |
| [yaw](/Skills/Conditions/yaw) |  | 检查实体的偏航角 |

## 位置条件 (Location Conditions)
这些条件检查位置的属性。

| 条件 | 别名 | 描述 |
|---|---|---|
| [biome](/Skills/Conditions/biome) |  | 检查位置的生物群系 |
| [blocktype](/Skills/Conditions/blocktype) |  | 检查位置的方块类型 |
| [lightlevel](/Skills/Conditions/lightlevel) |  | 检查位置的光照等级 |
| [world](/Skills/Conditions/world) |  | 检查位置所在的世界 |
| [isair](/Skills/Conditions/isair) |  | 检查位置是否为空气 |
| [iswater](/Skills/Conditions/iswater) |  | 检查位置是否为水 |
| [islava](/Skills/Conditions/islava) |  | 检查位置是否为熔岩 |

## 比较条件 (Compare Conditions)
这些条件用于比较值。

| 条件 | 别名 | 描述 |
|---|---|---|
| [comparevariables](/Skills/Conditions/comparevariables) |  | 比较两个变量 |
| [stringequals](/Skills/Conditions/stringequals) |  | 比较两个字符串 |
| [valueequals](/Skills/Conditions/valueequals) |  | 比较两个值 |

## 逻辑运算符 (Logical Operators)
您可以使用逻辑运算符来组合条件。

- `&` (与) - 必须满足所有条件
- `|` (或) - 只要满足其中一个条件
- `!` (非) - 必须不满足条件

## 通用属性 (Universal Attributes)
大多数条件支持以下属性：

| 属性 | 别名 | 描述 | 默认值 |
|---|---|---|---|
| action | a | 如果条件不满足时采取的操作 (true/false/cast/castinstead) | false |
| actionvar | av | 如果 action=cast，则施放的技能名称 | |

## 示例
```yaml
- damage{amount=10} @target ~onTimer:20 ?health{a=<50%}
```
如果目标的生命值低于 50%，每 20 tick 对目标造成 10 点伤害。

```yaml
- ignite{ticks=100} @PIR{r=10} ~onDeath ?day true
```
如果在白天死亡，点燃半径 10 内的玩家。
