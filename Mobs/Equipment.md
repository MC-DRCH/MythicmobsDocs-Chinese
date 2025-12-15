## 装备 (Equipment)

装备是生物的一个组成部分，允许您让生物在生成时装备原版物品或自定义 MythicItems。

装备部分位于生物配置内部，看起来像这样：
```yaml
InternalName:
  Type: Zombie
  Equipment:
  - <item> <slot>
  - <item> <slot>
  - ...
```
您可以在生物的装备列表中拥有任意数量的物品，只要每个槽位不超过一个。

## 槽位 (Slots)

| 槽位 | 别名 | 描述 |
|---|---|---|
| HAND | 0, MAINHAND | 生物的主手 |
| OFFHAND | 5 | 生物的副手 |
| HEAD | 4, HELMET | 生物的头部 |
| CHEST | 3, CHESTPLATE | 生物的胸部 |
| LEGS | 2, LEGGINGS | 生物的腿部 |
| FEET | 1, BOOTS | 生物的脚部 |
| SADDLE | | 马/猪/骆驼的鞍 |

## 物品 (Items)

物品语法非常简单：`<item name> <slot>`

`<item name>` 可以是配置的 MythicItem 的名称，也可以是任何有效的 Bukkit Material 名称。

您还可以将数据值添加到原版物品。

## 示例

```yaml
Skellington:
  Type: Skeleton
  Equipment:
  - SuperSword HAND
  - Shield OFFHAND
  - chainmail_helmet HEAD
  - chainmail_chestplate CHEST
  - chainmail_leggings LEGS
  - chainmail_boots FEET
```
```yaml
PimpSkeleton:
  Type: Skeleton
  Equipment:
  - diamond_helmet HEAD
  - diamond_chestplate CHEST
  - diamond_leggings LEGS
  - diamond_boots FEET
```
