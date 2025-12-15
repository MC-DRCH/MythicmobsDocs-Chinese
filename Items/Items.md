![](http://fs5.directupload.net/images/160306/or6m6n2s.jpg)

在 Mythic Mobs 中制作自定义物品非常简单。
然而，与生物和技能不同，使用此插件制作的物品没有任何特殊或独特的选项。
您使用 MythicMobs 创建的任何物品也可以通过 Minecraft 命令创建，
尽管使用 MythicMobs 配置制作物品要舒适得多。

在以下可用于物品的选项中，只有 `internal_name` 和 `Id` 是必需的。所有其他选项/属性都是完全可选的。

您可以在 `\plugins\MythicMobs\Items` 文件夹中创建任意数量的文件，并且它们可以命名为任何您喜欢的名称，只要文件以 .yml 结尾即可。

解析物品配置
-------------------------

#### Internal_Name (内部名称)
此字符串将是 MythicMobs 内部引用您的物品的方式，可以是您喜欢的任何名称。
必须是字母数字，**不允许包含空格**。
```yml
example_item:
```

#### Id (ID)
用于物品的基础材料，可以是 [这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) 列出的任何有效材料。
```yml
example_item:
  Id: leather_chestplate
```

#### Template (模板)
物品可以像生物一样使用 [模板 (Templating)](/Mobs/Templates)，同时引用其他物品。
```yaml
MyItem:
  Template: MyOtherItem
```
```yaml
MyOtherItem:
  Template: YetAnotherItem, AndAnotherOne
```

<!-- 
#### **Data**
Used to specify the *used up* durability points on items.
```yml
example_item:
  Id: leather_chestplate
  Data: 0
```
-->

#### Display (显示名称)
设置物品的显示名称。
```yml
example_item:
  Id: leather_chestplate
  Display: <green>An Example Item</green>
```

#### Lore (描述/说明)
设置物品的描述。您可以使用 `{min-max}`, `<random.#to#>`, 或 `<random.float.#to#>` 生成随机数。
```yml
example_item:
  Id: leather_chestplate
  Display: <green>An Example Item</green>
  Lore:
    - <rainbow>This line is a rainbow</rainbow>
    - <red>This line should be red</red>
    - This is a random generated number > <random.-1to50>
    - <gradient:#5e4fa2:#f79459>A really nice gradient</gradient>
    - There are some symbols, like <&sq>, that should never be put as is into a configuration. Use a placeholder!
```

#### CustomModelData (自定义模型数据)
设置物品上的 CustomModelData 标签。 `Model` 也是 `CustomModelData` 的别名。
```yml
example_item:
  Id: leather_chestplate
  Display: <green>An Example Item</green>
  CustomModelData: 12345
```
```yml
example_item:
  Id: leather_chestplate
  Display: <green>An Example Item</green>
  Model: 12345
```

#### MaxDurability (最大耐久度)
更改物品的最大使用次数。注意：必须是不可堆叠的物品。
```yaml
example_item:
  Id: diamond_sword
  MaxDurability: 600
```

#### Durability (耐久度)
设置要从物品上扣除的耐久度。下面的示例将钻石剑设置为具有 1461 耐久度，因为默认情况下它有 1561。
```yml
example_item:
  Id: diamond_sword
  Durability: 100
  Display: <green>An Example Item</green>
```

#### Attributes (属性)
特殊字段，允许将物品属性添加到某些盔甲槽。请参阅 [物品属性 (Item Attributes)](/Items/Attributes)。
```yml
example_item:
  Id: leather_chestplate
  Display: <green>An Example Item</green>
  Attributes:
    Chest:
      Health: 25
```

#### Amount (数量)
设置当插件调用此物品时默认给予的物品数量。
```yml
example_item:
  Id: leather_chestplate
  Display: <green>An Example Item</green>
  Amount: 1
```

#### Options (选项)
带有众多子选项的特殊字段。请参阅 [物品选项 (Item Options)](/Items/Options)。
```yml
example_item:
  Id: leather_chestplate
  Display: <green>An Example Item</green>
  Options:
    AppendType: true
    Color: 255,0,0
```

#### Enchantments (附魔)
任何物品都可以拥有任何附魔。
可以在 [这里](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html) 找到可用附魔的列表。
另请参阅 [附魔 (enchantments)](/items/Enchantments) 页面，了解如何配置物品附魔。
```yml
example_item:
  Id: leather_chestplate
  Display: <green>An Example Item</green>
  Options:
    Color: 255,0,0
  Enchantments:
    - PROTECTION_ENVIRONMENTAL:2
    - THORNS:3
```

#### Hide (隐藏)
允许从物品提示中隐藏特定内容的特殊字段。
可以找到所有可能的标志：
- [这里如果您使用 **Spigot**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)
- [这里如果您使用 **Paper**](https://jd.papermc.io/paper/1.21.3/org/bukkit/inventory/ItemFlag.html)
> 如果服务器版本 <1.20.5，您也可以使用 `HIDE_POTION_EFFECTS`
```yml
example_item:
  Id: leather_chestplate
  Display: <green>An Example Item</green>
  Attributes:
    Chest:
      Health: 25
  Enchantments:
    - THORNS:3
  Options:
    Color: 255,0,0
  Hide:
    - ATTRIBUTES
    - ENCHANTS
```

#### PotionEffects (药水效果)
设置物品的药水效果。如果 [基础物品 (#id)](#id) 不是 `potion`, `splash_potion`, `lingering_potion`, 或 `tipped_arrow`，这些效果将不起任何作用。
请参阅 [药水 (Potions)](/Items/Potions)。
```yml
example_item:
  Id: potion
  Display: <#f99cb3>Pink potion
  Options:
    Color: 249,156,179
  PotionEffects:
    - CONFUSION 100 2
```
| 效果属性 (Effects Attributes) | 别名 (Aliases) | 描述 (Description)                                                   | 默认值 (Default) |
|--------------------|---------|---------------------------------------------------------------|---------|
| duration           | d       | 效果的持续时间                                    | 60      |
| level              | l       | 效果的等级。实际等级将是这个等级 +1 | 0       |
| ambientparticles   | ambient, a | 是否应该出现环境粒子                | false   |
| hasparticles       | particles, p | 是否应该出现粒子                      | true    |
| hasicon            | icon, i | 是否应该显示效果图标                   | true    |


#### BannerLayers (旗帜图案)
设置旗帜或盾牌的旗帜图案。
请参阅 [旗帜图案 (Banner Layers)](/Items/Banner-Layers)。
```yml
example_item:
  Id: yellow_banner
  BannerLayers:
    - RED BASE
    - WHITE CURLY_BORDER
    - WHITE STRIPE_CENTER
```

#### CanPlaceOn (可放置在)
设置如果玩家处于冒险模式，此物品可以放置在哪些方块上。
```yaml
MyCoolAnvil:
  Id: ANVIL
  CanPlaceOn:
  - diamond_block
```

#### CanBreak (可破坏)
设置如果玩家处于冒险模式，此物品可以破坏哪些方块。
```yaml
MyCoolStick:
  Id: STICK
  CanBreak:
  - grass_block
  - diamond_block
  - obsidian
```

#### BlockStates (方块状态)
允许您指定物品的方块状态
```yaml
TestBlockStates:
  Material: OAK_SLAB
  Display: 'Waterlogged Slab'
  Options:
    Placeable: true # Crucible Option
  BlockStates:
  - type top
  - waterlogged true
```

#### Glider (滑翔)
允许物品用作鞘翅。
用于处理物品的 [glider 组件](https://minecraft.wiki/w/Data_component_format/glider)。
```yaml
MyItem:
  Glider: true
```

#### Group (组)
设置物品在 `/mm items browse` 中的组。
```yml
example_item:
  Id: leather_chestplate
  Display: <green>An Example Item</green>
  Group: 'Armor'
```

#### NBT
设置要在您的物品上放置哪些 NBT 标签。
这允许与许多其他插件交叉使用，或者仅用于存储自定义信息。

在向物品添加 NBT 标签之前，您必须了解 [SNBT 格式](https://minecraft.wiki/NBT_format#SNBT_format)。
可以通过在标签值前添加前缀来更改标签值的类型：

| 前缀 (Prefixes) | int/ | float/ | double/ | byte/ | bool/ | boolean/ |
|----------|------|--------|---------|-------|-------|----------|

让我们将此 snbt: `{name1:123,name2:"sometext1",name3:{subname1:456,subname2:"sometext2"}}` 转换为 mythic 格式：

```yml
example_item:
  Id: STICK
  NBT:
    name1: int/123
    name2: sometext1
    name3:
      subname1: int/456
      subname2: sometext2
```

```yml
#具有 MYTHIC_TYPE 标签的物品
example_item:
  Id: stick
  NBT:
    MYTHIC_TYPE: example_item
```

```yml
example_item:
  Id: diamond_sword
  NBT:
    CanDestroy:
      - stone
      - dirt
    Base:
      ATag: int/20
      SomeOtherTag: something
    SomeModifier:
      Value: double/0.25
      CanDoThis: boolean/true
    Denizen NBT:
      somedenizentag: a_string
```

```yml
another_example_item:
  Id: diamond_sword
  NBT:
    Base:
      ATag: 20
      SomeOtherTag: something
    GemSlots:
      RedGem: 0
    Denizen NBT:
      somedenizentag: a_string
```

#### Trim (纹饰)
设置物品的纹饰。
```yaml
example_item:
  Material: GOLDEN_CHESTPLATE
  Options:
    Trim:
      Material: iron
      Pattern: wild
```

#### Firework (烟花)
设置多个烟花或烟火之星物品。
有关每个选项的细分，请参阅 [烟花 (firework)](/Items/Firework)。
```yml
example_item:
  Id: firework
  Firework:
    Colors:
    - 255,0,255
    - 0,0,0
    FadeColors:
    - 200,0,0
    Flicker: true
    Trail: true
```

#### Book (书)
书的选项集
```yaml
SomeBook:
  Id: WRITTEN_BOOK
  Title: <green>How to make YouTube Videos
  Author: CarsonJF
  Pages:
  - "Page 1"
  - "Page 2\n\nwith some other lines"
  - "Page 3"
```

#### Consumable (可消耗)
允许物品被食用。包括可自定义的动画和声音。
用于处理物品的 [consumable 组件](https://minecraft.wiki/w/Data_component_format/consumable)。
```yaml
MyExampleItem:
  Consumable:
    ConsumeSeconds: 3
    HasParticles: false
    Animation: SPEAR
    Sound: item.crossbow.quick_charge_3
    ConsumeEffects:
    # 以下是 特殊机制，是您唯一可以在此字段中使用的机制
    - potion{type=absorption;d=200}
    - randomteleport{radius=5}
    - removePotion{type=wither}
    - clearAllEffects
    - sound{sound=entity.ghast.scream}     
```

#### DeathProtection (死亡保护)
如果存在，此物品通过恢复一点生命值来保护持有者免于死亡，就像不死图腾一样。
用于处理物品的 [death_protection 组件](https://minecraft.wiki/w/Data_component_format/death_protection)。
```yaml
MyTotemItem:
  DeathProtection:
    ConsumeEffects: # Same as Consumable's
    - potion{type=absorption;d=200}
    - randomteleport{radius=5}
    - removePotion{type=wither}
    - clearAllEffects
    - sound{sound=entity.ghast.scream}     
```


#### Food (食物)
用于处理物品的 [food 组件](https://minecraft.wiki/w/Data_component_format/food)。
需要设置 [Consumable (可消耗)](/Items/Items#consumable) 才能工作
```yaml
NetheritePops:
  Material: NETHERITE_SCRAP
  Display: 'Delicious Scraps'
  Food:
    Nutrition: 2
    Saturation: 2
    CanAlwaysEat: true
```


#### Equippable (可装备)
用于处理物品的 [equippable item 组件](https://minecraft.wiki/w/Data_component_format/equippable)

| 标签 (Tag)               | 描述 (Description)                                                             | 默认值 (Default)  |
|-------------------|-------------------------------------------------------------------------|----------|
| Model             | 装备时使用的装备模型的资源位置。如果不使用命名空间，则默认为 `minecraft:` |          |
| Slot              | 放置物品的 [槽位 (slot)](/Skills/EquipSlot)。如果未指定，插件将根据基础材质是否包含以下任何字符串来尝试“猜测”它：`_HELMET`, `_CHESTPLATE`, `_LEGGINGS`, `_BOOTS` 或 `SHIELD` |          |
| CameraOverlay     | 装备时使用的覆盖纹理的资源位置。如果不使用命名空间，则默认为 `minecraft:` |          |
| Dispensable       | 物品是否可以通过使用发射器发射                  | true     |
| Swappable         | 物品是否可以通过右键单击装备到相关槽位中 | true   |
| DamageOnHurt      | 当佩戴实体受到伤害时，此物品是否受损           | true   |
| EquipSound        | 物品装备时播放的声音                               | item.armor.equip_generic |
| EntityTypes       | 可以装备此物品的实体类型列表                           |        |

```yaml
KING_HELMET:
  Id: PAPER
  Display: '&dKing Helmet'
  Equippable:
    Model: yourNamespace:thePathToYourCustomModel
    Slot: HEAD
    CameraOverlay: yournamespace:thePathToYourTexture
    Dispensable: true
    Swappable: true
    DamageOnHurt: true
    EquipSound: "item.armor.equip_iron"
    EntityTypes: 
      - "PLAYER"
```

#### UseCooldown (使用冷却)
用于处理物品的 [use_cooldown item 组件](https://minecraft.wiki/w/Data_component_format/use_cooldown)

| 标签 (Tag)               | 描述 (Description)                                                             | 默认值 (Default)  |
|-------------------|-------------------------------------------------------------------------|----------|
| CooldownGroup     | 用于标识此冷却组的唯一资源位置。如果存在，该物品将包含在一个冷却组中，并且不再与其基本物品类型共享冷却时间，而是与属于同一冷却组的任何其他物品共享冷却时间。如果不使用命名空间，则默认为 `minecraft:` |         |
| CooldownSeconds   | 冷却持续时间（以秒为单位）。必须是整数，因此无法定义精确到 tick 的冷却时间 |          |

```yaml
ExampleItem:
  Material: STICK
  UseCooldown:
    CooldownGroup: coolwands # 只写小写！
    CooldownSeconds: 3
``` 

#### Tool (工具)
用于处理物品的 [tool item 组件](https://minecraft.wiki/w/Data_component_format/tool)

| 标签 (Tag)               | 描述 (Description)                                                             | 默认值 (Default)  |
|-------------------|-------------------------------------------------------------------------|----------|
| DamagePerBlock    | 每次使用此工具破坏方块时要移除的耐久度。必须是非负整数 |          |
| DefaultMiningSpeed | 此工具的默认挖掘速度，如果没有任何规则覆盖它则使用此速度    | 1.0      |
| Rules             | 工具的规则列表                                            |          |

| 规则属性 (Rule Attributes)    | 别名 (Aliases) | 描述 (Description)                                                   | 默认值 (Default) |
|--------------------|---------|---------------------------------------------------------------|---------|
| materials          |         | 此规则适用的材料列表。或者，也可以是单个方块标签   |         |
| speed              |         | 如果正在挖掘的材料匹配，则覆盖默认挖掘速度   | 1.0     |
| isCorrectForBlock  |         | 如果正在挖掘的材料匹配，则覆盖是否认为此工具适合以最有效的速度挖掘，以及如果方块的战利品表需要，是否掉落物品 | false  |

```yaml
OBSIDIAN_BREAKER:
  Id: COD
  Display: '&8Obsidian Breaker'
  Tool:
    DamagePerBlock: 1
    DefaultMiningSpeed: 0.0
    Rules:
      - materials: "OBSIDIAN,CRYING_OBSIDIAN"
        speed: 10000.0
        isCorrectForBlock: true
```
```yaml
TREE_BREAKER:
  Id: COD
  Display: '&aTree Breaker'
  Tool:
    DamagePerBlock: 1
    DefaultMiningSpeed: 0.0
    Rules:
      - materials: "completes_find_tree_tutorial" # 使用标签的示例
        speed: 10000.0
        isCorrectForBlock: true
```

#### TooltipStyle (提示样式)
用于处理物品的 [tooltip style](https://minecraft.wiki/w/Data_component_format/tooltip_style)。
提示背景和框架的自定义精灵的资源位置，引用纹理 `/assets/<namespace>/textures/gui/sprites/tooltip/<id>_background` 和 `/assets/<namespace>/textures/gui/sprites/tooltip/<id>_frame`，可以使用 TooltipStyle 的值 <namespace>:<id>

```yaml
ExampleItem:
  Id: STONE_SWORD
  TooltipStyle: minecraft:verycooltooltip
```

#### Spawner (刷怪笼)
配置刷怪笼物品的选项
```yaml
TestSpawner:
  Material: SPAWNER
  Display: 'Testing Spawner'
  Spawner:
    Delay: 0
    MinSpawnDelay: 20
    MaxSpawnDelay: 80
    RequiredPlayerRange: 16
    SpawnCount: 4
    SpawnRange: 8
    MaxNearbyEntities: 8
    Mobs:
    - Type: TestingDummy
      Weight: 5
      MinBlockLight: 10
      MaxBlockLight: 10
      MinSkyLight: 10
      MaxSkyLight: 10
```


#### DropOptions (掉落选项)
允许物品固有地以特定的 [FancyDrops 选项 (FancyDrops Options)](/drops/FancyDrops#drop-attributes) 掉落

```yaml
LegendarySword:
  Id: DIAMOND_SWORD
  Display: '<red>Legendary Sword'
  DropOptions:
    # 此物品的默认掉落设置
    DropGlowColor: GOLD
    DropBeamColor: '#FFA500' # Orange beam
    DropLootsplosion: true
    DropHologram: true
    DropVFX: true
    DropVFXMaterial: DIAMOND
    DropVFXData: 0
    DropVFXColor: '#55FF55'
    DropBillboarding: CENTER
    DropBrightness: 15
    DropClientSide: false
```

#### Rarity (稀有度)
设置物品的稀有度。
可以是 COMMON, UNCOMMON, RARE 和 EPIC
```yaml
TheMusical:
  Rarity: EPIC
  Material: COMPASS
```


## 示例
可以在 [示例 (Examples)](/examples/Common-Examples#items) 部分找到更多物品示例。
