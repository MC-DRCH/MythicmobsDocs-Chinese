DamageModifiers 属性允许您修改 Mythic Mob 受到不同伤害源伤害的方式。

您可以使它们免疫溺水、闪电或火焰。您可以使它们对远程攻击具有抗性，或者对近战攻击具有弱点。

## 伤害类型 (Damage Types)
| 伤害类型 | 描述 |
|---|---|
| BLOCK_EXPLOSION | 受到方块爆炸的伤害（TNT、床等） |
| CONTACT | 接触方块造成的伤害（仙人掌、浆果丛） |
| CRAMMING | 由于过多实体被挤在狭小空间中而造成的伤害 |
| CUSTOM | 自定义伤害源 |
| DRAGON_BREATH | 被末影龙的龙息击中造成的伤害 |
| DROWNING | 水下空气耗尽造成的伤害 |
| DRYOUT | 在水外太久造成的伤害（仅限守卫者/海豚/鱼） |
| ENTITY_ATTACK | 被其他实体近战攻击造成的伤害 |
| ENTITY_EXPLOSION | 实体爆炸造成的伤害（苦力怕、TNT 矿车等） |
| ENTITY_SWEEP_ATTACK | 扫荡攻击造成的伤害 |
| FALL | 坠落造成的伤害 |
| FALLING_BLOCK | 被下落方块击中造成的伤害 |
| FIRE | 站在火中造成的伤害 |
| FIRE_TICK | 持续燃烧造成的伤害 |
| FLY_INTO_WALL | 动能伤害（使用鞘翅飞入墙壁） |
| FREEZE | 冻结造成的伤害（细雪） |
| HOT_FLOOR | 站在热方块上造成的伤害（岩浆块） |
| LAVA | 在熔岩中造成的伤害 |
| LIGHTNING | 被闪电击中造成的伤害 |
| MAGIC | 被伤害药水或法术击中造成的伤害 |
| MELTING | 雪人融化造成的伤害 |
| POISON | 持续中毒效果造成的伤害 |
| PROJECTILE | 被投掷物攻击造成的伤害 |
| SONIC_BOOM | 被监守者 (Warden) 的声波攻击造成的伤害 |
| STARVATION | 饥饿条为空导致的饥饿伤害 |
| SUFFOCATION | 窒息在方块中造成的伤害 |
| SUICIDE | 自杀造成的伤害 |
| THORNS | 荆棘附魔反击造成的伤害 |
| VOID | 掉入虚空造成的伤害 |
| WITHER | 凋零药水效果造成的伤害 |
| WORLD_BORDER | 世界边界造成的伤害 |

<!--
这些选项是通过脚本自动生成的。请勿直接编辑它们。
-->

## 示例 (Examples)

注意：修正值为 1 将导致生物从该来源受到正常伤害。大于 1 的数字将使其受到的伤害乘以该数量。小于 1 的数字将使其受到的伤害减少该数量。0 将使生物对该伤害源免疫。
负值将导致生物从该类型的伤害中恢复生命值。请注意，如果生物天生免疫该伤害，则此方法无效，例如：铁傀儡免疫 FALL（坠落），烈焰人免疫 FIRE（火焰）、FIRE_TICK（燃烧）或 LAVA（熔岩）等。

在第一个示例中，我们的装甲僵尸只是一个基本的 MythicMob，没有添加任何内容。

```yaml
ArmoredZombie:
  Mobtype: zombie
  Display: '&aArmored Zombie'
  Health: 40
  Damage: 6
```

但是，如果我们给它添加 DamageModifiers 属性，我们就可以开始调整它的弱点和抗性。在这个例子中，我们将使近战和投掷物攻击只对我们的装甲僵尸造成正常伤害的 75%。

```yaml
ArmoredZombie:
  Mobtype: zombie
  Display: '&aArmored Zombie'
  Health: 40
  Damage: 6
  DamageModifiers:
  - ENTITY_ATTACK 0.75
  - PROJECTILE 0.75
```

好了，现在我们有了一个抗伤害的僵尸。它受到的任何近战和投掷物伤害都会减少 25%（包括来自玩家和其他生物的伤害），但现在它看起来有点过于强大，所以，让我们给它一个弱点来平衡一下。

```yaml
ArmoredZombie:
  Mobtype: zombie
  Display: '&aArmored Zombie'
  Health: 40
  Damage: 6
  DamageModifiers:
  - ENTITY_ATTACK 0.75
  - PROJECTILE 0.75
  - MAGIC 1.25
```

我们的小装甲僵尸仍然很好地防御投掷物和近战攻击，但我们给了它一个对魔法（喷溅治疗药水）的弱点作为补偿。


我们的第二个例子是一个火元素，这种生物不仅不会受到燃烧伤害，而且站在火中时还会恢复生命值，在熔岩中时恢复的生命值更多。注意：这**不适用**于下界生物，因为它们根本不受火焰伤害，从而阻止了修改它们的火焰和熔岩伤害。

```yaml
FireElemental:
  Mobtype: zombie
  Display: '&cFire Elemental'
  Health: 20
  DamageModifiers:
  - FIRE -1
  - LAVA -4
  - FIRE_TICK 0
```