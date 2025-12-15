**力量等级 (Power Level)**

技能力量 (Skill Power) 是所有技能都可用的属性，可增加技能的效力。在生物配置中设置的基础属性不会受到力量等级的影响。它主要用作随着生物等级增加技能力量的一种方式，并且只能使用 [等级修正 (Level Modifiers)](/Mobs/Levels) 来应用。某些机制具有可以乘以力量等级的特定属性。

未来的版本将允许您在其上定义缩放因子。在当前版本中，除了 [Projectile (投掷物)](/skills/mechanics/projectile) 和 [Missile (导弹)](/skills/mechanics/missile) 机制外，在使用机制时无法关闭力量等级的影响。如果您不想利用力量等级，只需不要在等级修正中使用它们即可。

受力量等级影响的机制 + 公式：

| 机制 (Mechanic) | 属性 (Attribute) | 力量等级效果 (Power Levels Effect) |
| ------------- | ----------| ----------------------------------------------------- |
| [basedamage (基础伤害)](/skills/mechanics/basedamage) | {multiplier=M} | damage = M * power |
| [consume (消耗)](/skills/mechanics/consume) | {damage=D} | damage = D * power |
| [consume (消耗)](/skills/mechanics/consume) | {heal=H} | heal = H * power |
| [damage (伤害)](/skills/mechanics/damage) | {amount=A} | damage = A * power |
| [leap (跳跃)](/skills/mechanics/leap) | {velocity=V} | velocity = V * ( 1 + power * 0.1 ) |
| [projectile (投掷物)](/skills/mechanics/projectile) | {velocity=V} | velocity = V * power |
| [projectile (投掷物)](/skills/mechanics/projectile) | {maxrange=MR} | maxrange = MR * power |
| [missile (导弹)](/skills/mechanics/missile) | {velocity=V} | velocity = V * power |
| [missile (导弹)](/skills/mechanics/missile) | {maxrange=MR} | maxrange = MR * power |

**示例**
```
ThornySkeleton:
  Type: SKELETON
  Health: 20
  LevelModifiers:
    Health: 10
    Power: 1
  Skills:
  - damage{amount=5} @trigger ~onDamaged
```
在这个例子中，一个 2 级的 ThornySkeleton 的力量为 2（基础为 1，+1 来自其等级修正），因此它的技能将造成 10 点伤害，因为伤害量属性乘以了它的力量。\
一个 3 级的 ThornySkeleton 由于有 3 点力量将造成 15 点伤害，依此类推。
