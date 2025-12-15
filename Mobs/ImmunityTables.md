免疫列表 (Immunity Tables) 允许生物跟踪每个玩家的伤害并单独分配无伤害 Tick (NoDamageTicks)，这样生物每半秒**每个玩家**只能受到一次伤害，而不是**总共**一次。本质上，它们允许多个玩家击打一个生物，并且仍然让他们的所有伤害都登记在案。

**启用免疫列表 (Enabling Immunity Tables)**

为生物开启免疫列表很容易。只需将 `Modules.ImmunityTable: true` 添加到您的生物中，如下所示：

```yaml
BigHealthBoss:
  Type: pig_zombie
  Display: '&6Hungry Hungry Piggy Zombie'
  Health: 20000
  Modules:
    ImmunityTable: true
  Options:
    NoDamageTicks: 10
```

就是这样！

如果您决定更改 NoDamageTicks 选项，免疫列表将考虑该选项，但这不是必需的，如果未指定，将使用 Minecraft 的默认值 10。
