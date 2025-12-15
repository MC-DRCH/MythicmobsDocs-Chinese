既然你已经知道了所有的基础知识，如何使用它们以及在哪里使用它们，我们将创建我们的第一个生物 (mob)！

我们将创建一个简单的生物，一个拥有几个基本技能和物品的骷髅王 (skeleton king)。

# 生物文件 (Mob File)
`/plugins/MythicMobs/Mobs/SkeletonKing.yml`

基本的 Mob，在这里我们给我们的 mob 一个 Internal ID (内部ID), Type (类型), Display (显示名称), Health (生命值) 和 Damage (伤害)。

这个 mob 的 Internal ID 将是 `SkeletonKing`，这对每个 mob 必须是唯一的，不能与其他 mobs 相同。我们将使用它来生成 mob `/mm m spawn SkeletonKing`
```yaml
SkeletonKing:
  Type: WITHER_SKELETON
  Display: '&6Skeleton King'
  Health: 500
  Damage: 10
```

接下来，我们将向我们的 mob 添加一些选项 (options)。
- `AlwaysShowName: true` 使 mobs Display 显示在其头顶上方
- `MovementSpeed: 0.2` 改变 mob 走动的速度
- `MaxCombatDistance: 25` 改变玩家可以与 mob 战斗的方块距离
- `PreventOtherDrops: true` 阻止 mob 类型掉落其原版掉落物
```yaml
SkeletonKing:
  Type: WITHER_SKELETON
  Display: '&6Skeleton King'
  Health: 500
  Damage: 10
  Options:
    AlwaysShowName: true
    MovementSpeed: 0.2
    MaxCombatDistance: 25
    PreventOtherDrops: true
```

现在我们将添加一些装备 (Equipment)，这允许我们自定义我们的 mob 的外观以及它使用的武器。我们在这里使用的物品包括一双原版靴子，和 2 个 Mythic Items，我们将在下面的 Items File 中创建它们。
```yaml
SkeletonKing:
  Type: WITHER_SKELETON
  Display: '&6Skeleton King'
  Health: 500
  Damage: 10
  Options:
    AlwaysShowName: true
    MovementSpeed: 0.2
    MaxCombatDistance: 25
    PreventOtherDrops: true
  Equipment:
  - KingsCrown HEAD
  - IRON_BOOTS FEET
  - SkeletonKingSword HAND
```

由于我们移除了 mob 的原版掉落物，我们将添加我们自己的。我们将使用 DropTable 来处理这些掉落物，我们将在下面创建它。
```yaml
SkeletonKing:
  Type: WITHER_SKELETON
  Display: '&6Skeleton King'
  Health: 500
  Damage: 10
  Options:
    AlwaysShowName: true
    MovementSpeed: 0.2
    MaxCombatDistance: 25
    PreventOtherDrops: true
  Equipment:
  - KingsCrown HEAD
  - IRON_BOOTS FEET
  - SkeletonKingSword HAND
  Drops:
  - SkeletonKingDrops
```

最后，我们将向我们的 mob 添加一些技能 (skills) 来赋予它有趣的能力！

我们向 mob 添加了 2 个 mechanics 和 2 个 MetaSkills，MetaSkills 将在下面的技能文件中创建。前往 [Mechanics](/Skills/Mechanics), [Targeters](/Skills/Targeters) 和 [Triggers](/Skills/Triggers) 页面查看机制的作用！
```yaml
SkeletonKing:
  Type: WITHER_SKELETON
  Display: '&6Skeleton King'
  Health: 500
  Damage: 10
  Options:
    AlwaysShowName: true
    MovementSpeed: 0.2
    MaxCombatDistance: 25
    PreventOtherDrops: true
  Equipment:
  - KingsCrown HEAD
  - IRON_BOOTS FEET
  - SkeletonKingSword HAND
  Drops:
  - SkeletonKingDrops
  Skills:
  - speak{m="None may challenge the Skeleton King!";cooldown=20} @PlayersInRadius{r=40} ~onCombat 0.2
  - speak{m="Ahahahahah! Die, <trigger.name>!"} @PlayersInRadius{r=40} ~onPlayerKill
  - skill{s=SummonSkeletons} @self 0.1
  - skill{s=SmashAttack} @target 0.2
```
通过在一些机制后添加 0.2 和 0.1，我们给它们一个执行的机会，意味着它们不会 100% 发生。机会是 1 分制的，所以 0.2 是 20% 的机会。

# 技能文件 (Skills File)
`/plugins/MythicMobs/Skills/SkeletonKing.yml`

技能文件将包含我们在 Mob 文件中使用的 MetaSkills `SummonSkeletons` 和 `SmashAttack`。

### SummonSkeletons
我们的技能有一个 `SummonSkeletons` 的 internal ID，这是我们在调用技能时将使用的，我们给它一个 15 秒的 Cooldown (冷却时间)，这意味着一旦技能被执行，它在那段时间内不能再次发生。

Mechanics (机制):
- [message](/mechanics/message) 我们向 mob 周围 40 半径内的所有玩家发送消息，通知他们骷髅正在生成。我们使用了 caster.name 占位符，它将获取我们 mob 的 Display 设置，以及 &co 占位符，它将插入一个 : 因为如果直接使用会弄乱语法。
- [delay 20](/mechanics/delay) 这在消息和下一个机制之间添加了 20 ticks (1 秒) 的延迟
- [summon](/mechanics/summon) 我们正在召唤 2 个基本的 skeleton mobs，它们将随机放置在 Skeleton King 周围 5 个方块内。summon 机制支持原版 mobs（像我们使用的那样）或其他使用其 Internal ID 的 MythicMobs。
我们重复 delay 和 summon 机制，这将在 3 秒的过程中生成总共 6 个骷髅。

```yaml
SummonSkeletons:
  Cooldown: 15
  Skills:
  - message{m="<caster.name><&co> Arise, my minions!"} @PlayersInRadius{r=40}
  - delay 20
  - summon{mob=SKELETON;amount=2;radius=5} @Self
  - delay 20
  - summon{mob=SKELETON;amount=2;radius=5} @Self
  - delay 20
  - summon{mob=SKELETON;amount=2;radius=5} @Self
```
> 注意，要多次重复一个机制，你也可以使用 `repeat` 和 `repeatInterval` 通用属性
> 所以，上面的 metaskill 可以重写为
> ```yaml
> SummonSkeletons:
>   Cooldown: 15
>   Skills:
>   - message{m="<caster.name><&co> Arise, my minions!"} @PlayersInRadius{r=40}
>   - delay 20
>   - summon{mob=SKELETON;amount=2;radius=5;repeat=2;repeatInterval=20} @Self
> ```

### SmashAttack
这个技能使 mob 传送到其目标，对目标造成伤害并将他们抛向空中。

我们使用一个 condition (条件) 来确保目标在设定的距离内，如果目标太远，那么技能就不会执行。
- [TargetWithin{d=25}]() 确保目标在 mob 的 25 个方块内

Mechanics (机制):
- [message](/mechanics/message) 我们向 40 方块半径内的所有玩家显示一条警告攻击的消息
- [teleport](/mechanics/teleport) 将 mob 直接传送到目标玩家
- [sound](/mechanics/Sound) 播放源自 mob 位置的末影人传送声音
- [delay](/mechanics/delay) 将技能延迟 10 ticks
- [damage](/mechanics/damage) 直接对 mob 5 个方块内的所有玩家造成 5 点伤害，无视他们的护甲
- [throw](/mechanics/throw) 以 velocity 和 Y velocity 投掷玩家
- [fakeexplosion](/mechanics/FakeExplosion) 造成爆炸效果，不造成伤害也不破坏方块。
```yaml
SmashAttack:
  Cooldown: 8
  Conditions:
  - targetwithin{d=25}
  Skills:
  - message{cooldown=30;m="<mob.name><&co> Hahahah! I will crush you, fool!"} @PlayersInRadius{r=40}
  - teleport @target
  - sound{s=mob.endermen.portal;volume=1.0;pitch=0.5}
  - delay 10
  - damage{amount=5;ignorearmor=true} @PlayersInRadius{r=5}
  - throw{velocity=10;velocityY=5} @PlayersInRadius{r=5}
  - fakeexplosion @Self
```
# 物品文件 (Items File)
`/plugins/MythicMobs/Items/SkeletonKing.yml`

现在我们将创建我们的 mob 所需的护甲和武器物品。

首先我们将创建我们的剑。我们将给它一个 Display 和 Lore，当你将鼠标悬停在库存中的物品上时会显示这些信息，我们将给它 enchantments (附魔)。DAMAGE_ALL 附魔是 Sharpness (锋利) 的名称。我们向剑添加 attributes (属性)，给予持有者 +10 生命值和 10% 额外的移动速度。

```yaml
SkeletonKingSword:
  Id: DIAMOND_SWORD
  Display: '&3Greatsword of the Skeleton King'
  Lore:
  - '&6A powerful sword used by'
  - '&6the King of Skeletons.'
  Enchantments:
  - DAMAGE_ALL:5
  - KNOCKBACK:2
  - FIRE_ASPECT:2
  Attributes:
    MainHand:
      Health: 10
      MovementSpeed: 0.1
```

现在我们将创建我们的皇冠，就像上面的剑一样，我们给它 Display, Lore, Enchantments 和 Attributes。我们要添加 2 个 Hide flags (隐藏标记)，这将隐藏 Attributes 和 Enchants 不在物品 lore 中显示。

```yaml
KingsCrown:
  Id: GOLDEN_HELMET
  Display: '&dCrown of the King'
  Lore:
  - '&6A kingly crowl that grants'
  - '&6the wearer unwavering power!'
  Enchantments:
  - PROTECTION_ENVIRONMENTAL:2
  - PROTECTION_PROJECTILE:2
  - PROTECTION_FIRE:2
  - PROTECTION_EXPLOSIONS:2
  Hide:
  - ATTRIBUTES
  - ENCHANTS
  Attributes:
    Head:
      Health: 10
      KnockbackResistance: 10
```

# 掉落文件 (Drops File)
`/plugins/MythicMobs/DropTables/SkeletonKing.yml`

对于我们的掉落物，我们创建了 2 个掉落表，并让第一个掉落第二个。我们使用一个 condition 来确保第二个掉落表中的物品只有在 mob 在夜间死亡时才会掉落。

掉落的格式是 `<Drop Type> <Amount> <Chance>` 所以在我们的第一个掉落表中，我们要 100% 的时间掉落 1 个 SkeletonKingItemDrops 掉落表，并掉落 100 到 150 之间的随机数量的 EXP。在 SkeletonKingItemDrops 中，我们给 Crown 1% 的掉落几率，给 Sword 10% 的掉落几率。

我们使用 MinItems 和 MaxItems 来指示我们希望掉落表总共掉落多少物品，它将从列表中掉落 1 或 2 个掉落物。这不是单个物品的总量，因为金粒和钻石有物品数量范围，它们可能掉落 64 个金粒和 12 个钻石，这仍然符合 MaxItems 为 2 的情况。

```yaml
SkeletonKingDrops:
  Drops:
  - SkeletonKingItemDrops 1 1
  - experience 100-150 1
  
SkeletonKingItemDrops:
  Conditions:
  - night
  MinItems: 1
  MaxItems: 2
  Drops:
  - KingsCrown 1 0.01
  - SkeletonKingSword 0.1
  - GOLD_NUGGET 32-64 1
  - DIAMOND 1-12 0.8
```

# 测试 (Testing)
现在你已经创建了我们的自定义 mob 所需的所有文件！接下来要做的是进入游戏并使用 `/mm reload` 将 mob 及其 items 加载到服务器中，然后使用 `/mm m spawn SkeletonKing` 生成它并检查它是否工作！

# 随机生成文件 (Random Spawn File)
`/plugins/MythicMobs/RandomSpawns/SkeletonKing.yml`

现在你有了你的 mob，你可能想让它在世界中随机生成。我们可以设置一个简单的 RandomSpawns 文件来实现这一点！

RandomSpawns 使用起来相当简单，你可以在他们的 wiki 页面上找到有关创建它们的信息。

对于本指南，我们将制作一个基本的生成，使我们的 Skeleton King 在夜间生成在室外。我们将使用 REPLACE 动作，它用我们的自定义 mob 替换原版 mob 生成，并给它一个条件，使它只替换 Skeletons。

我们使用的几率是 `0.005`，这将使生成有 0.5% 的几率替换一个 skeleton，每次 skeleton 生成时。

确保将 `world` 替换为你希望 mob 生成的世界名称（或用 , 分隔的世界列表）。

```yaml
RandomSkeletonKing:
  Type: SkeletonKing
  Worlds: world
  Chance: 0.005
  Priority: 1
  Action: REPLACE
  Conditions:
  - outside true
  - night true
  - entitytype{t=SKELETON}
```

**[>> Step 4](/Guides/(Step-4)-Essential-Commands)**
