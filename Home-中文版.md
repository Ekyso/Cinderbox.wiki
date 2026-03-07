欢迎来到Cinderbox的wiki！

## Installation Guide 安装指南中文版
1.安装apk文件，即安装包
2.在你的用户存储根目录下创建一个文件夹，名为StardewValley。注意，你的设备不需要进行root操作，这里指的根目录是你在进入任何文件夹之前的主储存。
3.解压`smapi-internal.zip`并放进对应的文件夹
   ```
   StardewValley/smapi-internal
   ```
4.从官方正版来源提取所需的PC游戏文件：

- ⁨⁨`Stardew Valley.dll`⁩⁩ 
- ⁨⁨`StardewValley.GameData.dll`⁩⁩
- ⁨⁨`BmFont.dll`⁩⁩
- ⁨⁨`xTile.dll`⁩⁩
 - ⁨⁨`Lidgren.Network.dll`⁩⁩
 - ⁨⁨`Content/`⁩⁩ (这个文件夹 **必须是来自PC游戏的Content文件夹**)

将这些文件放进这里：
   ```
   StardewValley/GameFiles
   ```

在你第一次启动游戏之后，名为 `cinderbox-internal` 的文件夹以及里面的`config.ini` 文件会一起自动出现。在`config.ini`文件里你可以设置调整可选的按键。不过，性能补丁(performance patches)仍在实验阶段。目前使用模组没有遇到任何问题，但是如果你遇到了问题，请将他们设置为“否”(false)。

### 最后的文件结构如下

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
