**难度：中级 (Difficulty: Intermediate)**

有些时候你可能希望你的技能只能使用一定次数，也许你有一个可以发射 7 个火球的 Zombie，在本指南中我们将这样做！

我们将使用 variables (变量) 来跟踪技能被使用的次数，一旦它达到我们想要使用的总数，技能将停止工作。

# 特定用途 (Specific Uses)
此示例将增加一个变量，但一旦它达到 7，技能将停止工作。
```yaml
FireballSkill:
  Conditions:
  - variableequals{var=caster.fireballs;val=7} false
  Skills:
  - setvariable{var=caster.fireballs;val=<caster.var.fireballs|0>+1}
  - <Your skills mechanics go here>
```
在这个例子中，每次技能运行时我们都给变量增加值 "1"，如果变量根本不存在，则通过 [variable fallbacks](/Skills/Variables#variable-fallback) 将其设置为 1，然后我们像往常一样运行我们的机制。

我们的技能设置了 [VariableEquals](/skills/conditions/variableequals) 条件，这意味着一旦变量达到 7，条件将阻止技能运行。

如果你想重置计数器，你可以简单地使用 [VariableUnset]() 机制。
```yaml
Skills:
- variableunset{var=caster.fireballs}
```
