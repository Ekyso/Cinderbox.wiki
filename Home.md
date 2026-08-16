Welcome to the Cinderbox wiki!

## Installation Guide

1. Install the Cinderbox apk from [Nexus](https://www.nexusmods.com/stardewvalley/mods/43278), from [here](https://github.com/Ekyso/Cinderbox/releases), or from [Discord](https://discord.com/invite/cinderbox-1464708507923124264).
2. Allow permissions when prompted.
3. Follow the setup instructions.

Just compress the Stardew Valley folder into a zip file, then follow the steps in the app to install it. The required files will be detected by Cinderbox.

As of v0.8.0, you can also choose to login directly to Steam during setup and this enables the app to download the game files for you. You will need to authenticate your account on the Steam app.

Make sure the SMAPI version and Cinderbox Pack are the corresponding ones for your Cinderbox version.
- If your Cinderbox is from Nexus, you can use the app to download and install these.
- If your Cinderbox is the beta or alpha version from Discord, download and install the SMAPI and Cinderbox Pack zip files that come along with it.

The setup flow has an option for Mobile, which requires files from the Play Store game. This is experimental and does not fully work. Expect bugs.

## Folder Structure
```
/storage/emulated/0/StardewValley/
│ 
├── cinderbox-internal/
│ 
├── smapi-internal/
│   └── (all SMAPI files)
│
├── desktop/
│   │
│   ├── ErrorLogs/
│   │
│   ├── GameFiles/
│   │   ├── Content/
│   │   │   └── (all game assets)
│   │   ├── BmFont.dll
│   │   ├── Lidgren.Network.dll
│   │   ├── Stardew Valley.dll
│   │   ├── StardewValley.GameData.dll
│   │   └── xTile.dll
│   │
│   ├── Mods/
│   │   └── (your desktop mods)
│   │
│   ├── SaveBackups/
│   │
│   ├── Saves/
│   │
│   ├── Screenshots/
│   │
│   └── config.ini
│
└── mobile/
    │
    ├── ErrorLogs/
    │
    ├── GameFiles/
    │   └── (your files from the mobile game)
    │
    ├── Mods/
    │   └── (your mobile mods)
    │
    ├── SaveBackups/
    │
    ├── Saves/
    │
    ├── Screenshots/
    │
    └── config.ini
```