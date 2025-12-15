触发器 (Triggers) 用于确定技能何时激活。
触发器在您的技能 YAML 语法中用波浪号表示，并且必须是技能行中的最后一项，除了几率。

```yaml
- mechanic{option=value} @targeter ~onTrigger 0.5
```

[[_TOC_]]

## 技能触发器 (Skill Triggers)
这些触发器在生物技能中使用。

| 触发器 | 别名 | 描述 |
|---|---|---|
| [~onAttack](/Skills/Triggers/onAttack) |  | 当生物攻击时触发 |
| [~onBowHit](/Skills/Triggers/onBowHit) |  | 当生物用弓箭击中目标时触发 |
| [~onBreed](/Skills/Triggers/onBreed) |  | 当生物繁殖时触发 |
| [~onBucket](/Skills/Triggers/onBucket) |  | 当玩家用桶与生物互动时触发 |
| [~onCombat](/Skills/Triggers/onCombat) |  | 在战斗中每秒触发一次 |
| [~onCreeperCharge](/Skills/Triggers/onCreeperCharge) |  | 当苦力怕被闪电击中并充电时触发 |
| [~onDamaged](/Skills/Triggers/onDamaged) |  | 当生物受到伤害时触发 |
| [~onDeath](/Skills/Triggers/onDeath) |  | 当生物死亡时触发 |
| [~onDespawn](/Skills/Triggers/onDespawn) |  | 当生物消失时触发 |
| [~onDismounted](/Skills/Triggers/onDismounted) | ~onDismount | 当实体从生物上下来时触发 |
| [~onDropCombat](/Skills/Triggers/onDropCombat) |  | 当生物脱离战斗时触发 |
| [~onEnterCombat](/Skills/Triggers/onEnterCombat) |  | 当生物进入战斗时触发 |
| [~onExplode](/Skills/Triggers/onExplode) |  | 当生物爆炸时触发 |
| [~onChangeTarget](/Skills/Triggers/onChangeTarget) |  | 当生物改变其目标时触发 |
| [~onChangeWorld](/Skills/Triggers/onChangeWorld) |  | 当生物改变世界时触发 |
| [~onHear](/Skills/Triggers/onHear) |  | 当生物听到声音时触发 (需要 [Hearing](/Mobs/Mobs#hearing) 选项) |
| [~onInteract](/Skills/Triggers/onInteract) |  | 当玩家与生物互动（右键点击）时触发 |
| [~onLoad](/Skills/Triggers/onLoad) |  | 当生物被加载时触发 |
| [~onPlayerKill](/Skills/Triggers/onPlayerKill) |  | 当生物杀死玩家时触发 |
| [~onPrime](/Skills/Triggers/onPrime) |  | 当 TNT 或苦力怕被点燃时触发 |
| [~onProjectileHit](/Skills/Triggers/onProjectileHit) |  | 当生物的投掷物击中某物时触发 |
| [~onProjectileLand](/Skills/Triggers/onProjectileLand) |  | 当生物的投掷物落地时触发 |
| [~onReady](/Skills/Triggers/onReady) |  | 当生物准备好攻击时触发 |
| [~onShoot](/Skills/Triggers/onShoot) |  | 当生物射击投掷物时触发 |
| [~onSignal](/Skills/Triggers/onSignal) |  | 当生物收到信号时触发 |
| [~onSignal:[signal]](/Skills/Triggers/onSignal) |  | 当生物收到特定信号时触发 |
| [~onSkillDamage](/Skills/Triggers/onSkillDamage) |  | 当生物受到技能伤害时触发 |
| [~onSpawn](/Skills/Triggers/onSpawn) |  | 当生物生成时触发 |
| [~onSpawnOrLoad](/Skills/Triggers/onSpawnOrLoad) |  | 当生物生成或被加载时触发 |
| [~onTame](/Skills/Triggers/onTame) |  | 当生物被驯服时触发 |
| [~onTeleport](/Skills/Triggers/onTeleport) |  | 当生物传送时触发 |
| [~onTimer:[ticks]](/Skills/Triggers/onTimer) |  | 每隔指定 tick 数触发一次 |
| [~onTrade](/Skills/Triggers/onTrade) |  | 当玩家与村民交易时触发 |

## 物品触发器 (Item Triggers)
这些触发器在 [Artifacts](https://git.mythiccraft.io/mythiccraft/mythiccrucible) 或 [Items](/Items/Items) 配置中使用。

| 触发器 | 别名 | 描述 |
|---|---|---|
| ~onAttack |  | 当玩家持有/穿着物品攻击时触发 |
| ~onBlockBreak |  | 当玩家持有/穿着物品破坏方块时触发 |
| ~onBlockPlace |  | 当玩家持有/穿着物品放置方块时触发 |
| ~onBowHit |  | 当玩家持有/穿着物品用弓箭击中目标时触发 |
| ~onBowShoot |  | 当玩家持有/穿着物品射箭时触发 |
| ~onConsume |  | 当玩家消耗物品时触发 |
| ~onCrouch | ~onSneak | 当玩家持有/穿着物品蹲下时触发 |
| ~onDamaged |  | 当玩家持有/穿着物品受到伤害时触发 |
| ~onDeath |  | 当玩家持有/穿着物品死亡时触发 |
| ~onDrop |  | 当玩家丢弃物品时触发 |
| ~onEquip |  | 当玩家装备物品时触发 |
| ~onInteract | ~onRightClick | 当玩家持有物品右键点击时触发 |
| ~onItemBreak |  | 当物品耐久度耗尽并破碎时触发 |
| ~onLeftClick |  | 当玩家持有物品左键点击时触发 |
| ~onPickup |  | 当玩家捡起物品时触发 |
| ~onSwing |  | 当玩家持有/穿着物品挥动手臂时触发 |
| ~onTimer:[ticks] |  | 当玩家持有/穿着物品时，每隔指定 tick 数触发一次 |
| ~onUnCrouch | ~onUnSneak | 当玩家持有/穿着物品停止蹲下时触发 |
| ~onUnEquip |  | 当玩家卸下物品时触发 |
| ~onUse |  | 当玩家使用物品（如弓、三叉戟等）时触发 |

> 注意：物品触发器需要 [MythicCrucible](https://git.mythiccraft.io/mythiccraft/mythiccrucible) 附属插件才能完全发挥作用，或者至少对于高级触发器来说是这样。
