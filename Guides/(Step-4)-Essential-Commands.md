MythicMobs 有 [很多命令]。虽然它们本身都很有用，但在深入研究之前，您可能想了解更有用的命令，本指南正是为此目的而设计的！

# 重载插件
`/mm reload`
如果不重新加载，您所做的所有更改都不会应用！

# 基础命令 (Essentials)
### 生成生物
`/mm mobs spawn [mobtype]`
允许您生成指定的生物
### 移除生物
`/mm mobs kill [mobtype]` 杀死指定的生物类型
`/mm mobs killall` 杀死所有非持久性生物
`/mm mobs killall <radius>` 杀死半径内的所有非持久性生物
### 获取物品
`/mm items get [itemname]`
获取指定的物品

# 实用工具 (Utility)
### 调试级别
`/mm debug [level]`
啊，唯一的调试命令！它允许将有关正在执行的机制和事件的更多信息打印到控制台中，基于传递给它的级别参数（使用 `/mm debug 4` 将启用显示“高达 4 级”的调试消息，而 `/mm debug 0` 将禁用所有调试消息）
### 列出活动生物
`/mm mobs listactive <mobtype>`
允许您列出所有活动的生物，可选择按其生物类型过滤，并获取有关其条目的更多信息，传送到它们或杀死/移除它们
### 获取坐标
`/mm utilities getcoordinates`
允许您获取您所在位置、指向位置和目标位置的格式化坐标
### 获取物品信息
`/mm utilities getiteminfo`
允许您查看手持物品上存在的所有 NBT
### 获取路径
`/mm utilities getpathstring`
使用此命令，您可以放置方块并获取坐标列表，您可以在 patrol (巡逻) AI 目标或类似实例中使用这些坐标
### 列出所有实体
`mm utilities listallentities <radius/mobtype>`
允许您列出所有实体，使您能够按距离或类型过滤它们

**[>> 步骤 5](/Guides/(Step-5)-Extra-Notes)**
