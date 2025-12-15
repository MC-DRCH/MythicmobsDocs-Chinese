**难度：初学者 (Difficulty: Beginner)**

使用一些基本的技巧，你可以使用 MythicMobs 来创建高度通用的 NPC。基本的想法是创建一个没有 AI/移动且不会消失的 mob。然后我们可以将各种机制和技能附加到我们的 NPC mob 上，例如消息、命令或你能想到的任何技能。

# 第一步 - 基本 NPC (Step 1 - Basic NPC)

第一步仅仅是制作你的 mob 文件，这可以在任何地方，对于这个例子，我们将制作一个 NPC 子文件夹。

使用下面的 mob 作为基础，我们可以制作一个简单的只会站着不动的 NPC。我们正在使用 [LibsDisguises](https://www.spigotmc.org/resources/libs-disguises-free.81/) 使 mob 看起来像一个玩家。

`plugins/MythicMobs/Mobs/NPC/Steve.yml`

```yaml
NPC_Steve:
  Type: INTERACTION
  Display: 'Steve the Guide'
  Disguise: Player <Inherit> setSkin Steve setDynamicName true
  Options:
    AlwaysShowName: true
    Despawn: persistent
```

- `NPC_Steve` 这是你将用来生成你的 NPC 的名称。/mm m spawn NPC_Steve
- `Type: INTERACTION` 你可以使用任何你喜欢的，但我们将使用一个 interaction 实体，因为它没有 AI，没有声音等。
- `Display: 'Steve the Guide'` 这是将出现在你的 NPC 头顶上的内容。
- `Disguise: Player <Inherit> setSkin Steve setDynamicName true` 这是使我们的 NPC 看起来像玩家的原因。你可以用你想使用的任何玩家的皮肤替换 "Steve"。你必须保持 setDynamicName 为 true，以便 NPC 可以使用 Display 设置。`<Inherit>`（区分大小写）占位符设置 NPC 以显示其 `Display:` 名称。关于使用自定义皮肤的更多信息 [点击这里阅读](/Mobs/Disguises)。
- `AlwaysShowName: true` 这使得名牌显示在你的 NPC 上方。
- `Despawn: persistent` 这将使你的 NPC 在重载、重启和区块卸载时保持生成状态。


# 第二步 - 添加消息和命令 (Step 2 - Adding messages and commands)

你可以使用 [Message](/Skills/mechanics/message) 和 [Command](/Skills/mechanics/command) 机制向你的 NPC 添加消息或命令。对于本指南，我们将使用 @trigger 和 onInteract，这将为右键单击 NPC 的用户显示消息或运行命令。当你测试时，确保你处于 SURVIVAL (生存) 模式，因为 creative (创造) 模式玩家无法作为目标。

### 消息 (Message)
这个例子将在玩家右键单击 NPC 时向他们发送一条消息。我们正在添加 [Universal Attribute (通用属性)](Skills/Mechanics#universal-attributes) `cd=3`，这将给点击之间 3 秒的冷却时间。
```yaml
  Skills:
  - message{m=&bWelcome to Hypixel &a<trigger.name>&b!;cd=3} @trigger ~onInteract
```

### 命令 (Commands)
这个例子将为右键单击 NPC 的玩家打开一个来自 DeluxeMenus 的菜单。
```yaml
  Skills:
  - command{c="dm open shops-blocks <trigger.name>"} @trigger ~onInteract
```

你可以向你的 NPC 添加任意数量的技能或机制，不仅仅是消息和命令。你可以运行任何机制和任何 metaskill。


# 第三步 - ModelEngine (可选) (Step 3 - ModelEngine (Optional))

如果你希望你的 NPC 使用 ModelEngine 模型，我们可以移除 disguise 行，改为使用 2 个技能将模型应用给它。我们将使用 onSpawn 和 onLoad 来确保模型即使在重启后也始终应用于 mob。

你还需要向你的模型添加一个 nametag bone (名牌骨骼) 以在其上方显示名称。你可以通过在 Blockbench 中打开你的模型并创建一个空骨骼并将其命名为 `tag_name`，然后将新编辑的模型上传到你的 Blueprints 文件夹并使用 `/meg reload` 来完成此操作。

 `plugins/MythicMobs/Mobs/NPC/Steve.yml`
```yaml
NPC_Steve:
  Type: INTERACTION
  Display: 'Steve'
  Options:
    AlwaysShowName: true
    Collidable: false
    Despawn: persistent
  Skills:
  - model{m=SteveModel;n=name;save=true} @self ~onSpawn
```

对于 model 机制，属性是
- `m=SteveModel` 这是你的模型名称所在的位置，例如我们有 `plugins/ModelEngine/Blueprints/SteveModel.bbmodel`
- `n=name` 这是我们要创建的 [nametag bone](https://git.mythiccraft.io/mythiccraft/model-engine-4/-/wikis/Modeling/Bone-Behaviors#nametag) 的名称。
- `save=true` 告诉 ModelEngine 模型应该被保留，即使跨越重启


# 第四步 - 生成 NPC (Step 4 - Spawning the NPC)

你现在可以使用 `/mm reload` 来重载修改后的文件并将你的 NPC 添加到服务器中。只需站在你想让 NPC 在的地方并使用 `/mm m spawn NPC_Steve`。

你现在拥有了一个由 MythicMobs 创建的 NPC。
