## 命令

Mythic Mobs 拥有简单的命令结构，可以通过输入 **/mythicmobs** 访问。输入该命令将显示包含所有可用命令的菜单，每一级命令都会提供菜单或有关您可以执行的操作的信息。所有被 [] 包围的命令参数都是必需的，而 &lt;&gt; 包围的参数是可选的。

## 标志 (Flags)
某些命令可以在其第一个参数之前设置一组标志，从而改变命令的行为。

| 标志 | 描述            | 受影响的命令                      | 示例                       |
| ---- | -----------------------|--------------------------------------- | ----------------------------- |
| -s                                                                                                              | 静默命令，不会给出任何聊天反馈                                                                                                              | `mm mobs spawn`<br>`mm item give`<br>`mm test cast`<br>`mm test mechanic`                                                                                                             |`/mm test cast -s [metaskill]`                                                                                                              |
| -p <玩家名>                                                                                                              | 使用此标志使命令在给定玩家处执行                                                                                                              | `mm mobs spawn`<br>`mm spawners create`<br>`mm spawners move`                                                                                                             |`/mm m s -p <player> [mobname]`                                                                                                              |
| -t                                                                                                              | 在目标位置执行命令                                                                                                              | `mm mobs spawn`                                                                                                             |`/mm m s -t [mobname]`                                                                                                              |
| -n                                                                                                             | 伪造生物为自然生成 (`NATURAL` 生成原因，而不是 `COMMAND`)                                                                                                              | `mm mobs spawn`                                                                                                            |`/mm m s -n [mobname]`                                                                                                              |
| -p                                                                                                              | 是否该命令也应该杀死持久性 (persistent) 生物                                                                                                              | `mm mobs killall`                                                                                                              | `/mm m killall -p`                                                                                                              |
| -f                                                                                                              | 杀死所有匹配指定派系的生物                                                                                                              | `mm mobs kill`                                                                                                             |`/mm m kill -f [factionname]`                                                                                                              |
| -d                                                                                                              | 如果库存已满，物品是否应该掉落在地上                                                                                                              | `mm item give`                                                                                                              | `/mm i give -d [itemname]`                                                                                                              |

<!--
As a general note, a command can be made **silent** by using the **`-s`** flag before the first argument. A silent command will not give any chat feedback.
-->

## 通用命令

-    **/mm** (别名: **/mythicmobs**) *插件的基础命令。显示所有其他命令。*
-    **/mm debug [level]** (别名: **/mm d [level]** *设置插件的调试级别。0 = 关闭。*
-    **/mm debugmode [true/false]** *启用调试模式，这将禁用随机生成器、生物刷怪笼和其他使调试变得困难的随机事物。*
-    **/mm reload** (别名: **/mm r**)  *重载插件。*
-    **/mm save** *强制保存所有活动的生物和刷怪笼。*
-    **/mm version** *显示 MythicMobs 版本。*

物品命令 (Item Commands)
-------------

-    **/mm items** (别名: **/mm i**)  *所有物品相关命令的基础。*
-    **/mm items get [item_name] &lt;amount&gt;** *给自己一个配置好的生物装备中的物品。*
-    **/mm items give [player] [item_name] &lt;amount&gt;**  *给玩家一个配置好的生物装备中的物品。*
-    **/mm items give -s [player] [item_name] &lt;amount&gt;**  *静默地给玩家一个配置好的生物装备中的物品。*
-    **/mm items give -d [player] [item_name] &lt;amount&gt;**  *给玩家一个配置好的生物装备中的物品，如果库存满了，多余的物品会掉落在地上。*
-    **/mm items list** * *列出所有配置好的生物装备。*
-    **/mm item import &lt;itemName&gt; [fileName]** * *将手持物品导入 Items 文件夹。（文件名默认为 &lt;itemName&gt;.yml）*
-    **/mm items browse** *打开一个 GUI，显示所有已加载的 Mythic 物品。* (仅限高级版)

生物命令 (Mob Commands)
------------

-    **/mm mobs** (别名: **/mm m**) *所有生物相关命令的基础。*
-    **/mm mobs info [mob_name]** *显示有关 Mythic Mob 的大量信息。*
-    **/mm mobs list** *显示已加载到服务器的生物列表。*
-    **/mm mobs listactive** *显示当前生成的生物列表以及每种生物的数量。*
-    **/mm mobs kill [mob_name]** *移除所有具有提供名称的 Mythic Mobs。*
-    **/mm mobs kill -f [faction]** *移除所有具有提供派系的 Mythic Mobs。*
-    **/mm mobs killall** *移除所有活动的 Mythic Mobs。*
-    **/mm mobs killall -p** *移除所有持久性 (persistent) Mythic Mobs。*
-    **/mm mobs spawn [mob_name]:&lt;level&gt; &lt;amount&gt; &lt;world,x,y,z,yaw,pitch&gt;** *生成具有提供名称的生物。*
-    **/mm mobs spawn -s [mob_name]:&lt;level&gt; &lt;amount&gt; &lt;world,x,y,z,yaw,pitch&gt;** *静默生成生物 - 无控制台文本。*
-    **/mm mobs stats** *显示有关服务器上加载了多少生物的有用信息。（数量）*

生物蛋命令 (Mob Egg Commands)
----------------

-    **/mm egg** (别名: **/mm e**) *所有蛋相关命令的基础。*
-    **/mm egg get [mob_name] &lt;amount&gt;** *给自己指定 Mythic Mob 的生物蛋。*
-    **/mm egg give [player] [mob_name] &lt;amount&gt;** *给玩家指定 Mythic Mob 的生物蛋。*

刷怪笼命令 (Spawner Commands)
----------------

-   生物刷怪笼可以使用特殊的过滤器和通配符在大多数命令中代替刷怪笼名称，以便在多个刷怪笼上运行命令。
-   使用 **g:group_name** 在整组刷怪笼上运行命令。
-   使用 **r:radius** 在 **radius** 半径方块内的所有刷怪笼上运行命令
-   使用 **?** 作为单字符通配符：运行命令 **/mm s set ?at leashrange 32** 将在名为 Cat, Rat, Fat 的刷怪笼上设置它，但不会在名为 Matt 的刷怪笼上设置。
-   使用 ***** 作为任意数量的通配符字符：运行命令 **/mm s set T\* leashrange 32** 将把所有以 T 开头的刷怪笼的牵引范围设置为 32
-   **使用 \* 作为刷怪笼名称运行命令将更改所有刷怪笼**
-   **/mm spawners** (别名: **/mm s**) *所有刷怪笼相关命令的基础。*
-   **/mm s create** *[spawner_name]* *[mob name]*
    -   在玩家准星位置创建一个新的刷怪笼。
    -   刷怪笼将生成您给出的 mob_name，这可以是任何内部 minecraft 生物或您在 ExampleMobs.yml 配置页面下创建的生物名称。
    -   **/mm s create Ruins_Skeleton1 DecayingSkeleton**
-   **/mm s set [spawner_name] [setting] [value]**
    -   更改刷怪笼的设置。有关所有设置，请参见下文
    -   请参阅 [刷怪笼选项部分](Spawners) 了解可在此处设置的所有内容。
-   **/mm s addcondition [spawner_name] [condition] [value]**
    -   添加刷怪笼条件，该条件决定生物是否应在计时器结束时生成。
    -   请参阅 [刷怪笼条件](/Skills/conditions) 了解可在此处应用的条件
-   **/mm s removecondition [spawner_name] [condition]**
    -   移除刷怪笼条件。
    -   **/mm s removecondition Ruins_Skeleton1 outside**
-   **/mm s info [spawner_name]**
    -   提供有关特定刷怪笼的信息列表。
    -   **/mm s info Ruins_Skeleton1** (列出有关 Ruins_Skeleton1 刷怪笼的信息)
-   **/mm s listnear &lt;distance&gt;**
    -   列出附近的所有刷怪笼。
    -   添加距离参数以缩小列表范围。
    -   **/mm s listnear 15** (显示 15 个方块内的所有刷怪笼名称)
-   **/mm s resettimers [name]**
    -   重置列出的刷怪笼的冷却和重置计时器。
-   **/mm s resettimers Ruins_Skeleton1** (重置 Ruins_Skeleton1 刷怪笼)
-   **/mm s activate [name]**
    -   激活（强制生成）特定生物刷怪笼。
-   **/mm s activate** Ruins_Skeleton1** (生成 Ruins_Skeleton1 刷怪笼)
-   **/mm s cut [search_string]**
    -   根据给定字符串剪切一组刷怪笼。
-   **/mm s cut g:BoneCastle** (剪切 "BoneCastle" 刷怪笼组中的所有刷怪笼)
-   **/mm s cut r:200** (剪切半径 200 方块内的所有刷怪笼)
-   **/mm s cut Elementals_** (剪切所有名称以 Elementals_ 开头的刷怪笼)
-   **/mm s cut** (剪切所有刷怪笼。请非常小心！)
-   **/mm s paste**
    -   在新的相对位置粘贴一组剪切的刷怪笼。
    -   刷怪笼可以粘贴多次，但会替换以前的粘贴。（它们不会重复）
-   **/mm s undo**
    -   撤消上一次剪切操作并将它们放回原处。
    -   仅当您尚未剪切新的一组刷怪笼时才有效。

Pins 命令
-------------
查看 [Pins wiki 页面](/Pins#commands)

实用命令 (Utility Commands)
----------------
- **/mm test cast [skillname]** - 允许您像生物一样运行技能。
- **/mm test mechanic [line]** - 允许您像生物一样运行机制行。
-  **/mm i get [droptable]** - 允许您从掉落表中获取物品，就像您杀死了掉落它的生物一样。

信号命令 (Signal Commands)
---------------

-   **/mm signal &lt;UUID&gt; &lt;signal&gt;**
  -   用于向生物发送信号以切换某些技能
  -   仅在使用生物 UUID 时有效，不适用于生物名称
  -   通常用作 tellraw 命令组件
  - 要使用此功能，必须授予所有这 3 个权限
    - `mythicmobs.signal`
    - `mythicmobs.command.signal`
    - `mythicmobs.command.base`

菜单命令 (Menu Commands)
-------------
- **/mm menu open [menu name]** - 打开关联的自定义菜单。需要 MythicMobs Premium 或 MythicRPG

权限 (Permissions)
===========

目前，MythicMobs 仅支持两个权限节点来授予对插件的完全访问权限。原因在于 MythicMobs 中的几乎所有命令都很容易被滥用，目前我认为没有理由为每个功能设置单独的权限。无论如何，我有时间的话将来会添加更多权限，但这并不是我的优先事项。

通用 (General)
-------

-   **mythicmobs.admin** - *授予对插件命令的完全访问权限。*


命令 (Commands)
--------

-   可以使用 **mythicmobs.command.&lt;command&gt;** 授予对单个命令的访问权限

- **mythicmobs.command.info** - *访问 **/mm info** 命令的权限。*
- **mythicmobs.command.mobs.list** - *访问 **/mm mobs list** 命令的权限。*
- **mythicmobs.command.signal** - *使用 "/mm signal &lt;mob.uuid&gt; &lt;signal&gt;" 命令的权限*
- **mythicmobs.command.test.cast** - *使用 "/mm test cast" 命令的权限*
- **mythicmobs.command.test.addthreat** - *使用 "/mm test addthreat" 命令的权限*
- **mythicmobs.command.test.reducethreat** - *使用 "/mm test reducethreat" 命令的权限*
