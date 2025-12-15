MythicMobs 有一个匹配器系统，允许您将 Mythic 物品与一组条件进行匹配。
当需要处理更高级的情况时，这很有用，例如
- 您想匹配附魔等级范围
- 您想匹配显示名称或描述 (lore) 中包含的字符串
- 您想匹配物品材料列表

匹配器目前在以下地方工作：
- [技能](/Skills/Skills) 中的 [testfor mechanic](/Skills/Mechanics/testfor)
- 掉落表中的 `matcher` 条件
- [Item 触发器](/Skills/Triggers/ItemTriggers) 中的 `matcher` 属性
- [MythicCrucible](https://git.mythiccraft.io/mythiccraft/mythiccrucible)

## 语法
```yaml
material=DIAMOND_SWORD,IRON_SWORD;model=2,3;enchants=DAMAGE_ALL:1to3;lore=test;name=test
```

## 匹配器
所有匹配器都可以是单个值、列表、范围（如果适用）或 [Regex](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html)。

| 匹配器 | 别名 | 描述 |
|---|---|---|
| amount | a | 匹配物品数量 |
| material | m, type, id | 匹配物品材料 |
| model | custommodeldata, cmd | 匹配物品自定义模型数据 |
| name | n, display | 匹配物品显示名称 |
| lore | l | 匹配物品描述 (lore) |
| color | c | 匹配物品颜色 |
| enchants | enchant, enchantment, e | 匹配物品附魔 |
| storedEnchants | storedEnchant, storedEnchantment, se | 匹配物品存储的附魔 |
| potiontype | pt | 匹配物品药水类型 |
| potioneffects | potioneffect, pe | 匹配物品药水效果 |
| speed | s, attackspeed | 匹配物品攻击速度 |
| damage | d, attackdamage | 匹配物品攻击伤害 |
| armor | ar | 匹配物品护甲 |
| armortoughness | at, toughness | 匹配物品护甲韧性 |
| durability | dur, damage | 匹配物品耐久度 |
| unbreakable | u | 匹配物品是否不可破坏 |
| skullowner | owner | 匹配头颅所有者 |
| mythicitem | mi | 匹配 Mythic 物品 ID |
| nbt | | 匹配 NBT 标签 |

## 示例
```yaml
# 匹配名称为 "Test" 或 "Test2" 的物品
name=Test,Test2

# 匹配具有锋利附魔（等级 1 到 5）和击退附魔（等级 2）的物品
enchants=DAMAGE_ALL:1to5,KNOCKBACK:2

# 匹配具有自定义模型数据 1、2 或 3 的钻石剑或铁剑
material=DIAMOND_SWORD,IRON_SWORD;model=1,2,3

# 匹配具有 "Test" 描述行且名称以 "Sword" 结尾的物品
lore=Test;name=*Sword
```
