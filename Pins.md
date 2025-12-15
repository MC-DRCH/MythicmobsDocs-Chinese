# Pins

Pins 是 MythicMobs 的一项功能，允许您创建持久的世界标记。它们可用于各种目的，例如航点、重生点或脚本位置。

### 概念
Pin 本质上是存储在文件中的位置。您可以给它们命名，并通过技能操作它们。

### 命令
- `/mm pins list`: 列出所有 Pins。
- `/mm pins create [group] [name]`: 在您的位置创建一个 Pin。
- `/mm pins move [group] [name]`: 将 Pin 移动到您的位置。
- `/mm pins remove [group] [name]`: 删除 Pin。

### 机制
- [**movepin**](/skills/mechanics/movepin): 移动 Pin。
- [**setpin**](/skills/mechanics/setpin): 设置 Pin。

### 目标选择器
- [**@Pin**](/skills/targeters/pin): 针对 Pin 的位置。

### 示例
创建一个名为 "SpawnPoint" 的 Pin，然后在生物死亡时将玩家传送到那里。

```yaml
MyMob:
  Type: ZOMBIE
  Skills:
  - teleportto{location=@Pin{group=MyGroup;name=SpawnPoint}} @trigger ~onDeath
```
