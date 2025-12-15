MythicMobs 允许您向物品添加自定义属性。这些属性将使持有或穿着它们的实体获得奖励。

有关这些属性如何工作和计算的更多信息，请访问 [Minecraft Wiki 上的 Attribute](https://minecraft.wiki/w/Attribute#Operations)。

## 槽位 (Slots)
可用于分配属性的槽位：
`MainHand`, `OffHand`, `Helmet`, `Chest`, `Leggings`, `Boots`, `All`

## 运算 (Operations)
在为物品分配属性时，您可以使用 `ADD`、`ADD_SCALAR`（或 `MULTIPLY_BASE`）和 `MULTIPLY`（或 `MULTIPLY_TOTAL`）。
`ADD` 是默认运算。

## 属性 (Attributes)

以下是可分配属性的列表，其中大多数可以映射到 [Spigot Attribute Enum](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html) 中的条目。

<!-- ENUM mythicbukkitattributes START -->

### ARMOR
此属性定义了实体拥有的护甲点数。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      ARMOR: 2 ADD
```

### ARMOR_TOUGHNESS
此属性定义了实体拥有的韧性点数。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      ARMOR_TOUGHNESS: 2 ADD
```

### ATTACK_DAMAGE
此属性定义了实体造成的伤害量。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      ATTACK_DAMAGE: 2 ADD
```

### ATTACK_KNOCKBACK
此属性定义了实体攻击其他实体时造成的水平击退强度。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      ATTACK_KNOCKBACK: 2 ADD
```

### ATTACK_SPEED
此属性定义了实体可以攻击的速度。该值表示每秒完全强度的攻击次数。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      ATTACK_SPEED: 2 ADD
```

### FLYING_SPEED
此属性定义了实体的飞行速度。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      FLYING_SPEED: 2 ADD
```

### FOLLOW_RANGE
此属性定义了生物跟踪目标的范围（以方块为单位）。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      FOLLOW_RANGE: 2 ADD
```

### KNOCKBACK_RESISTANCE
此属性定义了对攻击造成的击退的抗性。值 1.0 表示 100% 的击退抗性。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      KNOCKBACK_RESISTANCE: 1 ADD
```

### LUCK
此属性定义了实体的幸运值。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      LUCK: 2 ADD
```

### MAX_HEALTH
此属性定义了实体的最大生命值。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      MAX_HEALTH: 2 ADD
```

### MOVEMENT_SPEED
此属性定义了实体的移动速度。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      MOVEMENT_SPEED: 2 ADD
```

### HORSE_JUMP_STRENGTH
此属性定义了马的跳跃强度。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      HORSE_JUMP_STRENGTH: 2 ADD
```

### ZOMBIE_SPAWN_REINFORCEMENTS
此属性定义了僵尸生成增援的几率。值 1.0 表示 100% 的几率。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      ZOMBIE_SPAWN_REINFORCEMENTS: 1 ADD
```

### GRAVITY
此属性定义了适用于此实体的重力加速度。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      GRAVITY: 2 ADD
```

### SAFE_FALL_DISTANCE
此属性定义了实体在受坠落伤害之前可以坠落的距离（以方块为单位）。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      SAFE_FALL_DISTANCE: 2 ADD
```

### FALL_DAMAGE_MULTIPLIER
此属性定义了实体受到的坠落伤害的乘数。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      FALL_DAMAGE_MULTIPLIER: 2 ADD
```

### SCALE
此属性定义了此实体的大小乘数。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      SCALE: 2 ADD
```

### BLOCK_BREAK_SPEED
此属性定义了实体打破方块的相对速度。值为 1.0 表示正常速度。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      BLOCK_BREAK_SPEED: 2 ADD
```

### BLOCK_INTERACTION_RANGE
此属性定义了实体能够与方块互动的范围（以方块为单位）。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      BLOCK_INTERACTION_RANGE: 2 ADD
```

### ENTITY_INTERACTION_RANGE
此属性定义了实体能够与实体互动的范围（以方块为单位）。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      BLOCK_INTERACTION_RANGE: 2 ADD
```

### JUMP_HEIGHT
此属性定义了实体跳跃时的初始垂直速度（以每 tick 方块数为单位）。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      JUMP_HEIGHT: 2 ADD
```

### STEP_HEIGHT
实体可以在不跳跃的情况下跨过的最大方块数。潜行仅防止从高于此属性的高度坠落。这仅在玩家高于方块的高度等于或小于该属性时发生。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      STEP_HEIGHT: 2 ADD
```

### MAX_ABSORPTION
此实体的最大吸收伤害值。
确定他们可以通过伤害吸收效果获得的最大生命值。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      MAX_ABSORPTION: 1 ADD
```


### BURNING_TIME
此属性是实体在被点燃后保持燃烧时间的乘数。
值为 0 可消除燃烧时间。
它对停留在火中时增加的燃烧时间没有影响。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      BURNING_TIME: 1 ADD
```

### EXPLOSION_KNOCKBACK_RESISTANCE
此属性定义了实体抵抗爆炸击退的百分比。
值为 1 可消除击退。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      EXPLOSION_KNOCKBACK_RESISTANCE: 1 ADD
```

### MOVEMENT_EFFICIENCY
此属性是改善在减慢移动速度的地形上行走的因素。
值为 1 可消除减速。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      MOVEMENT_EFFICIENCY: 1 ADD
```

### OXYGEN
此属性决定了实体在水下时，其空气数据标签在任何给定的游戏 tick 中减少的几率。几率由 $`\frac{1}{(OXYGEN + 1)}`$ 给出。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      OXYGEN: 1 ADD
```

### SNEAKING_SPEED
此属性决定了潜行或爬行时的移动速度系数。
系数为 1 表示潜行或爬行的速度与行走一样快，系数为 0 表示在潜行或爬行时无法移动。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      SNEAKING_SPEED: 1 ADD
```

### WATER_MOVEMENT_EFFICIENCY
此属性是淹没时的移动速度系数。值越高，实体移动得越快。这仅代表淹没系数本身；其他因素（如疾跑）也适用。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      WATER_MOVEMENT_EFFICIENCY: 1 ADD
```

### SUBMERGED_MINING_SPEED
此属性决定了水下的挖掘速度系数。系数为 1 表示挖掘速度与陆地上一样快，系数为 0 表示无法在水下挖掘。这仅代表淹没系数本身；其他因素（如不接触地面）也适用。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      SUBMERGED_MINING_SPEED: 1 ADD
```

### MINING_EFFICIENCY
此属性是在使用正确的工具时加快挖掘方块速度的因素。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      MINING_EFFICIENCY: 1 ADD
```

### TEMPT_RANGE
此属性决定了生物可以被引诱的范围（以方块为单位）。当被引诱时，如果玩家持有特定物品，生物会跟随玩家。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      TEMPT_RANGE: 1 ADD
```

### SWEEPING_DAMAGE_RATIO
此属性决定了在扫荡攻击中，基础攻击伤害有多少转移到次要目标。这是除了扫荡伤害本身的基础攻击之外的。值为 1 表示转移所有基础攻击伤害（扫荡伤害为 attack_damage + 1）。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      SWEEPING_DAMAGE_RATIO: 0.5 ADD
```

### SPAWN_REINFORCEMENTS
此属性决定了僵尸在受到攻击时生成另一只僵尸的几率。
```yml
custom_item:
  Id: wooden_sword
  Attributes:
    All:
      SPAWN_REINFORCEMENTS: 0 MULTIPLY
```

<!-- ENUM mythicbukkitattributes STOP -->

## 示例 (Examples)
此示例物品在主手持有时将给予 +10 幸运，但如果物品在副手持有时将给予 +7 幸运和 +2 额外伤害：
```yml
lucky_charms:
  Id: potato_item
  Display: 'Rotten Lucky Charm'
  Attributes:
    MainHand:
      Luck: 10
    OffHand:
      Luck: 7
      Damage: 2
```
此示例物品无论在哪个槽位持有都会给予 +2 额外生命值，但如果物品穿在脚部槽位，还将给予 +4% 的移动速度：
```yml
happy_feet:
  Id: leather_boots
  Display: 'Penguin Hide'
  Attributes:
    All:
      Health: 2
    Feet:
      MovementSpeed: 0.04
```
每次生成此物品时，其主手持有时将具有 3 到 5 之间的随机伤害值和 1% 到 5% 之间的随机速度加成：
```yml
lucky_sword:
  Id: wood_sword
  Display: '<yellow>Lucky Sword</yellow>'
  Attributes:
    MainHand:
      Damage: 3-5
      MovementSpeed: 0.01-0.05 MULTIPLY_BASE
```