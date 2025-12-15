如果您的 ModelEngine 模型在服务器重启或离开生物所在区域时消失，您需要确保模型已将 `save` 属性设置为 true

您当前的生物文件可能包含如下行：
```yaml
Skills:
- model{m=Duck;n=name} @self ~onSpawn
```

虽然您可以通过添加以下内容来解决此问题：
```yaml
Skills:
- model{m=Duck;n=name;save=true} @self ~onSpawn
```
