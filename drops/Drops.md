要为您的生物添加战利品，您必须将 `Drops` 字段添加到您的生物中。
您可以在 `Drops` 字段下添加任意数量的掉落物。

[[_TOC_]]

## 语法

```yaml
InternalName:
  Type: Zombie
  Drops:
  - <item/xp/droptable> <amount> <chance>
  - <item/xp/droptable> <amount> <chance>
  - ...
```

**`<item/xp/droptable>`**
您可以从原版物品、MythicItems、Mythic 掉落表、经验中进行选择，甚至如果支持，还可以从其他插件中进行选择。

**`<amount>`**
要掉落多少物品。可以是像 `1-3` 这样的范围。
也可以像使用 [变量](/Skills/Variables) 一样使用占位符，例如 `<caster.level>`

**`<chance>`**
物品掉落的几率。0.5 = 50%

## 掉落类型

### Vanilla Items (原版物品)
要掉落原版物品，只需使用有效的 Bukkit Material 名称。
您还可以将数据值添加到原版物品。

- `dirt`
- `diamond_sword`
- `sand`

### Mythic Items (Mythic 物品)
要掉落 Mythic 物品，只需使用物品的内部名称。

- `MyCustomItem`
- `SkeletonKingSword`

### Mythic DropTables (Mythic 掉落表)
要让生物掉落掉落表，只需使用掉落表的内部名称。

- `MyCustomDropTable`
- `SkeletonKingDrops`

### Experience (经验)
要掉落经验，请使用 `exp` 或 `experience`。
- `exp`

### Economy (经济)
**需要 Vault**
- `money` 或者是 `vault`

### Supported Plugins (支持的插件)
MythicMobs 能够从各种其他插件掉落物品。

**MMOItems:**
- `mmoitems <TYPE> <ID>`
- `mmoitems SWORD CUTLASS`

**ItemsAdder:**
- `itemsadder <namespace:name>`
- `itemsadder my_namespace:custom_item`

**Oraxen:**
- `oraxen <item_id>`
- `oraxen my_custom_item`

## 示例

```yaml
SnowLovingZombie:
  Type: zombie
  Drops:
  - snowball 1-5 0.5
  - snow_block 1 0.1
  - exp 20 1
```

## 内联物品属性 (Inline item attributes)
您还可以直接向掉落物添加属性，而无需创建 MythicItem。这在使用 [fancy drops](/drops/FancyDrops) 时特别有用。
可用的内联属性：

| 属性 | 别名 | 描述 |
|---|---|---|
| name | n | 物品的显示名称 (支持颜色代码) |
| lore | l | 物品的描述 (Lore) (支持颜色代码) |
| amount | a | 物品的数量 (覆盖掉落配置中的数量) |
| enchants | enchant | 物品的附魔 (格式: `ENCHANT:LEVEL,ENCHANT:LEVEL`) |
| color | c | 物品的颜色 (用于皮革盔甲和药水) |
| potion | p | 药水类型 |
| skullOwner | owner | 头颅所有者 (用于玩家头颅) |
| model | m | CustomModelData |

**示例:**
```yaml
Panda:
  Type: PANDA
  Drops:
  - DIAMOND_BOOTS{name="Panda<&sq>s Speed";lore="A Panda must be fast";enchants=PROTECTION_ENVIRONMENTAL:4,DURABILITY:3,MENDING:1,PROTECTION_FALL:4,DEPTH_STRIDER:3} 1 1
```
