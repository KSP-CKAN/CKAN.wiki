This page will supply you with basic troubleshooting advice to get CKAN running on the off chance that it doesn't work out of the box as well as attempt to answer some frequent questions. Note that this page is an eternal work in progress and might lack answers to certain problems or have notes of additions to be made.

Some problems may be solved by the [[clean and reinstall your KSP installation|Clean and reinstall process]].

## CKAN won't start

- If you are on an macOS or Linux system first of all make sure that you have [the latest version of Mono](http://www.mono-project.com/download/). This also applies if you are getting the `Error in autoupdate: Error getting response stream (Write: The authentication or decryption has failed.): SendFailure` message on startup.

  *You can check your current version with `mono --version` in a terminal of your choice*

- Under Linux or macOS you might need to update mono's certificates. See [[SSL certificate errors]] if you encounter errors related to certificates.

- CKAN requires .NET 4.5 or later on Windows, make sure you have it installed and updated.

- If you are getting a `ERROR CKAN.KSP (null) - Could not find KSP version` message and you have your ckan.exe stored somewhere other than your KSP directory, make sure you don't have a "GameData" folder in the same location. CKAN will erroneously assume there is a complete KSP installation there and fail. Put ckan.exe in its own folder and you should be right.

## I'm on Unix, I cannot run .exe files!

You can with this one, because CKAN is magic! More seriously, the CKAN client is built using [Mono](http://www.mono-project.com/), which makes it a cross-platform executable.

You will need to install the latest Mono release in order to use the CKAN client on a Unix platform.

## No GUI on macOS

On macOS Catalina (10.15) or later, when you double click CKAN.app, it will open the console UI, because the WinForms GUI is no longer functional due to [Apple removing 32-bit](https://github.com/KSP-CKAN/CKAN/issues/2272) support.

## I installed CKAN but some mods are marked as AD and I cannot interact with them

AD stands for AutoDetected and means CKAN has detected the mod as manually installed installed. Since CKAN has not installed them, it will not care for them since it cannot guarantee consistency.

To convert those mods to CKAN-managed ones, you can select them for "Upgrade". If you get an error like:

> DLL for module X found at Y, but it's not where CKAN would install it

... you need to manually uninstall the mod first.

Note that not all manually installed mods can be autodetected. CKAN considers a mod to be manually installed if and only if it finds a DLL file that it didn't install with a filename matching the module's identifier in the CKAN metadata (plus some optional version info). For example, if you manually install `ModuleManager.4.2.2.dll` in your GameData folder, CKAN will consider `ModuleManager` to be manually installed. This means that CKAN cannot autodetect mods without plugins or mods where the plugin name does not match the identifier. If you are a mod author interested in renaming your DLL to help with autodection of your mod, we would be happy to help you figure out your mod's identifier.

## I have a very fast broadband connection but files are downloading extremely slow

This can be due to many reasons: 

- If you are installing very many or large mods at once the supplier of those mods might throttle your download speed (this is known to sometimes happen while downloading many mods at once from Github repositories). Since CKAN cache all your finished downloads it can at times help to cancel the download, wait a few minutes and then try again. You will not have to redownload finished downloads from the previous session.

- Some mod developers use their own hosting solutions which might have slower upload or be under heavy load. You can see what sources CKAN download mods from in the installation window during the installation process.

## I get errors when I attempt to download mods

All mods you download through CKAN are hosted on pages outside of CKAN's control. These include SpaceDock, GitHub, and a variety of more or less private solutions. If a mod repeatedly fail to download, the page supplying it might be down. If you get many failed downloads in a short time a good first step is to check if [SpaceDock](https://spacedock.info/) is up, since it is one of the primary suppliers of mods through CKAN.

If you're on Linux or macOS, make sure your Mono installation is complete and fully configured.

- [Update your version of `libmono-*security`](https://github.com/KSP-CKAN/CKAN/issues/2527#issuecomment-426474063)
- [Update the files in `/etc/mono` with your OS's packaging system](https://github.com/KSP-CKAN/CKAN/issues/2542#issuecomment-431645456)

## I get a CodePage 437 not supported error

Apparently Mono installations don't always come with as much locale support as we expect by default! If you're on a Ubuntu/Mint/Debian machine, try:

```
sudo apt-get install libmono-i18n-west2.0-cil libmono-i18n-west4.0-cil
```

## How to get to the command prompt

On Windows, follow the instructions from [this awesome reddit comment](https://www.reddit.com/r/KerbalSpaceProgram/comments/2m9hyl/the_comprehensive_kerbal_archive_network_ckan_mod/cm2qmg4):

1. In the folder where the .exe lives go up one folder.
2. Hold shift and right-click the folder you just left.
3. Select "open command window here"
4. Type `ckan.exe help` to get started!

On Linux or macOS, open a new terminal window, navigate to the folder where you placed `ckan.exe`, and run:

```
mono ckan.exe help
```

Note: on Windows, you don't need Mono provided you have the .NET framework installed (and you most likely have it by default).