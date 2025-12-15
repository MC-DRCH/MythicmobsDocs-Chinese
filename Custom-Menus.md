# 自定义菜单 (Custom Menus)

MythicMobs 允许您创建可以由玩家打开的自定义 GUI 菜单。这对于创建商店、选择器或信息屏幕很有用。

### 配置文件
菜单配置通常放在 `plugins/MythicMobs/Menus` 文件夹中（如果该文件夹不存在，您可以创建它）。

### 语法
```yaml
MyMenu:
  Title: 'My Awesome Menu'
  Size: 27
  Items:
    Icon1:
      Material: DIAMOND_SWORD
      Slot: 11
      Display: '&aCool Sword'
      Lore:
      - '&7Click to get a sword!'
      Skills:
      - command{c="give <trigger.name> diamond_sword 1"} @trigger ~onInteract
    Icon2:
      Material: BARRIER
      Slot: 15
      Display: '&cClose'
      Skills:
      - closeinventory @trigger ~onInteract
```

### 选项
- **Title**: 菜单顶部的标题。
- **Size**: 菜单的大小（必须是 9 的倍数，最大 54）。
- **Items**: 菜单中的物品列表。

### 物品选项
- **Material**: 物品的材质。
- **Slot**: 物品的槽位（0-53）。
- **Display**: 物品的显示名称。
- **Lore**: 物品的描述。
- **Skills**: 点击物品时执行的技能列表。

### 打开菜单
您可以使用命令 `/mm menu open [menu_name]` 打开菜单，或者使用 `menu:open` 机制。
