**难度：初学者 (Difficulty: Beginner)**

[Random Spawns](/Random-Spawns) 系统允许你让你的自定义 MythicMobs 在你的世界中随机生成！你可以使用许多选项和条件微调这些生成，让它们按照你想要的方式生成！

创建生成时可以使用 2 个动作，ADD 和 REPLACE。使用 replace 将使 MythicMobs 覆盖原版 mob 生成，这意味着原版 mobs 生成将会减少，而且你对它的控制也会减少。另一方面，Add 会在原版生成点旁边生成生成点，这意味着它不会影响原版生成，而且你有更多的控制权。

当使用 add 时，你必须在 `/plugins/MythicMobs/config/config-spawning.yml` 中启用 `GenerateSpawnPoints` 设置，并且你必须处于 Survival (生存) 模式或 Adventure (冒险) 模式才能让 mobs 生成。

在本指南中，我们将使用 ADD 动作，因为它通常是更好的选择。

你的 Random Spawns 放在 `/plugins/MythicMobs/RandomSpawns` 文件夹中，也可以放在子文件夹中以便更好地组织。你也可以在 [pack](/Packs) 中创建一个 `RandomSpawns` 文件夹。


# 基本设置 (Basic Setup)
RandomSpawn 的基本设置包括几个设置。

```yaml
SkeletonKingSpawn:
  Action: ADD
  Type: SkeletonKing
  Chance: 0.1
  Priority: 10
  Worlds: world,world_nether
```

在这个基本示例中，我们要让我们的 mob `SkeletonKing` 在名为 `world` 和 `world_nether` 的世界中以 10% 的几率生成。

- `Action: ADD` 我们正在使用 [ADD](/wikis/Random-Spawns#important-differences) 动作来产生生成点。
- `Type: SkeletonKing` 我们正在生成的 MythicMob 的 [Internal Name (内部名称)](/Mobs/Mobs#internal_name)。
- `Chance: 0.1` chance 是 1 分制的百分比，所以 0.1 是 10%
- `Priority: 10` 如果我们有多个 randomspawns 并且有 2 个被选中在同一位置生成，优先级较高的那个将会生成。
- `Worlds: world,world_nether` mob 将只在这些世界中生成，在基本的服务器设置中，这是主世界和下界。

### 生物群系 (Biomes)

我们可以更进一步，指定我们的 mobs 生成的生物群系！我们可以使用 Biomes 选项来做到这一点。我们可以只添加 1 个或多个生物群系的列表。

Biomes 使用 [Spigot Biome Names](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html)
```yaml
SkeletonKingSpawn:
  Action: ADD
  Type: SkeletonKing
  Chance: 0.1
  Priority: 10
  Worlds: world,world_nether
  Biomes: JUNGLE,FOREST,SOUL_SAND_VALLEY
```
在这个例子中，我们的 mob 可以在世界 `world` 和 `nether` 中生成，并且只能在 `JUNGLE`, `FOREST` 和 `SOUL_SAND_VALLEY` 生物群系中生成。

### 位置类型 (Position Type)
当使用 ADD 动作时，你可以设置 Position Type，这告诉 mythic mob 应该在陆地上还是水中生成。
```yaml
SkeletonKingSpawn:
  Action: ADD
  Type: SkeletonKing
  Chance: 0.1
  Priority: 10
  Worlds: world,world_nether
  Biomes: JUNGLE,FOREST,SOUL_SAND_VALLEY
  PositionType: LAND
```
现在我们的 SkeletonKing 将只会在陆地上生成，不会在海洋和河流中生成。

### 等级 (Level)
如果你使用 [Levels](/Mobs/Levels) 系统并希望你的 mobs 以特定等级生成，你也可以设置它。
```yaml
SkeletonKingSpawn:
  Action: ADD
  Type: SkeletonKing
  Level: 4
  Chance: 0.1
  Priority: 10
  Worlds: world,world_nether
```
这将生成等级为 4 的 mob。

# 添加条件 (Adding Conditions)
我们可以向我们的随机生成添加几乎任何 [Condition](/Skills/conditions) 来进一步决定我们要如何生成我们的 mobs。我们通常只能使用 Entity 和 Location 类型的条件，Replace 动作将检查 Entity 条件。

```yaml
SkeletonKingSpawn:
  Action: ADD
  Type: SkeletonKing
  Chance: 0.1
  Priority: 10
  Worlds: world,world_nether
  Biomes: JUNGLE,FOREST,SOUL_SAND_VALLEY
  Conditions:
  - night true
  - raining true
```
在这个例子中，我们添加了条件，使我们的 mob 只有在既是晚上又下雨的时候才会生成。列表中的所有条件都必须满足，mob 才会生成。

**高级说明 (Advanced Note)**

使用 [Composite Conditions](/Skills/conditions#composite-conditions) 你可以设置匹配其中之一但不匹配两者的条件。

# 限制 (Limiting)
你可以使用 conditions 来限制你的 mob 生成并只允许生成一定数量的 mobs。做这件事最常见的 2 种方式是使用 [MobsInRadius](/skills/conditions/mobsinradius) 和 [MobsInChunk](/skills/conditions/mobsinchunk) 条件。
```yaml
SkeletonKingSpawn:
  Action: ADD
  Type: SkeletonKing
  Chance: 0.1
  Priority: 10
  Worlds: world,world_nether
  Biomes: JUNGLE,FOREST,SOUL_SAND_VALLEY
  Conditions:
  - night true
  - raining true
  - mobsinchunk{a=<10} true
  - mobsinradius{t=SkeletonKing;a=<3;r=64} true
```
在这个例子中，我们只允许在区块中 *任何* mob 少于 10 个，并且在 64 方块半径内 SkeletonKings 少于 3 个的情况下生成我们的 SkeletonKing。

# 缩放 (Scaling)
本节仅适用于如果你的 mobs 设置了 [Level Modifiers](/Mobs/Levels)。

我们可以使用 [WorldScaling](/Mobs/Levels#world-scaling) 来决定 mobs 等级是否应该根据距离增加。默认情况下这是启用的，所以如果你的 mobs 有等级修饰符，并且你 *不* 希望它们根据世界缩放增加等级，请将其设置为 false。
```yaml
SkeletonKingSpawn:
  Action: ADD
  Type: SkeletonKing
  Chance: 0.1
  Priority: 10
  Worlds: world,world_nether
  UseWorldScaling: false
```
