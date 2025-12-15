自定义击杀信息 (Kill Messages) 允许您在生物杀死玩家时自定义发送给玩家的聊天信息。

您可以根据需要添加任意数量的自定义信息。MythicMobs 会随机选择一条来显示。如果不想在生物杀死玩家时显示任何信息，请将列表留空。

要添加自定义击杀信息，只需将 `KillMessages` 字段添加到您的生物中。

该字段中的每行代表一条潜在的信息。您可以使用颜色代码、变量，如果您的信息需要，还可以使用引号。

示例：
```yaml
SpecialZombie:
  Type: zombie
  Display: '&aSpecial Zombie'
  Health: 200
  Damage: 10
  KillMessages:
  - '<target.name> was killed by a Special Zombie'
  - '<target.name> thought he could take on a Special Zombie'
  - 'A Special Zombie has killed <target.name>'
```
```yaml
AnotherZombie:
  Type: zombie
  KillMessages:
  - '<target.name> was completely annihilated by <caster.name>!'
```
```yaml
SilentKiller:
  Type: zombie
  KillMessages: []
```
`SilentKiller` 不会广播任何死亡信息。
