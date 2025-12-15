### 生物伪装 (Mob Disguises)

**生物伪装依赖于插件 [LibsDisguises ](https://www.spigotmc.org/resources/libs-disguises.81/)。没有这两个插件，它们将无法工作。[LibsDisguises 的最新文档可以在这里找到](https://www.spigotmc.org/wiki/lib-s-disguises/)**

大多数功能不需要 LibsDisguises 的高级版本，因为 LibraryAddict 是个很好的人。

### 既然技术术语讲完了... 什么是伪装？

伪装允许您让您的生物看起来像另一个生物、方块，甚至是一个物品！伪装非常适合改变生物的外观，允许您做一些本来不可能做到的事情……例如，制造一个看起来像僵尸的蜘蛛——一个会爬墙的僵尸！可能性是巨大的。

spigot 文档中找到的任何实体类型都应该可以正常工作。
https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html

## 如何设置伪装
在较新版本的 MythicMobs 中，伪装现在可以使用与游戏内 `/disguise` 命令相同的 **disguise string (伪装字符串)** 语法完全内联完成。

例如，假设我们想要一个发光、旋转且着火的骷髅。要在游戏中获得此伪装，我们将使用命令：`/disguise SKELETON setGlowing setSpinning setBurning`。
我们可以获取此命令，并将其用于伪装选项旁边的生物，如下例所示：
```yml
SLSkelF:
  Type: ZOMBIE
  Equipment:
  - IRON_SWORD HAND
  - SHIELD OFFHAND
  - LEATHER_HELMET HEAD
  - LEATHER_CHESTPLATE CHEST
  - LEATHER_LEGGINGS LEGS
  - LEATHER_BOOTS FEET
  Display: '&BSkeletal Fighter\n&ELv.<mob.level>'
  Disguise: SKELETON setGlowing setSpinning setBurning
```
## 伪装选项 (Disguise Options)

您可以使用 `/dhelp <disguisetype>` 查看其他伪装选项。您也可以使用 `/dhelp` 查看有关类型的更多信息。\
示例：

```yml
#隐形的带电苦力怕
Disguise: creeper setPowered true setInvisible true

#带有白点和金马铠的棕色马
Disguise: horse setColor brown setStyle white_dots setHorseArmor 418

#倒立的玩家伪装，使用 Notch 的皮肤
Disguise: player Dinnerbone setSkin Notch
```

## 保存伪装 (Saving Disguises)

1. 下载您想要用于伪装的 skin.png 文件，并将其放入 server/plugins/libsdisguises/skins 文件夹中。
2. 使用命令 `/savedisguise RumiIsAwesome player <inherit> setSkin RumiExMachina.png setDynamicName` 将您的皮肤保存为伪装。
3. 使用 `Disguise: RumiIsAwesome` 将其应用到您的 MythicMob

### 详细步骤

1. `RumiIsAwesome` 将是您的伪装名称
2. `player` 表示这是一个玩家伪装
3. `<inherit>` 表示它将从 `Display:` 获取名称，而不是在此处添加
4. `setSkin RumiExMachina.png` 告诉它将伪装皮肤设置为 skins 文件夹中的 .png 文件。因此，如果您的 skins 文件夹中有一个名为 Goblin.png 的皮肤，请使用 setSkin Goblin.png
5. `setDynamicName` 用于允许伪装名称经常更改，当您想在实体名称中显示其实体生命值时很有用

过度示例：
```yml
SneakyDisguisingMob:
  Type: wither_skeleton
  Display: 'meh'
  CustomKillMessages:
  - '<target.name> was sneaked upon! (to death)'
  Health: 128
  Disguise: player Steve setSkin meeeh.png setBurning true setSneaking true setSprinting true setModifyBoundingBox false setDynamicName true
```

#### 名牌 (Nameplates)

名牌允许您扩展玩家伪装生物的名牌，通常限制为 16 个字符。
要使用此功能，只需安装 Holograms，然后在您的伪装中省略“Player”字段（皮肤仍然是必需的！）。
如果您不指定玩家字段，它将使用 Display 字段代替使用自定义名牌。
此外，生物名称可以使用变音符号 (\n) 放在多行上
 

```yml
Monkey:
  Type: skeleton
  Display: "this display name is too \n long for players normally"
  Disguise: player Steve setSkin Kurdie.png
```
此功能需要 LibsDisguises 和 Holograms 插件：[https://www.spigotmc.org/resources/holograms.4924/](https://www.spigotmc.org/resources/holograms.4924/)

如果您拥有 LibsDisguises 高级版，则可以使用 `setDynamicName` 选项使用多行伪装名称

![image](uploads/e9f3926c7a8d74dfb1b8fa6d2cd2d67c/image.png)

#### 示例 (Examples)

使用的伪装示例：

```yml
ExampleMob:
  Type: skeleton
  Disguise: player libraryaddict setCustomName "&8Not Darkitect" setSkin Darkitect.png
```

```yml
ExampleMob2:
  Type: skeleton
  Health: 20
  Disguise: player Ashijin setSkin Notch.png
```

```yml
ExampleMob3:
  MobType: skeleton
  Health: 20
  Disguise: pig
```

```yml
ExampleMob4:
  MobType: skeleton
  Health: 20
  Disguise: FALLING_BLOCK STONE
```

<!-- 不再使用！如果有人想使用伪装选项语法，请保留此内容
## 旧版：伪装选项

### 注意：截至 MM 5.0，您必须使用内联伪装设置伪装。
这些选项不再用于现代伪装，文档仅出于历史目的而保留。

所有伪装都有某些可用的选项。这些选项位于 Disguises 块下，并且只能与伪装一起使用（它们本身不起作用）。某些选项是特定于生物的。可以使用 `/dhelp <entity>` 找到任何实体的选项列表。因为这是由您的插件生成的，所以它应该_始终_是最新的。

以下是您可能感兴趣的一些常见选项：

- Disguise.Burning: true - 使生物看起来总是燃烧
- Disguise.Blocking: true - 使某些伪装卡在“格挡”动画中。
- Disguise.Invisible: true - 使生物永久隐形
- Disguise.Name: - 设置伪装实体的名称
- Disguise.ShowName: true - 在通常没有名牌的某些伪装（例如方块或物品）上方显示名牌
- Disguise.Sneaking: true - 使某些伪装卡在“潜行”动画中。
- Disguise.Sprinting: true - 使某些伪装卡在“疾跑”动画中。
- Disguise.ModifyBoundingBox: false - 将此设置为 false 将使生物保持其原始碰撞箱。
- Disguise.Glowing: [true/false] - 使伪装永久发光。
- Disguise.Gliding: [true/false] - 使伪装永久滑翔。

“Glowing”和“Gliding”是在版本 2.3.2 中添加的。
-->