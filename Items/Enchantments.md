附魔属性用于将附魔应用于使用 MythicMobs 制作的物品。
其中任何一个都可以放在任何物品上，并且可以超过 Minecraft 设置的自然附魔等级限制。
某些附魔如果放在非其设计的物品上可能没有任何效果。

语法 (Syntax)
------
```yml
internal_itemname:
  Id: <material>
  Enchantments:
  - <enchantment> <level>
  - <enchantment> <level>
  - ...
```
**\<enchantment>**  
要应用于指定物品的附魔类型。

**\<level>**  
指定附魔的等级。

## 可用附魔 (Available Enchantments)

可以在 spigot javadocs 上找到可用 [附魔](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html) 的列表

如果有其他提供者，也可以通过 `namespace:enchant_name` 语法添加附魔

## 示例 (Example)
```yml
lethal_pickaxe:
  Id: diamond_pickaxe
  Enchantments:
  - SHARPNESS 3
  - KNOCKBACK 1
  - mythic:example_enchant 2
```