虽然 MythicMobs 可以使用大量的实体类型，但每一个都有其独特的怪癖 (quirks)，每个配置人员都需要了解这些怪癖，以便最大限度地减少它们可能造成的损害，或者总的来说，更好地使用实体。

以下是目前发现的所有怪癖的列表。更主流和明显的问题目前不包括在内，只处理那些小众的问题。如果你发现了任何其他问题，请在我们的 [Discord](https://discord.com/invite/K3tqXfT) 上告诉我们

[[_TOC_]]

## 生物组 (Mobs by Group)
### 所有僵尸 (All Zombies)
可以作为首领生成，拥有几倍于配置的生命值。

### 所有被动动物 (All passive animals)
可能会被其他实体激怒 (aggroed)。

### 所有可繁殖动物 (All breedable animals)
它们通常可以用某些物品喂养，随后尝试繁殖。
这可以通过拦截 [~onBreed](/Skills/Triggers/onBreed) 事件（然后取消它或执行其他机制）来处理，或者通过使用 [Age](/Mobs/Options#age) 选项完全阻止

### 大多数 Boss (Most bosses)
具有硬编码的 AI 或其他一些硬编码的功能。

### 被水伤害的实体 (Entities damaged by water)
受影响的实体包括 Enderman, Snowman 和 Blaze。
这些情况下的伤害类型是 `DROWNING` 类型，因此可以通过使用负值作为 [DamageModifier](/Mobs/DamageModifiers) 或使用以下技能来完全防止它
```yaml
   - cancelevent{sync=true} ~ondamaged ?damagecause{c=drowning}
```

## 特定生物 (Specific Mobs)
### ARMOR_STAND (盔甲架)
默认情况下不会被多实体目标选择器选中，必须使用 [specific filter (特定过滤器)](/Skills/Targeters#target-filters)。

### AXOLOTL (美西螈)
可以用桶装。使用 [onBucket](/Skills/Triggers/onBucket) 触发器来防御此行为

### BEE (蜜蜂)
当允许随机飞行时，它将进入放置的蜂箱并为花授粉。
没有确切的答案，除了清除它的 AI 并构建一个新的。

### BLAZE (烈焰人)
会被水、雪球等伤害。使用 [Damage Modifier](/Mobs/DamageModifiers) 来防止这种情况。

### CAT (猫)
吓跑苦力怕 (Creepers) 和幻翼 (Phantoms)

### CHICKEN (鸡)
可以下蛋并被其他动物猎杀。
对于“蛋问题”，使用 [Jockey Option](/Mobs/Options#jockey)。

### COW (牛)
可以被挤奶。

### DROWNED (溺尸)
默认情况下，如果不在水方块中，它在白天不会攻击其目标。必须设置 [custom ai](/Mobs/Custom-AI) 才能移除此行为

### ENDER_DRAGON (末影龙)
具有硬编码的 AI。

### ENDERMAN (末影人)
躲避弹射物并被水伤害。

### ENDERMITE (末影螨)
吸引末影人的仇恨。

### FOX (狐狸)
具有独特的攻击模式，可能有用但也可能有问题。

### GHAST (恶魂)
具有硬编码的 AI。
可以被火球一击必杀。

### GIANT (巨人)
具有硬编码的 AI。

### IRON_GOLEM (铁傀儡)
可以通过使用铁锭治疗，并且默认情况下吸引大多数敌对 mobs 的仇恨。

### MAGMA_CUBE (岩浆怪)
具有硬编码的 AI。

### PARROT (鹦鹉)
可以被曲奇一击必杀。

### PHANTOM (幻翼)
具有硬编码的 AI。

### PIGLIN (猪灵)
具有硬编码的仇恨优先级

### PILLAGER (掠夺者)
如果出于任何原因，掠夺者在持有充能的弩时失去了目标，那么它将冻结

### PUFFERFISH (河豚)
具有非常独特的交互和行为，可能会导致问题。

### RABBIT (兔子)
吸引其他中立 mobs 的仇恨，例如狐狸。

### SKELETON (骷髅)
吸引狼的仇恨

### SLIME (史莱姆)
具有硬编码的 AI。

### SQUID (鱿鱼)
不适用于诸如 [lunge](/skills/mechanics/lunge) 和 [throw](/skills/mechanics/throw) 之类的机制。
这也适用于 GLOW_SQUID

### VEX (恼鬼)
具有硬编码的 AI。

### WARDEN (监守者)
具有硬编码的仇恨系统。

### WITHER (凋灵)
具有硬编码的 AI。

### WOLF (狼)
可以通过使用特定物品治疗
一旦它变成 "Tamed" (驯服)，生命值会重置。
