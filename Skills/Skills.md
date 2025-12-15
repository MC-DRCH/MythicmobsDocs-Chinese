技能是 MythicMobs 的一项完整功能。
所有生物（以及物品，如果您有 [Crucible] 附属插件）都可以拥有各种类型的技能，这些技能可以在不同的情况下以不同的条件触发。
一旦您习惯了，MythicMob 技能系统就非常直观，可用于创建从简单的生物到极其复杂的 Boss 的任何东西。

技能由几个不同的部分组成：

-   [机制 (Mechanics)][Mechanics]
-   [目标选择器 (Targeters)][Targeters]
-   [触发器 (Triggers)][Triggers]
-   [条件 (Conditions)][Conditions]


# 入门指南

那么，什么构成了技能呢？

技能由 [技能机制 (skill mechanics)][Mechanics] 或“基础技能”组成，它们本身是 MythicMobs 自带的简单基础技能。每个技能机制都在生物的 **Skills** 部分调用。让我们看一个示例，看看它是什么样子的：

```yaml
FieryZombie:
  Type: ZOMBIE
  Display: 'Fiery Zombie'
  Health: 50
  Skills:
  - mechanic1
  - skill{skill=Skill1}
  - skill{s=Skill2}
  - skill:Skill3
  - etc
```

每个技能机制都像上面的列表一样分配给生物。但是真正的机制是什么样子的呢？这是一个真实的例子：
```yaml
FieryZombie:
  Type: ZOMBIE
  Display: 'Fiery Zombie'
  Health: 50
  Skills:
  - ignite{ticks=100} @target ~onAttack <50% 0.5
```

哎呀！这都是什么意思？让我们看看这个技能是由什么组成的：

```yaml
Skills:
- mechanic{argument=value} @[targeter] ~on[trigger] [health_modifier] [chance]
```

这可能看起来仍然很吓人，但每个部分本身都很简单，有些甚至是可选的。让我们分别细分每个部分！


## 机制 (Mechanics)

技能的第一个也是最重要的部分是机制。这是您想要发生的事情，是您正在执行的基础技能。它可能是造成伤害，或者点燃某物，或者发出闪电。[有很多不同的机制][Mechanics]可供您使用，但它们主要由两种类型组成：针对实体的机制和针对位置的机制。有些可以同时针对两者，或者都不针对。

大多数机制也有参数。这些参数直接位于机制名称之后，并用花括号 {} 包围。每个参数用分号 (;) 分隔。每个机制都有自己的参数，所有这些参数都可以在 [机制 (Mechanics)][Mechanics] wiki 页面上找到。

```yaml
Skills:
- mechanic{option1=value;option2=value;option2=value;...}
```

如果您愿意，您也可以扩展语法使其更易读，但保持正确的缩进非常重要，否则 YAML 会出错。下面是我个人推荐的格式，既清晰又整洁。

```yaml
Skills:
- mechanic{option=value;
           option=value;
           option=value}
```

设置机制就像确定您要使用的机制并插入您想要的选项一样简单。大多数选项都有默认值，并且是可选的。因此，如果您想让某人着火 5 秒，您可以使用 ignite 机制并将 "ticks" 选项设置为 100（1 秒有 20 ticks）：

```yaml
Skills:
- ignite{ticks=100}
```


## 目标选择器 (Targeters)

目标选择器是实现技能的另一个核心部分。目标选择器是“您希望技能针对的目标”。有多种类型的目标选择器，大多数可以归类为针对“实体”或“位置”。为您想要做的事情选择正确的目标选择器很重要。[这里是所有目标选择器的列表][Here is a list of all the targeters]。

目标选择器直接位于技能行的机制之后，并始终以 @ 符号为前缀。有些也可以有自己的选项，这些选项也位于目标选择器之后的花括号中。

```yaml
    Skills:
    - mechanic{option=value} @targeter{option1=value;option2=value;...}
```

回到前面的例子，假设您想让它点燃生物的目标。您只需这样做...

```yaml
Skills:
- ignite{ticks=100} @target
```

或者也许您想让附近的所有玩家着火。假设在 5 个方块半径内...

```yaml
Skills:
- ignite{ticks=100} @PlayersInRadius{radius=5}
```

本质上，目标选择器就是您希望机制击中的对象。


## 触发器 (Triggers)

触发器也是技能中非常重要的部分。触发器决定“什么导致此技能发生”。

触发器直接位于目标选择器之后，通常以 **~on** 开头，后跟触发器名称。

```yaml
Skills:
- mechanic{option=value} @targeter{option=value} ~onTrigger
```

回到前面的例子，假设您希望此触发器在生物攻击其目标时触发，因此其近战攻击也会施加火焰。

```yaml
Skills:
- ignite{ticks=100} @target ~onAttack
```

某些目标选择器也与某些触发器协同工作。例如，@Trigger 目标选择器针对触发技能的任何实体。在下面的示例中，右键单击生物（与生物交互）的玩家将被点燃，因为他们是 @Trigger。

```yaml
Skills:
- ignite{ticks=100} @Trigger ~onInteract
```

**注意：物品有一套不同的触发器。[点击这里查看哪些触发器适用于 Crucible][Click here to see which triggers work with Crucible]。**


## 生命值修正 (Health Modifiers)

生命值修正是一种特殊类型的条件，位于触发器之后。这些允许您轻松设置技能执行的生命值范围，并且完全是可选添加的。生命值修正有几种简单的形式。这是一些示例：

-   **=90%** - 技能仅在生物生命值低于 90% 时触发。请注意，使用此修饰符将导致技能仅触发一次。
-   **&lt;50%** - 技能仅在生物生命值低于 50% 时触发。
-   **=30%-50%** - 技能仅在生物生命值介于 30% 和 50% 之间时触发。
-   **&lt;2000** - 技能仅在生物生命值低于 2000 时触发。
-   **&gt;500** - 技能仅在生物生命值高于 500 时触发。

生命值修正直接位于触发器之后，并以 **=**、**&lt;** 或 **&gt;** 为前缀，具体取决于您要使用的范围。

```yaml
Skills:
- mechanic{option=value} @targeter{options=value} ~onTrigger =/</> HealthModifier
```

回到前面的例子，假设您希望技能仅在生物生命值低于 50% 时起作用：

```yaml
Skills:
- ignite{ticks=100} @target ~onAttack <50%
```

## 几率 (Chance)

几率是您可以添加到技能行的另一个简单且可选的条件。几率始终是您放在技能行上的最后一项，是一个简单的小数，其中 1.0 是 100%，0.5 是 50%，0 是 0%。

总结这个例子，假设您希望此触发器仅在生命值低于 50% 时在 50% 的近战攻击中触发：

```yaml
Skills:
- ignite{ticks=100} @target ~onAttack <50% 0.5
```

# 总结

如您所见，虽然原始技能看起来很吓人，但将其分解成各个部分会使事情变得简单得多。

一旦您掌握了使用单个基础技能的窍门，就可以使用元技能 (Meta-Skills) 将它们组合成更复杂的技能。这将在以后的文章中介绍。

  [Crucible]: https://git.mythiccraft.io/mythiccraft/mythiccrucible
  [Mechanics]: /Skills/Mechanics/
  [Targeters]: /Skills/Targeters/
  [Triggers]: /Skills/Triggers/
  [Conditions]: /Skills/conditions/
  [Here is a list of all the targeters]: /Skills/Targeters/
  [Click here to see which triggers work with Crucible]: https://git.mythiccraft.io/mythiccraft/mythiccrucible/-/wikis/Skills/Triggers

# 速查表
![image](uploads/ebf67740e7bc604db56a95cf62397030/image.png)
> 您可以使用由 [ShenKuro](https://discord.com/users/695202854134218763) 制作的这个很棒的图解
