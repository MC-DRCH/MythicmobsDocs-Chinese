自定义 AI 目标 (Custom AI goals) 是 MythicMobs 的一项高级功能，允许您修改生物的 AI。
AI 监听器应放置在 **AIGoalSelectors** 或 **AITargetSelectors** 下。

## AI 目标选择器 (AI Goal Selectors)
AI 目标选择器告诉生物应该做什么。

| 目标 | 别名 | 描述 |
|---|---|---|
| arrowattack |  | 使用弓攻击目标（仅限骷髅） |
| avoidcreepers |  | 逃离苦力怕（仅限猫） |
| avoidtarget |  | 逃离目标 |
| beg |  | 乞求食物（仅限狼） |
| breakblocks |  | 破坏方块以到达目标（仅限僵尸） |
| breakdoors |  | 破坏门以到达目标（仅限僵尸） |
| breathair |  | 跳出水面呼吸空气 |
| breed |  | 与附近的伙伴繁殖 |
| clear |  | 移除所有默认 AI 目标 |
| crossbowattack |  | 使用弩攻击目标（仅限掠夺者） |
| doorexplode |  | 遇到门时爆炸（仅限苦力怕） |
| dointeract |  | 与交互方块交互 |
| dolphinplay |  | 与物品玩耍（仅限海豚） |
| dragonattack |  | 攻击目标（仅限末影龙） |
| dragoncharge |  | 冲向目标（仅限末影龙） |
| dragondeath |  | 飞向传送门并死亡（仅限末影龙） |
| dragonfloat |  | 盘旋在目标/传送门周围（仅限末影龙） |
| dragonholding |  | 停留在原地（仅限末影龙） |
| dragonland |  | 降落在末地传送门上（仅限末影龙） |
| dragonstrafe |  | 扫射目标（仅限末影龙） |
| dragonshout |  | 对目标咆哮（仅限末影龙） |
| eatgrass |  | 吃草块（仅限绵羊） |
| eatile |  | 吃掉落在地上的物品 |
| enderattack |  | 攻击看着它的玩家（仅限末影人） |
| enderdodge |  | 躲避远程攻击（仅限末影人） |
| explode |  | 自爆（仅限苦力怕） |
| fleeplayers |  | 逃离玩家 |
| fleesun |  | 逃离阳光 |
| fleevillagers |  | 逃离村民（仅限僵尸） |
| fleewolves |  | 逃离狼（仅限骷髅） |
| float |  | 在水中漂浮 |
| followowner |  | 跟随其主人（仅限可驯服生物） |
| followparent |  | 跟随其父母（仅限幼年动物） |
| gohome |  | 前往其家位置（仅限海龟/蜜蜂/村民） |
| gotolocation |  | 前往特定位置 |
| gotoowner |  | 前往其主人（仅限鹦鹉/猫） |
| gototarget |  | 前往当前目标 |
| guardianattack |  | 使用光束攻击目标（仅限守卫者） |
| hurtbytarget |  | 攻击伤害它的目标 |
| jumponground |  | 在地面上跳跃（仅限史莱姆/岩浆怪） |
| leapattarget |  | 跳向目标 |
| lookatplayers |  | 看着附近的玩家 |
| meleeattack |  | 近战攻击目标 |
| movetowardsrestriction |  | 移动到受限区域（仅限守卫者） |
| nearestattackabletarget |  | 寻找最近的可攻击目标 |
| opendoors |  | 打开门以通过（仅限村民） |
| ownerhurtbytarget |  | 攻击伤害主人的目标（仅限可驯服生物） |
| ownerhurttarget |  | 攻击主人正在攻击的目标（仅限可驯服生物） |
| panic |  | 受到伤害时惊慌失措 |
| patrol |  | 在特定路径上巡逻 |
| pickupitems |  | 捡起地上的物品（仅限村民/僵尸/骷髅/猪灵） |
| raid |  | 参与袭击（仅限掠夺者） |
| randomfly |  | 随机飞行（仅限飞行生物） |
| randomlookaround |  | 随机环顾四周 |
| randomstroll |  | 随机漫步 |
| randomstrollland |  | 随机在陆地上漫步 |
| randomswim |  | 随机游泳 |
| rangedattack |  | 使用远程攻击（仅限恶魂/烈焰人/雪傀儡等） |
| restrictedsun |  | 限制在阳光下活动 |
| silverfishwakeup |  | 唤醒方块中的蠹虫（仅限蠹虫） |
| skeletonhorse |  | 骷髅马行为 |
| spiderattack |  | 像蜘蛛一样攻击 |
| squid |  | 像鱿鱼一样移动 |
| swell |  | 膨胀（仅限苦力怕） |
| targetdummy |  | 目标假人 |
| trade |  | 与玩家交易（仅限村民） |
| wraithattack |  | 像幻翼一样攻击 |
| zombieattack |  | 像僵尸一样攻击 |

## AI 攻击目标选择器 (AI Target Selectors)
AI 攻击目标选择器告诉生物应该针对谁。

| 目标 | 别名 | 描述 |
|---|---|---|
| attacker |  | 针对伤害过它的生物 |
| clear |  | 移除所有默认 AI 目标 |
| creatures |  | 针对所有生物（被动型） |
| golems |  | 针对铁傀儡/雪傀儡 |
| hurtbytarget |  | 针对伤害过它的生物 |
| monsters |  | 针对所有怪物（敌对型） |
| nearestcondtionaltarget |  | 针对最近的符合条件的生物 |
| otherfaction |  | 针对其他派系的生物 |
| otherfactionmonsters |  | 针对其他派系的怪物 |
| otherfactionvillagers |  | 针对其他派系的村民 |
| ownerhurtbytarget |  | 针对伤害过主人的生物 |
| ownerhurttarget |  | 针对主人正在攻击的生物 |
| players |  | 针对玩家 |
| specificfaction |  | 针对特定派系的生物 |
| specificfactionmonsters |  | 针对特定派系的怪物 |
| villagers |  | 针对村民 |

> 提示：如果生物不攻击，请确保它在 `AIGoalSelectors` 中同时具有 `meleeattack` (近战攻击) 或 `rangedattack` (远程攻击)！

## 示例
```yaml
Guard:
  Type: zombie
  Display: 'Guard'
  AIGoalSelectors:
  - clear
  - meleeattack
  - randomstroll
  AITargetSelectors:
  - clear
  - attacker
  - monsters
```
这将创建一个守卫僵尸，它会攻击怪物和任何伤害它的东西。
