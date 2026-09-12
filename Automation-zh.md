All of the functionality offered by Win11Debloat is available right from the command line. This allows you to not only run Win11Debloat directly from Powershell, but also integrate it in your existing setup/configuration scripts or automate it using Task Scheduler. You can find a few different examples below.

> [!TIP]
> Check out the Parameters section on [this page](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters) for a full list of all parameters that are supported by Win11Debloat. 

## Examples

### Example 1: Automatically download and run Win11Debloat

This example will automatically download and run the latest version of Win11Debloat. 4 parameters are passed to the script in this example: `-Silent` to ensure the script runs without requiring any user input, `-CreateRestorePoint` ensures a restore point is created before execution, `-RemoveApps` removes the [default selection](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#default-app-selection) of apps, and `-DisableTelemetry` disables telemetry.

```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -Silent -CreateRestorePoint -RemoveApps -DisableTelemetry
```

### Example 2: Run Win11Debloat in a background process

This example starts a new powershell process where the script is executed in a hidden window. The process points to the script at `C:\Win11Debloat\Win11Debloat.ps1`. The script is run with 2 parameters: `-Silent` to ensure the script runs without requiring any user input, and `-RunDefaults` which runs the [default settings](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings) automatically. `-Verb RunAs` ensures the command is run as administrator.

```Powershell
Start-Process powershell.exe -PassThru -ArgumentList "-executionpolicy bypass -WindowStyle Hidden -File C:\Win11Debloat\Win11Debloat.ps1 -Silent -RunDefaults" -Verb RunAs
```
### Example 3: Automate with Task Scheduler

This example will use [Task Scheduler](https://learn.microsoft.com/en-us/windows/win32/taskschd/about-the-task-scheduler) to execute Win11Debloat. Task Scheduler is a built-in Windows utility that allows users to automate the execution of scripts, programs, or tasks at specified times or events. In the case of this example we'll create a basic task that runs when you sign in.

First, open Task Scheduler and create a basic task

![Image](https://github.com/user-attachments/assets/b287ea2b-ec8a-4144-9c65-aa8b186373ff)

Choose a name for the task

![Image](https://github.com/user-attachments/assets/af13603f-8c77-4149-9b39-b0787029cf72)

Set the start trigger to 'When I log on' to ensure the script is run after the user logs on.

![Image](https://github.com/user-attachments/assets/96ae5895-18b3-47f2-9265-cbd1aae2ee23)

Set action type to `Start a program`.

![Image](https://github.com/user-attachments/assets/c9070a32-9d2f-482c-b1ac-974be7439a56)

Set program to `powershell.exe`, and set arguments to the script file path and add any parameters you want to use at the end, with spaces in between. Below are a few different options. For these examples the script is run with the `-Silent` and `-RunDefaults` parameters.

**Option 1**

Run the script using a locally saved copy at `C:\Win11Debloat\Win11Debloat.ps1`.
```Powershell
"C:\Win11Debloat\Win11Debloat.ps1" -RunDefaults -Silent
```

**Option 2**

Run the script in a hidden window, using a locally saved copy at `C:\Win11Debloat\Win11Debloat.ps1`.
```Powershell
-WindowStyle Hidden "C:\Win11Debloat\Win11Debloat.ps1" -RunDefaults -Silent
```

**Option 3**

Automatically download & run the latest version of the script.
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RunDefaults -Silent
```

![Image](https://github.com/user-attachments/assets/90dd5720-6a9f-40db-8d3b-c34e10de85a5)

Next, make sure to tick `Open the Properties dialog for this task when I click Finish`, then click `Finish`.

![Image](https://github.com/user-attachments/assets/75c51e8d-9c40-49e7-81ac-4fafcb9356d6)

Now the Properties window will open, make sure to select the correct user here and tick `Run with highest privileges`. 

![image](https://github.com/user-attachments/assets/7757ce8b-b6de-4ca1-9cb2-0a2c61476157)

And you're done! The script should now automatically run every time you log on.aWin11Debloat 提供的所有功能都可以直接从命令行使用。这不仅允许你直接从 PowerShell 运行 Win11Debloat，还可以将其集成到现有的安装/配置脚本中，或使用任务计划程序将其自动化。你可以在下面找到几个不同的示例。

> [!TIP]
> 查看[此页面](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters)上的“参数”部分，了解 Win11Debloat 支持的所有参数的完整列表。

## 示例

### 示例 1：自动下载并运行 Win11Debloat

此示例将自动下载并运行最新版本的 Win11Debloat。在此示例中，有 4 个参数传递给脚本：`-Silent` 确保脚本在不需要任何用户输入的情况下运行，`-CreateRestorePoint` 确保在执行前创建还原点，`-RemoveApps` 移除[默认选择](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#default-app-selection)的应用，`-DisableTelemetry` 禁用遥测。

```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -Silent -CreateRestorePoint -RemoveApps -DisableTelemetry
```

### 示例 2：在后台进程中运行 Win11Debloat

此示例启动一个新的 PowerShell 进程，脚本在隐藏窗口中执行。该进程指向 `C:\Win11Debloat\Win11Debloat.ps1` 处的脚本。脚本使用 2 个参数运行：`-Silent` 确保脚本在不需要任何用户输入的情况下运行，`-RunDefaults` 自动运行[默认设置](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings)。`-Verb RunAs` 确保命令以管理员身份运行。

```Powershell
Start-Process powershell.exe -PassThru -ArgumentList "-executionpolicy bypass -WindowStyle Hidden -File C:\Win11Debloat\Win11Debloat.ps1 -Silent -RunDefaults" -Verb RunAs
```
### 示例 3：使用任务计划程序自动化

此示例将使用[任务计划程序](https://learn.microsoft.com/en-us/windows/win32/taskschd/about-the-task-scheduler)执行 Win11Debloat。任务计划程序是 Windows 内置实用工具，允许用户在指定的时间或事件自动执行脚本、程序或任务。在此示例中，我们将创建一个在登录时运行的基本任务。

首先，打开任务计划程序并创建基本任务

![Image](https://github.com/user-attachments/assets/b287ea2b-ec8a-4144-9c65-aa8b186373ff)

为任务选择一个名称

![Image](https://github.com/user-attachments/assets/af13603f-8c77-4149-9b39-b0787029cf72)

将启动触发器设置为“当我登录时”，以确保脚本在用户登录后运行。

![Image](https://github.com/user-attachments/assets/96ae5895-18b3-47f2-9265-cbd1aae2ee23)

将操作类型设置为 `启动程序`。

![Image](https://github.com/user-attachments/assets/c9070a32-9d2f-482c-b1ac-974be7439a56)

将程序设置为 `powershell.exe`，并将参数设置为脚本文件路径，然后在末尾添加你要使用的任何参数，中间用空格分隔。以下是几个不同的选项。对于这些示例，脚本使用 `-Silent` 和 `-RunDefaults` 参数运行。

**选项 1**

使用本地保存的副本 `C:\Win11Debloat\Win11Debloat.ps1` 运行脚本。
```Powershell
"C:\Win11Debloat\Win11Debloat.ps1" -RunDefaults -Silent
```

**选项 2**

使用本地保存的副本 `C:\Win11Debloat\Win11Debloat.ps1` 在隐藏窗口中运行脚本。
```Powershell
-WindowStyle Hidden "C:\Win11Debloat\Win11Debloat.ps1" -RunDefaults -Silent
```

**选项 3**

自动下载并运行最新版本的脚本。
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RunDefaults -Silent
```

![Image](https://github.com/user-attachments/assets/90dd5720-6a9f-40db-8d3b-c34e10de85a5)

接下来，确保勾选 `单击“完成”时，为此任务打开属性对话框`，然后单击 `完成`。

![Image](https://github.com/user-attachments/assets/75c51e8d-9c40-49e7-81ac-4fafcb9356d6)

现在将打开属性窗口，确保在此处选择正确的用户，并勾选 `使用最高权限运行`。

![image](https://github.com/user-attachments/assets/7757ce8b-b6de-4ca1-9cb2-0a2c61476157)

完成！脚本现在应该会在你每次登录时自动运行。