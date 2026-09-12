## Reinstalling apps

Nearly all applications removed by Win11Debloat can easily be reinstalled through the [Microsoft Store](https://apps.microsoft.com/home) or via their respective websites. Alternatively they can also be reinstalled via [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/). To my knowledge, the only apps that cannot (easily) be reinstalled are the `Microsoft Store` itself and the `XboxSpeechToTextOverlay`.

> [!TIP]  
> Some apps like [Xbox Game Bar](https://apps.microsoft.com/detail/9nzkpstsnw4p) cannot be found through the Microsoft Store search, even though these apps are actually available on the store. If this is the case for the app you want to reinstall, try looking for the app in the Microsoft Store `Library` tab or search for a direct link to the app's Microsoft Store page by other means.

If you removed the Microsoft Store itself please refer to [this guide](https://www.elevenforum.com/t/uninstall-or-reinstall-microsoft-store-app-in-windows-10-and-windows-11.11428/) to reinstall it.

If you uninstalled any Xbox-related services, I advise using the official Microsoft [Gaming Service Repair Tool](https://support.xbox.com/en-US/help/games-apps/troubleshooting/gaming-services-repair-tool) to reinstall all required services for games.

## Restoring system registry backup

Starting with release 2026.05.10, Win11Debloat creates a backup of your system registry settings before applying any changes. You can use this registry backup to easily restore the system settings that were modified by the script. This backup does not restore any applications that were uninstalled by the script. You will need to manually reinstall those apps after restoring the registry settings.

<details>

<summary>Click here for instructions</summary>

1. Open the Options menu in the top right, and select the `Restore backup` option.

<img alt="Restore" src="https://github.com/user-attachments/assets/e1d7fb50-6daf-4c96-8b7f-f4425dd7aa92" />

2. Next, select `Restore Registry Backup`.
<img alt="Restore Registry" src="https://github.com/user-attachments/assets/b300aca1-70ef-4548-be85-94a5d7501ee3" />

3. Click `Select backup file` and select your desired registry backup file.

<img alt="Restore Registry 2" src="https://github.com/user-attachments/assets/19ef976e-426e-4717-9dd8-a6e2bcf98941" />

4. Carefully read through the changes summary and click `Restore from backup`.

<img alt="Restore Registry 3" src="https://github.com/user-attachments/assets/3152a53f-fa89-4803-ae87-aabd54679e69" />

5. Restart your PC and confirm that the changes have been reverted. Some features, like [Widgets](#re-enable-widgets) and [Bing Web Search](#re-enable-bing-web-search) also require their respective apps to be reinstalled from the [Microsoft Store](https://apps.microsoft.com/).

</details>

## Restoring Start Menu pinned apps layout

If you used Win11Debloat to clear your Start Menu pinned apps layout, you can easily restore it by using Win11Debloat's Restore Backup feature.

<details>

<summary>Click here for instructions</summary>

1. Open the Options menu in the top right, and select the `Restore backup` option.

<img alt="Restore" src="https://github.com/user-attachments/assets/e1d7fb50-6daf-4c96-8b7f-f4425dd7aa92" />

2. Next, select `Restore Start Menu Backup`.

<img alt="Restore Start" src="https://github.com/user-attachments/assets/74eb3ec2-1ac6-4780-a1f1-b51563a8c47b" />

3. Choose for which user(s) you want to restore the Start Menu pinned apps layout. Optionally uncheck the `Automatically find Start Menu backup` if you want to manually select a backup.

<img alt="Restore Start 2" src="https://github.com/user-attachments/assets/5acb2b7e-641c-4a83-bd64-deb52cb37dc0" />

4. Click `Restore backup`, or if you opted to manually select a backup click `Select backup file` and choose your desired backup file. 

</details>

### Manual Method

You can also manually restore the pinned apps in your Start Menu using the backup created by the script.

<details>

<summary>Click here for instructions</summary>

1. Open Windows Explorer
2. Copy and paste the path below into the addressbar to navigate to the correct folder: 
```
%localappdata%\Packages\Microsoft.Windows.StartMenuExperienceHost_cw5n1h2txyewy\LocalState\
```
3. In this folder you should see at least 2 files: `start2.bin` and `start2.bin.bak`. Rename the `start2.bin` file to something else, like `start2.bin.old`
4. Next, copy and paste the `start2.bin.bak` file inside the folder to duplicate it and name the copy `start2.bin`
5. Lastly sign out of your user account or restart your PC. After logging back in your old start menu layout should be back!

</details>

## Manually reverting changes

> [!IMPORTANT]
> The instructions for manually reverting changes are meant for reverting changes on your own user account. Ensure you log in to the user you want to restore changes for, or use the registry backup feature instead.

Almost all changes can be reverted simply by running the script again and unchecking any tweaks you want to undo. Ensure you have the `Detect applied tweaks` checkbox checked on the System Tweaks page to do this.

### Re-enable Bing Web Search

Bing Web Search in Windows Search can be restored by running the `Enable_Bing_Cortana_In_Search.reg` file that is provided by the script. You can find it by navigating to `Win11Debloat` > `Regfiles` > `Undo`. You can alternatively download this registry file [here](https://github.com/Raphire/Win11Debloat/tree/master/Regfiles/Undo/Enable_Bing_Cortana_In_Search.reg).

If your Windows Region is set to a country within the EEA (European Economic Area) you may also need to reinstall the [Web Search from Microsoft Bing](https://apps.microsoft.com/detail/9nzbf4gt040c) app. Ensure this app is enabled in the Windows Search settings.

Please note that you may need to sign out of your user account or restart your PC to apply the changes.


### Re-enable Widgets

Win11Debloat completely disables the Widget by removing the associated apps. To re-enable widgets simply reinstall the [Start Experiences App](https://apps.microsoft.com/detail/9pc1h9vn18cm), [Widgets Platform Runtime](https://apps.microsoft.com/detail/9n3rk8zv2zr8) and [Windows Web Experience Pack](https://apps.microsoft.com/detail/9MSSGKG348SP).

If you used older versions of Win11Debloat to disable widgets you may also need to revert the registry changes made by the script. You can do that by running the registry file found [here](https://github.com/Raphire/Win11Debloat/blob/2a5cb986c963ae4c4229f3bf898999631d02c970/Regfiles/Undo/Enable_Widgets_Service.reg).

Please note that you may need to sign out of your user account or restart your PC to apply the changes.


### Re-enable the Home, Gallery and OneDrive sections in File Explorer

Win11Debloat adds an option that allows you to show/hide the Home, Gallery and OneDrive sections easily via the File Explorer folder options. These can be found by simply searching for `File Explorer Options` in Windows Search. You can also access them within File Explorer by clicking the three dots in the top bar.

Once opened, navigate to the view tab and scroll all the way down. Here you can find the toggles to show/hide the Home, Gallery and OneDrive sections. If you don't see these options, please use the method described [below](#reverting-other-changes).

![image](https://github.com/user-attachments/assets/3f38371a-6793-446e-b699-7d7793b204af)

Please note that you may need to sign out of your user account or restart your PC to apply the changes.


### Re-enable settings in Microsoft Edge

Win11Debloat may have disabled/locked certain settings in Microsoft Edge, this depends on the settings you used when executing the script. 

You can unlock these settings by using the registry files: `Enable_Edge_Ads_And_Suggestions.reg` and `Enable_Edge_AI_Features.reg`. You can find these files by navigating to `Win11Debloat` > `Regfiles` > `Undo`. You can alternatively download the registry files individually [here](https://github.com/Raphire/Win11Debloat/tree/master/Regfiles/Undo/Enable_Edge_Ads_And_Suggestions.reg) and [here](https://github.com/Raphire/Win11Debloat/tree/master/Regfiles/Undo/Enable_Edge_AI_Features.reg).

You will need to fully restart Microsoft Edge to apply the changes.


### Reverting other changes

All of the other changes can be reverted by using the registry files that are provided with the script, these registry files can be found by navigating to `Win11Debloat` > `Regfiles` > `Undo`. Alternatively these registry files can be individually viewed and downloaded [here](https://github.com/Raphire/Win11Debloat/tree/master/Regfiles/Undo). 

Simply run the registry file that applies to the setting you want to revert, and you're done! You can find an overview of all features and the related registry files [here](https://github.com/Raphire/Win11Debloat/wiki/Features).

Please note that you may need to sign out of your user account or restart your PC to apply the changes.

## System restore

Are you encountering issues that are not resolved by following the instructions above? You may be able to perform a system restore using a restore point created by Win11Debloat. A system restore does not restore user data or documents, so it will not cause you to lose your files, e-mail, browsing history, or favorites. It will however remove apps, drivers, and updates installed after the restore point was made.

For more information about how to do a system restore, please refer to this [detailed guide](https://www.elevenforum.com/t/use-system-restore-in-windows-11.3604/).