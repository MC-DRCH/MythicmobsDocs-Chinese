# 模型引擎 (ModelEngine)

[ModelEngine](https://www.spigotmc.org/resources/model-engine-ultimate-custom-entity-model-manager.79477/) 是一个允许您将 Blockbench 模型用作生物外观的插件。MythicMobs 与 ModelEngine 深度集成，允许您轻松控制这些模型。

### 设置模型
要在 MythicMob 上使用模型，请使用 `Model` 选项。

```yaml
MyModelMob:
  Type: ZOMBIE
  Model:
    Id: my_model_id
    ViewRadius: 64
    Drive: true
    DamageTint: true
```

### 选项
- **Id**: 模型的 ID（您在 ModelEngine 中使用的名称）。
- **ViewRadius**: 模型的可见半径。
- **Drive**: 生物是否像车辆一样移动。
- **DamageTint**: 受到伤害时模型是否变红。

### 机制
MythicMobs 提供了一些特定的机制来控制 ModelEngine 模型。

- [**model:state**](/skills/mechanics/modelstate): 设置模型的动画状态。
- [**model:bone**](/skills/mechanics/modelbone): 控制模型的骨骼。
- [**model:damage**](/skills/mechanics/modeldamage): 播放伤害动画。
- [**model:tint**](/skills/mechanics/modeltint): 给模型着色。

### 示例
```yaml
CoolRobot:
  Type: IRON_GOLEM
  Model:
    Id: robot_v1
  Skills:
  - model:state{mid=robot_v1;state=attack;speed=1} @self ~onAttack
  - model:damage @self ~onDamaged
```
