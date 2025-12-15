MythicMobs 内置了几个特殊选项，允许您自定义物品。
这些选项位于配置的 `Options` 部分。

### Color
设置物品的颜色。
接受使用 R,G,B 或 [DyeColor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html) 格式的颜色值。
适用于药水、皮革盔甲和烟花之星。
```yml
example_item:
  Id: leather_chestplate
  Options:
    Color: 255,0,0
```

### Damage
设置物品的耐久度。
仅适用于有耐久度的物品。
```yml
example_item:
  Id: diamond_sword
  Options:
    Damage: 100
```

### DigSpeed
设置物品的挖掘速度。
仅适用于工具。
```yml
example_item:
  Id: diamond_pickaxe
  Options:
    DigSpeed: 20
```

### Durability
与 [Damage](#damage) 相同。
```yml
example_item:
  Id: diamond_sword
  Options:
    Durability: 100
```

### FollowRange
设置生物穿戴此物品时的跟踪范围。
覆盖生物的 `FollowRange` 选项。
仅适用于放在盔甲槽或手持的物品。
```yml
example_item:
  Id: diamond_helmet
  Options:
    FollowRange: 32
```

### Health
设置生物穿戴此物品时的最大生命值。
覆盖生物的 `MaxHealth` 属性。
仅适用于放在盔甲槽或手持的物品。
```yml
example_item:
  Id: diamond_chestplate
  Options:
    Health: 20
```

### KnockbackResistance
设置生物穿戴此物品时的击退抗性。
覆盖生物的 `KnockbackResistance` 选项。
仅适用于放在盔甲槽或手持的物品。
```yml
example_item:
  Id: diamond_leggings
  Options:
    KnockbackResistance: 0.5
```

### MovementSpeed
设置生物穿戴此物品时的移动速度。
覆盖生物的 `MovementSpeed` 选项。
仅适用于放在盔甲槽或手持的物品。
```yml
example_item:
  Id: diamond_boots
  Options:
    MovementSpeed: 0.3
```

### Player
设置头颅所有者的名称。
仅适用于玩家头颅 (`PLAYER_HEAD`)。
```yml
example_item:
  Id: player_head
  Options:
    Player: Notch
```

### PotionType
设置药水的类型。
仅适用于药水、喷溅药水、滞留药水和药箭。
```yml
example_item:
  Id: potion
  Options:
    PotionType: FIRE_RESISTANCE
```

### RepairCost
设置物品在铁砧上的维修成本。
```yml
example_item:
  Id: diamond_sword
  Options:
    RepairCost: 10
```

### SkullType
设置头颅的类型。
已弃用，请使用 `Id` 和 `Options.Player` 代替。
```yml
example_item:
  Id: player_head
  Options:
    SkullType: PLAYER
```

### Unbreakable
设置物品是否不可破坏。
```yml
example_item:
  Id: diamond_sword
  Options:
    Unbreakable: true
```

### SkinTexture
设置头颅的皮肤纹理。
这通常用于 Base64 编码的皮肤数据。
仅适用于玩家头颅。
```yml
example_item:
  Id: player_head
  Options:
    SkinTexture: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOGQ5YjYzM2Y4N2Y1ZGM2NTM4ODU5ZThmNzRhNzM1NDNlOWVjODU5ZThmNzRhNzM1NDNlOWVjIn19fQ==
```

### Model
设置物品的 CustomModelData。
与 `CustomModelData` 相同。
```yml
example_item:
  Id: stick
  Options:
    Model: 1
```
