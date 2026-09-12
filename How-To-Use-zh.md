## 启动脚本

> [!Warning]
> 我们已尽力确保此脚本不会意外破坏任何操作系统功能，但使用风险自负！如果你遇到任何问题，请在[此处](https://github.com/Raphire/Win11Debloat/issues)报告。

### 快速方法

通过 PowerShell 自动下载并运行脚本。使用此方法时，任何文件都将下载到 `%temp%/Win11Debloat`。脚本完成后，这些文件将自动清理。

1. 打开 PowerShell 或终端，最好以管理员身份打开。
2. 将以下命令复制并粘贴到 PowerShell 中：

```PowerShell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/")))
```

3. 等待脚本自动下载 Win11Debloat。
4. 仔细阅读并遵循屏幕上的说明。

此方法支持命令行参数以自定义脚本的行为。请单击[此处](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters)了解更多信息。

### 传统方法

手动下载并运行脚本。

1. [下载最新版本的脚本](https://github.com/Raphire/Win11Debloat/releases/latest)，并将 .ZIP 文件解压到所需位置。
2. 导航到 Win11Debloat 文件夹
3. 双击 `Run.bat` 文件以启动脚本。注意：如果控制台窗口立即关闭且没有任何反应，请尝试下面的高级方法。
4. 接受 Windows UAC 提示以管理员身份运行脚本，这是脚本正常运行所必需的。
5. 仔细阅读并遵循屏幕上的说明。

### 高级方法

手动下载脚本并通过 PowerShell 运行脚本。推荐高级用户使用。

1. [下载最新版本的脚本](https://github.com/Raphire/Win11Debloat/releases/latest)，并将 .ZIP 文件解压到所需位置。
2. 以管理员身份打开 PowerShell 或终端。
3. 通过输入以下命令临时启用 PowerShell 执行：

```PowerShell
  Set-ExecutionPolicy Unrestricted -Scope Process -Force
```

4. 在 PowerShell 中，导航到文件解压到的目录。示例：`cd c:\Win11Debloat`
5. 现在通过输入以下命令运行脚本：

```PowerShell
  .\Win11Debloat.ps1
```

6. 仔细阅读并遵循屏幕上的说明。

此方法支持命令行参数以自定义脚本的行为。请单击[此处](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters)了解更多信息。

## 用法

Win11Debloat 提供了用户友好的图形界面以及强大的命令行界面 (CLI)。

### 图形界面

默认情况下，Win11Debloat 会启动一个交互式安装向导，旨在引导你逐步完成整个自定义过程。在此处，你可以选择要移除的应用程序、切换系统设置，以及选择要将更改应用到哪个用户帐户。选择所需的更改后，你可以查看所有待处理的更改，并选择创建系统还原点。确认后，Win11Debloat 将自动应用你选择的更改。

<img alt="win11debloat 调整界面" src="https://github.com/user-attachments/assets/e2d033e8-a20d-4477-aee5-6f13e3ab1b44" />

### 命令行界面

Win11Debloat 强大的命令行界面 (CLI) 允许你直接从终端应用更改。单击[此处](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface)了解更多信息。

<img alt="命令行界面" src="https://github.com/user-attachments/assets/001394b6-6406-4c6e-9f39-e304e6674684" />