*此次更新是围绕v0.8.0展开。*

## 下载相关

### 我在哪里可以下载Cinderbox的安装包？

目前，**唯一**可以下载Cinderbox的地方在[这个页面](https://github.com/Ekyso/Cinderbox/releases/)，[Nexus](https://www.nexusmods.com/stardewvalley/mods/43278)，或者是[Cinderbox的公开官方服务器](https://discord.gg/cinderbox-1464708507923124264)。一旦源代码上传，这种情况将会有所改变。

### 我在哪里可以找到PC版本的游戏文件？

从以下三种途径购买正版： [Steam](https://store.steampowered.com/app/413150/Stardew_Valley/)，[GOG](https://www.gog.com/en/game/stardew_valley)，或者[HumbleBundle](https://www.humblebundle.com/store/stardew-valley)。

### 在哪里可以找到Cinderbox能够使用的SMAPI？

最新版本的供Cinderbox使用的SMAPI可以在[这里](https://github.com/Ekyso/SMAPI-for-Cinderbox/releases/)找到并下载。

### 如果我不能接触到电脑，我可以玩Cinxerbox吗？

如果你在Steam上购买了游戏，你可以在配置这步登录Steam。用你的Steam app验证你的账号，以直接下载游戏文件（GameFiles）。

你也可以使用模拟器如Winlator来获得文件。

### 源代码在哪里？

目前有多个部分正在被分离出来，所以我将它们分别放入各自的代码库中。这些包括MonoGame的框架分支、SMAPI、Harmony、Mono运行时间以及Cinderbox启动器本身。一旦它们被分离出来并且有合适的证明文件，它们将会在MIT许可协议下被上传到相应的GitHub项目库中。

## 兼容性相关

### Cinderbox所需的设备配置是什么？

必须是64位的设备，运行安卓12及以上的系统。

从v0.8.0版本开始，添加对安卓8到安卓12的基本支持。现在仅在模拟器上测试这个，且需要拥有这些设备的人来测试。

### 能够在Cinderbox上运行的SMAPI版本是哪个？

目前，我们使用的是来自Pathoschild的最新4.5.2的定制分支。

### 我可以使用官方PC版本的SMAPI吗？

PC版本的SMAPI**不会**在Cinderbox上运行。你**必须**下载我们的定制分支版本。同理，支持Cinderbox的SMAPI也同样**不能**在PC版本的星露谷工作。

## 安装与排错相关

### 为什么显示初始化失败（Initialization failed）的错误并且没有日志？

只有在游戏开始后，日志才会生成。如果游戏没能启动，日志将不会存在。

你的错误有可能是因为一些与文件相关的问题。请确保：
   - 正确的游戏文件
   - 与你的Cinderbox版本相对应的SMAPI
   - 没有重复存在的文件
   - 没有遗漏文件
   - 文件名字拼写与源文件一样

### 怎样安装mod？

大多数mod以zip压缩包文件的形式被上传，你可以在app里通过Mods页面添加它们。

至于其他文件类型，你需要提取mod文件到`StardewValley/desktop/Mods`文件夹。就像你在电脑版本上的操作一样。

### 如果我的游戏崩溃了，我怎么才能查看日志(logs)？

点击主页的`上次运行`，把你的日志上传到SMAPI网站。在某个地方粘贴文本，比如Discord中的[cinderbox-log-dump](https://discord.com/channels/1464708507923124264/1489476644971479040)频道，并且打开链接。

日志也可以被手动上传：

1. 来到这个链接 https://smapi.io/log
2. 找到这个`StardewValley/desktop/ErrorLogs`文件夹，并且上传名为`SMAPI-crash.txt`或者`SMAPI-latest.txt`的文件。

### 我应该担心我得到的警告（warnings）吗？

一般来说，SMAPI日志分析器（SMAPI log parser）中的橙色警告没什么可担心的。他们通常是用于报告信息的，并且不表示你游戏过程或者存档文件中有问题。

这里是一些常见的例子：

- **"Couldn't check for a new version of SMAPI. This won't affect your game, but you won't be notified of new versions if this keeps happening."**
   - 这不适用于Cinderbox，因为这里的检查更新是用于PC端的SMAPI的。你可以使用app中的更新页面，或者加入Discord服务器以获得beta版本发布。

- **"Couldn't check for new mod versions. This won't affect your game, but you won't be notified of mod updates if this keeps happening."**
   - 这意味着一些你安装的mod没有update key，所以SMAPI不能自动检查它们的更新情况。

- **"These mods change the save serializer. They may corrupt your save files, or make them unusable if you uninstall these mods."**  
  - 被列出的mod会改变存档文件的写入方式。当这些mod被安装，这些变化会成为存档的一部分，所以之后移除它们会使存档出现问题。

   - 特别说明的是，Spacecore以一种安全的方式处理这个问题，所以如果造成这个警告的mod只有它一个，不会产生问题。

- **"Game init timeout - continuing anyway"**  
  - 启动游戏花费的时间比预计的要长，但SMAPI仍在加载。这是由设备存储空间造成的，或是安装太多mod、或者安装一个很大的mod造成的。

- **"SMAPI fixed maps loaded by this mod to prevent errors. See the log file for details."**
   - 这之后提到的地图mod有一些不一致之处。你也许会看见一些奇怪的或者不匹配的地图块，但是这不会破坏你的存档。

### 为什么我的游戏很卡？
在Cinderbox主页，点击右上角的设置图标，打开`事件分析`。你可以玩过游戏里的一天，然后关闭游戏，点击主页的`上次运行`以上传你的日志。查看运行时间花费更久的或者出现比其他的更频繁的mod。考虑移除造成卡顿的mod。

当你不使用事件分析功能的时候，确保已经把它关上。因为对于你的设备运行来说，它会造成额外负担。

在`StardewValley/cinderbox-internal`文件夹中，有一个叫`config.ini`的文件，文件里面有一些也许有助于优化的选项。如果你的Cinderbox版本没有app设置，你也可以在这里打开事件分析。

启用桌面版性能（Desktop Performance）这一项下的前三个选项会有帮助。

### 为什么我的游戏没有背景音？
确保你的星露谷游戏已经更新到最新版本，复制整个星露谷文件夹然后用它重新安装你的GameFiles。

或者，你也可以清理app数据，你会被提示完成配置流程，在这里你可以直接登录Steam来获得文件。

### 为什么我从Vortex下载的文件运行不成功？

如果你通过Nexus的Vortex模组管理器来下载你的mod，你需要复制的原始mod文件被存在Vortex的`downloads/appdata`文件夹，不是你的Stardew文件夹。

## 控制方式与导航方式相关

### Cinderbox支持哪些输入方式？
- 触摸控制，包括定制的虚拟手柄。这种方式和移动端星露谷中的虚拟手柄相似。
- 实体游戏手柄。就像你在电脑上用手柄玩星露谷。
- 实体鼠标和键盘，就像在电脑上玩星露谷一样。如果你在使用实体的鼠标和键盘时，在游戏过程中断开或者连接，将会造成程序崩溃。这个将会在之后的更新版本中修复。

### 可以用点击来移动吗？

可以。可选择的插件**CinderTap**是Cinderbox Pack的一部分, 你会被提示在配置这一步进行安装。它包括使用武器和弹弓的自动攻击；拖动以选择地块进行浇水/耕种；把物品放进机器/从机器取出；斜着投掷钓鱼竿。

### 我怎样才能通过触摸控制来打开游戏菜单？
确保你安装的Cinderbox Pack中有**Cinderbox DayTimeMoneyBox**。如果它被设置成原版的（vanilla），点击右上角的时间金钱栏。你也可以将它的外观变为移动端或者混合模式，并且设置单独的按键。

### 怎样才能在我的背包中分离一组物品？
- **触摸**:
   长按物品，来获得你需要的一定数目的物品。
- **虚拟摇杆**:
   打开游戏中的选项，设置虚拟手柄显示在菜单之上（show above menus）。把光标移动到物品上，双击物品。点击左按钮（A）。

### 怎样给我的鱼竿添加鱼饵，给弹弓加上弹药？
- **触摸**:
   长按鱼饵或者弹药以选中你需要的数量。如果是工具，你只需要点击它就可以选中。长按鱼竿/弹弓来放置物品。你也可以长按鱼竿/弹药来把物品取回来。
- **虚拟摇杆**:
   打开游戏中的选项，设置虚拟手柄显示在菜单之上（show above menus）。把光标移动到鱼饵或是弹药上，双击它。点击右按钮（B）并把它拖到鱼竿或是弹弓上。点击左按钮（A）。

### 我能使用指令台（commamds）吗？
你需要Cinderbox专门版本的**So Many Toolbars**，即从v0.8.0起的Cinderbox Pack中的一部分。你还需要控制台（Console Commands），它是一个默认被包含在SMAPI中的一个mod。

创建一个快捷操作（QuickAction）工具栏。然后，返回到全局工具栏设置，并且滑动至底部找到新创建工具栏的选项。选择`Manage saved commands`。在这里，添加你想使用的各个指令。你可以用他们作为快捷操作按键，就像使用其他按键一样。

## 支持与帮助

### 我在哪里可以寻求关于Cinderbox的支持、帮助？

寻求帮助的最快方式是加入我们的[Discord服务器](https://discord.gg/Cinderbox)并在support频道提问。出于对星露谷官方Discord服务器的尊重，请不要为了官方服务器无法回答的问题而打扰他们。

### 我可以提供捐赠吗？

我们不接受任何形式的捐赠。我们建立这个启动器只是因为我们像你们一样喜欢星露谷这个游戏。因此，你可以通过从官方渠道购买正版星露谷来或者在官方商店[https://www.stardewvalley.net/shop/](https://www.stardewvalley.net/shop/)购买相关商品，来支持ConcernedApe和他的团队。