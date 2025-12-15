MythicMobs 包含许多不同的功能和术语，学习这些非常重要。此页面简要介绍了您在制作生物时可能遇到的所有不同事物。

## 生物 (Mobs)
[生物 Wiki](/Mobs/Mobs)

顾名思义，生物是 MythicMobs 最重要、最核心的组件。

### 选项 (Options)
[生物选项 Wiki](/Mobs/Options)

生物选项允许您更改有关生物的各种设置。并非所有生物都可以使用所有选项，因此请查看 Wiki 页面以了解哪些选项可用于哪些生物类型。

### 自定义 AI (Custom AI)
[自定义 AI Wiki](/Mobs/Custom-AI)

自定义 AI 允许您更改生物的默认行为方式。您可以让它们选择不同的目标，并对它们采取不同的行动。自定义 AI 由 2 个选择器组成：目标 (Goals) 和对象 (Targets)。

目标 (Goals)：确定您的生物做什么，例如逃离玩家、在水中漂浮和攻击。

对象 (Targets)：确定您的生物针对谁或什么，例如玩家和其他生物。

## 机制 (Mechanics)
[机制 Wiki](/Skills/Mechanics)

机制是为您创建的生物添加有趣和独特能力的主要方式。使用机制的最基本方法是将其添加到生物的 Skills 部分以及触发器和目标选择器，但您也可以将它们添加到元技能 (MetaSkills) 中。大多数机制都有一个属性列表，可以与它们一起使用以修改它们的工作方式。

`- giveitem{i=DIAMOND;cd=10} @NearestPlayer ~onTimer:20`

## 目标选择器 (Targeters)
[目标选择器 Wiki](/Skills/Targeters)

目标选择器告诉您的机制针对谁。例如，如果您使用 giveitem (给予物品) 机制，目标选择器将决定将物品给谁。

`- giveitem{i=DIAMOND;cd=10} @NearestPlayer ~onTimer:20`

## 触发器 (Triggers)
[触发器 Wiki](/Skills/Triggers)

触发器告诉您的生物何时激活其机制和能力。触发器必须以 `~` 开头并放置在目标选择器之后。触发器只能直接放在您的生物上，如果写在元技能中则不起作用。在示例中，`~onTimer:20` 是触发器，告诉机制每 20 tick（1 秒）运行一次

`- giveitem{i=DIAMOND;cd=10} @NearestPlayer ~onTimer:20`


## 条件 (Conditions)
[条件 Wiki](/Skills/Conditions)

条件允许您限制事物的执行方式。您可以使用内联条件或在使用它们的任何地方使用 conditions 部分。


## 属性 (Attributes)
属性是您可以传递给机制/目标选择器/条件以自定义其工作方式的信息。在此示例中，`cd=10` 和 `i=DIAMOND` 是属性，告诉机制要给予的物品以及具有 10 秒的冷却时间。属性由 `;` 符号分隔，并且必须在设置的内容之前有一个 `=`。

`- giveitem{i=DIAMOND;cd=10} @NearestPlayer ~onTimer:20`

<details><summary>属性表 (Attributes Table)</summary>
在每个机制 Wiki 页面中，您都会看到一个表格，上面写有所有可用的属性（如果有）以及相关信息。
例如：

| 属性 (Attribute) | 别名 (Aliases)   | 描述 (Description)                                                          | 默认值 (Default) |
|-----------|-----------|----------------------------------------------------------------------|---------|
| attribute1| alias1, alias2| 属性作用的描述                 | 默认值 |
| attribute2| alias3    | 属性作用的描述                     | 默认值 |
| attribute3|           | 属性作用的描述                     | 默认值 |

这告诉您该机制有 3 个不同的属性：`attribute1`、`attribute2` 和 `attribute2`。每个属性都有对其作用的相关描述和一个“默认值”，如果没有明确指定，将应用该默认值。某些属性还有“别名”，它们只是您可以用​​来设置相同属性的不同名称。
</details>

<details><summary>属性继承 (Attributes Inheritance)</summary>
有时您会在属性部分看到类似这样的内容：

> 此机制继承 [Damage](/Skills/Mechanics/Damage) 机制的所有*可继承*属性

这意味着，除了 Wiki 页面本身的属性外，还会使用指定机制中的属性，除非是“不可继承的”。例如，用于示例的 Damage 机制有一个无法继承的属性 (`amount`)，而所有其他属性都被使用
</details>


## 元技能 (MetaSkills)
[元技能 Wiki](/Skills/Metaskills)

技能是 MythicMobs 的一项基本功能，它们允许您将多种机制组合成一种，使您能够创建具有多种效果和视觉效果的有趣攻击和功能。

## 物品 (Items)
[物品 Wiki](/Items/Items)

MythicMobs 能够创建基本的自定义物品，这些物品可供生物使用或给予玩家。如果您拥有 [MythicCrucible](https://mythiccraft.io/index.php?resources/crucible-custom-items-armor-furniture-blocks-more.2/) 附加插件，您可以扩展这些物品。

## 随机生成 (RandomSpawns)
[随机生成 Wiki](/Random-Spawns)

随机生成用于使您的生物自然生成在您的世界中，而无需命令或刷怪笼。您可以添加条件来决定它们何时生成。

## 刷怪笼 (Spawners)
[刷怪笼 Wiki](/Spawners)

刷怪笼可用于在设定位置定期生成生物。这些对于地下城或 RPG 地图很有用。

请注意：刷怪笼文件**不能**在服务器运行时编辑，您必须停止服务器才能编辑文件。您可以改用游戏内命令。

## 变量 (Variables)
[变量 Wiki](/Skills/Variables)

变量是一个方便的系统，用于存储信息。然后，您可以在各种其他地方使用该信息，例如机制和条件中的占位符。

## 占位符 (Placeholders)
[占位符 Wiki](/Skills/Placeholders)

占位符用于显示/获取来自实体、位置或元技能的信息。例如，`<caster.hp>` 占位符可用于获取施法实体的生命值

**[>> 步骤 2](/Guides/(Step-2)-Files-And-Directories)**