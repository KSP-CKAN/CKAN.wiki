## Installing and running

* Make sure you have [.NET 4.5](https://www.microsoft.com/en-au/download/details.aspx?id=30653) installed

* Download `ckan.exe` (under "Assets") from [the latest CKAN release](https://github.com/KSP-CKAN/CKAN/releases)

* Save `ckan.exe` somewhere you remember. People often place it inside the root of their KSP folder, on their Desktop, or in their user folder. Don't put it in GameData though.

* Run ckan.exe

**Windows XP is not officially supported but there is an [unofficial guide](https://github.com/KSP-CKAN/CKAN/wiki/Installing-CKAN-on-Windows-XP-%28Unsupported%29).**

## Dark theme

As of CKAN v1.36.4, dark mode is natively supported on Windows 11 via the standard system setting.

<details>
  <summary>Click to expand if you have an older version of Windows</summary>

CKAN's colors are controlled by the Windows Control Panel's advanced appearance settings:

![settings](https://i.imgur.com/boA74nw.png)

Microsoft removed this window in Windows 8 and later, but the settings are still there in the registry and still work. If you wish you could still edit these colors, consider letting Microsoft know how you feel about that decision as their customer. You can set the registry keys by importing `.reg` files:

- [DarkTheme.reg](https://github.com/KSP-CKAN/CKAN/raw/master/GUI/DarkTheme.reg) - Install this to set a dark theme created for Windows users by the CKAN team:
  ![Dark CKAN](https://i.imgur.com/iT2GPF3.png)

- [DefaultTheme.reg](https://github.com/KSP-CKAN/CKAN/raw/master/GUI/DefaultTheme.reg) - Install this to revert to revert back to normal bright colors

![import](https://i.imgur.com/Y0doplI.png)

Click Yes, then reboot to apply the settings.

</details>
