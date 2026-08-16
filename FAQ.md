*This is updated for version 0.8.0.*

## Downloads

### Where can I find the Cinderbox apk?

Currently, the **ONLY** place to download the file is from [this repo](https://github.com/Ekyso/Cinderbox/releases/), [Nexus](https://www.nexusmods.com/stardewvalley/mods/43278), or the official [Cinderbox Discord server](https://discord.gg/cinderbox-1464708507923124264). This will change once the source code is uploaded.

### Where can I find the Stardew Valley PC game files?

Purchase from [Steam](https://store.steampowered.com/app/413150/Stardew_Valley/), [GOG](https://www.gog.com/en/game/stardew_valley), or [HumbleBundle](https://www.humblebundle.com/store/stardew-valley). 

### Where can I find SMAPI for Cinderbox?

The latest version can be found [here](https://github.com/Ekyso/SMAPI-for-Cinderbox/releases/).

### Can I play without having any access to a PC?

If you purchased the game from Steam, you can login to Steam during the setup process. Use your Steam app to authenticate your account. This allows you to download your game files directly.

You can also use an emulator like Winlator to obtain the files.

### Where's the source code?

There are multiple components that are in the process of being decoupled so I can separate them into their own repos. These include forks of the MonoGame Framework, SMAPI, Harmony, Mono runtime and the Cinderbox Launcher itself. Once these are separated and have proper documentation, they will be uploaded to their respective repos here on Github under the MIT license.


## Compatibility

### What are the device requirements for Cinderbox?

The device must be 64-bit, running Android 12 or higher.

As of v0.8.0, initial support has been added for Android 8 through Android 12. This has been tested on a simulator, and needs to be tested by people with these devices.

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

For other file types, extract the mod file into the `StardewValley/desktop/Mods` folder. Just like you would on the desktop version.

### My game crashed! How can I view the logs?

Tap `Last Session` on the home screen and upload your log to the SMAPI website. Paste the text somewhere, like the #[cinderbox-log-dump](https://discord.com/channels/1464708507923124264/1489476644971479040) channel on Discord, and open the link.

The log can also be manually uploaded:
1. Go to https://smapi.io/log
2. Find the `StardewValley/desktop/ErrorLogs` folder and upload the file named `SMAPI-crash.txt` or `SMAPI-latest.txt`.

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

On the Cinderbox Home screen, tap the cog on the top right. Under Desktop Performance, turn on `Event Profiling`. You can play for a day, then close the game and tap `Last Session` on the home screen to upload your log. Check for mods that take longer to work or appear more often than others. Consider removing mods that cause issues.

Make sure to turn Event Profiling off when you're not using it as it is an extra thing for your device to process.

The first three options under Desktop Performance can help when enabled. 

### Why does my game have no background sound?

Make sure your Stardew Valley game is updated to the latest version, copy the entire Stardew Valley folder and reinstall your GameFiles with it.

Alternatively, you can also clear app data. Upon opening the app, you will be prompted to go through the setup flow, which allows you to login to Steam directly to get your files.

### Why are my files from Vortex not working?

If you download your mods through Nexus Mods's Vortex mod manager, the original mod files you need to copy are stored in Vortex’s `downloads/appdata` folder, not your Stardew folder.


## Controls & Navigation

### What inputs does Cinderbox support?

- Touch controls including a custom Virtual Joypad similar to the Virtual Joypad found on the mobile version of Stardew Valley.
- Physical gamepads work like the desktop version of Stardew Valley.
- Physical mouse and keyboard work like the desktop version of Stardew Valley. If you use a physical keyboard and mouse, disconnecting/connecting mid-game will cause the app to crash. This will be fixed in a later version.

### Is TapToMove available?

Yes. The optional add-on **CinderTap** is part of the Cinderbox Pack, which you are prompted to install during setup. It includes autocombat for melee weapons and slingshot, allows you to drag on tiles to water/till or place/take items in machines, and can cast fishing rods diagonally.

### How do I open the game menu with just touch controls?

Make sure you have **Cinderbox DayTimeMoneyBox** from the Cinderbox Pack installed. If it's set to vanilla, tap on the DayTimeMoneyBox in the top right. You can also change the appearance to mobile or hybrid and have a separate button for options.

### How can I split a stack of items in my inventory?
- **Touch**:
   Hold the item to get however many you need.
- **Virtual Joypad**:
   Go to the in-game options and set the virtual joypad to show above menus. Move the cursor onto the item or tap the item twice. Tap the left button (A).

### How can I add bait/tackle to my fishing rod and ammo to my slingshot?
- **Touch**:
   Hold the bait/ammo to select as many as you want. If it's tackle, you can just tap on it to select. Hold the rod/slingshot to place the item. You can also hold the rod/slingshot to take the items back.
- **Virtual Joypad**:
   Go to the in-game options and set the virtual joypad to show above menus.  Move the cursor onto the bait/ammo by tapping on it twice. Tap the right button (B) and navigate to the fishing rod or slingshot. Tap the left button (A).

### Can I use commands?

You will need the special Cinderbox version of **So Many Toolbars**, which is part of the Cinderbox Pack as of v0.8.0. You also need Console Commands, which is a mod included with SMAPI by default.

Create a QuickAction toolbar. Then, return to the global toolbar settings and scroll down to the options for the newly created toolbar. Select `Manage saved commands`. From there, add the individual commands you want to use. You can then use these as QuickAction keys, similar to other keybinds.


## Support

### Where can I find support for Cinderbox?

The fastest way to get support is to join our [Discord server](https://discord.com/invite/cinderbox-1464708507923124264) and ask in our support channels. As a courtesy to the Official Stardew Valley Discord server, please do not hound them for questions they cannot answer.

### Can I donate?

We do not accept donations of any kind. We built this launcher because we love Stardew Valley as much as you do. Instead, send your support to ConcernApe and his team by purchasing Stardew Valley from official channels or Stardew Valley merchandise from the official store: [https://www.stardewvalley.net/shop/](https://www.stardewvalley.net/shop/)