欢迎访问 Win11Debloat wiki。请从右侧边栏选择你的主题。

## 关于 Win11Debloat

Win11Debloat 是一个轻量级、易于使用的 PowerShell 脚本，允许你快速精简和自定义 Windows 体验。它可以移除预安装的臃肿软件应用、禁用遥测、移除侵入性界面元素等等。该脚本还包含许多系统管理员和高级用户会喜欢的功能。例如强大的命令行界面、对 Windows 审核模式的支持以及更改其他 Windows 用户的选项。

<img alt="win11debloat 调整界面" src="https://github.com/user-attachments/assets/9d677ff7-7e54-407c-9c17-3ce6e5ff6af9" />

## 常见问题

### 支持哪些版本的 Windows？

Win11Debloat 适用于 Windows 10 和 Windows 11。但是，某些功能可能仅限于特定的 Windows 版本。

### 默认设置中包含了哪些更改？

在[此页面](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings)上，你可以找到默认设置中包含的所有更改的完整列表。

### 我可以撤销 Win11Debloat 所做的更改吗？

Win11Debloat 所做的所有更改都可以轻松还原，几乎所有应用都可以通过 Microsoft Store 重新安装。大多数更改可以通过再次运行脚本并取消选中要撤销的调整来还原。还可以通过还原注册表备份来撤销脚本更改的所有系统注册表设置。单击[此处](https://github.com/Raphire/Win11Debloat/wiki/Reverting-Changes)了解更多信息。

### 为什么某些设置显示“由你的组织管理”？

与消息可能暗示的相反，你的计算机/浏览器实际上并未由任何组织管理。此消息出现是因为 Win11Debloat 使用本地计算机策略来更改 Windows 和 Microsoft Edge 中的某些设置。策略通常由组织用于更改和锁定某些设置，这就是出现此消息的原因。我们尽可能避免使用策略，但对于某些设置，这是应用相应更改的唯一方法。如果你愿意，可以通过[还原更改](https://github.com/Raphire/Win11Debloat/wiki/Reverting-Changes)来移除此消息。

### 为什么某些 Windows 疑难解答不再工作？

Microsoft 已将一些以前内置的疑难解答移至单独的 `获取帮助` 应用。如果你移除了此应用，可以在[此处](https://apps.microsoft.com/detail/9pkdzbmv1h3t)重新安装。