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
借助 Sysprep 模式，Win11Debloat 甚至可以在创建任何帐户之前对 Windows 映像进行更改。为此，你首先需要在 OOBE（开箱体验）屏幕中按 **CTRL+SHIFT+F3** 进入 Windows 审核模式。这会将计算机启动到 Windows 内置管理员帐户。然后，以管理员身份启动新的 PowerShell 窗口，并如上所述使用 `-Sysprep` 参数启动脚本。脚本完成后，只需退出 Windows 审核模式即可完成！所有用户帐户都将自动应用这些更改。

有关 Windows 审核模式的详细信息，请参阅 Microsoft 的[这篇文章](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/boot-windows-to-audit-mode-or-oobe?view=windows-11)。

Win11Debloat 可以从你的电脑中移除各种应用程序，无论是来自 Microsoft、HP 等 OEM 的应用，还是 TikTok 等第三方应用。该脚本使用 Windows 内置的包管理工具 [Appx](https://learn.microsoft.com/en-us/powershell/module/appx/) 和 [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/) 来移除应用。

## 支持的应用

以下是 Win11Debloat 可以移除的所有应用程序列表。请访问[此页面](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#default-app-selection)查看其中哪些应用被选为默认选择。

| 名称 | 描述 | App ID |
| --- | --- | --- |
| 3D Builder | 基本 3D 建模软件 | Microsoft.3DBuilder |
| 3D Viewer | 3D 模型查看器 | Microsoft.Microsoft3DViewer |
| ACG Media Player | 媒体播放器应用 | ACGMediaPlayer |
| Actipro Software | 可能是 UI 控件或软件组件，通常由 OEM 捆绑 | ActiproSoftwareLLC |
| Adobe Photoshop Express | 来自 Adobe 的基本照片编辑应用 | AdobeSystemsIncorporated.AdobePhotoshopExpress |
| 闹钟和时钟 | 闹钟和时钟应用 | Microsoft.WindowsAlarms |
| Amazon | Amazon 购物应用 | Amazon.com.Amazon |
| Asphalt 8 | 赛车游戏 | Asphalt8Airborne |
| Autodesk SketchBook | 数字绘图和素描应用 | AutodeskSketchBook |
| 必应财经 | 通过必应提供的财经新闻和跟踪（已停用） | Microsoft.BingFinance |
| 必应美食 | 通过必应提供的食谱和美食新闻（已停用） | Microsoft.BingFoodAndDrink |
| 必应健康 | 通过必应提供的健康和健身跟踪/新闻（已停用） | Microsoft.BingHealthAndFitness |
| 必应新闻 | 通过必应提供的新闻聚合器（已被 Microsoft News/Start 取代） | Microsoft.BingNews |
| 必应搜索 | 来自 Microsoft 必应的 Web 搜索（集成到 Windows 搜索） | Microsoft.BingSearch |
| 必应体育 | 通过必应提供的体育新闻和比分（已停用） | Microsoft.BingSports |
| 必应翻译 | 通过必应提供的翻译服务 | Microsoft.BingTranslator |
| 必应旅行 | 通过必应提供的旅行规划和新闻（已停用） | Microsoft.BingTravel |
| 必应天气 | 通过必应提供的天气预报 | Microsoft.BingWeather |
| Bubble Witch 3 | 来自 King 的益智游戏 | king.com.BubbleWitch3Saga |
| Caesars Slots | 赌场老虎机游戏 | CaesarsSlotsFreeCasino |
| 计算器 | 计算器应用 | Microsoft.WindowsCalculator |
| 相机 | 用于使用内置或连接的相机的相机应用 | Microsoft.WindowsCamera |
| Candy Crush Saga | 来自 King 的益智游戏 | king.com.CandyCrushSaga |
| Candy Crush Soda | 来自 King 的益智游戏 | king.com.CandyCrushSodaSaga |
| Clipchamp | 来自 Microsoft 的视频编辑器 | Clipchamp.Clipchamp |
| Cooking Fever | 餐厅模拟游戏 | COOKINGFEVER |
| Copilot+ AI Hub | Copilot+ AI Hub 应用（Windows 11 24H2+） | Microsoft.Windows.AIHub |
| Cortana | Microsoft Cortana 语音助手（已停用） | Microsoft.549981C3F5F10 |
| 跨设备体验 | 文件资源管理器、相机等中的手机集成（手机连接功能的一部分） | MicrosoftWindows.CrossDevice |
| CyberLink Media Suite | 多媒体软件套件（通常由 OEM 预安装） | CyberLinkMediaSuiteEssentials |
| Dell Digital Delivery Services | 用于交付预购软件的 Dell OEM 软件 | DellInc.DellDigitalDelivery |
| Dell Mobile Connect | 用于将 Android/iOS 手机连接到 PC 的 Dell OEM 应用（已被手机连接取代） | DellInc.DellMobileConnect |
| Dell SupportAssist | Dell OEM 支持、诊断和更新工具 | DellInc.DellSupportAssistforPCs |
| Dev Home | 开发人员仪表板和工具配置实用程序（已停用） | Microsoft.Windows.DevHome |
| Disney Magic Kingdoms | Disney 主题公园建造游戏 | DisneyMagicKingdoms |
| Disney+ | Disney+ 流媒体服务应用 | Disney.37853FC22B2CE |
| Drawboard PDF | PDF 查看和注释应用，通常侧重于笔输入 | DrawboardPDF |
| Duolingo | 语言学习应用 | Duolingo-LearnLanguagesforFree |
| Eclipse Manager | 通常与特定 OEM 软件或实用程序相关（例如用于管理屏幕设置） | EclipseManager |
| Facebook | Facebook 社交媒体应用 | FACEBOOK.FACEBOOK |
| 家庭安全 | 用于管理家庭帐户和设置的家庭安全应用 | MicrosoftCorporationII.MicrosoftFamily |
| FarmVille 2 | 农场模拟游戏 | FarmVille2CountryEscape |
| 反馈中心 | 用于向 Microsoft 提供有关 Windows 反馈的应用 | Microsoft.WindowsFeedbackHub |
| Flipboard | 以杂志风格呈现的新闻和社交网络聚合器 | Flipboard |
| 获取帮助 | 某些 Windows 11 疑难解答和支持交互所需 | Microsoft.GetHelp |
| 开始使用 | Windows 的提示和介绍指南（在 Windows 11 中无法卸载） | Microsoft.Getstarted |
| Hidden City | 隐藏物品益智冒险游戏 | HiddenCity |
| HP AI Experience Center | HP OEM 软件，AI 增强功能和支持 | AD2F1837.HPAIExperienceCenter |
| HP Connected Music | HP OEM 音乐软件（可能已停用） | AD2F1837.HPConnectedMusic |
| HP Connected Photo | HP OEM 照片软件，与 Snapfish 集成（可能已停用） | AD2F1837.HPConnectedPhotopoweredbySnapfish |
| HP Desktop Support Utilities | 提供桌面支持工具的 HP OEM 软件 | AD2F1837.HPDesktopSupportUtilities |
| HP Easy Clean | 用于系统清理或优化的 HP OEM 软件 | AD2F1837.HPEasyClean |
| HP File Viewer | 用于查看特定文件类型的 HP OEM 软件 | AD2F1837.HPFileViewer |
| HP JumpStarts | 用于教程、应用发现或快速访问 HP 功能的 HP OEM 软件 | AD2F1837.HPJumpStarts |
| HP PC Hardware Diagnostics | 用于 PC 硬件诊断的 HP OEM 软件 | AD2F1837.HPPCHardwareDiagnosticsWindows |
| HP Power Manager | 用于管理电源设置和电池的 HP OEM 软件 | AD2F1837.HPPowerManager |
| HP Printer Control | 用于管理 HP 打印机的 HP OEM 软件 | AD2F1837.HPPrinterControl |
| HP Privacy Settings | 用于管理隐私设置的 HP OEM 软件 | AD2F1837.HPPrivacySettings |
| HP QuickDrop | 用于设备间快速文件传输的 HP OEM 软件 | AD2F1837.HPQuickDrop |
| HP QuickTouch | HP OEM 软件，可能用于触摸特定快捷方式或控制 | AD2F1837.HPQuickTouch |
| HP Registration | 用于产品注册的 HP OEM 软件 | AD2F1837.HPRegistration |
| HP Support Assistant | 用于支持、更新和故障排除的 HP OEM 软件 | AD2F1837.HPSupportAssistant |
| HP Sure Shield AI | HP OEM 安全软件，可能是基于 AI 的威胁防护 | AD2F1837.HPSureShieldAI |
| HP System Information | 用于显示系统信息的 HP OEM 软件 | AD2F1837.HPSystemInformation |
| HP Welcome | 提供欢迎体验或初始设置帮助的 HP OEM 软件 | AD2F1837.HPWelcome |
| HP WorkWell | 专注于健康的 HP OEM 软件，可能包含休息提醒或人体工程学提示 | AD2F1837.HPWorkWell |
| Hulu | Hulu 流媒体服务应用 | HULULLC.HULUPLUS |
| iHeartRadio | 互联网电台流媒体应用 | iHeartRadio |
| Instagram | Instagram 社交媒体应用 | Facebook.Instagram |
| Lenovo Vantage | Lenovo OEM 中心应用，用于设备设置、更新和支持 | E046963F.LenovoCompanion |
| Lenovo Vantage Service | Lenovo Vantage 的后台服务组件 | LenovoCompanyLimited.LenovoVantageService |
| LG Monitor App | 用于控制 LG 显示器的 LG OEM 软件，如果你连接了 LG 显示器，Windows 更新可能会静默重新安装此应用 | LGElectronics.LGMonitorApp |
| LinkedIn | LinkedIn 职业社交应用 | LinkedInforWindows |
| Live Wallpaper | 动态壁纸应用 | Sidia.LiveWallpaper |
| 邮件和日历 | 邮件和日历应用套件（已停用） | Microsoft.windowscommunicationsapps |
| March of Empires | 策略游戏 | MarchofEmpires |
| 媒体播放器 | 现代媒体播放器（取代 Groove 音乐，播放本地音频/视频） | Microsoft.ZuneMusic |
| 消息 | 消息应用，通常与 Skype 集成（大部分已停用） | Microsoft.Messaging |
| Microsoft 365 伴侣 | Microsoft 365（商业版）日历、文件和人员迷你应用，如果由 Microsoft 365 管理员启用，这些应用可能会重新安装 | Microsoft.M365Companions |
| Microsoft Copilot | 集成到 Windows 中的 AI 助手 | XP9CXNGPPJ97XX |
| Microsoft Edge | Windows 的默认浏览器，警告：移除此应用还会移除 Windows 沙盒中唯一的浏览器，并可能影响其他应用 | Microsoft.Edge, XPFFTQ037JWMHS |
| Microsoft Journal | 针对笔输入优化的数字笔记应用 | Microsoft.MicrosoftJournal |
| Microsoft 新闻 | 新闻聚合器（取代必应新闻，现为 Microsoft Start 的一部分） | Microsoft.News |
| Microsoft PC Manager | Microsoft PC Manager 系统清理和优化工具（通常预安装） | Microsoft.PCManager |
| Microsoft Store | Microsoft Store，警告：如果移除，此应用无法轻松重新安装！ | Microsoft.WindowsStore |
| Microsoft Teams（新） | 新的 Microsoft Teams 应用（工作/学校或个人） | MSTeams |
| Microsoft Teams（旧） | 旧的 Microsoft Teams 个人版（MS Store 版本） | MicrosoftTeams |
| Microsoft To Do | 待办事项列表和任务管理应用 | Microsoft.Todos |
| 混合现实门户 | Windows 混合现实头戴显示设备的门户 | Microsoft.MixedReality.Portal |
| 电影和电视 | 用于租借/购买/播放视频内容的电影和电视应用（已更名为“Films & TV”） | Microsoft.ZuneVideo |
| myHP | HP OEM 中心应用，用于设备信息、支持和服务 | AD2F1837.myHP |
| Netflix | Netflix 流媒体服务应用 | 4DF9E0F8.Netflix |
| 网络速度测试 | 互联网连接速度测试实用程序 | Microsoft.NetworkSpeedTest |
| 记事本 | 记事本文本编辑器应用 | Microsoft.WindowsNotepad |
| NYT Crossword | 纽约时报填字游戏应用 | NYTCrossword |
| Office 中心 | 用于访问 Microsoft Office 应用和文档的中心（Microsoft 365 应用的前身） | Microsoft.MicrosoftOfficeHub |
| One Calendar | 日历聚合应用 | OneCalendar |
| One Connect | 移动运营商管理应用（已被移动套餐取代） | Microsoft.OneConnect |
| OneDrive | OneDrive 消费者云存储客户端 | Microsoft.OneDrive |
| OneNote | 数字笔记应用（通用 Windows 平台版本） | Microsoft.Office.OneNote |
| Windows 版 Outlook | 新的 Windows 版 Outlook 邮件客户端 | Microsoft.OutlookForWindows |
| 画图 | 经典画图（传统 2D 画图应用程序） | Microsoft.Paint |
| 画图 3D | 画图 3D（具有 3D 功能的现代画图应用程序） | Microsoft.MSPaint |
| Pandora | Pandora 音乐流媒体应用 | PandoraMediaInc |
| 人脉 | 邮件和日历所需并随其提供（已停用） | Microsoft.People |
| 手机连接 | 手机连接（将 Android/iOS 手机连接到 PC） | Microsoft.YourPhone |
| 照片 | 默认照片查看和基本编辑应用 | Microsoft.Windows.Photos |
| Phototastic Collage | 照片拼贴创建应用 | PhototasticCollage |
| PicsArt | 照片编辑和创意应用 | PicsArt-PhotoStudio |
| Polarr Photo Editor | 照片编辑应用（学术版） | PolarrPhotoEditorAcademicEdition |
| Power Automate | 桌面自动化工具（RPA） | Microsoft.PowerAutomateDesktop |
| Power BI | 业务分析服务客户端 | Microsoft.MicrosoftPowerBIForWindows |
| Prime Video | Amazon Prime Video 流媒体服务应用 | AmazonVideo.PrimeVideo |
| 打印 3D | 3D 打印准备软件 | Microsoft.Print3D |
| 快速助手 | 远程协助工具 | MicrosoftCorporationII.QuickAssist |
| 远程桌面 | 远程桌面客户端应用 | Microsoft.RemoteDesktop |
| Royal Revolt | 塔防/策略游戏 | flaregamesGmbH.RoyalRevolt |
| Skype（通用 Windows 平台） | Skype 通信应用，通用 Windows 平台版本（已停用） | Microsoft.SkypeApp |
| Sling TV | 直播电视流媒体服务应用 | SlingTV |
| 截图工具 | 截图工具（屏幕截图和注释工具） | Microsoft.ScreenSketch |
| 纸牌集合 | 纸牌游戏集合 | Microsoft.MicrosoftSolitaireCollection |
| 录音机 | 基本音频录制应用 | Microsoft.WindowsSoundRecorder |
| Spotify | Spotify 音乐流媒体应用 | SpotifyAB.SpotifyMusic |
| 便笺 | 数字便笺应用（已停用，由 OneNote 取代） | Microsoft.MicrosoftStickyNotes |
| Sway | 演示和故事叙述应用 | Microsoft.Office.Sway |
| TikTok | TikTok 短视频应用 | BytedancePte.Ltd.TikTok |
| TuneIn Radio | 互联网电台流媒体应用 | TuneInRadio |
| 白板 | 数字协作白板应用 | Microsoft.Whiteboard |
| 小组件体验 | 此应用为 Windows 小组件“我的源”提供支持 | Microsoft.StartExperiencesApp |
| 小组件平台运行时 | Windows 小组件正常运行所需的运行时 | Microsoft.WidgetsPlatformRuntime |
| Windows 地图 | 地图和导航应用 | Microsoft.WindowsMaps |
| Windows 终端 | Windows 11 中的默认终端应用（命令提示符、PowerShell、WSL），警告：如果你从 Windows 终端启动 Win11Debloat，请勿移除，否则会导致脚本失败。 | Microsoft.WindowsTerminal |
| Windows Web 体验包 | 帮助通过 Microsoft Store 提供和更新某些功能，如小组件 | MicrosoftWindows.Client.WebExperience |
| WinZip | 文件压缩和解压缩实用程序（通用 Windows 平台版本） | WinZipUniversal |
| Xbox 主机伴侣 | 旧 Xbox 主机伴侣应用（已停用） | Microsoft.XboxApp |
| Xbox 游戏覆盖 | 游戏覆盖，某些游戏需要/有用（Xbox Game Bar 的一部分） | Microsoft.XboxGameOverlay |
| Xbox 游戏应用 | 现代 Xbox 游戏应用，安装某些 PC 游戏所需 | Microsoft.GamingApp |
| Xbox 游戏覆盖 | 游戏覆盖，某些游戏需要/有用（Xbox Game Bar 的一部分） | Microsoft.XboxGamingOverlay |
| Xbox 身份提供程序 | Xbox 登录框架，某些游戏和 Xbox 服务所需 | Microsoft.XboxIdentityProvider |
| Xbox 语音转文本 | 某些游戏所需的无障碍功能，警告：此应用无法轻松重新安装！ | Microsoft.XboxSpeechToTextOverlay |
| Xbox TCUI 框架 | UI 框架，似乎为 Microsoft Store、照片和某些游戏所需 | Microsoft.Xbox.TCUI |

## 通过 CLI 移除应用

Win11Debloat 包含通过命令行而不是正常用户界面移除应用的选项。例如，你可以通过使用 `-RemoveApps` 参数启动脚本，并使用 `-Apps` 参数提供要移除的逗号分隔应用列表，来快速移除特定应用。如果完全省略 `-Apps` 参数，则将移除 `Apps.json` 文件中定义的默认应用选择。

> [!IMPORTANT]
> 请注意，使用 `-Apps` 提供的应用名称必须与 `Apps.json` 文件中写入的应用 `AppId` 匹配。`Apps.json` 文件中未找到的任何应用都不会被卸载，以防止意外移除错误的应用。

移除 `Phone Link` 和 `Cross Device Experience` 应用的示例：
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RemoveApps -Apps "Microsoft.YourPhone,MicrosoftWindows.CrossDevice"
```

还可以移除某些应用子集，例如移除游戏相关应用和 HP 特定应用。

移除游戏相关应用的示例：
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RemoveGamingApps
```

默认情况下，Win11Debloat 将为所有用户移除应用。但是，可以通过使用 `-AppRemovalTarget` 参数提供用户名（或 `CurrentUser`）来仅为特定用户移除应用。示例：
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RemoveApps -AppRemovalTarget "Raphire"
```

下表列出了脚本支持的所有与应用移除相关的参数。在[此页面](https://github.com/Raphire/Win11Debloat/wiki/Command%E2%80%90line-Interface#parameters)上，你可以找到所有受支持参数的完整列表。

| 参数 | 描述 |
| :---: | --- |
| -AppRemovalTarget `<USERNAME>` | 这允许你指定为哪些用户移除应用。也可以输入 `AllUsers` 或 `CurrentUser` 分别为所有用户或当前用户移除应用。如果省略此参数，将为所有用户移除应用。如果指定特定用户，该用户必须至少登录一次。 |
| -RemoveApps | 移除使用 `-Apps` 参数指定的应用。如果省略 `-Apps` 参数，则移除默认应用选择。 |
| -Apps `<APPS>` | 要移除的应用选择，指定为逗号分隔列表。如果省略 `-Apps` 参数，则移除默认应用选择。示例用法：`-RemoveApps -Apps "Microsoft.OneDrive,Microsoft.Whiteboard"` |
| -RemoveGamingApps | 移除 Xbox 应用和 Xbox Game Bar。 |
| -RemoveHPApps | 移除预安装的 HP 应用。 |

**游戏应用**

<details>
  <summary>单击查看使用 `-RemoveGamingApps` 参数时移除哪些应用</summary>
  <blockquote>

    - Microsoft.GamingApp (现代 Xbox 游戏应用，安装某些游戏所需)
    - Microsoft.XboxGameOverlay (游戏覆盖，某些游戏所需)
    - Microsoft.XboxGamingOverlay (游戏覆盖，某些游戏所需)
</blockquote>
</details>

<b id="hp-apps">HP 应用</b>

<details>
  <summary>单击查看使用 `-RemoveHPApps` 参数时移除哪些应用</summary>
  <blockquote>

    - AD2F1837.HPAIExperienceCenter
    - AD2F1837.HPConnectedMusic
    - AD2F1837.HPConnectedPhotopoweredbySnapfish
    - AD2F1837.HPDesktopSupportUtilities
    - AD2F1837.HPEasyClean
    - AD2F1837.HPFileViewer
    - AD2F1837.HPJumpStarts
    - AD2F1837.HPPCHardwareDiagnosticsWindows
    - AD2F1837.HPPowerManager
    - AD2F1837.HPPrinterControl
    - AD2F1837.HPPrivacySettings
    - AD2F1837.HPQuickDrop
    - AD2F1837.HPQuickTouch
    - AD2F1837.HPRegistration
    - AD2F1837.HPSupportAssistant
    - AD2F1837.HPSureShieldAI
    - AD2F1837.HPSystemInformation
    - AD2F1837.HPWelcome
    - AD2F1837.HPWorkWell
    - AD2F1837.myHP
</blockquote>
</details>

### 应用选择界面

当在 CLI 模式下运行脚本时（例如使用 `-CLI` 参数启动脚本），你可以通过应用选择界面选择要移除的应用。如下所示，你将看到一个界面，可以在其中选择要移除的任何应用。脚本通常会移除的所有应用默认处于选中状态，但你可以使用顶部的复选框轻松全选/取消全选。如果你只想查看已安装的应用，可以勾选左下角的 `Only show installed apps` 选项。

<img alt="image" src="https://github.com/user-attachments/assets/d14f073b-8966-47c6-a142-ec5ffe33d0d2" />