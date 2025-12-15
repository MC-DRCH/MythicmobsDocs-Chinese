# API (应用程序接口)

### 在线 Javadocs
[**MythicMobs Javadocs**](https://ci.lumine.io/job/MythicMobs/javadoc/)

### 如何在您的插件中获取 MythicMobs
```java
public class MyPlugin extends JavaPlugin {
  private MythicMobs mythicMobs;

  @Override
  public void onEnable() {
    mythicMobs = JavaPlugin.getPlugin(MythicMobs.class);
  }
}
```

### 如何生成 Mythic Mob
```java
// 检查给定的生物类型是否存在
if(mythicMobs.getMobManager().getMythicMob("SkeletalKnight").isPresent()){
    // 获取 MythicMob
    MythicMob mob = mythicMobs.getMobManager().getMythicMob("SkeletalKnight").get();

    // 在给定位置生成生物
    ActiveMob knight = mob.spawn(BukkitAdapter.adapt(location), 1);

    // 如果您想获取 org.bukkit.entity.Entity
    Entity entity = knight.getEntity().getBukkitEntity();
}
```

### 事件 (Events)
要使用事件，您必须将 `MythicMobs` 添加为您的插件的 `depend`（依赖项）。

| 事件 | 描述 |
|---|---|
| `MythicMobSpawnEvent` | 当 Mythic Mob 生成时触发 |
| `MythicMobDeathEvent` | 当 Mythic Mob 死亡时触发 |
| `MythicMobDespawnEvent` | 当 Mythic Mob 消失时触发 |
| `MythicMobLootDropEvent` | 当 Mythic Mob 掉落战利品时触发 |
| `MythicMechanicLoadEvent` | 当 Mythic Mechanic 加载时触发 |
| `MythicConditionLoadEvent` | 当 Mythic Condition 加载时触发 |
| `MythicTargeterLoadEvent` | 当 Mythic Targeter 加载时触发 |
| `MythicDropLoadEvent` | 当 Mythic Drop 加载时触发 |
| `MythicReloadedEvent` | 当 MythicMobs 重载时触发 |

### 示例：创建自定义机制
```java
public class MyCustomMechanic implements ITargetedEntitySkill {
    
    public MyCustomMechanic(MythicLineConfig config) {
        super(config.getLine(), config);
    }

    @Override
    public SkillResult castAtEntity(SkillMetadata data, AbstractEntity target) {
        // 在这里做您的事情
        return SkillResult.SUCCESS;
    }
}
```
然后您需要注册它：
```java
@EventHandler
public void onMythicMechanicLoad(MythicMechanicLoadEvent event) {
    if(event.getMechanicName().equalsIgnoreCase("MyCustomMechanic")) {
        event.register(new MyCustomMechanic(event.getConfig()));
    }
}
```
现在您可以在您的技能配置中使用它：
```yaml
Skills:
- MyCustomMechanic @target
```
