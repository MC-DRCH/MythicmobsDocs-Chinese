机制 (Mechanics) 是 MythicMobs 技能系统的核心，它们是技能实际“做”的事情。
机制在您的技能 YAML 语法中作为第一个元素出现。

```yaml
- mechanic{option=value} @targeter
```

[[_TOC_]]

## 实体机制 (Entity Mechanics)
这些机制针对实体。

| 机制 | 别名 | 描述 |
|---|---|---|
| [AddTag](/skills/mechanics/addtag) | tag | 向目标添加记分板标签 |
| [ArrowVolley](/skills/mechanics/arrowvolley) |  | 发射一阵箭雨 |
| [Attribute](/skills/mechanics/attribute) |  | 修改目标属性 |
| [BodyClamp](/skills/mechanics/BodyClamp) |  | 限制生物的身体旋转 |
| [BreakBlock](/skills/mechanics/breakblock) |  | 破坏目标方块 |
| [CancelEvent](/skills/mechanics/cancelevent) |  | 取消触发技能的事件 |
| [Command](/skills/mechanics/command) | cmd | 运行命令 |
| [Consume](/skills/mechanics/consume) |  | 消耗目标（伤害/治疗） |
| [Cooldown](/skills/mechanics/cooldown) |  | 设置技能冷却 |
| [CustomMechanic](/skills/mechanics/custommechanic) |  | 运行自定义 Java 机制 |
| [Damage](/skills/mechanics/damage) |  | 对目标造成伤害 |
| [Disguise](/skills/mechanics/disguise) |  | 伪装目标 |
| [DropItem](/skills/mechanics/dropitem) |  | 强制目标掉落物品 |
| [Effect:Particle](/skills/mechanics/effect) |  | 播放粒子效果 |
| [Effect:Sound](/skills/mechanics/sound) |  | 播放声音效果 |
| [EjectPassenger](/skills/mechanics/ejectpassenger) |  | 弹出乘客 |
| [Equip](/skills/mechanics/equip) |  | 装备物品 |
| [Explosion](/skills/mechanics/explosion) |  | 在目标处产生爆炸 |
| [Firework](/skills/mechanics/firework) |  | 在目标处发射烟花 |
| [ForcePull](/skills/mechanics/forcepull) |  | 将目标拉向施法者 |
| [Glow](/skills/mechanics/glow) |  | 使目标发光 |
| [Heal](/skills/mechanics/heal) |  | 治疗目标 |
| [Ignite](/skills/mechanics/ignite) |  | 点燃目标 |
| [Jump](/skills/mechanics/jump) |  | 使目标跳跃 |
| [Leap](/skills/mechanics/leap) |  | 使目标向前跳跃 |
| [Lightning](/skills/mechanics/lightning) |  | 在目标处召唤闪电 |
| [Message](/skills/mechanics/message) | msg | 向目标发送消息 |
| [Mount](/skills/mechanics/mount) |  | 骑乘目标 |
| [Orbital](/skills/mechanics/orbital) |  | 创建轨道投掷物 |
| [Particle](/skills/mechanics/particle) |  | 播放粒子 |
| [Potion](/skills/mechanics/potion) |  | 应用药水效果 |
| [Prison](/skills/mechanics/prison) |  | 将目标囚禁在方块中 |
| [Projectile](/skills/mechanics/projectile) | proj | 发射投掷物 |
| [Pull](/skills/mechanics/pull) |  | 将目标拉向施法者 |
| [Rally](/skills/mechanics/rally) |  | 召集附近的生物 |
| [RandomSkill](/skills/mechanics/randomskill) |  | 随机施放技能 |
| [Remove](/skills/mechanics/remove) |  | 移除目标 |
| [RemoveTag](/skills/mechanics/removetag) |  | 移除目标的记分板标签 |
| [SetHealth](/skills/mechanics/sethealth) |  | 设置目标的生命值 |
| [SetLevel](/skills/mechanics/setlevel) |  | 设置目标的等级 |
| [SetOwner](/skills/mechanics/setowner) |  | 设置目标的主人 |
| [SetSpeed](/skills/mechanics/setspeed) |  | 设置目标的速度 |
| [SetStance](/skills/mechanics/setstance) |  | 设置目标的姿态 |
| [Shoot](/skills/mechanics/shoot) |  | 发射投掷物（旧版） |
| [ShootFireball](/skills/mechanics/shootfireball) |  | 发射火球 |
| [ShootPotion](/skills/mechanics/shootpotion) |  | 发射药水 |
| [ShootSkull](/skills/mechanics/shootskull) |  | 发射凋零头颅 |
| [Skill](/skills/mechanics/skill) |  | 运行元技能 |
| [Speak](/skills/mechanics/speak) |  | 让生物说话（在聊天中） |
| [Spin](/skills/mechanics/spin) |  | 使目标旋转 |
| [Suicide](/skills/mechanics/suicide) |  | 杀死施法者 |
| [Summon](/skills/mechanics/summon) |  | 召唤生物 |
| [Swap](/skills/mechanics/swap) |  | 交换位置 |
| [Teleport](/skills/mechanics/teleport) | tp | 传送目标 |
| [Throw](/skills/mechanics/throw) |  | 投掷目标 |
| [ToggleLever](/skills/mechanics/togglelever) |  | 切换拉杆 |
| [Undisguise](/skills/mechanics/undisguise) |  | 移除伪装 |
| [Velocity](/skills/mechanics/velocity) |  | 设置目标的速度 |
| [Weather](/skills/mechanics/weather) |  | 改变天气 |
| [ActivateSpawner](/skills/mechanics/activatespawner) | | 激活刷怪笼 |
| [AnimateArmorStand](/skills/mechanics/animatearmorstand) | | 动画化盔甲架 |
| [Atomic](/skills/mechanics/atom) | | 原子效果 |
| [BlockWave](/skills/mechanics/blockwave) | | 方块波浪效果 |
| [BossBar](/skills/mechanics/bossbar) | | 修改 Boss 血条 |
| [Cast](/skills/mechanics/cast) | | 施放技能 |
| [ClearThreat](/skills/mechanics/clearthreat) | | 清除仇恨 |
| [CurrencyGive](/skills/mechanics/currencygive) | | 给予货币 |
| [CurrencyTake](/skills/mechanics/currencytake) | | 扣除货币 |
| [DamageArmor](/skills/mechanics/damagearmor) | | 伤害盔甲 |
| [DamageBuff](/skills/mechanics/damagebuff) | | 伤害增益 |
| [Delay](/skills/mechanics/delay) | | 延迟 |
| [DoNothing](/skills/mechanics/donothing) | | 什么也不做 |
| [DropInventory](/skills/mechanics/dropinventory) | | 掉落物品栏 |
| [EndProjectile](/skills/mechanics/endprojectile) | | 结束投掷物 |
| [FakeLightning](/skills/mechanics/fakelightning) | | 假闪电 |
| [FallingBlock](/skills/mechanics/fallingblock) | | 下落方块 |
| [Feed](/skills/mechanics/feed) | | 喂食 |
| [ForceLoadChunk](/skills/mechanics/forceloadchunk) | | 强制加载区块 |
| [GiveItem](/skills/mechanics/giveitem) | | 给予物品 |
| [GlobalCooldown](/skills/mechanics/globalcooldown) | | 全局冷却 |
| [GlowEffect](/skills/mechanics/gloweffect) | | 发光效果 |
| [GoTo](/skills/mechanics/goto) | | 前往 |
| [Log](/skills/mechanics/log) | | 记录日志 |
| [Look](/skills/mechanics/look) | | 看 |
| [Lunge](/skills/mechanics/lunge) | | 猛扑 |
| [Missile](/skills/mechanics/missile) | | 导弹 |
| [ModifyProjectile](/skills/mechanics/modifyprojectile) | | 修改投掷物 |
| [MountMe](/skills/mechanics/mountme) | | 骑乘我 |
| [MovePin](/skills/mechanics/movepin) | | 移动 Pin |
| [OnAttack](/skills/mechanics/onattack) | | 攻击时 |
| [OnDamaged](/skills/mechanics/ondamaged) | | 受伤时 |
| [OnDeath](/skills/mechanics/ondeath) | | 死亡时 |
| [OnInteract](/skills/mechanics/oninteract) | | 交互时 |
| [OnJump](/skills/mechanics/onjump) | | 跳跃时 |
| [OnShoot](/skills/mechanics/onshoot) | | 射击时 |
| [OnSwing](/skills/mechanics/onswing) | | 挥手时 |
| [OnUse](/skills/mechanics/onuse) | | 使用时 |
| [OpenInventory](/skills/mechanics/openinventory) | | 打开物品栏 |
| [Oxygen](/skills/mechanics/oxygen) | | 氧气 |
| [PasteSchematic](/skills/mechanics/pasteschematic) | | 粘贴原理图 |
| [PlayAnimation](/skills/mechanics/playanimation) | | 播放动画 |
| [Propel](/skills/mechanics/propel) | | 推进 |
| [Push](/skills/mechanics/push) | | 推 |
| [RayTrace](/skills/mechanics/raytrace) | | 光线追踪 |
| [RayTraceTo](/skills/mechanics/raytraceto) | | 光线追踪至 |
| [RemoveAura](/skills/mechanics/removeaura) | | 移除光环 |
| [RemovePotion](/skills/mechanics/removepotion) | | 移除药水 |
| [Repeat](/skills/mechanics/repeat) | | 重复 |
| [Saddle](/skills/mechanics/saddle) | | 鞍 |
| [SendTitle](/skills/mechanics/sendtitle) | | 发送标题 |
| [SendToast](/skills/mechanics/sendtoast) | | 发送提示 (Toast) |
| [SetAir](/skills/mechanics/setair) | | 设置空气 |
| [SetBlock](/skills/mechanics/setblock) | | 设置方块 |
| [SetCooldwon](/skills/mechanics/setcooldown) | | 设置冷却 |
| [SetFaction](/skills/mechanics/setfaction) | | 设置派系 |
| [SetGameMode](/skills/mechanics/setgamemode) | | 设置游戏模式 |
| [SetGlide](/skills/mechanics/setglide) | | 设置滑翔 |
| [SetGravity](/skills/mechanics/setgravity) | | 设置重力 |
| [SetItemCooldown](/skills/mechanics/setitemcooldown) | | 设置物品冷却 |
| [SetMaxHealth](/skills/mechanics/setmaxhealth) | | 设置最大生命值 |
| [SetMobName](/skills/mechanics/setmobname) | | 设置生物名称 |
| [SetNoDamageTicks](/skills/mechanics/setnodamageticks) | | 设置无伤害 Tick |
| [SetPitch](/skills/mechanics/setpitch) | | 设置俯仰角 |
| [SetRotation](/skills/mechanics/setrotation) | | 设置旋转 |
| [SetVariable](/skills/mechanics/setvariable) | | 设置变量 |
| [SetWorldTime](/skills/mechanics/setworldtime) | | 设置世界时间 |
| [SetYaw](/skills/mechanics/setyaw) | | 设置偏航角 |
| [Signal](/skills/mechanics/signal) | | 信号 |
| [Sound](/skills/mechanics/sound) | | 声音 |
| [SpawnParticle](/skills/mechanics/spawnparticle) | | 生成粒子 |
| [Spring](/skills/mechanics/spring) | | 弹簧 |
| [StopSound](/skills/mechanics/stopsound) | | 停止声音 |
| [SudoSkill](/skills/mechanics/sudoskill) | | Sudo 技能 |
| [Switch](/skills/mechanics/switch) | | 切换 |
| [Taunt](/skills/mechanics/taunt) | | 嘲讽 |
| [Threat](/skills/mechanics/threat) | | 仇恨 |
| [Tnt](/skills/mechanics/tnt) | | TNT |
| [ToggleSitting](/skills/mechanics/togglesitting) | | 切换坐下 |
| [Totem](/skills/mechanics/totem) | | 图腾 |
| [UnsetVariable](/skills/mechanics/unsetvariable) | | 取消设置变量 |
| [VariableAdd](/skills/mechanics/variableadd) | | 变量增加 |
| [VariableMath](/skills/mechanics/variablemath) | | 变量数学 |
| [VariableSubtract](/skills/mechanics/variablesubtract) | | 变量减少 |
| [Volley](/skills/mechanics/volley) | | 齐射 |
| [Wait](/skills/mechanics/wait) | | 等待 |
| [WolfSit](/skills/mechanics/wolfsit) | | 狼坐下 |

## 元机制 (Meta Mechanics)
这些机制运行其他技能或以特殊方式操纵技能执行。

| 机制 | 别名 | 描述 |
|---|---|---|
| [Aura](/skills/mechanics/aura) |  | 像光环一样对目标施放技能 |
| [Chain](/skills/mechanics/chain) |  | 使技能在目标之间连锁 |
| [Delay](/skills/mechanics/delay) |  | 延迟列表中的下一个技能 |
| [ForEach](/skills/mechanics/foreach) |  | 对每个目标运行技能 |
| [OnBlockBreak](/skills/mechanics/onblockbreak) |  | 当目标破坏方块时施放技能 |
| [OnBlockPlace](/skills/mechanics/onblockplace) |  | 当目标放置方块时施放技能 |
| [OnDamaged](/skills/mechanics/ondamaged) |  | 当目标受到伤害时施放技能 |
| [OnDeath](/skills/mechanics/ondeath) |  | 当目标死亡时施放技能 |
| [OnInteract](/skills/mechanics/oninteract) |  | 当目标交互时施放技能 |
| [OnJump](/skills/mechanics/onjump) |  | 当目标跳跃时施放技能 |
| [OnShoot](/skills/mechanics/onshoot) |  | 当目标射击时施放技能 |
| [OnSwing](/skills/mechanics/onswing) |  | 当目标挥手时施放技能 |
| [OnUse](/skills/mechanics/onuse) |  | 当目标使用物品时施放技能 |
| [RandomSkill](/skills/mechanics/randomskill) |  | 从列表中施放随机技能 |
| [Skill](/skills/mechanics/skill) |  | 施放已定义的元技能 |
| [SudoSkill](/skills/mechanics/sudoskill) |  | 强制目标施放技能 |
| [Switch](/skills/mechanics/switch) |  | 根据条件运行技能 |
| [While](/skills/mechanics/while) |  | 当条件为真时运行技能 |

## 示例
```yaml
- damage{amount=10} @target
```
对目标造成 10 点伤害。

```yaml
- ignite{ticks=100} @PIR{r=10}
```
点燃半径 10 内的所有玩家。
