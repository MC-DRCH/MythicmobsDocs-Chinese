MythicMobs 拥有一个功能齐全的自定义刷怪笼系统，非常适合角色扮演游戏、地下城或任何您需要从世界中的方块生成生物的地方。

## 刷怪笼命令 (Spawner Commands)

所有刷怪笼都通过游戏内命令进行管理。您可以[在这里找到命令列表](/Commands-and-Permissions#spawner-commands)。

## 刷怪笼选项 (Spawner Options)

| 选项 | 描述 | 命令 | 默认值 |
|---|---|---|---|
|**group: &lt;string&gt;**|设置生成的组名称。对于较大的配置，例如，如果您正在填充地下城，您可以将所有刷怪笼分组，然后同时更改所有刷怪笼的设置。|/mm s set g:\<group\> \<setting\> \<value\>|N/A|
|**X: / Y: / Z:**|刷怪笼的坐标||创建位置|
|**radius: &lt;number&gt;**|这是刷怪笼周围生物可以生成的半径。| /mm s set \<name\> radius \<radius\>|0|
|**radiusY: &lt;number&gt;**|这是刷怪笼周围生物可以生成的垂直半径|/mm s set \<name\> radiusy \<radius\>|0|
|**usetimer: &lt;true/false&gt;**|刷怪笼是否按计时器激活。|/mm s set \<name\> usetimer <true/false>|True|
|**maxmobs: &lt;number&gt;**|这是此刷怪笼可以在世界中生成并存在的最大生物数量。**必须等于或大于 mobsperspawn**|/mm s set \<name\> maxmobs \<amount\>|1|
|**moblevel: &lt;number&gt;**|这是应该从此刷怪笼生成的生物的等级。生物必须具有等级配置才能正常工作。|/mm s set \<name\> moblevel \<level\>|1|
|**mobsperspawn: &lt;number&gt;**|这是刷怪笼每次生成生物时生成的生物数量。|/mm s set <name> mobsperspawn \<amount\>|1|
|**cooldown: &lt;number&gt;**|这是刷怪笼在生成一个生物之后等待下一个生物生成的时间量（以秒为单位）。|/mm s set <name> cooldown <time>|0|
|**cooldowntimer: &lt;number&gt;**|此选项由刷怪笼自动设置。用于在服务器重启期间桥接冷却时间。|*不需要任何用户设置*||
|**warmup: &lt;number&gt;**|刷怪笼开始冷却之前的时间量（以秒为单位）。热身在激活时开始，如果达到 maxmobs 且生物死亡，则开始。|/mm s set <name> warmup <duration>|0|
|**warmuptimer: &lt;number&gt;**|此选项由刷怪笼自动设置，用于在服务器重启期间桥接热身。|*不需要任何用户设置*。||
|**checkforplayers: &lt;true/false&gt;**|玩家是否必须靠近刷怪笼才能使其“激活”||true (推荐用于性能)|
|**activationrange: &lt;number&gt;**|玩家必须在多大半径内才能激活刷怪笼。||40 blocks|
|**leashrange: &lt;number&gt;**|这是生物在被传送回其刷怪笼之前可以从其生成位置移动的最大距离。|/mm s set \<name\> leashrange \<distance\>|-1(none)|
|**healonleash: &lt;true/false&gt;**|生物被牵引回其刷怪笼时是否应恢复满生命值|/mm s set \<name\> healonleash <true/false>|false|
|**resetthreatonleash: &lt;true/false&gt;**|当生物传送回其刷怪笼时重置仇恨列表（如果已启用）。||false|
|**showflames: &lt;true/false&gt;**|将此设置为 true 以在刷怪笼周围显示火焰。|/mm s set \<name\> showflames <true/false>|false|
|**breakable: &lt;true/false&gt;**|确定刷怪笼是否可以被放置在其上的方块破坏||false|
|**conditions:**|刷怪笼激活所需满足的条件。|/mm s addcondition \<name\> \<condition\> \<action\>|None|
| **SpawnConditions**| 尝试生成生物的位置必须满足的条件 |      | None |
|**activemobs: &lt;number&gt;**|用于跟踪连接到（由其生成）刷怪笼的生物。|*不需要任何用户设置*。||

**关于生成时间的说明:** ```Timing: warmup-> mob spawns-> cooldown-> mob spawns*>```
