欢迎来到Cinderbox的wiki！

## 安装指南

1. 安装Cinderbox的apk文件。你可以从[Nexus](https://www.nexusmods.com/stardewvalley/mods/43278)，或[github](https://github.com/Ekyso/Cinderbox/releases)，或[Discord](https://discord.com/invite/cinderbox-1464708507923124264)下载apk文件。
2. 当提示出现时，允许给予权限。
3. 跟随配置指引。

你只需要将Stardew Valley文件夹压缩成zip文件，然后在app里一步步安装即可。Cinderbox会自行检测所需文件。

从v0.8.0起，你也可以选择在配置中直接登录Steam，这可以允许app下载游戏文件。你需要在你的Steam app上验证你的账号。

请确保SMAPI版本与你的Cinderbox版本是对应的。
- 如果你的Cinderbox是从Nexus下载的，你可以使用app下载并安装SMAPI。
- 如果你的Cinderbox是来自Discord服务器的beta或者alpha版本，下载并安装和Cinderbox app一起发布出来的SMAPI。

配置流程中有一个关于移动端（Mobile）的选项，它需要来自从Play Store下载的游戏内文件。目前仍在实验阶段中并且不能完全正常运行，有一些问题存在。

### 最后的文件结构

```
/storage/emulated/0/StardewValley/
│ 
├── cinderbox-internal/
│ 
├── smapi-internal/
│   └── (所有的SMAPI文件)
│
├── desktop/
│   │
│   ├── ErrorLogs/
│   │
│   ├── GameFiles/
│   │   ├── Content/
│   │   │   └── (所有的游戏资产assets文件)
│   │   ├── BmFont.dll
│   │   ├── Lidgren.Network.dll
│   │   ├── Stardew Valley.dll
│   │   ├── StardewValley.GameData.dll
│   │   └── xTile.dll
│   │
│   ├── Mods/
│   │   └── (你的桌面版游戏mod)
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
    │   └── (来自移动端游戏的文件)
    │
    ├── Mods/
    │   └── (你的移动端mod)
    │
    ├── SaveBackups/
    │
    ├── Saves/
    │
    ├── Screenshots/
    │
    └── config.ini
```