**难度：初学者 (Difficulty: Beginner)**

你可能有一个特殊的 mob 生成，例如 boss，你想让服务器上的玩家知道它。你可以结合使用 [Message Mechanic](/skills/mechanics/message) 和 [onSpawn Trigger](/Skills/Triggers/onSpawn) 来实现这一点。

值得注意的是，这对于从位于当前未加载区块中的 Spawner 生成的 mobs 可能不起作用。

在这个基本示例中，我们只是向 [@server](/Skills/Targeters/PlayersOnServer) 发送一条消息，通知他们 mob 已经生成。

```yaml
SkeletonKing:
  Type: WITHER_SKELETON
  Display: '&6Skeleton King'
  Health: 500
  Damage: 10
  Skills:
  - message{m="&6The Skeleton King has spawned!"} @server ~onSpawn
```

这就很好用了，但你可能想让你的 mob 向玩家显示它的坐标！你可以使用 [Caster Placeholders](/Skills/Placeholders) 来实现这一点。

```yaml
SkeletonKing:
  Type: WITHER_SKELETON
  Display: '&6Skeleton King'
  Health: 500
  Damage: 10
  Skills:
  - message{m="&6The Skeleton King has spawned! You can find it at, &aX<&co>&b<caster.l.x> &aY<&co>&b<caster.l.y> &aZ<&co>&b<caster.l.x>"} @server ~onSpawn
```

我们使用了以下占位符：
- `<&co>` 这将插入一个 `:` 符号，否则会干扰语法。
- `<caster.l.x>` 这显示施法者的 X 坐标
- `<caster.l.y>` 这显示施法者的 Y 坐标
- `<caster.l.z>` 这显示施法者的 Z 坐标
