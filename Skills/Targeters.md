目标选择器 (Targeters) 是 MythicMobs 技能系统的核心部分。它们允许您确定技能的目标。
目标选择器在您的技能 YAML 语法中用 `@` 符号表示。

```yaml
- mechanic{option=value} @targeter
```

[[_TOC_]]

## 实体目标选择器 (Entity Targeters)
这些目标选择器针对实体。

| 目标选择器 | 别名 | 描述 |
|---|---|---|
| [@Caster](/Skills/Targeters/Self) | @Self | 针对施法者自己 |
| [@Target](/Skills/Targeters/Target) |  | 针对施法者的当前目标 |
| [@Trigger](/Skills/Targeters/Trigger) |  | 针对触发技能的实体 |
| [@NearestPlayer](/Skills/Targeters/NearestPlayer) | @Player | 针对最近的玩家 |
| [@WolfOwner](/Skills/Targeters/WolfOwner) | @Owner | 针对狼的主人（如果存在） |
| [@Mount](/Skills/Targeters/Mount) |  | 针对施法者的坐骑 |
| [@Passenger](/Skills/Targeters/Passenger) |  | 针对施法者的乘客 |
| [@Children](/Skills/Targeters/Children) |  | 针对施法者的所有子实体（由 Summon 技能召唤） |
| [@Father](/Skills/Targeters/Father) | @Parent | 针对施法者的父实体（召唤施法者的实体） |
| [@Mother](/Skills/Targeters/Mother) |  | 针对施法者的母实体（如果存在） |
| [@Siblings](/Skills/Targeters/Siblings) |  | 针对施法者的所有兄弟实体（具有相同父实体的实体） |
| [@LivingInRadius{r=#}](/Skills/Targeters/LivingInRadius) | @LIR | 针对半径内的活体实体 |
| [@PlayersInRadius{r=#}](/Skills/Targeters/PlayersInRadius) | @PIR | 针对半径内的玩家 |
| [@MobsInRadius{r=#}](/Skills/Targeters/MobsInRadius) | @MIR | 针对半径内的生物 |
| [@EntitiesInRadius{r=#}](/Skills/Targeters/EntitiesInRadius) | @EIR | 针对半径内的实体 |
| [@LivingInCone{a=#;r=#;rot=#}](/Skills/Targeters/LivingInCone) |  | 针对锥形范围内的活体实体 |
| [@PlayersInCone{a=#;r=#;rot=#}](/Skills/Targeters/PlayersInCone) |  | 针对锥形范围内的玩家 |
| [@MobsInCone{a=#;r=#;rot=#}](/Skills/Targeters/MobsInCone) |  | 针对锥形范围内的生物 |
| [@EntitiesInCone{a=#;r=#;rot=#}](/Skills/Targeters/EntitiesInCone) |  | 针对锥形范围内的实体 |
| [@PlayerByName{name="name"}](/Skills/Targeters/PlayerByName) |  | 针对特定名称的玩家 |
| [@World](/Skills/Targeters/World) |  | 针对世界中的所有玩家 |
| [@Server](/Skills/Targeters/Server) |  | 针对服务器上的所有玩家 |
| [@Ring{r=#;points=#}](/Skills/Targeters/Ring) |  | 针对环形范围内的实体 |
| [@PIRGO{r=#}](/Skills/Targeters/PlayersNearOrigin) |  | 针对原点附近的玩家 |
| [@EIRGO{r=#}](/Skills/Targeters/EntitiesNearOrigin) |  | 针对原点附近的实体 |
| [@MIRGO{r=#}](/Skills/Targeters/MobsNearOrigin) |  | 针对原点附近的生物 |
| [@LIRGO{r=#}](/Skills/Targeters/LivingInRadius) |  | 针对原点附近的活体实体 |
| [@ThreatTable](/Skills/Targeters/ThreatTable) | @TT | 针对仇恨列表中的实体 |
| [@ThreatTablePlayers](/Skills/Targeters/ThreatTablePlayers) | @TTP | 针对仇恨列表中的玩家 |
| [@RandomThreatTarget](/Skills/Targeters/RandomThreatTarget) | @RTT | 针对仇恨列表中的随机实体 |
| [@TargetedTarget](/Skills/Targeters/TargetedTarget) |  | 针对目标的目标 |
| [@Vehicle](/Skills/Targeters/Vehicle) |  | 针对施法者的载具 |
| [@TrackedPlayers](/Skills/Targeters/TrackedPlayers) |  | 针对跟踪的玩家（仅在 skill.yaml 中使用） |

## 位置目标选择器 (Location Targeters)
这些目标选择器针对位置。

| 目标选择器 | 别名 | 描述 |
|---|---|---|
| [@SelfLocation](/Skills/Targeters/SelfLocation) | @Location | 针对施法者的位置 |
| [@TargetLocation](/Skills/Targeters/TargetLocation) |  | 针对目标的位置 |
| [@TriggerLocation](/Skills/Targeters/TriggerLocation) |  | 针对触发技能的位置 |
| [@Origin](/Skills/Targeters/Origin) |  | 针对技能的起源位置 |
| [@SpawnLocation](/Skills/Targeters/SpawnLocation) |  | 针对施法者的生成位置 |
| [@Location{c=x,y,z}](/Skills/Targeters/Location) |  | 针对特定坐标的位置 |
| [@TargetBlock](/Skills/Targeters/TargetBlock) |  | 针对施法者正在看的方块 |
| [@TargetBlockLocation](/Skills/Targeters/TargetBlock) |  | 针对施法者正在看的方块的位置 |
| [@RingLocation{r=#;points=#}](/Skills/Targeters/Ring) |  | 针对环形范围内的位置 |
| [@ConeLocation{a=#;r=#;rot=#}](/Skills/Targeters/Cone) |  | 针对锥形范围内的位置 |
| [@RandomLocationsNearOrigin{r=#}](/Skills/Targeters/RandomLocationsNearOrigin) |  | 针对原点附近的随机位置 |
| [@RandomLocationsNearCaster{r=#}](/Skills/Targeters/RandomLocationsNearCaster) |  | 针对施法者附近的随机位置 |
| [@RandomLocationsNearTarget{r=#}](/Skills/Targeters/RandomLocationsNearTargets) |  | 针对目标附近的随机位置 |

## 元目标选择器 (Meta Targeters)
这些目标选择器以特殊方式定位实体或位置，通常基于其他目标选择器。

| 目标选择器 | 别名 | 描述 |
|---|---|---|
| [@LivingInLine{l=#;w=#}](/Skills/Targeters/LivingInLine) |  | 针对直线上的活体实体 |
| [@PlayersInLine{l=#;w=#}](/Skills/Targeters/PlayersInLine) |  | 针对直线上的玩家 |
| [@EntitiesInLine{l=#;w=#}](/Skills/Targeters/EntitiesInLine) |  | 针对直线上的实体 |
| [@MobsInLine{l=#;w=#}](/Skills/Targeters/MobsInLine) |  | 针对直线上的生物 |
| [@BlockInLine{l=#;w=#}](/Skills/Targeters/BlockInLine) |  | 针对直线上的方块 |
| [@FloorOfTargets](/Skills/Targeters/FloorOfTargets) |  | 针对目标下方的地板位置 |
| [@Forward{d=#}](/Skills/Targeters/Forward) |  | 针对前方的位置 |
| [@Backward{d=#}](/Skills/Targeters/Backward) |  | 针对后方的位置 |
| [@Left{d=#}](/Skills/Targeters/Left) |  | 针对左侧的位置 |
| [@Right{d=#}](/Skills/Targeters/Right) |  | 针对右侧的位置 |
| [@Offset{x=#;y=#;z=#}](/Skills/Targeters/Offset) |  | 针对偏移位置 |
| [@EyeLocation](/Skills/Targeters/EyeLocation) |  | 针对目标的眼睛位置 |
| [@BlocksInRadius{r=#}](/Skills/Targeters/BlocksInRadius) |  | 针对半径内的方块 |
| [@BlocksInCone{a=#;r=#;rot=#}](/Skills/Targeters/BlocksInCone) |  | 针对锥形范围内的方块 |

## 特殊目标选择器 (Special Targeters)
这些目标选择器具有特殊用途。

| 目标选择器 | 别名 | 描述 |
|---|---|---|
| [@Pin](/Skills/Targeters/Pin) |  | 针对 Pin 的位置 |
| [@PIG](/Skills/Targeters/PlayersInGroup) |  | 针对组中的玩家 |
| [@MIRP](/Skills/Targeters/MobsInRadiusOfPlayer) |  | 针对玩家半径内的生物 |
| [@NearestStructure](/Skills/Targeters/NearestStructure) |  | 针对最近的结构 |

## 目标过滤器 (Target Filters)
目标过滤器允许您过滤掉不想针对的目标。
它们作为参数添加到目标选择器中。

| 过滤器 | 描述 |
|---|---|
| ignore=X | 忽略特定实体类型 (ignore=creeper,zombie) |
| target=X | 仅针对特定实体类型 (target=player) |
| limit=X | 限制目标数量 (limit=5) |
| sort=X | 对目标进行排序 (sort=DISTANCE, sort=RANDOM, sort=HIGHEST_THREAT, sort=LOWEST_THREAT, sort=HIGHEST_HEALTH, sort=LOWEST_HEALTH) |
| radius=X | 设置目标选择器的半径 (radius=20, r=20) |
| minradius=X | 设置目标选择器的最小半径 (minradius=5, mr=5) |
| angle=X | 设置锥形目标选择器的角度 (angle=90, a=90) |
| rotation=X | 设置锥形目标选择器的旋转 (rotation=0, rot=0) |
| points=X | 设置环形目标选择器的点数 (points=20, p=20) |

## 示例
```yaml
- damage{amount=10} @PIR{r=10;limit=3;sort=RANDOM}
```
对半径 10 内的 3 个随机玩家造成 10 点伤害。

```yaml
- ignite{ticks=100} @EIR{r=20;target=zombie;ignore=baby}
```
点燃半径 20 内的所有僵尸（忽略幼年僵尸）。
