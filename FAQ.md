## Downloads

### Where can I find the Cinderbox apk?

Currently, the **ONLY** place to download the file is from [this repo](https://github.com/Ekyso/Cinderbox/releases/), [Nexus](https://www.nexusmods.com/stardewvalley/mods/43278), or the official [Cinderbox Discord server](https://discord.gg/cinderbox-1464708507923124264). This will change once the source code is uploaded.

### Where can I find the Stardew Valley PC game files?

Purchase from [Steam](https://store.steampowered.com/app/413150/Stardew_Valley/), [GOG](https://www.gog.com/en/game/stardew_valley), or [HumbleBundle](https://www.humblebundle.com/store/stardew-valley). 

### Where can I find SMAPI for Cinderbox?

The latest version can be found [here](https://github.com/Ekyso/SMAPI-for-Cinderbox/releases/).

### Can I play without having any access to a PC?

You can use an emulator like Winlator to obtain the files.

If you have the game purchased on your Steam account, you can try the Cinderbox Companion app by ObfuscatedVoid. You will need to log in with your Steam account.

### Where's the source code?

There are multiple components that are in the process of being decoupled so I can separate them into their own repos. These include forks of the MonoGame Framework, SMAPI, Harmony, Mono runtime and the Cinderbox Launcher itself. Once these are separated and have proper documentation, they will be uploaded to their respective repos here on Github under the MIT license.


## Compatibility

### What are the device requirements for Cinderbox?

The device must be 64-bit, running Android 12 or higher.

### What version of SMAPI does Cinderbox run? 

Currently, we are on a custom fork of the latest 4.5.2 build by Pathoschild.

### Can I use the official desktop version of SMAPI?

The PC SMAPI will **NOT** work for Cinderbox. You MUST download our forked version. Likewise, the SMAPI for Cinderbox will **NOT** work on a desktop for Stardew Valley.


## Installation & Troubleshooting

### Why I am getting an error saying "Initialization failed" without logs?

The error log is generated once the game starts. If the game can't start, the log won't exist.

Your error is likely due to issues with the files. Make sure you have:
   - the right game files
   - the corresponding SMAPI version for your Cinderbox version
   - no duplicate files
   - no missing files
   - file names spelled exactly like the source files

### How do I install a mod?

Most mods are uploaded as zip files, which can be added via the Mods tab in the app.

For other file types, extract the mod file into the `StardewValley/Mods` folder. Just like you would on the desktop version.

### My game crashed! How can I view the logs?

Tap `Last Session` on the home screen and upload your log to the SMAPI website. Paste the text somewhere, like the #[cinderbox-log-dump](https://discord.com/channels/1464708507923124264/1489476644971479040) channel on Discord, and open the link.

The log can also be manually uploaded:
1. Go to https://smapi.io/log
2. Find the `StardewValley/ErrorLogs` folder and upload the file named `SMAPI-crash.txt` or `SMAPI-latest.txt`.

### Should I worry about the warnings I am getting?

Generally, warnings with orange text in the SMAPI log parser are not something to worry about. These are mostly informational and do not indicate a problem with gameplay or your save file.

Here are a few common examples:

- **"Couldn't check for a new version of SMAPI. This won't affect your game, but you won't be notified of new versions if this keeps happening."**
   - This does not apply to Cinderbox as the update check is for PC SMAPI. You can use the Updates tab in the app, or join the Discord server for early beta releases.

- **"Couldn't check for new mod versions. This won't affect your game, but you won't be notified of mod updates if this keeps happening."**
   - This means that some installed mods did not include an update key, so SMAPI cannot automatically check for updates.

- **"These mods change the save serializer. They may corrupt your save files, or make them unusable if you uninstall these mods."**  
  - The listed mods change how save files are written. The changes become part of the save while the mods are installed, so removing them later can make the save have issues.

   - SpaceCore in particular handles this in a safe way, so it will not cause issues if it is your only mod causing this warning.

- **"Game init timeout - continuing anyway"**  
  - The game is taking longer than expected to start up, but SMAPI keeps loading regardless. This can be caused by device storage, having many mods, or a heavy mod.

- **"SMAPI fixed maps loaded by this mod to prevent errors. See the log file for details."**
   - There are some inconsistencies with the map mods mentioned after. You may see some odd or mismatched tiles, but this will not break your save.

### Why is my game lagging?
On the Cinderbox home screen, tap the cog on the top right and turn on `Event Profiling`. You can play for a day, then close the game and tap `Last Session` on the home screen to upload your log. Check for mods that take longer to work or appear more often than others. Consider removing mods that cause issues.

Make sure to turn Event Profiling off when you're not using it as it is an extra thing for your device to process.

In the `StardewValley/cinderbox-internal` folder, there is a file named `config.ini` with some options that may help with optimization. Event Profiling can also be turned on here if you are on a version where it is not included in the app settings.

### Why does my game have no background sound?
Make sure your Stardew Valley game is updated to the latest version, copy the entire Content folder and replace your Content files with it. Make sure all the files are the same as what you have on PC.

### Why are my files from Vortex not working?

If you download your mods through Nexus Mods's Vortex mod manager, the original mod files you need to copy are stored in Vortex’s `downloads/appdata` folder, not your Stardew folder.


## Controls & Navigation

### What inputs does Cinderbox support?

- Touch controls including a custom Virtual Joypad similar to the Virtual Joypad found on the mobile version of Stardew Valley. 
- Physical gamepads work like the desktop version of Stardew Valley.
- Physical mouse and keyboard work like the desktop version of Stardew Valley. If you use a physical keyboard and mouse, disconnecting/connecting mid-game will cause the app to crash. This will be fixed in a later version.

### Is TapToMove available?

No. However, an add-on mod with similar capabilities is being worked on.

### How do I open the game menu with just touch controls?

Tap on the DayTimeMoneyBox in the top right.

### How can I split a stack of items in my inventory?
Go to the in-game options and set the virtual joypad to show above menus. Move the cursor onto the item or tap the item twice. Tap the left button (A).

### How can I add bait to my fishing rod and ammo to my slingshot?
Go to the in-game options and set the virtual joypad to show above menus.  Move the cursor onto the bait/ammo by tapping on it twice. Tap the right button (B) and navigate to the fishing rod or slingshot. Tap the left button (A).

### Can I use commands?
You will need the special Cinderbox version of [So Many Toolbars](https://discord.com/channels/1464708507923124264/1506740407466201189) found on the Discord server. The Nexus version will not work. [Console Commands](https://discord.com/channels/1464708507923124264/1482758017953829035) is also downloadable on the Discord server.

Create a QuickAction toolbar. Then, return to the global toolbar settings and scroll down to the bottom of the options for the newly created toolbar. Select `Manage saved commands`. From there, add the individual commands you want to use. You can then use these as QuickAction keys, similar to other keybinds.


## Support

### Where can I find support for Cinderbox?

The fastest way to get support is to join our [Discord server](https://discord.com/invite/cinderbox-1464708507923124264) and ask in our support channels. As a courtesy to the Official Stardew Valley Discord server, please do not hound them for questions they cannot answer.

### Can I donate?

We do not accept donations of any kind. We built this launcher because we love Stardew Valley as much as you do. Instead, send your support to ConcernApe and his team by purchasing Stardew Valley from official channels or Stardew Valley merchandise from the official store: [https://www.stardewvalley.net/shop/](https://www.stardewvalley.net/shop/)