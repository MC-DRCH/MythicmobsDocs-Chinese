# 随机生成不工作 (RandomSpawns not working)

- 检查随机生成的 `Chance` (几率)：如果太低，那可能是问题所在，因此将其设置为 `1` 以检查这是否是问题。如果不是，请继续执行以下步骤，而不将其改回，直到问题解决。
- 检查世界难度：如果您尝试生成敌对生物类型，它不应该是和平模式！
- 移除 **任何限制**，例如 `biome` (生物群系) 和 `conditions` (条件)，然后看看它是否有效
- 检查是否有任何拼写错误的单词，例如：
    - 生物内部名称
    - 世界名称
- 如果删除所有条件后 RandomSpawn 开始工作，请开始逐个将它们添加回来，看看是哪一个导致了问题。如果您无法理解为什么找到的条件有问题，请通过我们的 [discord] 寻求帮助
- 如果随机生成仍然不工作，请根据随机生成的 `Action` (操作) 采取下面列出的操作继续调试

### ADD Action (添加操作)
- 确保插件的生成配置已正确设置
  - (MM 5.6.1 以下)：配置文件位于：`/MythicMobs/config.yml`
  - (MM 5.6.1 或以上)：配置文件位于：`/MythicMobs/config/config-spawning.yml`
- 确保您已在配置文件中启用 `GeneraSpawnPoints`，否则 ADD 操作将不起作用
- 确保您处于生存或冒险模式，因为其他游戏模式将不起作用
- 如果以上所有方法都失败，请通过我们的 [discord] 寻求帮助

### REPLACE Action (替换操作)
- 检查世界难度：它不应该是和平模式！
- 确保世界可以自然生成怪物（例如，通过确保 `doMobSpawning` 游戏规则设置为 `true` 以及其他类似事项）。
- 检查区域（[World Guard](https://dev.bukkit.org/projects/worldguard), [Grief Defender](https://www.spigotmc.org/resources/1-12-2-1-20-4-griefdefender-claim-plugin-grief-prevention-protection.68900/) 等）[标志 (flags)](https://worldguard.enginehub.org/en/latest/regions/flags/#mobs-fire-and-explosions) 以查看该区域是否有任何 [阻止生物生成的标志](https://worldguard.enginehub.org/en/latest/regions/flags/#mobs-fire-and-explosions)


<!-- LINKS -->
[discord]: https://www.mythiccraft.io/discord
