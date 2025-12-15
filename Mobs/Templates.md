模板 (Templates) 允许您创建具有共享属性和能力的生物，这些生物可以用作其他生物的“基础”，而无需重复大量的配置代码。
这允许您创建“基本”类型，然后创建使用该基本类型的许多变体。

### 模板的工作原理
模板本质上是生物（或物品），它们已将其配置注入到从它们继承的生物中。
例如，如果我们有一个名为 `BaseZombie` 的生物，我们可以通过使用 `Template: BaseZombie` 设置将 `BaseZombie` 的所有属性赋予另一个生物，如下所示：
```yaml
BaseZombie:
  Type: zombie
  Display: '&aZombie'
  Health: 100
  Damage: 10
  Options:
    MovementSpeed: 0.3
  Drops:
  - gold_nugget 1 1

FasterZombie:
  Template: BaseZombie
  Options:
    MovementSpeed: 0.4
```

这将创建一个名为 `FasterZombie` 的生物，它具有与 `BaseZombie` 完全相同的属性（100 生命值，10 伤害等），除了它的移动速度将被覆盖为 0.4。

### 排除元素
对于 AI 目标选择器 (AIGoalsSelector) 和 AI 目标选择器 (AITargetSelectors) 元素的行为，必须加以说明，因为仅仅说它们是“合并的”有点过于简化。事实上，生物的选择器被添加到模板的选择器的**末尾**。因此，例如，如果模板具有 `clear`、`meleeattack` AI 目标，而生物具有 `randomstroll` AI 目标，则最终的生物将有效地具有 `clear`、`meleeattack`、`randomstroll` 作为其 AI 目标。
如果希望重置模板中的选择器，可以使用 [`Exclude`](#excluding-elements) 元素或使用 `clear` 选择器，因为这将“删除”之前的所有选择器。

### 排除元素 (Excluding Elements)
可以使用以下语法阻止生物从其模板继承不需要的元素
```yaml
  Exclude:
  - Element1
  - Element2
  - {...}
```

因此，例如，如果我们希望一个生物不继承装备、AI 目标选择器和技能，我们将使用

```yaml
ExampleMob:
  Template: MobTemplate
  Exclude:
  - Equipment
  - AITargetSelectors
  - Skills
```
现在，该生物将不会继承指定的元素。

## 链式模板 (Chained Templates)
但是为什么要止步于一个模板呢？毕竟，模板也可以有模板！让我们重新审视之前的示例，但这次将其拆分得更细一些

```yaml
MonsterFaction_Base:
  Type: ZOMBIE
  Faction: Monster
  Drops:
  - exp 10-15 1
  Options:
    AlwaysShowName: true
    PreventOtherDrops: true
    PreventRandomEquipment: true
    PreventSunburn: true
    PreventItemPickup: true
    PreventJockeyMounts: true
    PreventTransformation: true
  DamageModifiers:
  - PROJECTILE 0.75
  - ENTITY_ATTACK 0.75
  KillMessages:
  - '<target.name> was killed by a <caster.name>'
```

```yaml
MonsterFaction_MeleeEntity:
  Template: MonsterFaction_Base
  Equipment:
  - Iron_Helmet HEAD
  - Iron_Chestplate CHEST
  - Iron_Leggings LEGS
  - Iron_Boots FEET
  - Shield OFFHAND
  AITargetSelectors:
  - clear
  - attacker
  - players
  AIGoalSelectors:
  - clear
  - meleeattack
  - randomstroll
  Skills:
  - skill{s=SelectRandomWeapon} @self ~onSpawn

```

```yaml
ZombieBrute:
  Template: MonsterFaction_MeleeEntity
  Display: "&2Zombie Brute &7[Lv. <caster.level>]&r"
  Health: 30
  Damage: 5
  Drops:
  - rotten_flesh 1-2 1
  - ZombieBrute_Hearth 1 0.01
  DamageModifiers:
  - PROJECTILE 1.15
  KillMessages:
  - '<target.name> was reduced to paste by a <caster.name>'
  - 'Despite his best efforts, <target.name> could not prevail against a <caster.name>'
  Skills:
  - skill{s=ZombieBrute_Bash} @target ~onTimer:60 0.4 ?targetwithin{d=10}
  - skill{s=CallZombies} @EIR ~onTimer:180 0.6
```

通过这种方式，我们创建了一个新生物 `MonsterFaction_MeleeEntity`，它使用 `MonsterFaction_Base` 作为模板。

当 `ZombieBrute` 使用 `MonsterFaction_MeleeEntity` 作为模板时，它不仅继承了 `MonsterFaction_MeleeEntity` 的元素，还继承了 `MonsterFaction_MeleeEntity` 本身继承的所有元素。

```mermaid
flowchart TD
    A[MonsterFaction_Base] -->|Is Inherited by| B[MonsterFaction_MeleeEntity] -->|Is Inherited by| C[ZombieBrute]
```

## 多重模板 (Multi Templates)
到目前为止，我们已经展示了如何在生物内部使用单个模板，但生物可以同时使用多个模板。

只需使用模板列表作为 Template 参数，我们就可以使生物**从列表中最左边的到最右边的**依次继承一个模板。简单来说，通过制作模板列表，就像我们将多个模板链接在一起，从最左边的开始，到最右边的结束。

让我们看一个例子来弄清楚：
```yaml
DiamondArmorSet:
  Type: ZOMBIE
  Equip:
  - Diamond_Helmet HEAD
  - Diamond_Chestplate CHEST
  - Diamond_Leggings LEGS
  - Diamond_Boots FEET
```
这个生物本身并没有什么特别之处，它唯一的特点是装备了一套钻石盔甲。但是如果我们像这样使用它：

```yaml
ZombieBrute:
  Template: MonsterFaction_MeleeEntity, DiamondArmorSet
  Display: "&2Zombie Brute &7[Lv. <caster.level>]&r"
  Health: 30
  Damage: 5
  Drops:
  - rotten_flesh 1-2 1
  - ZombieBrute_Hearth 1 0.01
  DamageModifiers:
  - PROJECTILE 1.15
  KillMessages:
  - '<target.name> was reduced to paste by a <caster.name>'
  - 'Despite his best efforts, <target.name> could not prevail against a <caster.name>'
  Skills:
  - skill{s=ZombieBrute_Bash} @target ~onTimer:60 0.4 ?targetwithin{d=10}
  - skill{s=CallZombies} @EIR ~onTimer:180 0.6
```

那么我们要亲爱的 `ZombieBrute` 现在生成时将穿戴一套闪亮的新钻石盔甲，因为 `DiamondArmorSet` 模板覆盖了 `MonsterFaction_MeleeEntity` 中存在的一些装备。

```mermaid
flowchart TD
    A[MonsterFaction_Base] -->|Is Inherited by| B[MonsterFaction_MeleeEntity] --->|Is Inherited by| C[ZombieBrute]
    D[DiamondArmorSet]  --> |Is Inherited by| C[ZombieBrute]
```

##

## 物品模板 (Item Templates)
[物品](/Items/Items#template) 可以像生物一样使用模板，同时引用其他物品！
```yaml
MyItem:
  Template: MyOtherItem
```
```yaml
MyOtherItem:
  Template: YetAnotherItem, AndAnotherOne
```
