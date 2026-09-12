Win11Debloat 的**默认模式**允许你快速轻松地应用推荐给大多数人的更改。这包括移除许多烦人的干扰、禁用遥测和跟踪，以及可选地卸载各种应用。

你可以通过在菜单中选择**默认模式**，或在**自定义设置**中勾选**快速选择**菜单下的**默认应用**和**默认设置**选项，快速应用默认设置。你甚至可以通过使用 `-RunDefaults` 或 `-RunDefaultsLite` 参数运行脚本，完全绕过图形界面。使用 `-RunDefaults` 参数将应用默认设置并移除默认应用选择。而使用 `-RunDefaultsLite` 参数将应用默认设置而不移除任何应用。示例：
```Powershell
& ([scriptblock]::Create((irm "https://debloat.raphi.re/"))) -RunDefaults
```
  
## 默认调整

> [!TIP]
> 你可以通过编辑 `Config` 文件夹中的 `DefaultSettings.json` 来修改默认设置。单击[此处](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#changing-the-default-settings)了解更多信息。

- 禁用遥测、诊断数据、活动历史记录、应用启动跟踪和定向广告。
- 禁用 Windows 中的提示、技巧、建议和广告。
- 禁用 Microsoft Edge 中的广告、建议和 MSN 新闻源。
- 从 Windows 搜索中禁用并移除必应 Web 搜索、必应 AI 和 Cortana。
- 禁用 Windows 搜索中的 Microsoft Store 应用建议。（仅限 Windows 11）
- 禁用并移除 Microsoft Copilot。
- 禁用 Windows Recall。（仅限 Windows 11）
- 禁用 Click to Do，AI 文本和图像分析工具。（仅限 Windows 11）
- 阻止 AI 服务 (WSAIFabricSvc) 自动启动。（仅限 Windows 11）
- 禁用任务栏和锁屏界面上的小组件。
- 从任务栏隐藏聊天（立即开会）图标。（仅限 Windows 10）
- 禁用用于共享和移动文件的拖动托盘。（仅限 Windows 11）
- 显示已知文件类型的文件扩展名。
- 从文件资源管理器中隐藏“此电脑”下的 3D 对象文件夹。（仅限 Windows 10）
- 如果支持，在新式待机期间禁用网络连接以减少电池消耗。（仅限 Windows 11）

## 默认应用选择

> [!TIP]
> 你可以通过修改 `Apps.json` 文件来更改 Win11Debloat 的默认应用选择。单击[此处](https://github.com/Raphire/Win11Debloat/wiki/Default-Settings#changing-the-default-app-selection)了解详细信息。

### Microsoft 应用

| 名称 | 描述 | App ID |
| --- | --- | --- |
| 3D Builder | 基本 3D 建模软件 | Microsoft.3DBuilder |
| 3D Viewer | 3D 模型查看器 | Microsoft.Microsoft3DViewer |
| 闹钟和时钟 | 闹钟和时钟应用 | Microsoft.WindowsAlarms |
| 必应财经 | 通过必应提供的财经新闻和跟踪（已停用） | Microsoft.BingFinance |
| 必应美食 | 通过必应提供的食谱和美食新闻（已停用） | Microsoft.BingFoodAndDrink |
| 必应健康 | 通过必应提供的健康和健身跟踪/新闻（已停用） | Microsoft.BingHealthAndFitness |
| 必应新闻 | 通过必应提供的新闻聚合器（已被 Microsoft News/Start 取代） | Microsoft.BingNews |
| 必应体育 | 通过必应提供的体育新闻和比分（已停用） | Microsoft.BingSports |
| 必应翻译 | 通过必应提供的翻译服务 | Microsoft.BingTranslator |
| 必应旅行 | 通过必应提供的旅行规划和新闻（已停用） | Microsoft.BingTravel |
| 必应天气 | 通过必应提供的天气预报 | Microsoft.BingWeather |
| Clipchamp | 来自 Microsoft 的视频编辑器 | Clipchamp.Clipchamp |
| Copilot+ AI Hub | Copilot+ AI Hub 应用（Windows 11 24H2+） | Microsoft.Windows.AIHub |
| Cortana | Microsoft Cortana 语音助手（已停用） | Microsoft.549981C3F5F10 |
| Dev Home | 开发人员仪表板和工具配置实用程序（已停用） | Microsoft.Windows.DevHome |
| 家庭安全 | 用于管理家庭帐户和设置的家庭安全应用 | MicrosoftCorporationII.MicrosoftFamily |
| 反馈中心 | 用于向 Microsoft 提供有关 Windows 反馈的应用 | Microsoft.WindowsFeedbackHub |
| 开始使用 | Windows 的提示和介绍指南（在 Windows 11 中无法卸载） | Microsoft.Getstarted |
| 消息 | 消息应用，通常与 Skype 集成（大部分已停用） | Microsoft.Messaging |
| Microsoft Journal | 针对笔输入优化的数字笔记应用 | Microsoft.MicrosoftJournal |
| Microsoft 新闻 | 新闻聚合器（取代必应新闻，现为 Microsoft Start 的一部分） | Microsoft.News |
| Microsoft PC Manager | Microsoft PC Manager 系统清理和优化工具（通常预安装） | Microsoft.PCManager |
| Microsoft Teams（新） | 新的 Microsoft Teams 应用（工作/学校或个人） | MSTeams |
| Microsoft Teams（旧） | 旧的 Microsoft Teams 个人版（MS Store 版本） | MicrosoftTeams |
| Microsoft To Do | 待办事项列表和任务管理应用 | Microsoft.Todos |
| 混合现实门户 | Windows 混合现实头戴显示设备的门户 | Microsoft.MixedReality.Portal |
| 电影和电视 | 用于租借/购买/播放视频内容的电影和电视应用（已更名为“Films & TV”） | Microsoft.ZuneVideo |
| 网络速度测试 | 互联网连接速度测试实用程序 | Microsoft.NetworkSpeedTest |
| Office 中心 | 用于访问 Microsoft Office 应用和文档的中心（Microsoft 365 应用的前身） | Microsoft.MicrosoftOfficeHub |
| One Connect | 移动运营商管理应用（已被移动套餐取代） | Microsoft.OneConnect |
| OneNote | 数字笔记应用（通用 Windows 平台版本） | Microsoft.Office.OneNote |
| Power Automate | 桌面自动化工具（RPA） | Microsoft.PowerAutomateDesktop |
| Power BI | 业务分析服务客户端 | Microsoft.MicrosoftPowerBIForWindows |
| 打印 3D | 3D 打印准备软件 | Microsoft.Print3D |
| 快速助手 | 远程协助工具 | MicrosoftCorporationII.QuickAssist |
| Skype（通用 Windows 平台） | Skype 通信应用，通用 Windows 平台版本（已停用） | Microsoft.SkypeApp |
| 纸牌集合 | 纸牌游戏集合 | Microsoft.MicrosoftSolitaireCollection |
| 录音机 | 基本音频录制应用 | Microsoft.WindowsSoundRecorder |
| 便笺 | 数字便笺应用（已停用，由 OneNote 取代） | Microsoft.MicrosoftStickyNotes |
| Sway | 演示和故事叙述应用 | Microsoft.Office.Sway |
| Windows 地图 | 地图和导航应用 | Microsoft.WindowsMaps |
| Xbox 主机伴侣 | 旧 Xbox 主机伴侣应用（已停用） | Microsoft.XboxApp |

### 第三方应用

| 名称 | 描述 | App ID |
| --- | --- | --- |
| ACG Media Player | 媒体播放器应用 | ACGMediaPlayer |
| Actipro Software | 可能是 UI 控件或软件组件，通常由 OEM 捆绑 | ActiproSoftwareLLC |
| Adobe Photoshop Express | 来自 Adobe 的基本照片编辑应用 | AdobeSystemsIncorporated.AdobePhotoshopExpress |
| Amazon | Amazon 购物应用 | Amazon.com.Amazon |
| Asphalt 8 | 赛车游戏 | Asphalt8Airborne |
| Autodesk SketchBook | 数字绘图和素描应用 | AutodeskSketchBook |
| Bubble Witch 3 | 来自 King 的益智游戏 | king.com.BubbleWitch3Saga |
| Caesars Slots | 赌场老虎机游戏 | CaesarsSlotsFreeCasino |
| Candy Crush Saga | 来自 King 的益智游戏 | king.com.CandyCrushSaga |
| Candy Crush Soda | 来自 King 的益智游戏 | king.com.CandyCrushSodaSaga |
| Cooking Fever | 餐厅模拟游戏 | COOKINGFEVER |
| CyberLink Media Suite | 多媒体软件套件（通常由 OEM 预安装） | CyberLinkMediaSuiteEssentials |
| Disney Magic Kingdoms | Disney 主题公园建造游戏 | DisneyMagicKingdoms |
| Disney+ | Disney+ 流媒体服务应用 | Disney.37853FC22B2CE |
| Drawboard PDF | PDF 查看和注释应用，通常侧重于笔输入 | DrawboardPDF |
| Duolingo | 语言学习应用 | Duolingo-LearnLanguagesforFree |
| Eclipse Manager | 通常与特定 OEM 软件或实用程序相关（例如用于管理屏幕设置） | EclipseManager |
| Facebook | Facebook 社交媒体应用 | FACEBOOK.FACEBOOK |
| FarmVille 2 | 农场模拟游戏 | FarmVille2CountryEscape |
| Flipboard | 以杂志风格呈现的新闻和社交网络聚合器 | Flipboard |
| Hidden City | 隐藏物品益智冒险游戏 | HiddenCity |
| Hulu | Hulu 流媒体服务应用 | HULULLC.HULUPLUS |
| iHeartRadio | 互联网电台流媒体应用 | iHeartRadio |
| Instagram | Instagram 社交媒体应用 | Facebook.Instagram |
| LinkedIn | LinkedIn 职业社交应用 | LinkedInforWindows |
| Live Wallpaper | 动态壁纸应用 | Sidia.LiveWallpaper |
| March of Empires | 策略游戏 | MarchofEmpires |
| Microsoft Copilot | 集成到 Windows 中的 AI 助手 | XP9CXNGPPJ97XX |
| Netflix | Netflix 流媒体服务应用 | 4DF9E0F8.Netflix |
| NYT Crossword | 纽约时报填字游戏应用 | NYTCrossword |
| One Calendar | 日历聚合应用 | OneCalendar |
| Pandora | Pandora 音乐流媒体应用 | PandoraMediaInc |
| Phototastic Collage | 照片拼贴创建应用 | PhototasticCollage |
| PicsArt | 照片编辑和创意应用 | PicsArt-PhotoStudio |
| Polarr Photo Editor | 照片编辑应用（学术版） | PolarrPhotoEditorAcademicEdition |
| Prime Video | Amazon Prime Video 流媒体服务应用 | AmazonVideo.PrimeVideo |
| Royal Revolt | 塔防/策略游戏 | flaregamesGmbH.RoyalRevolt |
| Sling TV | 直播电视流媒体服务应用 | SlingTV |
| Spotify | Spotify 音乐流媒体应用 | SpotifyAB.SpotifyMusic |
| TikTok | TikTok 短视频应用 | BytedancePte.Ltd.TikTok |
| TuneIn Radio | 互联网电台流媒体应用 | TuneInRadio |
| WinZip | 文件压缩和解压缩实用程序（通用 Windows 平台版本） | WinZipUniversal |

## 更改默认设置

> [!IMPORTANT]
> 编辑 `DefaultSettings.json` 文件要求你在本地下载了脚本。如果你使用[快速方法](https://github.com/Raphire/Win11Debloat#quick-method)自动为你下载并启动脚本，此方法将无效。

脚本使用的默认设置定义在 `Config` 文件夹中的 `DefaultSettings.json` 文件里。你可以通过编辑与要更改的设置相对应的 `Value` 来编辑包含哪些功能。值为 `true` 表示将应用该设置，值为 `false` 确保不会应用该设置。

例如，如果你希望添加将任务栏左对齐和启用深色模式的设置，请将 `TaskbarAlignLeft` 和 `EnableDarkMode` 设置添加到 `DefaultSettings.json` 文件中，值为 `true`。

这看起来类似于这样：
```
{
    "Version": "1.0",
    "Settings": [
			...
			{
				"Name": "TaskbarAlignLeft",
				"Value": true
			},
			...
			{
				"Name": "EnableDarkMode",
				"Value": true
			}
			...
		]
}
```

有关所有受支持设置的完整列表，请参阅[此处](https://github.com/Raphire/Win11Debloat/blob/master/Assets/Features.json)的 `Features.json` 文件。

## 更改默认应用选择

> [!IMPORTANT]
> 编辑 `Apps.json` 文件要求你在本地下载了脚本。如果你使用[快速方法](https://github.com/Raphire/Win11Debloat#quick-method)自动为你下载并启动脚本，此方法将无效。

Win11Debloat 使用 `Config` 文件夹中的 `Apps.json` 文件来确定它可以移除哪些应用以及默认移除其中哪些应用。

要更改作为默认选择一部分移除的应用，只需在记事本或 Notepad++ 等程序中打开 `Apps.json` 文件。然后查找你希望更改的应用。如果你希望该应用作为默认选择的一部分被移除，请确保 `SelectedByDefault` 字段的值为 `true`。如果你不希望默认移除该应用，请将 `SelectedByDefault` 字段的值改为 `false`。