# 扩展包 (Packs)

MythicMobs 允许您将生物、技能、物品和其他配置打包成可分发的扩展包。这使得共享您的创作或安装其他人制作的扩展包变得容易。

### 扩展包结构
扩展包是一个包含标准 MythicMobs 文件夹结构的文件夹或 zip 文件。

```
MyPack/
  pack.yml
  Mobs/
  Skills/
  Items/
  ...
```

### pack.yml
每个扩展包都必须包含一个 `pack.yml` 文件来描述它。

```yaml
Name: My Awesome Pack
Author: YourName
Version: 1.0
Description:
- A collection of awesome mobs!
```

### 安装扩展包
要安装扩展包，只需将文件夹或 zip 文件放入 `plugins/MythicMobs/Packs` 文件夹中，然后重载插件。

### 依赖项
您可以指定您的扩展包依赖于其他扩展包。

```yaml
Dependencies:
- AnotherPack
```

### 命名空间
扩展包中的所有内容都会自动加上扩展包名称的命名空间。例如，如果您的扩展包名为 `MyPack`，并且您有一个名为 `SuperZombie` 的生物，那么在内部它会被引用为 `MyPack:SuperZombie`。这有助于防止冲突。
