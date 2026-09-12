## 替换开始菜单中的固定应用布局

Win11Debloat 可以为特定用户，或所有现有及新用户，替换 Windows 11 开始菜单中固定应用的布局。该脚本通过将负责存储固定应用列表的二进制 `start2.bin` 文件替换为提供的模板文件来实现此目的。要获取自己的模板文件，只需在开始菜单中创建所需的固定应用布局，然后从 `%localappdata%\Packages\Microsoft.Windows.StartMenuExperienceHost_cw5n1h2txyewy\LocalState\` 复制 `start2.bin` 文件。然后，你可以将此文件用于其他用户，甚至其他计算机。

> [!CAUTION]
> 请确保使用来自版本 22621 或更高版本 Windows 安装的有效 `start2.bin` 文件作为模板。使用无效文件将导致开始菜单布局还原为 Windows 默认值，并可能导致其他问题。

要替换开始菜单，请使用 `-ReplaceStart` 或 `-ReplaceStartAllUsers` 参数启动脚本，后跟模板文件的完整路径。示例：
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -ReplaceStart "C:/start2.bin"
```

## 以其他用户身份运行

Win11Debloat 可以将更改应用到其他用户配置文件，而不是当前登录的用户。这允许你快速将更改应用到多个用户，而无需切换帐户。它还使得可以为没有管理员权限的用户运行脚本。

> [!IMPORTANT]
> 指定的用户必须至少登录一次，Win11Debloat 才能对该帐户进行任何更改。

要以其他用户身份运行 Win11Debloat，只需在系统询问要将更改应用到哪个用户时，在图形界面中选择 `其他用户` 选项，然后输入该帐户的用户名。你也可以通过命令行界面以其他用户身份运行。为此，只需使用 `-User` 参数执行脚本，后跟用户帐户的名称。

示例：
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -User "Jack"
```

请注意，默认情况下，无论选择哪个用户，应用仍会为所有用户卸载。你可以通过使用 `-AppRemovalTarget` 参数指定用户来更改此行为。只需在命令中指定用户名，或使用 `CurrentUser` 为当前登录用户卸载应用。

示例：
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RemoveApps -AppRemovalTarget "Raphire"
```

## Sysprep 模式

Win11Debloat 中的 Sysprep 模式允许你将更改应用到 Windows 安装的默认用户配置文件。这可确保在运行脚本后创建的任何新用户帐户都会自动应用所有更改。

> [!NOTE]
> 由于技术限制，在 Sysprep 模式中所做的某些更改只会在新用户首次登录后应用。这意味着这些更改在用户注销并再次登录之前不会可见。

要使用 Sysprep 模式，请使用 `-Sysprep` 参数启动 Win11Debloat。

示例：
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -Sysprep
```

你可以将 `-Sysprep` 参数与[其他参数](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters)结合使用。例如，如果你希望在 Sysprep 模式下快速应用推荐的更改，且在运行时不需要任何用户输入，可以使用 -Sysprep、-RunDefaults 和 -Silent 参数运行脚本：
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -Sysprep -RunDefaults -Silent
```

### Windows 审核模式
借助 Sysprep 模式，Win11Debloat 甚至可以在创建任何帐户之前对 Windows 映像进行更改。为此，你首先需要在 OOBE（开箱体验）屏幕中按 **CTRL+SHIFT+F3** 进入 Windows 审核模式。这会将计算机启动到 Windows 内置管理员帐户。然后，以管理员身份启动新的 Powershell 窗口，并如上所述使用 `-Sysprep` 参数启动脚本。脚本完成后，只需退出 Windows 审核模式即可完成！所有用户帐户都将自动应用这些更改。

有关 Windows 审核模式的详细信息，请参阅 Microsoft 的[这篇文章](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/boot-windows-to-audit-mode-or-oobe?view=windows-11)。