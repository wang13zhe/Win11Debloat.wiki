此信息自动生成自 `Config/Features.json`，生成日期为 2026-08-24。

## 应用移除

Win11Debloat 可以从你的 PC 中移除各种应用程序。你可以在[此处](https://github.com/Raphire/Win11Debloat/wiki/App-Removal)找到有关应用移除的更多信息。

## 隐私和建议内容

### 禁用遥测、跟踪和定向广告

此设置禁用遥测、诊断数据收集、活动历史记录、应用启动跟踪、定向广告等。它限制发送给 Microsoft 的有关你的设备和使用情况的数据。如果你是 Windows 预览体验成员，在重新开启可选诊断数据收集之前，更新可能会被阻止。

参数：
`-DisableTelemetry`

注册表文件：

- **应用：** [Disable_Telemetry.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Telemetry.reg)
- **撤销：** [Enable_Telemetry.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Telemetry.reg)


### 禁用 Windows 中的提示、技巧和建议内容

此设置移除 Windows 中的许多烦人干扰。这包括通知、提醒和同步提供程序广告等内容。它还会阻止自动安装建议的应用。

参数：
`-DisableSuggestions`

注册表文件：

- **应用：** [Disable_Windows_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Windows_Suggestions.reg)
- **撤销：** [Enable_Windows_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Windows_Suggestions.reg)


### 禁用 Windows 通知（来自应用和其他发送者）

禁用来自应用和其他发送者的本机 Windows 通知，这包括来自 Discord、WhatsApp、Teams 和 Slack 等应用的通知。

参数：
`-DisableNotifications`

注册表文件：

- **应用：** [Disable_Notifications.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Notifications.reg)
- **撤销：** [Enable_Notifications.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Notifications.reg)


### 禁用 Windows 位置服务和应用位置访问

这将关闭 Windows 位置服务并拒绝应用访问你的位置。此功能使用策略，会锁定某些设置。

参数：
`-DisableLocationServices`

注册表文件：

- **应用：** [Disable_Location_Services.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Location_Services.reg)
- **撤销：** [Enable_Location_Services.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Location_Services.reg)


### 禁用查找我的设备位置跟踪

这将关闭“查找我的设备”功能，该功能会定期将你的设备位置发送给 Microsoft。此功能使用策略，会锁定某些设置。

参数：
`-DisableFindMyDevice`

注册表文件：

- **应用：** [Disable_Find_My_Device.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Find_My_Device.reg)
- **撤销：** [Enable_Find_My_Device.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Find_My_Device.reg)


### 禁用锁屏界面上的提示和技巧

这将关闭锁屏界面聚焦选项，并禁用锁屏界面上显示的提示、技巧和趣闻。

参数：
`-DisableLockscreenTips`

注册表文件：

- **应用：** [Disable_Lockscreen_Tips.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Lockscreen_Tips.reg)
- **撤销：** [Enable_Lockscreen_Tips.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Lockscreen_Tips.reg)


### 禁用 Edge 中的广告、建议和新闻源

这将关闭 Microsoft Edge 中的各种干扰，例如广告、建议和 MSN 新闻源。此功能使用策略，会锁定某些设置。

参数：
`-DisableEdgeAds`

注册表文件：

- **应用：** [Disable_Edge_Ads_And_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Edge_Ads_And_Suggestions.reg)
- **撤销：** [Enable_Edge_Ads_And_Suggestions.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Edge_Ads_And_Suggestions.reg)


### 隐藏设置主页中的 Microsoft 365 Copilot 广告

这将关闭设置主页中显示的 Microsoft 365 Copilot 广告。

参数：
`-DisableSettings365Ads`

注册表文件：

- **应用：** [Disable_Settings_365_Ads.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Settings_365_Ads.reg)
- **撤销：** [Enable_Settings_365_Ads.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Settings_365_Ads.reg)

*需要 Windows 内部版本 >= 22000*


## AI

### 禁用 Microsoft Copilot

这将禁用并卸载 Microsoft Copilot，即 Windows 内置的 AI 助手。

参数：
`-DisableCopilot`

注册表文件：

- **应用：** [Disable_Copilot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Copilot.reg)
- **撤销：** [Enable_Copilot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Copilot.reg)

*需要 Windows 内部版本 >= 22621*


### 禁用 Windows Recall

这将禁用 Windows Recall，这是一项 AI 驱动的功能，可快速访问最近使用的文件、应用和活动。此功能使用策略，会锁定某些设置。

参数：
`-DisableRecall`

注册表文件：

- **应用：** [Disable_AI_Recall.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_AI_Recall.reg)
- **撤销：** [Enable_AI_Recall.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_AI_Recall.reg)

*需要 Windows 内部版本 >= 22621*


### 禁用 Click To Do，AI 文本和图像分析

这将禁用 Click To Do，它在 Windows 中提供 AI 驱动的文本和图像分析功能。此功能使用策略，会锁定某些设置。

参数：
`-DisableClickToDo`

注册表文件：

- **应用：** [Disable_Click_to_Do.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Click_to_Do.reg)
- **撤销：** [Enable_Click_to_Do.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Click_to_Do.reg)

*需要 Windows 内部版本 >= 22621*


### 阻止 AI 服务自动启动

这将把 WSAIFabricSvc 服务设置为手动启动，阻止该服务随 Windows 自动启动。

参数：
`-DisableAISvcAutoStart`

注册表文件：

- **应用：** [Disable_AI_Service_Auto_Start.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_AI_Service_Auto_Start.reg)
- **撤销：** [Enable_AI_Service_Auto_Start.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_AI_Service_Auto_Start.reg)

*需要 Windows 内部版本 >= 22621*


### 禁用 Microsoft Edge 中的 AI 功能

这将关闭 Microsoft Edge 中的 AI 功能，例如 AI 驱动的侧边栏和 Copilot 功能。此功能使用策略，会锁定某些设置。

参数：
`-DisableEdgeAI`

注册表文件：

- **应用：** [Disable_Edge_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Edge_AI_Features.reg)
- **撤销：** [Enable_Edge_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Edge_AI_Features.reg)

*需要 Windows 内部版本 >= 22621*


### 禁用画图中的 AI 功能

这将关闭画图中的 AI 功能，例如 AI 驱动的图像生成和编辑工具。此功能使用策略，会锁定某些设置。

参数：
`-DisablePaintAI`

注册表文件：

- **应用：** [Disable_Paint_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Paint_AI_Features.reg)
- **撤销：** [Enable_Paint_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Paint_AI_Features.reg)

*需要 Windows 内部版本 >= 22621*


### 禁用记事本中的 AI 功能

这将关闭记事本中的 AI 功能，例如 AI 驱动的写作建议。此功能使用策略，会锁定某些设置。

参数：
`-DisableNotepadAI`

注册表文件：

- **应用：** [Disable_Notepad_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Notepad_AI_Features.reg)
- **撤销：** [Enable_Notepad_AI_Features.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Notepad_AI_Features.reg)

*需要 Windows 内部版本 >= 22621*


## 系统

### 禁用用于共享和移动文件的“拖动托盘”

拖动托盘是 Windows 11 中用于共享和移动文件的新功能，拖动文件时它会出现在屏幕顶部。

参数：
`-DisableDragTray`

注册表文件：

- **应用：** [Disable_Share_Drag_Tray.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Share_Drag_Tray.reg)
- **撤销：** [Enable_Share_Drag_Tray.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Share_Drag_Tray.reg)

*需要 Windows 内部版本 >= 26200*


### 使用经典 Windows 10 上下文菜单样式

这将恢复经典 Windows 10 风格上下文菜单，它通常隐藏在新 Windows 11 上下文菜单的“显示更多选项”条目后面。

参数：
`-RevertContextMenu`

注册表文件：

- **应用：** [Disable_Show_More_Options_Context_Menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Show_More_Options_Context_Menu.reg)
- **撤销：** [Enable_W11_Style_Context_Menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_W11_Style_Context_Menu.reg)

*需要 Windows 内部版本 >= 22000*


### 禁用增强指针精度（鼠标加速）

这将禁用 Windows 中默认启用的鼠标加速。这使鼠标移动更一致、更可预测。

参数：
`-DisableMouseAcceleration`

注册表文件：

- **应用：** [Disable_Enhance_Pointer_Precision.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Enhance_Pointer_Precision.reg)
- **撤销：** [Enable_Enhance_Pointer_Precision.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Enhance_Pointer_Precision.reg)


### 禁用粘滞键键盘快捷方式（按 5 次 Shift）

这将阻止连续按 5 次 Shift 键时出现粘滞键对话框。

参数：
`-DisableStickyKeys`

注册表文件：

- **应用：** [Disable_Sticky_Keys_Shortcut.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Sticky_Keys_Shortcut.reg)
- **撤销：** [Enable_Sticky_Keys_Shortcut.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Sticky_Keys_Shortcut.reg)

*需要 Windows 内部版本 >= 26100*


### 禁用存储感知自动磁盘清理

这将禁用存储感知，它会通过删除临时文件、清空回收站和清理“下载”文件夹中的文件来自动释放磁盘空间。

参数：
`-DisableStorageSense`

注册表文件：

- **应用：** [Disable_Storage_Sense.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Storage_Sense.reg)
- **撤销：** [Enable_Storage_Sense.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Storage_Sense.reg)

*需要 Windows 内部版本 >= 22000*


### 禁用快速启动

快速启动通过将系统映像保存到磁盘来帮助 PC 在关机后更快启动。禁用快速启动可能有助于解决某些问题，但可能导致启动时间稍长。

参数：
`-DisableFastStartup`

注册表文件：

- **应用：** [Disable_Fast_Startup.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Fast_Startup.reg)
- **撤销：** [Enable_Fast_Startup.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Fast_Startup.reg)


### 禁用 BitLocker 自动设备加密

对于支持它的设备，Windows 11 会自动启用 BitLocker 设备加密。禁用此设置将关闭设备的自动加密，但如果需要，你仍可以手动启用 BitLocker 加密。应用此设置时，已使用 BitLocker 加密的驱动器将保持加密状态。

参数：
`-DisableBitlockerAutoEncryption`

注册表文件：

- **应用：** [Disable_Bitlocker_Auto_Encryption.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Bitlocker_Auto_Encryption.reg)
- **撤销：** [Enable_Bitlocker_Auto_Encryption.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Bitlocker_Auto_Encryption.reg)

*需要 Windows 内部版本 >= 22000*


### 禁用新式待机网络连接

默认情况下，支持新式待机的设备在睡眠模式下保持网络连接。在新式待机期间禁用网络连接有助于节省电池寿命。

参数：
`-DisableModernStandbyNetworking`

注册表文件：

- **应用：** [Disable_Modern_Standby_Networking.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Modern_Standby_Networking.reg)
- **撤销：** [Enable_Modern_Standby_Networking.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Modern_Standby_Networking.reg)

*需要 Windows 内部版本 >= 22000*


## Windows 更新

### 阻止在有可用更新时立即获取更新

这将阻止你的 PC 成为首批接收新非安全更新的设备。你的 PC 最终仍会收到这些更新。

参数：
`-DisableUpdateASAP`

注册表文件：

- **应用：** [Disable_Update_ASAP.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Update_ASAP.reg)
- **撤销：** [Enable_Update_ASAP.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Update_ASAP.reg)


### 在登录状态下阻止更新后自动重新启动

只要仍有任何用户登录，这将阻止你的 PC 在更新后自动重新启动。

参数：
`-PreventUpdateAutoReboot`

注册表文件：

- **应用：** [Prevent_Auto_Reboot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Prevent_Auto_Reboot.reg)
- **撤销：** [Allow_Auto_Reboot.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Allow_Auto_Reboot.reg)


### 禁止与其他 PC 共享已下载的更新

这将阻止你的 PC 与本地网络或 Internet 上的其他 PC 共享已下载的更新。这还会阻止你的 PC 从其他 PC 下载更新。

参数：
`-DisableDeliveryOptimization`

注册表文件：

- **应用：** [Disable_Delivery_Optimization.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Delivery_Optimization.reg)
- **撤销：** [Enable_Delivery_Optimization.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Delivery_Optimization.reg)


### 阻止 Windows 自动安装设备配套应用

阻止 Windows 在你连接某些设备（如 LG 和 Alienware 的显示器）时通过 Windows 更新静默安装设备配套应用。这些设备仍将按预期工作，这只会阻止 Windows 更新在未经同意的情况下自动安装其他应用。

参数：
`-DisableDeviceAutoAppDownload`

注册表文件：

- **应用：** [Disable_Device_Auto_App_Download.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Device_Auto_App_Download.reg)
- **撤销：** [Enable_Device_Auto_App_Download.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Device_Auto_App_Download.reg)


## 外观

### 为系统和应用启用深色主题

这会将应用和系统主题设置为深色模式。

参数：
`-EnableDarkMode`

注册表文件：

- **应用：** [Enable_Dark_Mode.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Enable_Dark_Mode.reg)
- **撤销：** [Enable_Light_Mode.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Light_Mode.reg)


### 禁用透明效果

这将禁用 Windows 和界面上的透明效果。这有助于提高较旧硬件的性能。

参数：
`-DisableTransparency`

注册表文件：

- **应用：** [Disable_Transparency.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Transparency.reg)
- **撤销：** [Enable_Transparency.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Transparency.reg)


### 禁用动画和视觉效果

这将禁用 Windows 中的动画和某些视觉效果，这可使界面感觉更迅捷，尤其是在较旧硬件上。

参数：
`-DisableAnimations`

注册表文件：

- **应用：** [Disable_Animations.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Animations.reg)
- **撤销：** [Enable_Animations.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Animations.reg)


### 桌面上的 Windows 聚焦

此设置控制 Windows 聚焦桌面背景选项。保留轮换壁纸并显示或不显示“了解此图片”快捷方式，或完全禁用 Windows 聚焦。

参数：
`-EnableDesktopSpotlight` `-HideDesktopSpotlightIcon` `-DisableDesktopSpotlight`

注册表文件：

- **显示“了解此图片”快捷方式（默认）**：[Enable_Desktop_Spotlight.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Enable_Desktop_Spotlight.reg)
- **隐藏“了解此图片”快捷方式**：[Hide_Desktop_Spotlight_Icon.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Desktop_Spotlight_Icon.reg)
- **禁用 Windows 聚焦桌面背景**：[Disable_Desktop_Spotlight.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Desktop_Spotlight.reg)


## 开始菜单和搜索

### 从开始菜单移除固定应用

此设置允许你快速从开始菜单移除所有固定应用。

参数：
`-ClearStart` `-ClearStartAllUsers`

注册表文件：

- **为选定用户移除**
- **为所有用户移除**

*需要 Windows 内部版本 >= 22621*


### 开始菜单“所有应用”视图

此设置允许你更改开始菜单中“所有应用”部分的布局，或完全隐藏它。隐藏此部分可能会使你更难在系统上找到已安装的应用。此功能使用策略，会锁定某些设置。

参数：
`-DisableStartAllApps` `-StartAllAppsCategory` `-StartAllAppsGrid` `-StartAllAppsList`

注册表文件：

- **隐藏**：[Disable_Start_All_Apps.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Start_All_Apps.reg)
- **类别（默认）**：[Start_AllApps_Category.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Start_AllApps_Category.reg)
- **网格**：[Start_AllApps_Grid.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Start_AllApps_Grid.reg)
- **列表**：[Start_AllApps_List.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Start_AllApps_List.reg)

*需要 Windows 内部版本 >= 26200*


### 隐藏开始菜单中的推荐部分

这将隐藏开始菜单中的推荐部分，该部分显示最近添加的应用、最近打开的文件和应用推荐。此功能使用策略，会锁定某些设置。

参数：
`-DisableStartRecommended`

注册表文件：

- **应用：** [Disable_Start_Recommended.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Start_Recommended.reg)
- **撤销：** [Enable_Start_Recommended.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Start_Recommended.reg)

*需要 Windows 内部版本 >= 22621*


### 禁用开始菜单中的手机连接集成

当你的 PC 链接了移动设备时，这将移除开始菜单中的手机连接集成。

参数：
`-DisableStartPhoneLink`

注册表文件：

- **应用：** [Disable_Phone_Link_In_Start.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Phone_Link_In_Start.reg)
- **撤销：** [Enable_Phone_Link_In_Start.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Phone_Link_In_Start.reg)

*需要 Windows 内部版本 >= 22621*


### 禁用搜索中的必应 Web 搜索和 Copilot 集成

这将关闭 Windows 搜索体验中的必应 Web 搜索结果和 Copilot 集成。此功能使用策略，会锁定某些设置。

参数：
`-DisableBing`

注册表文件：

- **应用：** [Disable_Bing_Cortana_In_Search.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Bing_Cortana_In_Search.reg)
- **撤销：** [Enable_Bing_Cortana_In_Search.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Bing_Cortana_In_Search.reg)


### 禁用搜索中的 Microsoft Store 应用建议

这将禁用 Windows 搜索中的 Microsoft Store 应用建议。

参数：
`-DisableStoreSearchSuggestions`


*需要 Windows 内部版本 >= 22621*


## 任务栏

### 将任务栏左对齐

默认情况下，Windows 11 的任务栏按钮居中。启用此设置会将任务栏按钮移动到左侧，类似于以前版本的 Windows。

参数：
`-TaskbarAlignLeft`

注册表文件：

- **应用：** [Align_Taskbar_Left.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Align_Taskbar_Left.reg)
- **撤销：** [Align_Taskbar_Center.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Align_Taskbar_Center.reg)

*需要 Windows 内部版本 >= 22000*


### 任务栏搜索样式

此设置允许你自定义任务栏上搜索框的外观。

参数：
`-ShowSearchBoxTb` `-ShowSearchLabelTb` `-ShowSearchIconTb` `-HideSearchTb`

注册表文件：

- **显示搜索框（默认）**：[Show_Search_Box.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Search_Box.reg)
- **显示搜索图标和标签**：[Show_Search_Icon_And_Label.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Search_Icon_And_Label.reg)
- **仅显示搜索图标**：[Show_Search_Icon.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Search_Icon.reg)
- **隐藏**：[Hide_Search_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Search_Taskbar.reg)

*需要 Windows 内部版本 >= 22000*


### 隐藏任务栏上的“任务视图”按钮

这将禁用任务栏上的“任务视图”按钮，它允许你查看所有打开的窗口和虚拟桌面。

参数：
`-HideTaskview`

注册表文件：

- **应用：** [Hide_Taskview_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Taskview_Taskbar.reg)
- **撤销：** [Show_Taskview_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Taskview_Taskbar.reg)

*需要 Windows 内部版本 >= 22000*


### 禁用任务栏和锁屏界面上的小组件

这将禁用 Windows 中的小组件功能，包括任务栏上的小组件按钮以及可出现在锁屏界面上的小组件。

参数：
`-DisableWidgets`



### 隐藏任务栏上的聊天（立即开会）图标

这将禁用任务栏上的聊天（立即开会）图标。

参数：
`-HideChat`

注册表文件：

- **应用：** [Disable_Chat_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Chat_Taskbar.reg)
- **撤销：** [Enable_Chat_Taskbar.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Chat_Taskbar.reg)

*需要 Windows 内部版本 <= 22621*


### 在任务栏上下文菜单中显示“结束任务”选项

启用后，会向任务栏中应用的右键单击上下文菜单添加“结束任务”选项，允许你快速强制关闭应用。

参数：
`-EnableEndTask`

注册表文件：

- **应用：** [Enable_End_Task.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Enable_End_Task.reg)
- **撤销：** [Disable_End_Task.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Disable_End_Task.reg)

*需要 Windows 内部版本 >= 22631*


### 为任务栏应用启用“上次活动点击”行为

启用后，单击任务栏中的某个应用将切换到该应用的上次活动窗口，而不是仅显示缩略图预览。

参数：
`-EnableLastActiveClick`

注册表文件：

- **应用：** [Enable_Last_Active_Click.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Enable_Last_Active_Click.reg)
- **撤销：** [Disable_Last_Active_Click.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Disable_Last_Active_Click.reg)

*需要 Windows 内部版本 >= 22000*


### 在以下位置显示任务栏应用

此设置允许你选择使用多个显示器时任务栏应用按钮的显示位置。

参数：
`-MMTaskbarModeAll` `-MMTaskbarModeMainActive` `-MMTaskbarModeActive`

注册表文件：

- **所有任务栏（默认）**：[MMTaskbarMode_All.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/MMTaskbarMode_All.reg)
- **主任务栏和窗口打开所在的任务栏**：[MMTaskbarMode_Main_Active.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/MMTaskbarMode_Main_Active.reg)
- **窗口打开所在的任务栏**：[MMTaskbarMode_Active.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/MMTaskbarMode_Active.reg)

*需要 Windows 内部版本 >= 22000*


### 在主显示器上合并任务栏按钮

此设置允许你选择在主显示器上合并任务栏按钮的方式。

参数：
`-CombineTaskbarAlways` `-CombineTaskbarWhenFull` `-CombineTaskbarNever`

注册表文件：

- **始终（默认）**：[Combine_Taskbar_Always.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_Taskbar_Always.reg)
- **当任务栏已满时**：[Combine_Taskbar_When_Full.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_Taskbar_When_Full.reg)
- **从不**：[Combine_Taskbar_Never.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_Taskbar_Never.reg)

*需要 Windows 内部版本 >= 22000*


### 在辅助显示器上合并任务栏按钮

此设置允许你选择在辅助显示器上合并任务栏按钮的方式。

参数：
`-CombineMMTaskbarAlways` `-CombineMMTaskbarWhenFull` `-CombineMMTaskbarNever`

注册表文件：

- **始终（默认）**：[Combine_MMTaskbar_Always.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_MMTaskbar_Always.reg)
- **当任务栏已满时**：[Combine_MMTaskbar_When_Full.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_MMTaskbar_When_Full.reg)
- **从不**：[Combine_MMTaskbar_Never.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Combine_MMTaskbar_Never.reg)

*需要 Windows 内部版本 >= 22000*


## 文件资源管理器

### 打开文件资源管理器到

此设置允许你选择文件资源管理器打开的默认位置。

参数：
`-ExplorerToHome` `-ExplorerToThisPC` `-ExplorerToDownloads` `-ExplorerToOneDrive`

注册表文件：

- **主页（默认）**：[Launch_File_Explorer_To_Home.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_Home.reg)
- **此电脑**：[Launch_File_Explorer_To_This_PC.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_This_PC.reg)
- **下载**：[Launch_File_Explorer_To_Downloads.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_Downloads.reg)
- **OneDrive**：[Launch_File_Explorer_To_OneDrive.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Launch_File_Explorer_To_OneDrive.reg)


### 显示已知文件类型的文件扩展名

这将显示已知文件类型的文件扩展名。默认情况下，Windows 隐藏已知文件类型的文件扩展名，这可能导致混淆和安全风险。

参数：
`-ShowKnownFileExt`

注册表文件：

- **应用：** [Show_Extensions_For_Known_File_Types.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Extensions_For_Known_File_Types.reg)
- **撤销：** [Hide_Extensions_For_Known_File_Types.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Hide_Extensions_For_Known_File_Types.reg)


### 显示隐藏的文件、文件夹和驱动器

默认情况下，Windows 隐藏某些文件、文件夹和驱动器以防止意外修改或删除。启用此项可在文件资源管理器中显示所有文件。

参数：
`-ShowHiddenFolders`

注册表文件：

- **应用：** [Show_Hidden_Folders.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Hidden_Folders.reg)
- **撤销：** [Hide_Hidden_Folders.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Hide_Hidden_Folders.reg)


### 隐藏重复的可移动驱动器条目

默认情况下，Windows 会在“此电脑”下和导航窗格中分别显示可移动驱动器。启用此设置以仅在“此电脑”下显示可移动驱动器。

参数：
`-HideDupliDrive`

注册表文件：

- **应用：** [Hide_duplicate_removable_drives_from_navigation_pane_of_File_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_duplicate_removable_drives_from_navigation_pane_of_File_Explorer.reg)
- **撤销：** [Show_duplicate_removable_drives_in_navigation_pane_of_File_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_duplicate_removable_drives_in_navigation_pane_of_File_Explorer.reg)


### 从导航窗格隐藏“主页”

从文件资源管理器导航窗格中隐藏“主页”部分。

参数：
`-HideHome`

注册表文件：

- **应用：** [Hide_Home_from_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Home_from_Explorer.reg)
- **撤销：** [Show_Home_in_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Home_in_Explorer.reg)

*需要 Windows 内部版本 >= 22000*


### 从导航窗格隐藏“画廊”

从文件资源管理器导航窗格中隐藏“画廊”部分。

参数：
`-HideGallery`

注册表文件：

- **应用：** [Hide_Gallery_from_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Gallery_from_Explorer.reg)
- **撤销：** [Show_Gallery_in_Explorer.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Gallery_in_Explorer.reg)

*需要 Windows 内部版本 >= 22000*


### 从导航窗格隐藏“OneDrive”

从文件资源管理器导航窗格中隐藏“OneDrive”部分。

参数：
`-HideOnedrive`

注册表文件：

- **应用：** [Hide_Onedrive_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Onedrive_Folder.reg)
- **撤销：** [Show_Onedrive_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Onedrive_Folder.reg)


### 隐藏“此电脑”下的“3D 对象”文件夹

从文件资源管理器导航窗格中隐藏“3D 对象”文件夹。

参数：
`-Hide3dObjects`

注册表文件：

- **应用：** [Hide_3D_Objects_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_3D_Objects_Folder.reg)
- **撤销：** [Show_3D_Objects_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_3D_Objects_Folder.reg)

*需要 Windows 内部版本 <= 21999*


### 隐藏“此电脑”下的“音乐”文件夹

从文件资源管理器导航窗格中隐藏“音乐”文件夹。

参数：
`-HideMusic`

注册表文件：

- **应用：** [Hide_Music_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Music_Folder.reg)
- **撤销：** [Show_Music_Folder.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Show_Music_Folder.reg)

*需要 Windows 内部版本 <= 21999*


### 将常见文件夹添加回“此电脑”页面

此设置会将桌面、文档、下载、音乐、图片和视频等常见文件夹添加回文件资源管理器中的“此电脑”页面。

参数：
`-AddFoldersToThisPC`

注册表文件：

- **应用：** [Add_All_Folders_Under_This_PC.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Add_All_Folders_Under_This_PC.reg)
- **撤销：** [Remove_All_Folders_Under_This_PC.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Remove_All_Folders_Under_This_PC.reg)

*需要 Windows 内部版本 >= 22000*


### 在上下文菜单中隐藏“包含到库中”选项

从文件资源管理器上下文菜单中隐藏“包含到库中”选项。

参数：
`-HideIncludeInLibrary`

注册表文件：

- **应用：** [Disable_Include_in_library_from_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Include_in_library_from_context_menu.reg)
- **撤销：** [Enable_Include_in_library_in_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Include_in_library_in_context_menu.reg)

*需要 Windows 内部版本 <= 21999*


### 在上下文菜单中隐藏“授予访问权限”选项

从文件资源管理器上下文菜单中隐藏“授予访问权限”选项。

参数：
`-HideGiveAccessTo`

注册表文件：

- **应用：** [Disable_Give_access_to_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Give_access_to_context_menu.reg)
- **撤销：** [Enable_Give_access_to_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Give_access_to_context_menu.reg)

*需要 Windows 内部版本 <= 21999*


### 在上下文菜单中隐藏“共享”选项

从文件资源管理器上下文菜单中隐藏“共享”选项。

参数：
`-HideShare`

注册表文件：

- **应用：** [Disable_Share_from_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Share_from_context_menu.reg)
- **撤销：** [Enable_Share_in_context_menu.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Share_in_context_menu.reg)

*需要 Windows 内部版本 <= 21999*


### 驱动器号位置

此设置允许你选择在文件资源管理器中显示驱动器号的位置。

参数：
`-ShowDriveLettersLast` `-ShowDriveLettersFirst` `-ShowNetworkDriveLettersFirst` `-HideDriveLetters`

注册表文件：

- **在驱动器标签后显示驱动器号（默认）**：[Show_Drive_Letters_Last.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Drive_Letters_Last.reg)
- **在驱动器标签前显示驱动器号**：[Show_Drive_Letters_First.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Drive_Letters_First.reg)
- **在网络驱动器标签前显示驱动器号**：[Show_Network_Drive_Letters_First.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_Network_Drive_Letters_First.reg)
- **隐藏所有驱动器号**：[Hide_Drive_Letters.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Drive_Letters.reg)


## 多任务

### 禁用窗口贴靠

这将关闭将窗口贴靠到屏幕边缘或角落的功能。

参数：
`-DisableWindowSnapping`

注册表文件：

- **应用：** [Disable_Window_Snapping.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Window_Snapping.reg)
- **撤销：** [Enable_Window_Snapping.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Window_Snapping.reg)


### 在贴靠窗口时禁用显示应用建议

当你将窗口贴靠到屏幕边缘或角落时，这将关闭应用建议。

参数：
`-DisableSnapAssist`

注册表文件：

- **应用：** [Disable_Snap_Assist.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Snap_Assist.reg)
- **撤销：** [Enable_Snap_Assist.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Snap_Assist.reg)

*需要 Windows 内部版本 >= 22000*


### 隐藏屏幕顶部和最大化按钮上的贴靠布局浮出控件

这将关闭当悬停在最大化按钮上或将窗口拖动到屏幕顶部时出现的贴靠布局浮出控件。

参数：
`-DisableSnapLayouts`

注册表文件：

- **应用：** [Disable_Snap_Layouts.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Snap_Layouts.reg)
- **撤销：** [Enable_Snap_Layouts.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Snap_Layouts.reg)

*需要 Windows 内部版本 >= 22000*


### 在贴靠或按 Alt+Tab 时显示应用中的选项卡

此设置允许你选择在贴靠窗口或按 Alt+Tab 时是否显示应用中的选项卡（例如 Edge 浏览器选项卡）。

参数：
`-HideTabsInAltTab` `-Show3TabsInAltTab` `-Show5TabsInAltTab` `-Show20TabsInAltTab`

注册表文件：

- **不显示选项卡**：[Hide_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Hide_Tabs_In_Alt_Tab.reg)
- **显示最近 3 个选项卡（默认）**：[Show_3_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_3_Tabs_In_Alt_Tab.reg)
- **显示最近 5 个选项卡**：[Show_5_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_5_Tabs_In_Alt_Tab.reg)
- **显示最近 20 个选项卡**：[Show_20_Tabs_In_Alt_Tab.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Show_20_Tabs_In_Alt_Tab.reg)

*需要 Windows 内部版本 >= 22000*


## 游戏

### 禁用 Xbox 游戏/屏幕录制

这将禁用 Game Bar 应用附带的 Xbox 游戏/屏幕录制功能。此功能使用策略，会锁定某些设置。

参数：
`-DisableDVR`

注册表文件：

- **应用：** [Disable_DVR.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_DVR.reg)
- **撤销：** [Enable_DVR.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_DVR.reg)


### 禁用 Game Bar 集成

这将禁用 Game Bar 与游戏和控制器的集成。这会阻止启动游戏或连接控制器时恼人的 ms-gamebar 弹出窗口。

参数：
`-DisableGameBarIntegration`

注册表文件：

- **应用：** [Disable_Game_Bar_Integration.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Game_Bar_Integration.reg)
- **撤销：** [Enable_Game_Bar_Integration.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Game_Bar_Integration.reg)


## 其他

### 隐藏设置“主页”页面

从设置应用中移除“主页”页面。

参数：
`-DisableSettingsHome`

注册表文件：

- **应用：** [Disable_Settings_Home.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Settings_Home.reg)
- **撤销：** [Enable_Settings_Home.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Settings_Home.reg)

*需要 Windows 内部版本 >= 22000*


### 禁用 Brave 浏览器中的臃肿内容（AI、Crypto 等）

这将禁用 Brave 内置的 AI 功能、Crypto 钱包、News、Rewards、Talk 和 VPN。此功能使用策略，会锁定某些设置。

参数：
`-DisableBraveBloat`

注册表文件：

- **应用：** [Disable_Brave_Bloat.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Disable_Brave_Bloat.reg)
- **撤销：** [Enable_Brave_Bloat.reg](https://github.com/Raphire/Win11Debloat/blob/master/Regfiles/Undo/Enable_Brave_Bloat.reg)


## 可选的 Windows 功能

### 启用 Windows 沙盒

Windows 沙盒是一个轻量级桌面环境，用于安全地隔离运行应用程序。安装在 Windows 沙盒环境中的软件保持“沙盒”状态，并与主机分开运行。仅支持 Windows 11 专业版、工作站版和企业版。

参数：
`-EnableWindowsSandbox`


*需要 Windows 内部版本 >= 22483*


### 启用适用于 Linux 的 Windows 子系统

适用于 Linux 的 Windows 子系统允许你直接在 Windows 上运行 Linux 环境，而无需虚拟机。

参数：
`-EnableWindowsSubsystemForLinux`


*需要 Windows 内部版本 >= 22000*