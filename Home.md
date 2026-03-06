Welcome to the Cinderbox wiki!

## Installation Guide

1. Install the APK.
   
2. Create a folder named `StardewValley` in the root of your user storage. Your device does **not** need to be rooted. The root is just the main storage before you enter any folders.

   If you don't know where the root of your user storage is, you can launch the apk once and it should create the folders for you. After launching the game for the first time, the `cinderbox-internal` folder is created along with a config.ini file. In there, you can set `portrait` to `true` if you want to try playing in portrait orientation.

3. Extract `smapi-internal.zip` into its own folder:
   ```
   StardewValley/smapi-internal
   ```

4. Extract the following required PC game files from an official source:

- ⁨⁨`Stardew Valley.dll`⁩⁩ (Desktop version)
- ⁨⁨`StardewValley.GameData.dll`⁩⁩
- ⁨⁨`BmFont.dll`⁩⁩
- ⁨⁨`xTile.dll`⁩⁩
 - ⁨⁨`Lidgren.Network.dll`⁩⁩
 - ⁨⁨`Content/`⁩⁩ (this folder **MUST BE THE Content FOLDER FROM THE PC GAME**)

   Place them in:
   ```
   StardewValley/GameFiles
   ```

### Final Folder Structure

```
/storage/emulated/0/StardewValley/
├── GameFiles/
│   ├── Content/
│   │   └── (all game assets)
│   ├── BmFont.dll
│   ├── Lidgren.Network.dll
│   ├── Stardew Valley.dll
│   ├── StardewValley.GameData.dll
│   └── xTile.dll
│
├── smapi-internal/
│   ├── i18n/
│   │   └── (i18n files)
│   ├── 0Harmony.dll
│   ├── StardewModdingAPI.dll
│   ├── SMAPI.Toolkit.dll
│   ├── SMAPI.Toolkit.CoreInterfaces.dll
│   └── (other SMAPI files)
│
└── Mods/
    └── (your mods here)
```

## How to install mods

Extract the mod file into the `StardewValley/Mods` folder.

## How to view the parsed SMAPI log

1. Go to https://smapi.io/log

2. Find the `StardewValley/ErrorLogs` folder and upload the file named `SMAPI-crash.txt` or `SMAPI-latest.txt`.

***


You can also [join the community](https://www.discord.gg/cinderbox) for help from Android players and developers!
