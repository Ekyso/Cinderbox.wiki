欢迎来到Cinderbox的wiki！

## 安装指南

从v0.3.2及之后的版本起，无需手动选择所需文件。只需要把Stardew Valley文件夹压缩成zip文件，然后用app安装它。Cinderbox会自行检测所需文件。

请确保SMAPI版本与你的Cinderbox版本是对应的。
- 如果你的Cinderbox是从Nexus下载的，你可以使用app下载并安装SMAPI。
- 如果你的Cinderbox是来自Discord服务器的beta或者alpha版本，下载并安装和Cinderbox app一起发布出来的SMAPI。

下面是手动安装指南。

1.安装apk文件，即安装包

2.在你的用户存储根目录下创建一个文件夹，名为StardewValley。注意，你的设备不需要进行root操作，这里指的根目录是你在进入任何文件夹之前的主储存。

如果你不知道用户存储的根目录在哪里，你可以先运行一次启动器，它会为你创建文件夹。但是**如果你这样按照这个方法做，在文件移到正确位置之后，你需要清除应用程序的数据/缓存，然后再重新启动游戏。**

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

### 最后的文件结构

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
