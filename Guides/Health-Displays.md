**难度：初学者 (Difficulty: Beginner)**

你可能想向正在与之战斗的玩家显示你的 mobs 的生命值，有几种不同的方法可以做到这一点，本指南将介绍它们！

# Boss Bars
你可以为你的 mob 创建一个 Boss Bar，并用它来显示你的 mobs 生命值，就像 Ender Dragon 或 Wither 一样。过程很简单。
```yaml
SkeletonKing:
  Type: WITHER_SKELETON
  BossBar:
    Enabled: true
    Title: '&cSkeleton King!'
    Range: 50
    Color: GREEN
    Style: SEGMENTED_12
```

# 名牌 (Nameplate)
你可以在 mob 上方的名牌中显示 mobs 生命值，你可以用许多不同的方式做到这一点，这里有 2 个例子，一个显示 mobs 生命值为数字 (15/20)，另一个有一个条形，随着 mob 失去生命值而变化。

### 数字 (Number)
你需要使用 [SetName](/skills/mechanics/setname) 机制和 [~onDamaged](/Skills/Triggers/onDamaged) 触发器。我们将使用 mobs display 选项来设置信息。我们使用 caster.hp 和 caster.mhp 占位符来获取当前 HP 和最大 HP。
```yaml
SkeletonKing:
  Type: WITHER_SKELETON
  Display: '&6Skeleton King &7(<caster.hp>/<caster.mhp>)'
  Skills:
  - setname{n=<caster.name>;delay=2} @self ~onDamaged
```
