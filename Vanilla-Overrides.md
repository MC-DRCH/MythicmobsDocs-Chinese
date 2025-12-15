# 原版覆盖 (Vanilla Overrides)

您是否曾经想自定义原版生物，而不仅仅是制作新的生物？使用原版覆盖，这是可能的！

## 什么是覆盖？
原版覆盖是一种特殊类型的 MythicMob。像所有其他 MythicMobs 一样，它需要正常的生物语法，除了两个例外：

  - **[内部名称 (Internal Name)](/Mobs/Mobs#internal_name) 必须是原版生物的 [类型名称 (name of the type)](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)**
  - **生物不需要任何 [Type (类型)](/Mobs/Mobs#type) 元素**

完成此操作后，配置的生物将覆盖任何类型为原版覆盖内部名称的原版实体（例如，如果覆盖名为 `Cow`，则所有牛生物都将成为该 mythicmob）。无论生物是如何生成的，这都有效。

除此之外，在普通 mythicmob 上有效的所有内容也可以在原版覆盖中使用，因此您可以拥有例如带有伪装、自定义伤害修正或技能的覆盖！

但是请注意，并非所有生物都会成为原版覆盖：**通过繁殖其他生物生成的生物将不会成为覆盖！**

## 示例
```yaml
ZOMBIE:
  Options:
    PreventSunburn: true
```
##
```yaml
CREEPER:
  Health: 100
  Display: '&bJohn'
  Disguise: Dolphin
  Options:
    MovementSpeed: 0.5
  Skills:
  - message{m="Oh no! I have died!"} @PlayersInRadius{r=30} ~onDeath
```
##
下面显示了一个 PILLAGER 覆盖的示例，它仍然设法正确地发出不祥之兆效果，而普通的覆盖会阻止这种情况发生
```yaml
PILLAGER:
  Skills:
  - skill{s=[
    - potion{t=BAD_OMEN;l=4;d=120000} ?~haspotioneffect{t=BAD_OMEN;l=3to4}
    - potion{t=BAD_OMEN;l=3;d=120000} ?~haspotioneffect{t=BAD_OMEN;l=2}
    - potion{t=BAD_OMEN;l=2;d=120000} ?~haspotioneffect{t=BAD_OMEN;l=1}
    - potion{t=BAD_OMEN;l=1;d=120000} ?~haspotioneffect{t=BAD_OMEN;l=0}
    - potion{t=BAD_OMEN;l=0;d=120000}
    ]} @trigger ~onDeath ?~isPlayer ?wearing{m=WHITE_BANNER}

```
