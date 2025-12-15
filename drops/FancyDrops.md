您是否曾经觉得掉落物有点*太*平淡了？您想让它们更闪亮一点吗？别担心：此页面记录了如何做到这一点！

但是请记住！Fancy Drops 仅适用于 **Mythic, [MMOItems](/drops/Drops#drop-types), [掉落表 (Droptables)](/drops/DropTables) 或 原版物品**！

[[_TOC_]]

## 掉落选项 (Drop Options)
这是生物配置上的一个附加字段 `DropOptions`，允许您确定有关掉落物的各种行为。

```yaml
  DropOptions:
    DropMethod: FANCY
    ShowDeathChatMessage: false
    ShowDeathHologram: false
    PerPlayerDrops: false
    ClientSideDrops: false
    Lootsplosion: false
    HologramItemNames: false
    ItemGlowByDefault: false
    ItemBeamByDefault: false
    ItemVFXByDefault: false
    ItemVFX:
      Material: STONE
      Model: 0
    RequiredDamagePercent: 1
    HologramTimeout: 6000
    HologramMessage:
    - ...
    - ...
    ChatMessage:
    - ...
    - ...
```

### DropMethod (掉落方法)
可以是以下两个值之一：
- `VANILLA`，保留所有“正常”掉落行为
- `FANCY`，启用伤害跟踪、记分板和更高级的掉落效果。如果设置了相关配置以允许，掉落物也可以为每个参与者单独滚动，而不是只滚动一次。

因此，本质上，必须将其设置为 `FANCY` 才能使本页面的其余部分正常工作
默认为 `VANILLA`
```yaml
  DropOptions:
    DropMethod: FANCY
```


### ShowDeathChatMessage (显示死亡聊天信息)
是否向玩家显示死亡聊天信息。
默认为 `false`。
```yaml
  DropOptions:
    ShowDeathChatMessage: true
```


### ShowDeathHologram (显示死亡全息图)
是否向玩家显示死亡全息图。
默认为 `false`。
```yaml
  DropOptions:
    ShowDeathHologram: true
```


### PerPlayerDrops (每位玩家掉落)
是否为参与的每位玩家分别计算生物的掉落物。本质上，将为每位玩家滚动一次掉落物。
> **这是一个 [Paper-Only] 功能！**
```yaml
  DropOptions:
    PerPlayerDrops: true
```


### ClientSideDrops (客户端掉落)
掉落物是否应该以客户端方式按玩家可见。本质上，启用此功能后，每位玩家只能看到自己获得的战利品。
```yaml
  DropOptions:
    ClientSideDrops: false
```


### Lootsplosion (战利品爆炸)
掉落物是否应该默认执行战利品爆炸效果。
```yaml
  DropOptions:
    Lootsplosion: true
```


### HologramItemNames (全息图物品名称)
物品是否应该默认具有全息图名称来显示它们。
```yaml
  DropOptions:
    HologramItemNames: true
```


### ItemGlowByDefault (物品默认发光)
物品是否应该默认发光。
使用此选项似乎会向掉落的物品添加 NBT，使其无法与以这种方式获得的其他物品堆叠。
```yaml
  DropOptions:
    ItemGlowByDefault: true
```


### ItemBeamByDefault (物品默认光束)
物品是否应该默认有光束。
```yaml
  DropOptions:
    ItemBeamByDefault: true
```


### ItemVFXByDefault (物品默认 VFX)
物品是否应该默认有 vfx。
```yaml
  DropOptions:
    ItemVFXByDefault: true
```


### ItemVFX (物品 VFX)
有关物品默认 VFX 的选项
```yaml
  DropOptions:
    ItemVFX:
      Material: STONE # vfx 的默认材料
      Model: 0 # vfx 的默认模型
```


### RequiredDamagePercent (所需伤害百分比)
对生物造成的所需伤害量，量化为其生命值的百分比，以便为特定玩家生成掉落物。
```yaml
  DropOptions:
    RequiredDamagePercent: 1
```


### HologramTimeout (全息图超时)
生物死亡时生成的全息图消失之前的时间量
默认为 `6000`
```yaml
  DropOptions:
    HologramTimeout: 6000
```


### HologramMessage (全息图信息)
生物死亡时生成的全息图应该说什么。可以使用特定的占位符。
```yaml
  DropOptions:
    HologramMessage:
    - '<#FF9B00>========================'
    - '<mob.name> - <mob.hp>HP'
    - ''
    - '<#FFA300>1st Place | <1.name> | <1.damage>'
    - '<#D1FFFF>2nd Place | <2.name> | <2.damage>'
    - '<#D1FFFF>3rd Place | <3.name> | <3.damage>'
    - '<#E57A00>4th Place | <4.name> | <4.damage>'
    - '<#E57A00>5th Place | <5.name> | <5.damage>'
    - ''
    - 'Your rank: #<player.rank> | <player.damage>'
    - '<#FF9B00>========================'
```
> 如果在指定排名没有玩家（例如，如果生物被少于 5 名玩家杀死），则不会显示使用占位符的行


### ChatMessage (聊天信息)
当生物死亡时发送给玩家的信息应该说什么。可以使用特定的占位符。
```yaml
  DropOptions:
    ChatMessage:
    - '<#F28800>===================================='
    - '<#FFA300>BOSS DEFEATED!'
    - '<#F2B600><mob.name>'
    - ''
    - '<#ffe259>1st Place »<#ffe259> <1.name> - <1.damage>'
    - '<#D1FFFF>2nd Place »<#D1FFFF> <2.name> - <2.damage>'
    - '<#D1FFFF>3rd Place »<#D1FFFF> <3.name> - <3.damage>'
    - '<#E57A00>4th Place »<#E57A00> <4.name> - <4.damage>'
    - '<#E57A00>5th Place »<#E57A00> <5.name> - <5.damage>'
    - ''
    - '<#F2B600>Your rank: #<player.rank> - <player.damage> (<pity> Pity)'
    - '<#F28800>===================================='
```
> 如果在指定排名没有玩家（例如，如果生物被少于 5 名玩家杀死），则不会显示使用占位符的行



## 掉落属性 (Drop Attributes)
除了上面写的选项之外，您还可以通过将它们写为内联属性来确定生物每次掉落的具体行为

```yaml
  Drops:
  - amber_1{itemglow=true;itemglowcolor=GOLD;hn=true;lootsplosion=true;vfxmaterial=POTION;vfxdata=21;vfxc=#55ff55} 1 1
```

| 属性 | 别名 | 描述 | 默认值 |
|---|---|---|---|
| lootsplosion | lootsplosionenabled, ls | 掉落物生成后是否应向外移动        | |
| clientsidedrops | clientsidedropsenabled, csd | 掉落物是否应该是客户端侧的               | |
| hologramname | hologramnameenabled, hn | 掉落物是否应该有显示其名称的全息图 | |
| itemglow  | itemglowenabled, ig | 掉落物是否应该发光                                       | |
| itemglowcolor | glowcolor, gc | 发光的颜色（如果设置）                                        | |
| itembeam  | itembeamenabled, ib | 掉落物是否应该在其上方生成粒子光束      | |
| itembeamcolor | beamcolor, bc | 光束的颜色（如果设置）                                        | |
| itemvfx   | ivfx, vfx | 掉落物是否应该有物品 vfx                                      | |
| vfxmaterial | vfxmat, vfxm | vfx 的材料                                                 | |
| vfxdata   | vfxd      | vfx 的数据                                                  | 0       |
| vfxmodel   | vfxitemmodel | vfx 的物品模型。Minecraft 1.21.3+                             | |
| vfxcolor  | vfxc, color | vfx 的颜色                                                       | |
| pityModifier | pitymod, pmod | 遗憾 (pity) 的修饰符                                      | 0.0     |
| resetpity | resetp, rp | 遗憾 (pity) 是否应该重置                                    | false   |
| pcategory | pitycategory, category | 遗憾 (pity) 的类别                                | DEFAULT |
| damage    | mindamage, min | 为了能够为玩家生成此掉落物，必须对生物造成的最小伤害量                                  | 0.0     |
| top       | placement, required | 为玩家生成此掉落物所需的伤害排行榜排名                                                                    | 2147483647 |
| billboarding | billboard, bill | 全息图的 [广告牌效果 (billboarding)][billboarding]                         | VERTICAL |
| brightness | bright, b | 全息图的亮度                                      | 0       |
| fortune   | | 此掉落物是否应受时运附魔影响                    | false   |
| fortuneMod | | 时运附魔的每级对掉落数量的影响有多大             |         |


### 时运 (Fortune)
时运掉落数量计算：
```math
  amount = min(1, floor(<random.float.0to1> * (2 + fortuneLevel) * fortuneMod ) ) * amount
```

### 示例 (Example)
```yaml
  Drops:
  - amber_1{itemglow=true;itemglowcolor=GOLD;hn=true;lootsplosion=true;vfxmaterial=POTION;vfxdata=21;vfxc=#55ff55} 1 1
  - adamantium_ore{itemglow=true;itemglowcolor=WHITE;hn=true;lootsplosion=true;vfxmaterial=POTION;vfxdata=21;vfxc=#55ff55} 1 1
  - amethyst_1{itemglow=true;itemglowcolor=YELLOW;hn=true;lootsplosion=true;vfxmaterial=POTION;vfxdata=21;vfxc=#55ff55} 1 1
  - andesite_bricks{itemglow=true;itemglowcolor=LIGHT_PURPLE;hn=true;lootsplosion=true;vfxmaterial=POTION;vfxdata=21;vfxc=#55ff55} 1 1
  - bananarang{itemglow=true;itemglowcolor=RED;hn=true;lootsplosion=true;vfxmaterial=POTION;vfxdata=21;vfxc=#55ff55} 1 1
  - augment_sword_midas_6{itemglow=true;itemglowcolor=AQUA;hn=true;lootsplosion=true;vfxmaterial=POTION;vfxdata=21;vfxc=#55ff55} 1 1
  - blue_stained_tiles{itemglow=true;itemglowcolor=GREEN;hn=true;lootsplosion=true;vfxmaterial=POTION;vfxdata=21;vfxc=#55ff55} 1 1
  - black_stained_tiles{itemglow=true;itemglowcolor=BLUE;hn=true;lootsplosion=true;vfxmaterial=POTION;vfxdata=21;vfxc=#55ff55} 1 1
  - bismuth_2{itemglow=true;itemglowcolor=DARK_RED;hn=true;lootsplosion=true;vfxmaterial=POTION;vfxmodel="mythic:effects/item_beam_3"} 1 1
```

<!-- LINKS -->
[billboarding]: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Display.Billboard.html
[Paper-Only]: https://papermc.io/downloads/all