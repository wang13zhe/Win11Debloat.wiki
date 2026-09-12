# 如何贡献？

我们欢迎社区的贡献。你可以通过以下方式为 Win11Debloat 做出贡献：

- 在[此处](https://github.com/Raphire/Win11Debloat/issues/new?template=bug_report.yml)报告问题和 bug
- 在[此处](https://github.com/Raphire/Win11Debloat/issues/new?template=feature_request.yml)提交功能请求
- 测试 Win11Debloat
- 创建拉取请求
- 改进文档

# 测试 Win11Debloat

你可以帮助我们测试脚本的最新更改和新增内容。如果你遇到任何问题，请在[此处](https://github.com/Raphire/Win11Debloat/issues/new?template=bug_report.yml)报告。

> [!WARNING]
> Win11Debloat 的预发布版本供开发人员测试脚本使用。请勿在生产环境中使用！

你可以通过运行以下命令启动 Win11Debloat 的预发布版本：

```ps1
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -Dev
```

# 贡献代码

## 入门

### 复刻并克隆仓库

1. **复刻项目**：在 GitHub 上单击仓库页面右上角的“Fork”按钮。

2. **将仓库克隆**到本地计算机：

   ```powershell
   git clone https://github.com/YOUR-USERNAME/Win11Debloat.git
   cd Win11Debloat
   ```

3. **为你的贡献创建新分支**：

   ```powershell
   git checkout -b feature/your-feature-name
   ```

### 在本地运行脚本

1. 以管理员身份打开 PowerShell
2. 如有必要，启用脚本执行：

   ```powershell
   Set-ExecutionPolicy Bypass -Scope Process -Force
   ```

3. 导航到你的 Win11Debloat 目录
4. 运行脚本：

   ```powershell
   .\Win11Debloat.ps1
   ```

### 运行自动化测试

自动化测试使用 Pester 5，位于 `Tests` 目录中。它们涵盖注册表操作、应用移除、CLI/GUI 逻辑和配置处理。某些 Windows 行为已模拟，以便测试可以安全运行，但它们不能替代在 Windows 测试环境中的手动测试。

可以使用 bootstrap 选项自动在你的计算机上安装 Pester 并运行完整测试套件：

```powershell
.\Scripts\Run-Tests.ps1 -Bootstrap
```

初始设置后，你可以直接使用以下命令运行完整套件：

```powershell
.\Scripts\Run-Tests.ps1
```

在开发期间进行针对性测试运行时，你也可以直接调用 Pester：

```powershell
Invoke-Pester -Path .\Tests\Invoke-Changes.Tests.ps1 -Output Detailed
```

GitHub Actions 对拉取请求和推送到 `master` 运行相同的测试套件，使用 Windows PowerShell 5.1。

## 体系结构与设计

Win11Debloat 是一个 PowerShell 脚本，具有基于 WPF (Windows Presentation Foundation) 的 GUI 和命令行界面。CLI 提供了 GUI 的替代方案，允许通过命令行参数直接调用大多数功能。该项目使用数据驱动的体系结构，将功能和应用程序定义与应用它们的逻辑分离。

### 入口点

`Win11Debloat.ps1` 是主入口点，可以直接启动，也可以通过提供的启动器之一启动：

* `Run.bat` 启动本地下载的 `Win11Debloat.ps1` 副本。
* `Get.ps1` 下载 Win11Debloat 并启动 `Win11Debloat.ps1`。

`Get.ps1` 和 `Win11Debloat.ps1` 都支持[命令行参数](https://github.com/Raphire/Win11Debloat/wiki/Command-Line-Interface)，允许在不使用 GUI 的情况下配置和运行 Win11Debloat。

### 高层体系结构

`Win11Debloat.ps1` 加载配置和共享函数，然后通过 WPF GUI 或 CLI 路由执行。两个界面使用相同的底层功能和应用程序移除引擎。

```mermaid
flowchart TB
    Main[Win11Debloat.ps1] --> GUI[WPF GUI]
    Main --> CLI[CLI]

    Config["Config Files (JSON)"] --> GUI
    Config --> CLI

    GUI --> Changes[Apply Selected Changes]
    CLI --> Changes
    Config --> Changes

    Changes --> Regfiles[Regfiles]
    Changes --> Tools[Appx / WinGet]
```

### 项目结构

```text
Win11Debloat/
├── Win11Debloat.ps1             # 主 PowerShell 脚本
├── Run.bat                      # 本地启动器
├── Scripts/                     # 其他 PowerShell 脚本和函数
│   ├── Get.ps1                  # 下载并启动脚本
│   ├── Run-Tests.ps1            # Pester 测试运行器（可选引导 Pester）
│   ├── AppRemoval/              # 应用包移除逻辑
│   ├── CLI/                     # 命令行界面帮助程序
│   ├── Features/                # 功能应用、撤销、备份和还原逻辑
│   ├── FileIO/                  # 文件输入/输出帮助程序
│   ├── GUI/                     # GUI 窗口定义和逻辑
│   ├── Helpers/                 # 共享帮助程序函数
│   └── Threading/               # 线程处理实用程序
├── Config/
│   ├── Apps.json                # 支持移除的应用列表
│   ├── DefaultSettings.json     # 默认配置预设
│   ├── Features.json            # 所有功能及其元数据
│   └── LastUsedSettings.json    # 上次使用的配置（使用期间生成）
├── Regfiles/                    # 所有功能的注册表文件
│   ├── Undo/                    # 用于还原功能的注册表文件
│   └── Sysprep/                 # 用于 Sysprep 模式的注册表文件
├── Schemas/                     # XAML 视图和共享 GUI 资源
├── Assets/                      # 静态资产（图标、开始菜单模板）
├── Tests/                       # 脚本和 XAML 约定的 Pester 测试
├── Backups/                     # 注册表备份（使用期间生成）
└── Logs/                        # 脚本日志（使用期间生成）
```

## 实现指南

### 最佳实践

1. **全面测试**：在提交之前，始终在 Windows 测试环境中测试你的更改。这包括撤销调整以及以其他用户身份和 Sysprep 模式运行脚本。
2. **记录更改**：更新 `README.md`、wiki 和其他相关文档。
3. **遵循现有模式**：查看现有实现以获取指导。
4. **使用清晰的命名**：为功能、ID 和注册表文件选择描述性名称。
5. **最小更改**：注册表文件应只修改必要的内容。尽可能避免使用策略。
6. **注释你的代码**：在 PowerShell 脚本中为复杂逻辑添加注释说明你的理由。
7. **版本约束**：如果功能仅适用于特定 Windows 版本，请使用 `MinVersion` 和 `MaxVersion`。
8. **将拉取请求限制为 1 个功能**：将拉取请求限制为仅一个功能，这样更容易审查你的更改。

### 代码风格

- 在 PowerShell 脚本中使用 **4 个空格** 进行缩进
- 在 JSON 文件中使用 **2 个空格** 进行缩进
- 遵循现有命名约定
- 保持行长度合理
- 使用描述性变量名
- 如果可能，尽量将缩进限制在最多 4-5 级。
- 为图标使用 [Segoe Fluent 图标资产](https://learn.microsoft.com/en-us/windows/apps/design/iconography/segoe-fluent-icons-font)。

### 常见陷阱

贡献时避免这些常见错误：

1. **忘记 Get.ps1**：添加新的命令行参数时，贡献者通常会记得将其添加到 `Win11Debloat.ps1`，但忘记将相同的参数添加到 `Scripts/Get.ps1`。两个文件**必须**具有匹配的参数。

2. **缺少注册表文件**：对于基于注册表的功能，请创建一个 `Undo` 注册表文件以实现可逆性，并创建一个 `Sysprep` 注册表文件以将更改应用到其他用户和 Sysprep 模式。

3. **Sysprep 的注册表配置单元不正确**：Sysprep 注册表文件旨在将更改应用到其他用户。`HKEY_CURRENT_USER` 配置单元中的注册表项必须改用 `hkey_users\default`。确保更新文件中的**所有**注册表项。

4. **注册表文件位置错误**：
   - 主操作文件放在 `Regfiles/`
   - 撤销文件放在 `Regfiles/Undo/`
   - Sysprep 文件放在 `Regfiles/Sysprep/`

   将文件放在错误的目录中可能会导致脚本在尝试应用或撤销更改时失败。

5. **未测试撤销功能**：始终测试你的撤销注册表文件是否正确还原所有更改。

6. **未测试用户/Sysprep 功能**：始终测试你的功能在应用到其他用户或通过 Sysprep 应用到 Windows 默认用户时是否有效。可以在运行脚本后创建新用户来测试 Sysprep 更改。

7. **缺少类别**：没有 `Category` 字段（设置为 `null`）的功能不会出现在 GUI 中。对于仅命令行功能，这是有意为之，请确保在提交前这是你想要的。

8. **硬编码路径**：在编写 PowerShell 逻辑时，使用 `$PSScriptRoot` 和脚本变量而不是硬编码路径。这可确保脚本无论安装在何处都能正常工作。

## 实现新功能

### 添加对新应用的支持

> [!NOTE]
> 脚本会根据 Apps.json 文件中的应用信息自动生成 GUI 的应用选项。

要添加可通过 Win11Debloat 移除的新应用：

1. **查找 AppId**：对于 Appx 应用，使用以下命令查找包名称：

   ```powershell
   Get-AppxPackage | Select-Object Name, PackageFullName
   ```

   对于 WinGet 应用，使用 `winget list` 并使用其 `Id` 值。

2. **编辑 `Config/Apps.json`**：向 `"Apps"` 数组添加新条目：

   ```json
   {
     "FriendlyName": "Display Name",
     "AppId": "AppPackageIdentifier",
     "Description": "Brief description of the app",
     "SelectedByDefault": false,
     "Recommendation": "optional",
     "RemovalMethod": "Appx"
   }
   ```

   **字段描述**：

   - `FriendlyName`：在 GUI 中显示的显示名称。
   - `AppId`：来自 `Get-AppxPackage` 的包名称或来自 `winget list` 的 `Id`，具体取决于移除方法。当一个应用需要多个标识符时，请使用数组。
   - `Description`：在 GUI 中显示的应用的简要描述。
   - `SelectedByDefault`：仅对通常被视为臃肿软件的应用设置为 `true`，否则设置为 `false`。
   - `Recommendation`：指示建议移除该应用的强烈程度。以下之一：
     - `safe` — 对大多数用户来说可以安全移除
     - `optional` — 如果用户不需要该应用，可以安全移除
     - `unsafe` — 仅在用户知道自己在做什么时才应移除
   - `RemovalMethod`：用于移除应用的方法。以下之一：
     - `Appx` — 通过 `Remove-AppxPackage` 作为标准 Appx 包移除（大多数应用）
     - `WinGet` — 通过 WinGet (`winget uninstall`) 移除。用于非 Appx 应用，例如 Microsoft Copilot。

3. **遵循指南**：

   - 为 `FriendlyName` 使用清晰、用户友好的名称
   - 提供简要说明，解释应用的功能

### 添加新功能

功能在 `Config/Features.json` 中定义，可以通过注册表文件或 PowerShell 命令修改 Windows 设置。

> [!NOTE]
> 对于仅包含注册表更改的简单功能，除了添加相应的命令行参数外，主脚本中不需要实际编码。GUI 会使用 Features.json 文件中的信息自动构建。

#### 1a. 创建注册表文件

在 `Regfiles/` 目录中创建新的注册表文件：

- **禁用文件**：`Disable_YourFeature.reg`
- **启用文件**：`Undo/Enable_YourFeature.reg`（用于还原）
- **Sysprep 文件**：`Sysprep/Disable_YourFeature.reg`（用于 Sysprep 模式）

示例注册表文件结构：

```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\YourPath]
"SettingName"=dword:00000000
```

Sysprep 注册表文件应应用与正常操作相同的更改。将以 `HKEY_CURRENT_USER` 开头的注册表项的配置单元替换为 `hkey_users\default`。例如：

```reg
Windows Registry Editor Version 5.00

[hkey_users\default\Software\Microsoft\Windows\CurrentVersion\YourPath]
"SettingName"=dword:00000000
```

#### 1b. 实现功能逻辑

如果你的功能需要的不仅仅是应用注册表文件，请在主脚本的相应部分添加自定义逻辑。在大多数情况下，这涉及在 `Invoke-FeatureApply` 函数（位于 `Scripts/Features/Invoke-Changes.ps1`）中为你的新功能创建新条目。如果你的功能还需要自定义撤销逻辑（超简单的注册表文件导入），请在同一文件中的 `Invoke-FeatureUndo` 函数中添加相应的条目。

#### 2. 将功能添加到 Features.json

将你的功能添加到 `Config/Features.json` 中的 `"Features"` 数组：

```json
{
  "FeatureId": "YourFeatureId",
  "Label": "Short label describing the feature",
  "ToolTip": "Detailed explanation of what this feature does and its impact.",
  "Category": "Privacy & Suggested Content",
  "Priority": 1,
  "RegistryKey": "Disable_YourFeature.reg",
  "ApplyText": "Disabling your feature",
  "UndoLabel": "Short description for the undo",
  "ApplyUndoText": "Enabling your feature",
  "RegistryUndoKey": "Enable_YourFeature.reg",
  "RequiresReboot": false,
  "DisableWhenApplied": false,
  "MinVersion": null,
  "MaxVersion": null
}
```

**字段描述**：

- `FeatureId`：唯一标识符，必须与 Win11Debloat.ps1 和 Get.ps1 文件中的参数名称匹配。
- `Label`：在 UI 和 wiki 文档中显示的简短描述。
- `ToolTip`：功能作用的详细说明，用于 GUI 中的工具提示。
- `Category`：预定义类别之一（请参阅 Features.json 中的 Categories 数组），没有类别的功能不会加载到 GUI 中。
- `Priority`：可选。优先级值（整数）用于对类别中的功能进行排序。如果省略此字段，将根据 Features.json 文件中的顺序对功能进行排序。
- `RegistryKey`：要应用的注册表文件的文件名（在 Regfiles/ 目录中），如果功能不需要注册表更改，则为 null。
- `ApplyText`：应用功能时显示的消息。
- `UndoLabel`：UI 中显示的撤销的简短描述。
- `ApplyUndoText`：撤销功能时显示的消息。
- `RegistryUndoKey`：用于还原更改的注册表文件的文件名，如果功能不需要注册表更改，则为 null。
- `RequiresReboot`：可选布尔值。如果功能需要系统重新启动才能生效，则设置为 `true`。
- `DisableWhenApplied`：可选布尔值。如果功能没有支持的撤销方法，则设置为 `true`。
- `MinVersion`：最低 Windows 内部版本号（例如 "22000"）或 null。
- `MaxVersion`：最高 Windows 版本或 null。

#### 3. 添加命令行参数

向 `Win11Debloat.ps1` 和 `Scripts/Get.ps1` 都添加相应的参数，参数名称应与你在 `Features.json` 中定义的 FeatureId 匹配。在大多数情况下，这将是一个 switch 参数，例如：

```powershell
[switch]$YourFeatureId,
```

#### 4. 添加或更新测试

为新行为添加或更新 Pester 覆盖范围，然后运行完整套件。

### 将功能添加到默认预设

> [!IMPORTANT]
> 默认预设有意保持保守。添加到其中的功能应经过全面测试并广泛有益。如有疑问，请将该功能排除在默认预设之外。

默认预设（`Config/DefaultSettings.json`）定义了当用户以“默认模式”或使用 `-RunDefaults` 参数运行 Win11Debloat 时自动应用哪些功能。此预设应包含被广泛认为可以改善 Windows 体验且不会破坏功能的功能。

**何时将功能添加到默认预设：**

- 该功能移除明显的臃肿软件或干扰
- 该功能增强隐私而不破坏核心功能
- 该功能通常无争议且对大多数用户有益
- 如果需要，更改可以轻松还原

**何时不将功能添加到默认预设：**

- 该功能显著改变核心 Windows 行为
- 该功能可能会破坏某些用户的应用程序或工作流
- 该功能高度主观或基于偏好
- 该功能是实验性的或未经过全面测试

要将功能添加到默认预设，请编辑 `Config/DefaultSettings.json` 并向 `"Settings"` 数组添加新条目：

```json
{
  "Name": "YourFeatureId",
  "Value": true
}
```

**字段描述**：

- `Name`：必须与 Features.json 中的 `FeatureId` 完全匹配
- `Value`：设置为 `true` 以在默认模式下启用该功能

**示例：**

```json
{
  "Version": "1.0",
  "Settings": [
    {
      "Name": "CreateRestorePoint",
      "Value": true
    },
    {
      "Name": "DisableTelemetry",
      "Value": true
    },
    {
      "Name": "YourFeatureId",
      "Value": true
    }
  ]
}
```

### 添加类别

要添加用于组织功能的新类别：

- 向 `Config/Features.json` 中的 `"Categories"` 数组添加新类别条目：

  ```json
  {
    "CategoryId": "YourCategoryId",
    "Name": "Your Category Name",
    "Icon": "&#xE####;"
  }
  ```

> [!TIP]
> 为图标代码使用 [Segoe Fluent 图标资产](https://learn.microsoft.com/en-us/windows/apps/design/iconography/segoe-fluent-icons-font)。

### 添加 UI 组

UI 组允许功能在 GUI 中通过组合框（下拉列表）选择分组在一起。将组添加到 `Config/Features.json` 中的顶级 `"UiGroups"` 数组，并使用唯一的 `GroupId`：

```json
{
  "GroupId": "UniqueGroupId",
  "Label": "Display label for the group",
  "ToolTip": "Explanation of what this group controls",
  "Category": "Category Name",
  "Priority": 1,
  "Values": [
    {
      "Label": "Option 1",
      "FeatureIds": ["FeatureId1"]
    },
    {
      "Label": "Option 2",
      "FeatureIds": ["FeatureId2"]
    }
  ]
}
```

>[!IMPORTANT]
> 在添加组之前定义引用的功能。组的 `Values` 列表中的每个 `FeatureId` 必须已在 `Features.json` 的 `"Features"` 数组中定义。由组引用的功能通过该组显示，而不是作为独立控件显示。

## 提交拉取请求

1. **提交你的更改**，使用清晰、描述性的提交消息：

   ```powershell
   git add .
   git commit -m "Add feature: Description of your changes"
   ```

2. **推送到你的复刻**：

   ```powershell
   git push origin feature/your-feature-name
   ```

3. **在 GitHub 上创建拉取请求**：

   - 转到原始 Win11Debloat 仓库
   - 单击“新建拉取请求”
   - 选择你的复刻和分支
   - 提供更改的清晰描述。对于注册表更改，请包括使用的注册表项
   - 引用任何相关问题

4. **回应反馈**：准备好根据代码审查反馈进行调整。

# 有疑问？

如果你对贡献有疑问，请随时：

- 打开[讨论](https://github.com/Raphire/Win11Debloat/discussions)
- 对现有问题发表评论
- 在你的拉取请求中提问