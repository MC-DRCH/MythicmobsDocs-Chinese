# 统计 (Stats)

MythicMobs 5.0+ 引入了一个新的统计系统，允许您定义和使用自定义 RPG 风格的统计数据。

### 自定义统计选项
您可以在 `config-stats.yml` 文件中定义自定义统计数据。

```yaml
Stats:
  CRITICAL_CHANCE:
    Display: 'Critical Chance'
    Min: 0
    Max: 100
  CRITICAL_DAMAGE:
    Display: 'Critical Damage'
    Min: 0
    Max: 500
```

### 修正值 (Modifiers)
您可以向生物或物品添加统计数据修正值。

```yaml
MySword:
  Id: DIAMOND_SWORD
  Stats:
    CRITICAL_CHANCE: 10
    CRITICAL_DAMAGE: 50
```

### 内置统计
MythicMobs 附带一些内置统计数据。

- **HEALTH**: 生命值。
- **DAMAGE**: 伤害。
- **ARMOR**: 护甲。
- **MOVEMENT_SPEED**: 移动速度。
- **ATTACK_SPEED**: 攻击速度。
- **KNOCKBACK_RESISTANCE**: 击退抗性。

### 示例公式
您可以使用公式来计算伤害，结合您的自定义统计数据。

```yaml
DamageFormula: 1 + d * ( LD + AD - ED - FD + 0.5 * ( AE - VD ) ) / 100
```
