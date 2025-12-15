如果您在使用某个功能时遇到问题，请查看下面是否可以找到它：通过点击相关链接，您将进入一个页面，该页面为您提供了有关如何解决问题的分步指南。如果您仍然无法解决问题，请考虑通过我们的 [discord][discord] 寻求帮助。

## 一般准则 (General Guidelines)
#### 创造模式 (Creative Mode)
无论出于什么原因，永远不要在创造模式下进行测试。它会破坏大多数事情。请在生存模式下进行测试。

#### 最大生命值 (Max Health)
Spigot 默认将生物的最大生命值限制为 2048。您可以通过将 `maxHealth` 更改为更高的数字来在 `spigot.yml` 文件中更改此限制。

#### 控制台记录死亡 (Console logs deaths)
如果您在控制台中看到诸如 "Skeletal Knight was slain by PlayerName" 之类的消息，并且不想看到这些消息，您可以前往 `/spigot.yml` 并将 `log-named-deaths` 设置为 false，然后重启您的服务器。

## 特定功能 (Specific Features)
### MythicMobs
- [随机生成 (RandomSpawns)](./RandomSpawns)

### ModelEngine
- [ModelEngine 模型消失 (ModelEngine Model Vanishes)](./ModelEngine-Model-Vanishes)

<!-- LINKS -->
[discord]: https://www.mythiccraft.io/discord
