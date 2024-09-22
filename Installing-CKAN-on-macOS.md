## Why is this page popping up?

If this page popped up after launching CKAN, you are missing Mono! Follow the link in step 1 below to install it.

## Installing manually

1. [Download and install Mono](https://www.mono-project.com/download/stable/#download-mac)

2. Download CKAN.dmg from https://github.com/KSP-CKAN/CKAN/releases/latest

3. Open it

4. Drag CKAN.app to your desktop (or any other folder you prefer)

5. Double click it

6. If a permission request similar to  `"bash" wants access to control "Terminal"` pops up, press "OK"

If you are on macOS Catalina, you'll notice that CKAN's Console UI opens in a terminal, instead of the GUI.
This is because macOS dropped support for 32-bit applications with version 10.15, and Mono's WinForms implementation is 32-bit only.
For more information, check [this PR](https://github.com/KSP-CKAN/CKAN/pull/2911) and [this issue](https://github.com/KSP-CKAN/CKAN/issues/2272).

## Installing via Homebrew

**UPDATE as September 2024:**
Clean installation of Steam, KSP, Homebrew and CKAN on Sequoia worked just fine on an M1-series using the Mojave instructions below.

**UPDATE of January 2024:**
On MacOS Sonoma, CKAN will appear to work with the below commands, but will quickly break and begin hanging on every download.

**UPDATE of April 2020:**

This worked for me on macOS Mojave:
```
$ brew update
$ brew install mono
$ brew install ckan
$ ckan consoleui
```
Installed versions are:
```
ckan 1.27.0
mono 6.8.0.105
```

**NOTE**: As of early 2019, Mono does not work when installed via Homebrew, see [Homebrew/homebrew-core#35848](https://github.com/Homebrew/homebrew-core/issues/35848). Use the above method to install Mono.

**UPDATE**: The above issue has been closed by the Homebrew team despite the problem still existing and no progress having been made toward a fix. Do not use Homebrew.

<!--

_NOTE_: An earlier version of Mono will be installed, which is **not compatible** with CKAN under **El Capitan** (see [this issue](https://github.com/KSP-CKAN/CKAN/issues/1501))
```
brew install ckan
ckan help
```

Note that on some macs the loading of CKAN can generate spamming of Fontconfig warnings about not having a valid region tag and ignoring UTF-8 in the terminal. If this is the case the following line can be used instead of mono ckan.exe
```
LC_CTYPE="en_US.UTF-8" && mono ckan.exe
```
After ensuring that ckan.exe runs correctly you should check out the [CKAN OSX automator apps](https://github.com/KSP-CKAN/CKAN/issues/606).

After launching, go to the top of the CKAN window and click Settings>KSP Command line and change the path from what is there ![](http://imgur.com/tMZDRXC.png)

to ./KSP.app/Contents/MacOS/KSP ![](http://i.imgur.com/71toxpF.png)

_NOTE_: On OSX Yosemite, this needs to be `./KSP.app --args -single-instance`, per [this support issue](https://github.com/KSP-CKAN/CKAN/issues/1326#issuecomment-125541306).

You can verify that this is the correct path by going to your Kerbal Space Program folder, usually /Users/username/Library/Application Support/Steam/SteamApps/common/Kerbal Space Program ![](http://i.imgur.com/VU52ZUb.png)

_NOTE_: if you installed KSP from GOG rather than Steam, then it probably lives in /Applications/Kerbal\ Space\ Program and that folder is not navigable from the CKAN UI. The way around this is to create a link in your home directory:
```
cd $HOME
ln -s /Applications/Kerbal\ Space\ Program KSP
```
Now a directory "KSP" will appear in your "Personal Folder" in the file navigator within CKAN.

Right clicking KSP and choosing "Show Package Contents" ![](http://i.imgur.com/1dPO5fs.png)

and finding the KSP executable ![](http://i.imgur.com/aJaPu50.png)

install notes:

when you install Mono, you most likely are installing it to the base /applications folder where the path is ( Macintosh HD/Applications ) but... when you run ( mono ckan.exe ) it will perform "things" to the user specific folder where the path is ( Macintosh HD/Users/yourname ) so .... if you are getting ERRORs during the initial startup of CKAN when you run ( mono ckan.exe ) you may need to go the User specific folder settings, by right clicking on the folder that has yourname on it, click GET INFO, and make sure the folder is not locked.

![](https://cloud.githubusercontent.com/assets/20469046/16895885/7b30c1b4-4b50-11e6-859b-937c79923e24.png)

-->

## Using Console UI

If you are on macOS 10.15 or later, see [[the user guide|User-guide#using-the-console-ui]] for help with using the Terminal-based UI.