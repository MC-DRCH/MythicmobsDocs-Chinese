随机生成 (RandomSpawns) 让您可以完全控制生物应该如何在您的世界中生成。您可以完全自定义生物生成的地点、频率和数量，从而可以精确控制您的生物生成。

这是您第一次制作随机生成吗？考虑阅读 [随机生成初学者指南](/Guides/Your-First-Random-Spawn)

## 重要区别 (Important Differences)

有一些主要的随机生成选项很重要，需要区分：

-   **Action: REPLACE**
    -   REPLACE (替换) 操作用于将 Minecraft 自己的随机生成系统生成的生物替换为您自己的生物。
    -   这允许完全控制 Minecraft 的生成系统。
    -   如果您的服务器上关闭了 Minecraft 的随机生成器（例如设置 gamerule doMobSpawning false），此操作将不会执行任何操作。

<!-- -->

-   **Action: ADD**
    -   ADD (添加) 操作将利用 MythicMobs 自己的生成算法，该算法将以类似于 Minecraft 生成系统的方式在玩家周围生成随机生成点。
    -   但是，与 Minecraft 的生成点不同，这些生成点将在没有任何条件的情况下生成，允许您在任何光照等级和任何位置生成生物。
    -   有关这些生成点如何生成的详细配置可以在 MythicMobs 的配置文件 "config.yml" 中找到。
    -   **请注意** Action: ADD 仅在生存和冒险模式玩家周围生成点，并且仅当存在位置时才生成。
    -   如果使用了需要实体的条件，它将抛出异常。如果是 biome (生物群系) 条件，您可以使用 Biomes: 选项！
    -   为了使 Action: ADD 工作，您需要转到您的 `plugins/MythicMobs/config/config-spawning.yml` 并将 GenerateSpawnPoints 设置为 true！

<!-- -->

-   **Action: DENY**
    -   Deny (拒绝) 操作可用于防止生物生成。
    -   任何符合配置为 DENY 的随机生成条件的生物都不会生成。

<!-- -->

-   **Action: SCALE**
    -   *即将推出的功能*

## 选项 (Options)

所有可用随机生成选项的完整列表。

### 全局随机生成选项 (Global Randomspawn Options)

#### 示例
```yaml
    my_favorite_randomspawn:
      Action: ADD
      Type: cute_zombie
      Level: 2
      Chance: 0.01
      Priority: 10
      UseWorldScaling: false
      Worlds: my_overworld,my_overworld_nether
      Biomes: JUNGLE,PLAINS
      Conditions:
      - day true
```
-   **Action: \[action\]**
    -   要使用的生成方法，默认为 "ADD"
    -   Action: ADD
    -   Action: REPLACE

<!-- -->

-   **Type: \[mobtypes\]**
    -   定义要生成的生物类型。可以是数组/多种生物类型
    -   Type: SuperZombie
    -   Type: SkeletalMage,WitchBoss
    -   也可以使用原版生物类型。
    -   或者，也可以使用此语法让单个随机生成生成具有不同权重的多种生物

```yaml
Deeps:
  Types:
  - RegularZombie 100
  - BigZombie 50
  - GiantZombie 5
  - HugeZombie 1
  Worlds: world
  Chance: 0.1
  Priority: 1
  Action: ADD
  PositionType: LAND
```

<!-- -->

-   **Level: \[number\]**
    -   指定的生物生成时应具有的等级。
    -   必须是一个固定的数字，不会解析数字范围
    -   可能会被世界缩放设置覆盖（见下文选项）
    -   默认为 1
    -   Level: 7

<!-- -->

-   **Chance: \[number\]**
    -   生物生成的几率。
    -   默认为 1 [1]
    -   **Chance: 0.025**

<!-- -->

-   **Priority: \[number\]**
    -   当选择多个生物在同一生成点生成时，用于确定首选哪个随机生成的优先级
    -   经验法则：*优先级数字越高 = 选择多个生物时的被选中几率越高*
    -   默认为 1
    -   **Priority: 128**

<!-- -->

-   **UseWorldScaling: \[true/false\]**
    -   生成的生物等级是否应受世界缩放设置的影响
    -   默认为 true

<!-- -->

-   **Conditions: \[list\]**
    -   用于进一步塑造随机生成的条件列表。
    -   如果未满足任何给定条件，随机生成将失败
    -   可用条件的完整列表可以在这里找到：
        [条件手册页](/Skills/conditions#conditions)
    -   **Conditions:**
    -   **- condition 1**
    -   **- condition 2**
    -   **...**

<!-- -->

-   **Worlds: \[worldnames\]**
    -   应用随机生成的世界名称。
    -   可以是数组 / 多个世界
    -   这些名称对应于您的 minecraft 世界在游戏文件中的命名方式
    -   **Worlds: world**
    -   **Worlds: world,world\_the\_end,world\_nether**
    -   **Worlds: jays\_overworld**

<!-- -->

-   **Biomes: \[biomes\]**
    -   指定的生物类型可以在其中生成的生物群系。
    -   可以是数组 / 多个生物群系
    -   **Biomes: SNOWY\_TUNDRA,ICE\_SPIKES,SNOWY\_TAIGA,...**

<!-- -->

-   **Reason: \[reason\]**
    -   要匹配的 minecraft-randomspawn 原因
    -   可以是数组 / 多个原因
    -   如果存在此选项，随机生成将仅在匹配指定原因之一时起作用
    -   可以是此列表中的任何内容：
        [CreatureSpawnEvent.SpawnReason](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html)
    -   **Reason: NATURAL**

<!-- -->

-   **PositionType: \[LAND/SEA\]**
    -   此随机生成是应该使用陆地还是海洋点生成
    -   仅适用于 Action: ADD
    -   **PositionType: LAND**

<!-- -->
-   **Cooldown: \[number\]**
    -   同一个随机生成生成两个生物之间必须经过的间隔（以秒为单位）
    -   在 MythicMobs 5.2.0 中添加
    -   **Cooldown: 60**

<!-- -->
- **Structures: \[list\]**
  - 生物可以生成的结构列表。如果设置，生物将只能在那里生成。

```yaml
Nether_Fortress:
  Types:
  - blaze_wisp 100
  - blazer 60
  - blaze_soldier 60
  - blaze_skeleton 50
  Worlds: world_nether
  Chance: 0.02
  Priority: 1
  Action: ADD
  PositionType: LAND
  Structures:
  - 'minecraft:fortress'
  - 'incendium:forbidden_castle'
  - 'incendium:infernal_altar'
```


### config.yml 中的额外选项
您可以在 `MythicMobs/config/config-spawning.yml` 文件中找到通用的随机生成选项，其最新副本可以在 [这里](https://git.lumine.io/mythiccraft/MythicMobs/-/wikis/Config/config-spawning) 找到
