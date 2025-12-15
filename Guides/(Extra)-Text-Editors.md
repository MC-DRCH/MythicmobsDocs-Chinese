使用 MythicMobs 时，了解一切是如何工作的只是成功的一半：另一半是将它们写下来，如果你没有使用合适的文本编辑器，管理你需要创建的所有文件和配置可能会变得很有挑战性。幸运的是，有很多很棒的选择！虽然本指南将只关注 [Visual Studio Code](https://code.visualstudio.com/Download)，因为它是可以使用 [MythicScribe Extension] 扩展的编辑器，但任何文本编辑器都可以正常工作！


## [VSCode Extension](https://marketplace.visualstudio.com/items?itemName=Lxlp.mythicscribe)

## 创建工作区 (Creating a Workspace)
VSCode 最方便的功能之一是能够创建“工作区 (Workspace)”，这本质上允许你持久地保留所有打开的文件并为你的项目使用自定义设置。要制作一个工作区，你可以从右键单击你想开始的文件夹开始：对于 Mythicmobs，这个文件夹可以是根文件夹，也可以是 [Pack](Packs) 的文件夹，这取决于你正在使用什么以及你想做什么

- 你可以通过右键单击文件夹并选择“Open with Code”来选择它
![Selecting a folder](https://i.imgur.com/pOPO9cI.png)
- 打开后，你可以导航到 `File > Save Workspace As...` 并选择一个有效的路径来创建新的工作区文件
![Creating a Workspace](https://imgur.com/2CWpJnK.png)
- 要再次打开工作区，你可以双击生成的工作区文件
![Workspace file](https://imgur.com/Ja7mZcg.png)

就这样！你刚刚创建了一个工作区，这将允许你更轻松地跟踪更改和编辑内容！


## 自定义工作区 (Customizing The Workspace)
创建工作区后，可以进行特定于工作区的设置，以便只有选定的工作区才会拥有它们，以免“弄乱”其他工作区域。
要访问它们，在打开工作区后，你可以导航到 `File > Preferences > Settings > Workspace` 并设置它们！
![Workspace Settings](https://imgur.com/OpWkcEG.png)


## 工作区实用工具 (Workspace Utilities)
##### 编辑文件 (Editing Files)
- 你可以直接在 VSCode 的资源管理器中创建、编辑和重命名文件及文件夹：只需右键单击相关文件夹/文件并选择你想做的事情
##### 固定标签页 (Pinning Tabs)
- 你可以通过右键单击标签页并选择 `Pin` 来固定重要的标签页。这不仅会保持它们打开，而且使用任何“关闭所有 (close all)”选项都不会关闭固定的标签页，它们将固定在标签页列表的开始处
##### 拆分视图 (Split View)
- 如果你需要同时处理技能和生物文件，你可以拆分其中一个，这样你就可以同时看到它们。为此，只需单击相关的打开标签页并选择“Split X”，其中 X 是所需的位置（上、下、左、右）
##### 批量更改 (Bulk Changes)
- 如果你想重命名一个 metaskill 或一个 mob，你可以：
  - 使用右侧的搜索和替换功能（放大镜图标）在所有工作区文件中更改它
  - 使用 `Change All Occurrences` 按钮（选择你要更改的单词并使用右键单击）更改该单词在其文件中的每一次出现
- 如果你需要同时编辑多行，你可以单击鼠标中键并在相关行上拖动它，在每一行上创建一个光标，并同时编辑它们


<!-- LINKS -->
[MythicScribe Extension]: https://marketplace.visualstudio.com/items?itemName=Lxlp.mythicscribe
