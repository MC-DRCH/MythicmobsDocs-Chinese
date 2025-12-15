DropTables (掉落表) 是您可以分配给生物的物品/掉落物集合。掉落表之所以有用，是因为您可以将相同的物品集合分配给多个生物，这可以简化您的配置。

掉落表存储在位于 `/MythicMobs/Drops` 的自己的配置文件中。只要文件以 .yml 结尾，您就可以在此文件夹中创建自己的文件。

## 配置掉落表 (Configuring DropTables)
配置掉落表与配置生物的单个 Drops 部分非常相似。事实上，您甚至可以将一个掉落表放入另一个掉落表中，以实现嵌套的优点！

```yml
InternalName:
  TotalItems: [number]
  MinItems: [number]
  MaxItems: [number]
  Conditions:
  - condition 1
  - condition 2
  Drops:
  - <item/xp/droptable> [amount] [chance]
  - <item/xp/droptable> [amount] [chance]
  - ...
```
**TotalItems: [number]** (默认 1)
**MinItems: [number]** (默认 1)
**MaxItems: [number]** (默认 1)
这定义了掉落表将掉落多少物品。该表将从列表中触发这么多掉落。如果列表中有 10 个物品，并且 TotalItems 设置为 1，则只有 1 个物品会掉落。

**Conditions:**
玩家必须满足才能掉落物品的 [条件 (Conditions)](/Skills/conditions) 列表。如果不满足，则不会掉落任何东西。

**Drops:**
这是将要滚动的掉落物列表。

## 掉落表选项 (DropTable Options)
掉落表还有一些可以放在 **Drops** 部分的特殊选项。

**BonusLevelItems: [number]**
*Drops -> BonusLevelItems: .1*
生物每升一级，TotalItems 设置就会增加此数量。例如，如果一个 5 级生物掉落一个 TotalItems: 2 且 BonusLevelItems: 0.2 的表，该生物的总物品数将为 3。（5 * 0.2 = 1）

**BonusLuckItems: [number]**
*Drops -> BonusLuckItems: .1*
杀死生物的玩家每拥有一点幸运值，TotalItems 设置就会增加此数量。

## 示例 (Examples)

**一个简单的掉落表**
```yml
# Droptables/Skeletons.yml
SkeletonDrops:
  Drops:
  - bone 1 1
  - arrow 1 0.1
```

**一个更复杂的掉落表**
```yml
# Droptables/Zombies.yml
ZombieDrops:
  TotalItems: 2
  Drops:
  - rotten_flesh 1 1
  - carrot 1 0.05
  - potato 1 0.05
  - iron_ingot 1 0.01
```

**一个嵌套的掉落表**
```yml
# Droptables/LootBags.yml
LowLevelBag:
  TotalItems: 3
  Drops:
  - coin 5 1
  - coin 5 1
  - HealthPotion 1 0.2
```
```yml
# Mobs/Mobs.yml
LootBagMob:
  Type: zombie
  Drops:
  - LowLevelBag 1 1
```

**使用条件列表**
```yml
# Droptables/RareDrops.yml
RareSwordDrop:
  Conditions:
  - playerwithin{d=5} true
  Drops:
  - RareSword 1 1
```
