# Getting Started with WolvenKit

WolvenKit is the Witcher 3 Modding Community's mod editor. This means, it is a unified program to view and edit all the game's assets, e.g. the textures, models (w2mesh) and all the other game's files like entity files, behaviorgraphs, quest files etc etc.

**Quick Start:** Using WolvenKit should be easy and intuitive: All starts with creating a new **Mod Project**. Once you did this, you can use WolvenKit to browse the game's assets or create your own. Use the **Asset Browser** to browse the game files. To add a game file to your mod, click "Add to Mod". If you did your changes to the file, click **Pack Mod** (in the toolbar or the menu).

## First Launch

WolvenKit will ask you for two things on first launch:
1. The location of the Witcher 3 Game. It will try to automatically fetch this information based on your steam/gog install. 
2. The location of the Witcher 3 Modkit: If you don't already have the Modkit installed, you need to download it here: [https://www.nexusmods.com/witcher3/mods/3173](https://www.nexusmods.com/witcher3/mods/3173)

Make sure you have no spaces in the path to the Modkit! WolvenKit will warn you in any case, but is best to install the Modkit in a location like e.g. D:\MODDING\Modkit.

The first launch of WolvenKit may take some time (up to around 15minutes) indexing the game's files. Subsequent launches are very fast (around 1 minute).


## Creating a Witcher 3 Mod Project

In order to use WolvenKit's functions and tools you need to have a **Mod Project**. Create a new Mod Project either from the link on the **welcome page**, from the **Menu** or from the **Toolbar**. A WolvenKit mod project consists of a .w3modproj file and many folders, so it is advisable to create a new folder and save your WolvenKit project inside the new folder. Once you have created a new project, you can use WolvenKit to browse the game's assets or create your own.



***

## Quick Guide to WolvenKit Functions and Modding Actions

### Adding game assets to your mod
> Full Guide: [The Asset Browser](https://github.com/Traderain/Wolven-kit/wiki/Asset-Browser)

The Asset Browser opens in a new window and let's you look through the game's assets (Files, Textures, Models, etc). There are four different categories of assets:
1. Bundled Files: These are all files that are compressed inside a _Bundle_ (e.g. blob0.bundle) in the game's data.
2. Texture Cache: Contains all textures in raw format (e.g. tga). HINT: You can specify the extension to export in the settings.
3. Collision Cache: Contains specific files with collision data in raw format (e.g. apb).
4. Sound Cache: Contains the audio files of the game. 

The asset browser works like a file system: You can navigate through the game's folders like in Windows Explorer. 
* Double click on a file to add it to the list of files to add (displayed on the right-hand side)
* Right click on a folder and you have the option to "select all files of folder"
* To add the selected files to your mod project click either **Add to Mod** or **Add to DLC**.

### Adding files from an existing mod

### Editing scripts in WolvenKit

### Editing textures in WolvenKit

