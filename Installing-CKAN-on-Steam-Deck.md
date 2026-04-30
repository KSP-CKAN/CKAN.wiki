**NOTE: These instructions might not work in the future.
The Lutris-Method was last revised in 2026-04-30.**

**These instructions were contributed by CKAN users who have Steam Decks (no one on the CKAN team has one).**

___

# Lutris Method

## Installing Lutris

Open the Desktop Mode. 
Install Lutris via Discover.

## Installing CKAN

Download the latest ckan.exe from [GitHub Releases](https://github.com/KSP-CKAN/CKAN/releases). 

Open the file manager, in the navigation panel on the left click on `Home`. Add the folder `Games` (if it's not already present) and in it add the folder `ckan`. You can do that by right clicking on any empty spot in the right panel and selecting `Create New` and then `Folder`. 

Navigate to `Downloads`, copy `ckan.exe` and paste it in the folder you just created `Home/Games/ckan`. 

In Lutris, add a new game by clicking the `+` in the top left corner. 
Choose the `Add locally installed game` option. 
In the `Game info` tab, Enter a Name (ie. `CKAN`) and select `Wine (Runs Windows games)` as the Runner. 

Switch to the `Game options` tab.
For Executable, click on the three dots next to the text bar, navigate to `Home/Games/ckan`. Select `ckan.exe` and click `OK`.
For Arguments, enter `--asroot`. 
For Wine prefix, click on the three dots next to the text bar, navigate to `Home/Games/ckan`, create a new folder `wine` and click `OK`. 

Switch to the `System options` tab.
Scroll to the Game execution section, and add the following environment variable:
key: `WINEARCH`, value `win32`

Click `Save` in the top right corner.

## Prepare KSP

Open the file manager, in the navigation panel open `Home`. 

Click on the burger menu on the top right (the three horizontal bars) and select `show hidden files`.

Navigate to `.local/share/Steam/steamapps/common/Kerbal Space Program`. You will see `KSP.x86_64`. 
Click and drag the icon to a free place in the folder and let go. Select `Link Here`.

You will be prompted to enter a new link name. Enter `KSP.exe` (case sensitive!), so CKAN recognises the executable. 

## Running CKAN for the first time

Start CKAN in Lutris by clicking Play. Wait until the wine-pop-up closes. Wait a little longer. 

When creating a New game instance, click the `/` entry on the left hand side, then navigate to `/home/deck`, you'll need to type `.local` in the file name box and then hit enter to continue (since it is a hidden folder and you won't see it in the file browser) 

Continue navigating on to `/home/deck/.local/share/Steam/steamapps/common/Kerbal Space Program` or wherever you have KSP installed. 

Select `KSP.exe`.

## (OPTIONAL) Adding CKAN to Steam

If you want to be able to launch CKAN in Gaming mode, you can add it to Steam, but this isn't necessary and it is better usability-wise to just use CKAN in desktop mode for mod management, then return to Gaming mode to launch KSP and play. 

In Lutris, right click CKAN and select `Create steam shortcut`
I highly recommend you start CKAN in Desktop Mode for the first setup and initial configurations, as the UI-scaling in Gaming mode does not work properly and navigating different settings menus is quite clunky: press the STEAM button and select the menu you want to access in the game tab.

For regular mod management the Gaming mode works well enough.
Set the controller layout for CKAN to `Mouse Only`, as CKAN does not support controller input.
