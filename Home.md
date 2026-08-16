Welcome to the Cinderbox wiki!

## Installation Guide

Just compress the Stardew Valley folder into a zip file, then follow the steps in the app to install it. The required files will be detected by Cinderbox.

As of v0.8.0, you can also choose to login directly to Steam during setup and this enables the app to download the game files for you. You will need to authenticate your account on the Steam app.

Make sure the SMAPI version is the corresponding one for your Cinderbox version.
- If your Cinderbox is from Nexus, you can use the app to download and install it.
- If your Cinderbox is the beta or alpha version from Discord, download and install the SMAPI zip file that comes along with it.

The setup flow has an option for Mobile, which requires files from the Play Store game. This is experimental and does not fully work. Expect bugs.

***

The instructions below are for a manual installation for older versions. This is no longer recommended.

1. Install the APK.
   
2. Create a folder named `StardewValley` in the root of your user storage. Your device does **not** need to be rooted. The root is just the main storage before you enter any folders.

   If you don't know where the root of your user storage is, you can launch the apk once and it should create the folders for you. **If you do it this way, you need to clear the app data/cache after the files are in the correct directory and then relaunch the game.**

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
  After launching the game for the first time, the `cinderbox-internal` folder is created along with a `config.ini` file. In the `config.ini` file you'll find optional keys you can modify. Just a heads up, the performance patches are experimental. I haven't ran into any problems with mods, but if you run into any issues make sure these are set to false first.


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
