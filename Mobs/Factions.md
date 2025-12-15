MythicMobs 包含一个非常复杂的派系系统，允许您创建彼此战斗、仅攻击玩家、帮助玩家、攻击其他派系的怪物等等！

所有这些都通过 [自定义 AI (Custom AI)](/Mobs/Custom-AI) 页面上描述的 AI 目标选择器进行控制。

派系完全区分大小写，并且是即时创建的——只需在派系字段中编造任何名称，该生物现在就属于该派系！

下面我们将详细介绍两个常见的示例，以帮助您开始。

-   **注意：请确保使用 `Despawn: true` 选项，这样如果区块卸载，您就有了一个干净的状态来工作。这一点很重要，否则您的 AI 可能无法按您预期的方式运行。**
    * 现在假设我们希望骷髅攻击其他生物，并且我们希望它使用近战攻击而不是远程攻击。请参阅下文了解我们如何实现这一目标。

```yaml
DecayingSkeleton:
  Type: skeleton
  Display: '&aa decaying skeleton'
  Health: 15
  Damage: 1
  Faction: Undead
  AIGoalSelectors:
  - clear
  - meleeattack
  AITargetSelectors:
  - clear
  - hurtbytarget
  - otherfactionmonsters
  Equipment:
  - COS_WoodSword HAND
  Options:
    FollowRange: 10
    MovementSpeed: 0.2
    PreventOtherDrops: true
```

-   现在骷髅 AI 被编程为攻击其他生物，以及任何先攻击它的生物。此外，它将使用近战攻击而不是远程攻击。

<!-- -->

        * **AIGoalSelectors** 部分现在有 **meleeattack** 目标，表示使用近战攻击。需要注意的是，您现在必须为骷髅装备一把剑，这样它才能使用近战攻击，因为装备弓（骷髅默认武器）时无法进行近战攻击。但是，对于僵尸来说，这不是必需的。
        * **AITargetSelectors** 部分现在移除了 **players** 目标，因此骷髅不会主动攻击玩家。相反，它具有 **otherfactionmonsters** 目标，告诉它应该攻击任何不在其自己派系（在本例中为 Undead）中的怪物。还有一个优先级为 1 的 **hurtbytarget** 选择器，表示如果任何其他实体先攻击骷髅（例如玩家），那么它将进行报复。这个目标选择器很常见，应该设置为较高的优先级，以免生物被利用。如果没有这个，玩家可以在骷髅不还手的情况下杀死它，这通常不是我们想要的。

-   有关所有目标和目的选择器的列表，请参阅 [生物的自定义 AI](/Mobs/Custom-AI)

<!-- -->

-   在接下来的两节中，我将为您希望在服务器上实施的两种常见场景提供一些 AI 配置示例。

示例 1：守卫攻击附近的怪物
----------------------------------------

-   在这种情况下，我们希望在城市入口处设置一些守卫，他们应该击退游荡得太近的怪物。您可以使用伪装成村民的铁傀儡来实现此功能，但它们的 AI 更难控制，并且它们具有特殊的击飞攻击，这使得它们对生物不公平，所以我们将使用 MythicMobs 的自定义 AI 以更好的方式完成同样的事情。
-   首先我们需要一个强壮的守卫生物来保护我们的城镇。让我们创建一个伪装成村民的骷髅，并给他装备一把剑。

<!-- -->

```yaml
SummonedGuard1:
  Type: skeleton
  Display: '&Ea town guard'
  Health: 500
  Damage: 5
  Equipment:
  - COS_StoneSword HAND
  Options:
    Despawn: true
    FollowRange: 5
    AlwaysShowName: false
    MovementSpeed: 0.35
    PreventOtherDrops: true
    KnockbackResistance: 1
    PreventMobKillDrops: true
  Disguise: villager
```

-   因此，如果我们将此生物绑定到大门口的刷怪笼，他将去攻击我们镇上的所有玩家，因此我们需要进行一些调整以使其变得友好。

<!-- -->

```yaml
SummonedGuard1:
  Type: skeleton
  Display: '&Ea town guard'
  Health: 500
  Damage: 5
  Equipment:
  - COS_StoneSword HAND
  Faction: Guard
  AIGoalSelectors:
  - clear
  - opendoors
  - meleeattack
  AITargetSelectors:
  - clear
  - hurtbytarget
  - otherfactionmonsters
  Options:
    Despawn: true
    FollowRange: 5
    AlwaysShowName: false
    MovementSpeed: 0.35
    PreventOtherDrops: true
    KnockbackResistance: 1
    PreventMobKillDrops: true
  Disguise: Villager
```

-   现在，该生物将以除了他自己派系之外包含怪物的其他派系为目标，并将以任何伤害他的人为目标（这将阻止我们一些不道德的玩家为了好玩而杀死我们的守卫）。他还会打开挡在他面前的任何门来到达目标。
-   所以这是问题的前半部分。接下来我们需要确保在墙外游荡的怪物会反击我们的守卫。
-   下面我们将抓取我们的 Decaying Skeleton 生物并对其进行如下配置。

<!-- -->

```yaml
DecayingSkeleton:
  Type: skeleton
  Display: '&aa decaying skeleton'
  Health: 15
  Damage: 1
  Faction: Undead
  AIGoalSelectors:
  - clear
  - meleeattack
  AITargetSelectors:
  - clear
  - hurtbytarget
  - players
  Equipment:
  - COS_RawHead HEAD
  - COS_WoodSword HAND
  Options:
    Despawn: true
    FollowRange: 10
    AlwaysShowName: false
    MovementSpeed: 0.2
    PreventOtherDrops: true
```

-   我们的 Decaying Skeleton 现在处于 Undead 派系（不同于 Guard 派系），因此他将受到守卫的攻击。此外，通过添加 **hurtbytarget** 目标选择器，如果我们的 Decaying Skeleton 与守卫交战，现在将会反击（并最终死亡）。
-   对于我们在城镇附近生成的任何其他生物，我们将要添加与上面为骷髅配置的相同的 AI 目标和选择器，确保该生物具有与守卫不同的派系。

<!-- -->

-   现在，当我们为大门口的城镇守卫设置生物刷怪笼时，他将击退怪物但忽略玩家（只要他们不打扰守卫）。
-   在这种情况下，我们可能想要设置的一些额外设置是守卫的短跟随范围（本例中为 5）和生物刷怪笼的短牵引范围。这将确保守卫不会发狂并杀死我们希望玩家能够杀死以获得经验和战利品的所有怪物。我们还想确保守卫将 **PreventMobKillDrops** 设置为 true，这样他的击杀不会为我们的玩家掉落经验/战利品。

示例 2：兽人和哥布林互相攻击
---------------------------------------------

-   所以在我们的世界里有两个派系，哥布林和兽人，他们彼此不太喜欢。我们设置了一个战场，他们处于持续的战争中，只是现在他们都使用具有默认 AI 的骷髅生物类型，并且他们没有进行太多战斗。
-   我们想使用 Mythic Mobs 自定义 AI 配置它们，以便它们在附近时互相攻击，以及任何游荡到战场上的玩家。
-   让我们创建一个兽人生物和一个哥布林生物。

<!-- -->

```yaml
OrcCenturion:
  Type: villagezombie
  Display: '&aan orc centurion'
  Health: 50
  Damage: 4
  Faction: Orcs
  AIGoalSelectors:
  - clear
  - opendoors
  - meleeattack
  AITargetSelectors:
  - clear
  - hurtbytarget
  - specificfactionmonsters Goblin
  - players
  Equipment:
  - C_DeathfistSkullcap HEAD
  - C_DeathfistTunic CHEST
  - C_DeathfistLeggings LEGS
  - C_DeathfistBoots FEET
  - COS_WoodSword HAND
  Options:
    Despawn: true
    FollowRange: 10
    AlwaysShowName: false
    MovementSpeed: 0.25
    PreventOtherDrops: true
    PreventItemPickup: true
    KnockbackResistance: 0.25
    PreventMobKillDrops: true
```
```yaml
GoblinBattlemaster:
  Type: zombie
  Display: '&aa goblin battlemaster'
  Health: 80
  Damage: 4
  Faction: Goblin
  AIGoalSelectors:
  - clear
  - opendoors
  - meleeattack
  AITargetSelectors:
  - clear
  - hurtbytarget
  - specificfactionmonsters Orcs
  - players
  Equipment:
  - COS_BronzeHead HEAD
  - COS_BronzeChest CHEST
  - COS_BronzeLegs LEGS
  - COS_BronzeFeet FEET
  - COS_WoodAxe HAND
  Skills:
  - skill{s=BashI} ~onAttack >0 0.25
  Options:
    Despawn: true
    FollowRange: 10
    AlwaysShowName: false
    MovementSpeed: 0.25
    PreventOtherDrops: true
    PreventItemPickup: true
    KnockbackResistance: 0.4    
    PreventMobKillDrops: true
```
-   这里我们配置了几点值得注意的地方。

<!-- -->

        * 首先，我们将兽人生物设置为 **Orc Faction**，将哥布林生物设置为 **Goblin Faction**。这将在逻辑上区分这两种生物类型。
        * 接下来，我们为这两个生物配置了标准的 **clear, opendoors, 和 meleeattack** 动作，这是大多数近战类型生物所通用的。
        * 最后，我们清除 AI，然后设置三个 AI 目标选择器。

            * 首先是 **hurtbytarget** 选择器，如前所述，这是一个很好的后备选项，这样生物就不会被其他生物或玩家利用，因为它们不会对那些生物或玩家进行报复。
        * 接下来是包含对立派系的 **specifictargetfaction** 选择器。将其设置为优先级 2，这样哥布林和兽人在尚未战斗时将首先以对方为目标
            * 最后是 **players** 目标选择器，如果附近没有哥布林/兽人，它会告诉生物攻击玩家。
    * 最后记得将 **PreventMobKillDrops** 设置为 true，这样交战的 NPC 派系不会为碰巧经过的玩家掉落经验/战利品。
    * 如果我们有其他哥布林或兽人生物类型，我们只需将这些 AI 配置复制并粘贴到他们的生物设置中，它们的反应应该与上面的两个生物类似。
