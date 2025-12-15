**难度：初学者 (Difficulty: Beginner)**

大多数生物类型都有它们自己默认的做事方式，这些都内置在 Minecraft 中，其中许多动作可以使用 [CancelEvent](/skills/mechanics/cancelevent) 机制来阻止，允许你用自定义动作替换原版动作！

一个常见的例子是使用 ~onAttack 取消 mob 的攻击，并用你自己的攻击技能替换它。

请记住，CancelEvent 要求原始机制具有 `sync=true` 通用属性，并且并非支持所有触发器，可用触发器的列表可以在 [CancelEvent](/skills/mechanics/cancelevent) 机制页面上找到。你可能还会遇到一些怪癖，例如取消死亡以创建自定义死亡事件，或取消伤害事件以创建你自己的伤害事件，而你自己的伤害事件又被取消了，从而陷入循环，因此针对这些情况的提示可以在下面找到。

# 攻击 (Attack)
这是取消 mob 攻击并创建你自己的攻击技能的示例。

在你的 mob 上，你将运行此机制：

`- skill{s=FireAttack;sync=true} @target ~onAttack`

在你的技能文件中，你将创建一个像这样的 MetaSkill：
```yaml
FireAttack:
  Skills:
  - cancelevent
  - damage{a=5}
  - ignite @target
```

对于远程 mobs，你也可以使用 onShoot 触发器，因为它们无法修改其默认射击，你可以取消它并使用诸如 [Projectile](/skills/mechanics/projectile) 或 [Shoot](/skills/mechanics/shoot) 之类的机制创建你自己的射击！

这个例子，如果应用于 skeleton，将使它发射多支箭，造成更多伤害，而不是其标准的单箭攻击。

`- skill{s=ArrowVolley;sync=true} @target ~onShoot`

```yaml
ArrowVolley:
  Skills:
  - cancelevent
  - volley{type=EGG;velocity=5;damage=10;amount=20}
```

# 伤害 (Damage)

你可以取消 mob 的伤害事件，要么是为了让 mob 无敌，要么是为了修改它承受伤害的方式。

使用这种方法使 mob 无敌非常简单，只需将其添加到你的 mobs 技能部分

`- cancelevent{sync=true} @self ~onDamaged`

你可以使用 conditions (条件) 来增加此功能，以便你的 mob 仅在特定场景下无敌，此示例将使 mob 只要玩家用钻石剑攻击它，它就是无敌的。此示例使用 [In-Line Trigger Condition (行内触发器条件)](/Skills/Inline-Conditions#conditions-triggerconditions)

`- cancelevent{sync=true} @self ~onDamaged ?~holding{m=DIAMOND_SWORD}`

下面的这个例子将取消 mob 接收到的所有伤害，并用 damage 机制替换它，这将使 mob 始终受到特定数量的伤害，而不管武器如何。由于我们取消了伤害，然后直接伤害 mob，它会陷入循环，所以我们将使用 damageTag 并检查标签是否存在，如果存在，那么伤害将不会被取消，mob 将会受伤。

`- skill{s=SelfDamage;sync=true} @self ~onDamaged`

```yaml
SelfDamage:
  Conditions:
  - damageTag{tag=SELFDAMAGE} false
  Skills:
  - cancelevent
  - damage{a=10;tag=SELFDAMAGE} @self
```

# 死亡 (Death)

你可能想要取消死亡事件，以便你可以创建具有炫酷效果的自定义死亡。我们需要使用 remove 机制来移除 mob，而不是让它因受到伤害而被移除，所以如果你取消死亡，请记住 onDeath 技能将不起作用，需要修改为包含在这里，例如给予奖励等。

`- skill{s=DeathSkill;sync=true} @self ~onDeath`

```yaml
DeathSkill:
  Skills:
  - cancelevent
  - delay 10
  - fakeexplosion @self
  - particlesphere{particle=flame;amount=200;radius=5;repeat=5;repeatinterval=5} @self
  - delay 20
  - remove @self
```
