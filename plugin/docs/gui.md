---
title: Desktop builds
---

# 桌面版构建

桌面应用是 pokeldn 在 macOS、Windows 和 Linux 上的界面。一次发布会打包 PKHeX 和适用于 ESP32、ESP32-S2、ESP32-S3、ESP32-C3 和 ESP32-C6 的无线固件。用户需提供 `prod.keys`。

1. 设置：选择 `prod.keys`。
2. 主板页面：选择 USB 主板并安装无线固件。安装时会选择芯片自带的镜像；来自文件的镜像会与芯片校验。S3、C3 和 C6 通过原生 USB 串口/JTAG 连接，S2 通过原生 USB CDC 连接。
3. 选择游戏和工具，准备宝可梦或文件，按照控制台步骤操作并按 Start。收到的宝可梦会进入设置文件夹，通过 Output 按钮旁的按钮打开。

每个交易工具的宝可梦可留空：Start 时 PKHeX 会为你的训练家构建一个随机合法宝可梦（`command.prepare`），每次运行都会更新。

神秘礼物工具共享一个构建器（预设、自定义构建、`.pokegift`、`.wc8` 在剑/盾）。保存礼物文件导出时无需主板，格式为 `.pokegift`、`.wc3` 或 `.wc8`
([神秘礼物文件](gifts.md#desktop-app))。

## 首次启动

macOS 保留原生窗口按钮；Windows 和 Linux 在应用标题栏中绘制这些按钮，点击可拖动窗口并在双击时最大化。

| 系统 | 步骤 |
|---|---|
| macOS | 未签名：打开一次，关闭警告，然后前往系统设置、隐私与安全性，点击“仍然打开” |
| Windows | 解压 zip 并运行 `pokeldn.exe`，`_internal` 需放在旁边；SmartScreen：更多信息，仍然运行。出现点名某个 DLL 的 “Bad Image”、状态为 `0xc0e90002`：智能应用控制拒绝了此构建中未签名的文件；该功能不能只关一部分，因此打开 Windows 安全中心、应用和浏览器控制、智能应用控制，将其关闭。无 COM 端口：[Windows USB 驱动](#windows-usb-drivers) |
| Linux | 需要 GTK 3 和 libsecret；`sudo usermod -aG dialout $USER`（Arch 系统为 `uucp`），然后重新登录。参见 [Linux 串口](#linux-serial-ports) |

### 损坏的设置

`settings.json` 在启动时读取（`pokeldn.app.settings.load`）。若文件不是 JSON，或某个字段的值类型不对，会先把它复制为旁边的 `settings.json.bad`，然后再做任何替换；只有无法读取的字段会回到默认值。随后应用会显示哪些字段被重置，以及旧文件在哪里。

## Android 设置要求

[Android 应用](../examples/android/README.md) 是手机上的本界面。主板页面会在插入、拔出 USB、关闭 USB 提示和从设置返回时重新读取 USB 状态。原生 USB 主板（`303a:1001`）插入时会自动打开应用。

| 检测状态 | 提示 |
|---|---|
| 无兼容 USB 设备 | 检查数据线；显示手机的 USB 主机或 OTG 设置（OnePlus 有 OTG 开关） |
| 缺少或拒绝 USB 权限 | 解释 Android 的提示；提供重试选项 |
| 主板握手失败 | 检查主板和固件；显示错误信息 |
| 主板响应 | 显示主板和固件；继续操作 |
| 主板断开或从设置返回 | 刷新并在就绪时恢复 |

经典 ESP32 仅适配 CP210x 桥（`10c4:ea60`, `UsbStream.java`）；CH34x 和 FTDI 被命名为不支持。PKHeX 在手机上运行。保存和“打开文件夹”（zip 文件）使用 Android 的文件选择器。

## iOS 设置

[iOS 应用](../examples/ios/README.md) 是 iPhone 或 iPad 上的本界面（通过 AltStore 或 SideStore）。它通过蓝牙连接主板：从桌面版主板页面安装蓝牙无线固件（ESP32-C6 对应 `pokeldn-radio-ble-c6.bin`，经典 ESP32 对应 `pokeldn-radio-ble.bin`）；USB 仅供供电。当手机握住主板时，主板会忽略 USB：在其他地方使用前请先关闭 iOS 应用。应用文件位于文件、在我的 iPhone、pokeldn。

## 窗口大小

页面的面板布局由可用宽度决定（窗口变化时实时测量，参见 `gui/theme.py` 中的 `Panes`）。选项列最窄不能小于 440 点，其他面板也如此。

| 面板可用宽度 | 布局 |
|---|---|
| 侧面板全宽加上 440 | 并排显示 |
| 侧面板 88% 加上 440 | 并排显示，侧面板变窄 |
| 最后一个面板为 88% 加上 440（三面板页面） | 前两个在切换器中，最后一个并排 |
| 更少 | 切换器中一次显示一个面板 |

从并排布局缩窄窗口会将选项列提前。宽窗口时，选项列固定为 720 点并居中，尽可能多排在同一行；设置和插件页面固定为 760。调整大小后打开的页面会以其可用宽度启动相应布局。

桌面窗口最小可缩窄到 380 点。低于 760 点时，会实时切换为下方的手机布局，并在扩宽时切换回去；桌面窗口在内容上方保留标题栏。

## 手机版

低于 760 点时，页面以底部标签栏形式显示，面板通过切换器一次显示一个（游戏、选项、会话）。Android 和 iOS 没有控制或更新页面。带有文本和按钮的卡片（`gui/theme.py` 中的 `text_row`）会把按钮放在文本下方，银行的排序和筛选菜单各占一行；布局随宽度变化的视图会在窗口越过 760 点时于 `relayout()` 中重新渲染。

## 游戏页面

游戏列表每行显示一个活动：交易、神秘礼物，随后是每种团体战类型和联合环。运行该活动的方式是位于其选项上方的按钮，每行显示一个选项：

| 选项 | 按钮 | 显示位置 |
|---|---|---|
| 你的控制台 | 加入（pokeldn 作为主机）、主持（pokeldn 加入） | 主板或局域网上的交易、团体战、极巨大冒险 |
| 连接方式 | 主板、Wi-Fi（无主板）、在线 | 交易；剑/盾仅支持 Wi-Fi |
| 模式 | 任务、遭遇 | 联合环 |

每种组合对应一个目录工具（`pokeldn/app/catalog.py` 中 `Tool` 的 `activity` 和 `variant`），因此运行、保存的字段和 `python -m pokeldn TOOL` 都保持该工具的键。只有一个选项的选择不会显示：在线交易没有控制台选择。更改一个选择会保留该行上其他最近选择的选项。插件工具以同样的方式加入一行（参见 [工具的行](plugins.md#a-tools-row-112)）。

## 应用语言

设置中的应用语言列出英语和已安装的语言包（参见 [语言包](plugins.md#language-packs-15)）；更改后需重启生效，缺失字符串回退为英语。训练家语言单独设置。自带的 Noto Sans CJK SC 字体支持中文、日文和韩文（`gui/assets/fonts/LICENSE`）。其自带的‘ ’“ ”·…为全宽字符，因此 Noto Sans Punctuation（同字体中上述六个字符的拉丁宽度形式，参见 `scripts/gen_punctuation_font.py`）优先于它；每个语言包的 `font_family` 仍然优先。

## 你的训练家

设置中的你的训练家是应用构建的所有宝可梦的初始训练家：姓名、性别、语言和两个 ID 对（游戏中显示的形式）。一条记录存储一个 16 位 TID 和 16 位 SID，它们是 32 位 ID 的高低两部分。

| 游戏 | 显示的 ID | 秘密 ID | 存储 ID |
|---|---|---|---|
| 火红／叶绿 | TID，0 至 65535 | SID，0 至 65535 | `SID << 16 \| TID` |
| 去吧！皮卡丘／伊布、剑／盾、晶灿钻石／明亮珍珠、传说 阿尔宙斯、朱／紫、传说 Z-A | ID mod 10^6 | ID div 10^6，0 至 4294 | `secret * 10^6 + ID` |

`Settings.ids` 按游戏转换。每个连接控制台的工具都会将此训练家作为其玩家呈现（参见 `tests/test_gui_catalog.py`）。火红／叶绿的姓名被截断为七个第三世代字符；不可编码的姓名变为 `POKELDN`（参见 `Settings.name`）。传说 Z-A 仅在性别、ID 和姓名都匹配时，才会将收到的宝可梦视为玩家自己的（参见 [收到记录的内容](za.md#what-the-trade-writes-into-a-received-record)）；传说 阿尔宙斯的记录会携带性别（参见 [记录](pla.md#the-games-reader-and-the-pre-handler-phase)）。

来自其他游戏的宝可梦文件（`.pk4` 至 `.pk7`、`.pb7`，以及 PKHeX 能读取的任意作品格式，`pokeldn.pokemon.FOREIGN`）会像 [仓库](#importing) 移动宝可梦那样进入报价所在的游戏：PKHeX 的 `convert` 会去掉持有物和第三／第四世代的秘传招式，再经过 HOME 的转换（`Converted`）。游戏没有的种类或形态会连同原因一起被拒绝。

### 初训家

「设置」中的「把交换的宝可梦交给接收者的训练家」（`receiver_owns`，默认关闭）决定本应用为交换生成的宝可梦属于谁。交换界面不再询问。

| 报价 | 关闭设置时 | 开启设置时 | 写入时机 |
|---|---|---|---|
| 在应用中生成 | 「设置」中的训练家 | 被交换到的主机存档 | 生成时；开启时，在交换过程中、报价发出之前 |
| 宝可梦文件、仓库中的宝可梦 | 它自己的 | 它自己的 | 从不写入 |

当主机未标明存档，或 PKHeX 拒绝该训练家下的宝可梦（例如固定初训家的活动）时，启动器会按生成时的样子发送，应用弹出提示说明（`for_receiver.own_text`）。

异色在新训练家下仍保持异色（services/pkhex 的 `Retrain`）。从第七世代起，会移动 PID 的高半部分。若该遭遇把 PID 绑到其他数值（第三世代的 PID 算法，或剑／盾的野外或固定遭遇种子），或把记录绑到训练家的字节（极巨大冒险捕获的初训家名字，已进化的第三世代宝可梦的昵称），则会按该遭遇为新训练家重新生成（`Reroll`），性格和性别在可以保留时保留；个体值和体型会改变。新训练家不可能拥有的宝可梦（活动、游戏内交换、晶灿钻石／明亮珍珠蜂蜜树的小卡比兽）会被拒绝，并按生成时的样子发送。

开启此设置时，应用会把每个生成的报价作为 `--receiver-owns N` 传递，N 是其在队列中从 1 起的位置（`command._args`）；所有交换启动器都会接收它（`tests/test_gui_catalog.py`）。在我们的报价发出之前，主机会用自己的连接数据标明其存档：

| 启动器 | 用什么标明存档 |
|---|---|
| 火红／叶绿，两种角色 | 控制台的 LinkPlayer，在队伍数据块之前 |
| 剑／盾，两种角色 | 控制台实时快照中的 MyStatus（0x814），在我方快照发出之前 |
| 去吧！加入方 | 主机的第一条消息 |
| 晶灿钻石／明亮珍珠 加入方 | `TradeTranerData`；其缺少的性别，取自控制台展示的宝可梦 |
| 传说 阿尔宙斯 加入方 | 主机的数据交换记录，在交换箱子打开之前 |
| 朱／紫 加入方 | 身份记录 1，在第一次报价之前 |
| 传说 Z-A 加入方 | 主机的身份信息 |
| 去吧！、晶灿钻石／明亮珍珠、传说 阿尔宙斯、朱／紫、传说 Z-A 的主持方 | 控制台提供的、由其存档捕获的宝可梦，否则用会话数据，与 [为接收玩家生成的礼物](gift_simulated.md#whose-save-it-is) 相同 |

连接数据缺少的性别，先取自控制台展示过的宝可梦，再取自报价自身的记录（`for_receiver.trainer_from`）；重新训练不会写入语言，因此无法读取的语言字节不会造成中断。交换过程中被 PKHeX 拒绝的记录会按原样发送，并留下一条日志和弹出提示（`for_receiver.remake`，`ReceiverGift`）。「送回去」会把我们的报价送回给我们，因此 `--trade-back` 不会使用这些标记。PKHeX 服务启动后，每次重新训练一条记录不到 3 毫秒；各启动器在启动时做报价检查时就会拉起该服务，因此启动器在自己的循环内运行它。

### 查找你的训练家

“查找我的”会从最近一次从控制台读取的训练家中填充一行的 ID 和秘密 ID，以及姓名、性别和语言。Switch 游戏从不显示秘密 ID；链接会携带它。

| 行 | 什么命名了这个训练家 |
|---|---|
| 火红／叶绿 | 控制台的 LinkPlayer，`trainerId` = `SID << 16 \| TID`，在每次交易、神秘礼物和联盟房间会话中，无论是哪个角色 |
| 红宝石／蓝宝石／绿宝石 | 同样的 LinkPlayer，来自 LinkPlayer 版本为 1 至 3 的控制台 |
| Switch | 在去吧！皮卡丘／伊布、晶灿钻石／明亮珍珠、传说 阿尔宙斯、朱／紫或传说 Z-A 的交易会话中，控制台的会话数据，无论是哪个角色（参见 [这是谁的存档](gift_simulated.md#whose-save-it-is)）；在剑／盾交易中，无论是哪个角色，使用控制台实时快照中的 MyStatus；在任意作品中，控制台曾交易过且其存档捕获的宝可梦（handler 为 0，游戏自己的版本，非蛋） |

启动器每次打印一次 `[trainer] {json}`（参见 `pokeldn.console_trainer`）；应用会在 `settings.json` 的 `found_trainers` 中按行、并按游戏保留最新的训练家，并在私有日志掩码下记录。Switch 行适用于所有 Switch 游戏，因此会使用最近一次交易的训练家。若未找到任何训练家，“查找我的”会提示进行一次交易。

### 每个游戏的训练家

「每个游戏使用不同训练家」会让每款游戏各自拥有姓名、性别、语言、ID 和秘密 ID，一次编辑一款游戏；ID 按该游戏的显示方式。从未编辑过的游戏继续使用共用训练家。作为两个版本发售的游戏会分别列出每个版本（火红和叶绿、剑和盾，以及其他成对版本），因此同一游戏的两份存档可以各自保留训练家；从未编辑过的版本继续使用该游戏的训练家。当两个版本的训练家不同时，该游戏的工具会在「主持」和「加入」旁显示「你的游戏」，运行时使用所选版本的训练家。启动器接受 `--version` 的工具（火红和叶绿的交换（主持）和神秘礼物）会始终显示「你的游戏」，并且这是它唯一的版本选择：所选版本决定该启动器的 `--version`、构建器所用的版本及其遭遇，以及代欧奇希斯的形象，并对该游戏的所有工具生效。`settings.json` 用 `per_game_trainer` 保存开关，用 `game_trainers` 保存各游戏或版本中有差异的字段，并用 `played` 保存每款游戏所选的版本。`Settings.own(game)` 是某款游戏看到的训练家；`Settings.ids`、`Settings.name`、`Settings.trainer` 以及启动令牌 `{ot}`、`{tid}`、`{sid}`、`{language}`、`{gender}` 都经此读取（`tests/test_gui_catalog.py`）。对某款游戏按「找我的」会取用从该游戏读到的最新训练家。设置页会打开上次编辑的那款游戏。

`settings.json` 位于数据文件夹中，与应用分开，因此更新不会动到它：Windows 上为 `%APPDATA%\pokeldn`，macOS 上为 `~/Library/Application Support/pokeldn`，Linux 上为 `~/.local/share/pokeldn`。手机应用将其保存在私有存储中，卸载即会清除。

## Windows USB 驱动

经典 ESP32 的 USB 转串口桥在 Windows 分配 COM 端口前需要驱动（设备管理器问题代码 28）。S3、C3 和 C6 在原生 USB 上不需要驱动。

| 桥接器 | USB ID | 驱动 |
|---|---|---|
| CP210x | `10c4:ea60` | [CP210x VCP 驱动](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers)：右键点击 `silabser.inf`，安装，重新插入 |
| CH340 | `1a86:7523` | [CH341SER.EXE](https://www.wch-ic.com/downloads/CH341SER_EXE.html)：安装，重新插入 |

无 COM 端口时，主板页面每 2 秒轮询一次 `Win32_PnPEntity`（`ConfigManagerErrorCode <> 0`），并命名一个已知的桥接器（参见 `gui/board.py` 中的 `bridges_without_driver`）。

## Linux 串口

串口需要 `dialout` 用户组（Arch 系统为 `uucp`）；在收到 `EACCES` 错误时，主板页面会显示该组名。

| 服务 | 主板 | 影响 |
|---|---|---|
| brltty 6.4 (Ubuntu 22.04) | CH340 | 占用设备，无 `/dev/ttyUSB*`（参见 [LP 1990357](https://bugs.launchpad.net/bugs/1990357)）；解决方法：`sudo apt remove brltty` |
| brltty 6.6 (Ubuntu 24.04) | CH340 | 仅在 `1a40:0101` 集线器后被占用（参见 [LP 1958224](https://bugs.launchpad.net/bugs/1958224)） |
| ModemManager 1.23 | 全部 | 无忽略规则适用于 `10c4`、`1a86`、`303a` |

无端口时，主板页面读取 `/sys/bus/usb/devices` 并命名一个无 tty 的桥接器（参见 `gui/board.py` 中的 `bridges_without_port`）。

## 本地存储

每个工具会将其表单、礼物和提供内容记在 `settings.json`（`tool_values`）中。每个工具上方工具栏里、文档按钮旁边的圆形箭头按钮，会在确认后忘掉该工具的选择；文件、银行和设置会保留。

设置中的存储显示可回收的空间；清除本地文件会在确认后在后台删除，并暂时阻止会话和刷写操作。请先保存任何有助于报告 bug 的文件。

| 被删除 | 被保留 |
|---|---|
| `session/`（捕获、追踪、临时提供）、`logs/`、`pokemon/` 中未使用的生成或导入提供；空文件夹 | 一分钟以内的提供或被保存设置和队列引用的提供；收到的文件、银行、存档、密钥、固件、设置；符号链接；自检查后修改的文件 |

## 备份与恢复

设置、存储中的「备份」会写入一个 zip（`pokeldn.app.backup`），内含 `pokeldn-backup.json` 和以下文件夹；「恢复」则读回一个备份。「备份」操作会保持自动恢复快照不变。

| zip 中的文件夹 | 来源 |
|---|---|
| `settings/settings.json` | 数据文件夹中的 `settings.json` |
| `pokemon/` | 已生成和导入的报价 |
| `received/` | 设置中选择的「已接收」文件夹 |
| `bank/`、`saves/`、`gts/`、`macros/` | 银行、存档、GTS 和宏文件夹 |

`.keys` 文件绝不会写入备份，也不会从备份中恢复，插件及其数据也不包含在内。恢复时会先把当前文件备份到数据文件夹的 `backups/`（保留最新三个），然后将每个文件覆盖到同名位置；备份中没有的文件会保留。设置会写入 `settings.restore.json`，下次启动时在读取设置之前将其就位。备份中位于这些文件夹之外的成员、链接、含 `..` 的路径或未知格式会在写入任何内容之前拒绝整个恢复；数据与其 CRC 不匹配的成员也会中止恢复；已经写入的内容会保留。

## 你的存档

剑/盾神秘礼物工具的“你的存档”标签页会备份或恢复控制台的存档（参见 [存档备份与恢复](frlg_gift.md#save-backup-and-restore)）。存档位于 `Documents/pokeldn/Saves`（`pokeldn.app.saves`；当设置了 `POKELDN_DATA` 时位于其内部），每个存档对应一个 `.sav` 和一个 `.json`。

| 操作 | 结果 |
|---|---|
| 从 Switch 备份 | 写入 `backup-<run>.sav`；若备份中断，会保存在 `Saves/.partial` 中，下次恢复时继续 |
| 将存档放到 Switch | 传递 `--save-restore`；未选择存档时 Start 被阻止 |
| `+` 或拖入 `.sav` | 复制进去；丢弃 16 字节模拟器页脚，拒绝非 128 KB 的文件 |
| 重命名、导出、删除 | 删除会同时移除本地的两个文件 |
| 查看和编辑 | PKHeX 读取训练家、队伍和箱子 |

在没有完整存档副本或队伍中存在非法宝可梦时，恢复操作会被阻止，直到开启“仍然恢复”。编辑器会修改训练家姓名、性别、金钱、硬币和队伍；“另存为新存档”会通过 PKHeX 写入，重新计算扇区校验和，并作为新条目保存。

## 银行

银行页面保存收到的所有宝可梦，并将一个宝可梦交易到 HOME 将其移动到的任意游戏。
记录存放在 `Documents/pokeldn/Bank`（`pokeldn.app.bank`；在设置 `POKELDN_DATA` 时位于内部）中，
以该游戏的格式保存为 `.json`。

| 步骤 | 具体内容 |
|---|---|
| 交易完成 | 每个收到的文件按其字节内容存入银行一次 |
| 宝可梦被存入银行 | `.json` 保存物种、摘要、判定结果、来源、SHA-256、随机 63 位追踪码、`home_tracker` |
| 目的地 | 辅助程序的 `destinations` 尝试所有七个游戏 |
| 目的地被选中 | `move` 将其转换为该工具的队列，并附带 `"bank": id` |
| 交易 N 完成 | `[done] trade N complete` 将其从银行移除 |
| 运行失败 | 它仍留在银行和队列中 |

一次移动使用 PKHeX 的 HOME 转换（通过 `EntityConverter.ConvertToType` 至 `PKH`）以及目的地的
合法性检查。应用程序的训练家成为处理人（`IHandlerUpdate`，`PB8.UpdateHandler`）；
非法招式获得 PKHeX 建议的招式组；PID、加密常量、OT 和 ID 保留不变，运行时省略 `--fresh-pid`。

| 拒绝原因 | 来源 |
|---|---|
| 无法传回 火红／叶绿 | `EntityConverter.IsConvertibleToFormat` |
| 无法传至 Let's Go | HOME 仅从中接收宝可梦 |
| 蛋；带有物品或 HM 招式的 火红／叶绿 宝可梦 | HOME 的 火红／叶绿 筛选 |
| 物种或表单不存在 | 目的地的个人表 |
| Legends Z-A 记录无法导出 | PKHeX.Core 26.12.2 无对应路由 |

盒子列出所有存入银行的宝可梦，并提供对其摘要的搜索、排序（最新、最旧、图鉴编号、名称）、
过滤（异色、等待交易、不合法）以及选择功能，选择可同时选中多个宝可梦（长按也可触发），
进行批量导出到文件夹、移出交易或移除。精灵图的裁剪与其 SHA-256 一起保存在精灵图缓存的
`index.json` 中，因此盒子在显示过的 PNG 后无需再次解码即可打开。

宝可梦面板中的「制作副本」会把同一条记录再存入仓库一份，并拥有自己的 id 和 HOME 追踪码（`bank.duplicate`）；交换或移除只会拿走其中一份，另一份仍会留下。

宝可梦的面板显示其战斗组，从辅助程序的 `check`（`battle`）获取：IV、努力值和属性值，
按 Showdown 顺序显示，并以英文展示其 Showdown 集合，便于复制为 Showdown 集合。
努力值列显示为 Let's Go 的 AV（`IAwakened`）、Legends Arceus 的 GV（如游戏所示，
存储值加上 `GanbaruExtensions.GetBias` 的 IV）以及其他游戏的 EV。

图鉴盒列出银行七个游戏中拥有的每个物种（辅助程序 `species` 的并集），
显示银行的数量、精灵图和每个拥有的物种的异色标记；过滤器可显示拥有的、缺少的，
或尚无异色的物种。拥有的物种会自动在盒子中搜索该物种。

编辑功能遵循游戏允许的范围：昵称、等级提升、招式、携带物品。
辅助程序的 `check` 拒绝会使合法宝可梦变为非法的编辑。
已排队的宝可梦不可编辑。
`tests/test_bank.py` 涵盖招式、拒绝、编辑和导入等内容，通过真实辅助程序测试。

### 不合法的宝可梦

设置 → 高级 → 允许不合法的宝可梦（`Settings.allow_illegal`，默认关闭）会随每个辅助程序请求发送
`allow_illegal`；运行会以 `POKELDN_ALLOW_ILLEGAL` 继承该设置。生成器仍会先尝试所有合法遭遇。
若没有合法结果，辅助程序的 `Forged` 会取一次遭遇记录，并按要求写入物种、形态、等级、是否异色、
昵称、性格、性别、特性、个体值、招式、携带物品和球种；该记录会被标为不合法。此时特性与球种列表
会提供游戏中的全部取值。第三世代记录的性格与性别写在 PID 中，会重掷 PID 直至匹配，且只取该物种的特性。

该设置还会解除对非法文件、银行编辑、跨游戏移动和交换的拒绝。游戏没有的物种或形态仍会被拒绝。
GTS 仍只接受合法宝可梦，因为上架会对其他玩家可见，不合法的宝可梦在对方游戏取出时可能导致崩溃。

设置 → 高级 → 向银行导入不合法的宝可梦（`Settings.bank_illegal`，默认关闭）仅随辅助程序的
`import` 请求发送 `bank_illegal`。导入随后会保留 PKHeX 标记的记录（其自身格式或经 HOME 转换后），
银行会将其标为不合法。将其移出银行或交换仍遵循「允许不合法的宝可梦」。

### 游戏拒绝的名字

若一条记录唯一的拒绝原因是名字，就会截短该名字，直到 PKHeX 接受（辅助程序 `RepairNames`）。这适用于拖入的文件、银行导入、跨游戏移动和启动器的报价；每次改动都会显示给玩家，并由启动器打印。

| 拒绝 | 修复 |
|---|---|
| `OTLong`：初训家名字超过 `Legal.GetMaxLengthOT` | 截到上限：12 个字符；日文、韩文或中文语言的记录为 6 个字符 |
| 初训家上的 `WordFilterTooManyNumbers_0` | 去掉第 5 位之后的数字（第六世代之前为第 4 位之后） |
| 任何昵称拒绝 | 昵称清空为物种名 |

日文语言记录上 7 到 12 个字符的拉丁字母名字属于 `OTLong`；在加入这项修复之前，有玩家的 Pokémon GO 记录就是因此被拒绝的。
若截短后的名字仍被拒绝，修复会保持记录不变。在编辑器里输入的名字从不截短。开启「允许不合法的宝可梦」时不会截短任何名字。

### HOME tracker 设置

PKHeX 会在宝可梦被移动到其他游戏时以及通过 HOME 获得的礼物上标记缺失的 tracker（`TransferTrackerMissing`）。
HOME 3.1.0+ 拒绝其未发行的 tracker（错误代码 10015）。
设置 → 高级 → HOME tracker（`Settings.home_tracker`）会随每个辅助程序请求发送，
并作为 `POKELDN_HOME_TRACKER` 传递给运行。

| 设置 | 写入的 tracker | 合法性 | 警告 |
|---|---|---|---|
| `empty`（默认） | 无 | 带 tracker 时合法则接受 | PKHeX 标记缺失的 HOME tracker |
| `made` | 随机 63 位（银行的） | 不变 | 无法存入 HOME |

在 `empty` 模式下，辅助程序会根据带有 HOME 修改的 tracker 副本判断记录（`ValidWithTracker`），
因为 PKHeX 会在 HOME 游戏之间限制进化，并将 Z-A 的能力调整与 tracker 相关联。
礼物遵循该设置（`MendGift`）；一个 `made` 的 tracker 会附带 HOME 的修改（`HomeSeen`：
在 朱／紫 上显示为高度，Z-A 的高度、重量和 Alpha 标记）。
剑／盾 的神秘礼物卡从不携带 tracker（参见 [Pokemon HOME](swsh_gift.md#pokemon-home)）。

### 导入

加号按钮或拖放文件可导入 PKSM 银行、存档（`SaveUtil.TryGetSaveFile`；
3DS 的存档是一个名为 `main` 的文件）或任意 PKHeX 格式的单条记录（`FileUtil.TryGetPKM`）。
存档会先提取队伍槽位，然后盒子槽位；PKSM 银行则按顺序提取其盒子槽位。

| PKSM 银行（`.bnk`） | 布局（PKSM `common/source/BankFile.cpp`） |
|---|---|
| 文件头 | `PKSMBANK`，u32 版本，u32 盒子数量（版本 1 中缺失，根据长度读取） |
| 条目 | u32 生成标签，后跟用 `0xFF` 填充的解密记录；版本 1 和 2 为 264 字节，版本 3 为 0x150 字节 |
| 插槽 | 每盒 30 个，最多 500 盒 |
| 标签（PKSM-Core `Generation.hpp`） | 0 Gen 4，1 Gen 5，2 Gen 6，3 Gen 7，4 Let's Go，5 Gen 8（PK8），6 Gen 3，7 Gen 1，8 Gen 2；`0xFFFFFFFF` 表示为空 |

Gen 1 或 Gen 2 的条目是包含两个名称的单宝可梦列表：Gen 1 为 59 或 69 字节，Gen 2 为 63 或 73 字节，
日语长度为时最后一字节为 `0x50` 或 0（PKSM `3ds/source/Bank.cpp`，`Bank::pkm`）。
版本高于 3 的将被拒绝。盒子名称位于 PKSM 的 `.json` 中，与银行文件同目录，但不被读取。

| 记录 | 保留方式 |
|---|---|
| 银行游戏的格式 | 原样保留，若合法 |
| 其他格式 | 移除携带物品，忘记 Gen 3/4 的 HM 招式；若合法，移动到第一个接受它的游戏：火红／叶绿、朱／紫、剑／盾、BDSP、Legends Arceus、Legends Z-A |

非法记录、校验和错误、其他游戏的蛋以及不可达物种将被拒绝。
`Bank/.imported` 保存每条导入记录的 SHA-256，因此重新导入存档时仅会导入变更过的记录。此前已导入、现已不在银行中（已交换或已移除）的记录，会显示为「此前已导入」，并带有「再次导入」按钮：它会从该文件中去掉对应行并将其存入银行。点「移除」会立刻去掉被移除记录的那一行；已完成的交换会保留该行。

### 未解决问题

- HOME 是否接受 `made` 的 tracker，或在宝可梦跨游戏移动时接受 `empty` 的 tracker。
- HOME 的 火红／叶绿 规则是否超出蛋、携带物品和 HM 招式。
- 哪个字段携带 HOME 的 Switch 火红／叶绿 来源图标；PKHeX 会根据 Pal Park 血统转换 `.pk3`。

## GTS

GTS 页面列出符合物种筛选条件的公开挂单，以及玩家自己的挂单在“Yours”下。
“Shiny only”仅保留提供异色宝可梦的挂单；“My bank can answer”保留合法、未排队的银行宝可梦的挂单。
挂单按最新、结束日期、图鉴编号或等级排序。
异色宝可梦在提供、索要或选择存入时都会带有闪光效果。
存入操作需要一只合法、未排队的银行宝可梳，存放在 `Documents/pokeldn/GTS` 中并挂出，
最多可请求三个物种，每个物种可选是否异色，以及一个等级范围。
应用程序在运行时自动应答挂单（参见 [The GTS](online.md#the-gts)）。

## 主板与固件

主板页面列出所有插入的主板及其固件、版本和“最新”或“可更新”状态。
固件卡（`gui.board.FIRMWARES`）在确认后安装 Wireless 或 Controller 固件；
“从文件安装”接受一个 pokeldn 的 `.bin` 文件。

| 主板 | 发现方式 | 版本来源 |
|---|---|---|
| Wireless | 串口 | HELLO 回复 |
| Controller，经典 ESP32 | 串口 | 状态帧 |
| Controller，ESP32-S3 | USB id `0f0d:0092` | 蓝牙状态 |
| 无 | 串口，无回应 | 无 |

随带版本为 ESP-IDF 应用描述符的 `version`（魔数 `0xABCD5432`，位于合并镜像的 `0x10020`）。
运行 Controller 固件的 S3 主板会通过蓝牙接收下载命令；应用程序等待 20 秒寻找加载器端口，
并使用 `--from-loader` 进行刷写。

作为 [便携信标](hardware_esp32.md#portable-beacon) 的主板显示“Kept gift”及移除按钮。

### 主板详情

主板页面上的“复制主板详情”（无论是否选中主板）以纯文本复制详情并保存为
`logs/board-report-DATE.txt`（位于数据文件夹内；`gui/board_report.py`）。
复制详情会打开所选端口，因此主板可能会重启；在运行时，它仅列出端口。

| 部分 | 包含内容 |
|---|---|
| This computer | 应用版本（打包或源码）、系统、Python、pyserial 和 esptool 版本 |
| USB 串口 | pyserial 列出的每个端口，含 USB id、序列号、位置和 `hwid` |
| Drivers | Windows 桥接缺少驱动，Linux 桥接缺少 tty，控制器主板在 USB 上 |
| Opening the port | 打开端口的错误（含 `errno`/`winerror`），或前 2 秒读取的字节 |
| pokeldn 固件 | HELLO 和 STATUS，或为什么没有主板回应 |
| ESP32 bootloader | esptool 的芯片、描述、特性、晶振、MAC 和 USB-Serial/JTAG 模式 |
| Activity | 页面最近的 80 行日志 |

## 控制器

控制页面通过 Controller 固件（参见 [Controller board](hardware_pad.md)）按下 Switch 按钮并播放宏。
ESP32-S3 插入 Switch 并通过蓝牙低功耗连接；经典 ESP32 留在电脑的 USB 上，
并从“Change Grip/Order”配对。重新安装会清除配对。
当连接断开时，页面会持续搜索直到主板回应或点击“Stop looking”。

| 部分 | 功能 |
|---|---|
| 屏幕控制器 | 按住按钮；摇杆八方向，L3/R3 在中心 |
| 键盘 | 方向键为 D-pad，X 为 A，Z 为 B，S 为 X，A 为 Y，Q 为 L，W 为 R，1 为 ZL，2 为 ZR，Enter 为 +，Backspace 为 -，H 为 HOME，C 为 Capture |
| Record into the macro | 每次按下都会成为一个步骤，包含按住时间和暂停 |
| 宏编辑器 | 按钮、摇杆、等待、嵌套重复；Run once 和 Loop 部分 |
| Play on the board | 主板在其自身时钟上播放宏 |

宏为 `.pokemacro` 文件，存放在 `Documents/pokeldn/Macros` 中
（参见 [Controller board, Macros](hardware_pad.md#macros)）。
页面通过 `127.0.0.1:47800` 与 `pokeldn.pad.service` 通信。
在 macOS 26 中，作为 bundle 主可执行文件的已签名进程不会收到蓝牙发现，
因此打包应用会从 `Contents/Helpers/pokeldn-bluetooth` 运行服务，
这是一个裸签名副本，`_internal` 链接到 `../Frameworks`。

## 开发板的屏幕

设置中的「显示开发板屏幕」会在会话面板顶部绘制开发板 128×64 像素的屏幕，无论开发板是否接了屏幕（[屏幕](hardware_esp32.md#the-screen)）。应用会为一次运行设置 `POKELDN_SCREEN_MIRROR=1`；该运行随后会打印它发出的每条 DISPLAY 命令，并每秒一次从 STATUS 打印开发板的模式、已入座站点、数据帧和 BOOT 按下次数：

    [screen] reset
    [screen] cmd HEX
    [screen] radio MODE STATIONS RX TX PRESSES

`pokeldn.app.screen_render` 通过固件 `scene.c` 和 `screen.c` 的 Python 副本重放这些内容；`tests/test_screen_render.py` 将每一帧对照已编译的 C 代码。面板按固件的 50 ms 帧绘制，随开发板变暗，并在空闲十分钟后关闭。

## 宝可梦精灵图

图像按需从 [PokeAPI](https://github.com/PokeAPI/sprites) 获取，缓存于 `sprites/`。
设置 → 宝可梦精灵图 禁用下载并清除缓存。
缺失的图像显示占位图；缺失的异色图会回退为普通图。

道具、精灵球和奖章选择器从同一仓库显示图标（`sprites/items/`、`sprites/ribbons/generation-ix/`（其中以相同文件名收录全部第 8 世代文件），以及用于火红／叶绿记录的 `sprites/ribbons/generation-iii/`），缓存于 `sprites/items/`、`sprites/ribbons/` 和 `sprites/ribbons-g3/`。PokeAPI 没有纪念印记图标。辅助程序按英文名称命名每个文件（`IconName`："Poké Ball" 为 `poke-ball`；第 3 世代道具用其后来的名称；传说 阿尔宙斯自有的精灵球带 `la` 前缀）。缓存完成后每一行都会显示图标；若打开列表时图标尚未齐，会按列表顺序逐个下载，间隔 0.05 秒，每个缓存一个线程（`SpriteCache.prefetch`），每 24 个重绘一次。网络失败会结束本轮；下一次打开列表时从中断处继续。PokeAPI 没有的名称（招式学习器、大多数传说 Z-A 道具）不显示图标。

## 奖章

「奖章」是宝可梦「更多选项」中的最后一节，列出辅助程序 `ribbons` 命令返回的内容：该记录格式下（`RibbonInfo.GetRibbonInfo`）PKHeX 合法性分析在单独加到当前记录上时认可的奖章，并取它所允许的最高计数。第 3 世代华丽大赛奖章是计数，从普通（1）到大师级（4）。由遭遇赋予、已经佩戴的奖章（例如活动的经典奖章）不能取下。纪念印记是野生遭遇的掷点，不会列入；PK3 上的第 4 世代回忆计数也不会列入，因为没有任何第 3 世代游戏会写入它们。在「允许不合法的宝可梦」时，会列出全部奖章，其中不合法的以红色显示。更改该设置后会重新读取列表。

生成前，列表来自一份按所选种类、形态和选项建立的临时记录，读完即删；点按只标记奖章。已标记的奖章保存在这次交换的选项里（`ribbons`，`{name: count}`），每次生成后由辅助程序的 `check` 一并佩戴：能整套通过就整套加上；若 PKHeX 拒绝这套组合，则只加上它认可的，其余在结果下方标为未佩戴并取消标记。「允许不合法的宝可梦」会保留整套奖章。

在已生成或已载入的记录上，点按会发送带 `ribbons` `{property: count}` 的 `check`，并把结果另存为新文件；若 PKHeX 拒绝该结果，则丢弃，除非已开启「允许不合法的宝可梦」。记录已佩戴的奖章会显示在结果的一行里。列表取决于记录本身：用默认值生成的 100 级朱皮卡丘会列出好友、努力、大师级和帕底亚冠军；传说 Z-A 的生成结果则一个都没有。

## 团体战事件

朱／紫 的 Tera Raid（Host）Raid event 卡从
[EventsGallery](https://github.com/projectpokemon/EventsGallery)
（参见 [Event raids](sv_raid.md#event-raids)）获取团体战，
复制到 `EventsGallery/`（`pokeldn.app.events_gallery`）。
下载获取 `codeload.github.com` 上最近一次修改 `Released/Gen 9/SV/Raid Events` 的提交，
并保留每个事件的最新表格；“检查更新”比较该提交。
复制操作仅在完成后才会替换旧文件；Windows 以 `\\?\` 形式打开长路径。

选择一个事件会将团体战卡限制在其版本、进度和水晶上（`raid_event.constrain`），
并在“Find a raid”中限制到其水晶、Boss 和奖励表
（参见 [Finding a seed](sv_raid.md#finding-a-seed)、[Size marks](sv_raid.md#size-marks)）。
一次只能捕获的 Boss 会提供“Let it be caught again”选项（`--raid-catch-normal`）。
折叠卡片会恢复为标准团体战（“Off: Event”）；
复制中缺失的事件会显示“Missing: Event”，运行时拒绝该事件。

## 主持团体战奖励

奖励卡提供模板（训练道具、蛋蛤、战斗道具、浆果、进化道具、Tera 碎片、Herba Mystica、
秘宝、精球），共享数量为 1 到 999；编辑时切换为自定义奖励，最多 45 行。
团体战自身的奖励会清除覆盖（参见 [Hosting](sv_raid.md#hosting)；`gui/views/rewards.py`）。

## 团体战 NPC 伙伴

团体战 NPC 伙伴卡填充主机留下的空位（参见 [Partners](sv_raid.md#partners)；
`gui/views/raid_partners.py`）；未选择任何伙伴时，主机会像主机一样随机抽取伙伴。
伙伴的进度会传递 `--raid-partner-progress`；
每张卡显示训练家、宝可梦（等级为 Our Pokemon 的四五分之一）、Tera 属性、特性和招式，
而受欢迎的伙伴会带有蓝色或银色条（参见 [Favoured partners](sv_raid.md#favoured-partners)）。
每次点击会按插槽顺序传递 `--raid-partner`；缺少该插槽的选择会被丢弃。
## 联盟环

《紫罗兰》版本的联盟环工具可根据四位数字的链接代码，将一个控制台加入一个环中
（[联盟环](sv_union_circle.md)）；该字段最初是空的。

- 任务：解锁剩余的 Snacksworth 传奇宝可梦或给予 BP（1 到 9,999,999）；Snacksworth 运行
会绘制一个清除进度条（[progress](#progress)）。
- 遭遇：生成卡（`gui/views/encounter.py`）可设置物种、闪光、形态、等级、太晶类型、
性格、性别、能力、道具、比例和 IV；仅限合法遭遇（默认）限制在 PKHeX 接受的范围内并列出有效的地点。它会传递 `--spawn` 和 `--spawn-*` 参数。

当运行持续时，`[panel]` 卡片（[状态卡](plugins.md#status-cards-18)）会显示在工具的选项上方。`--verbose-circle` 会记录每个环的消息。

## 神秘礼物 - 模拟

在《宝可梦：Let's Go》、《宝可梦：BDSP》、《宝可梦：阿尔宙斯》、《紫罗兰》和《宝可梦：Z-A》的工具卡上，列出了来自 PKHeX 活动表的礼物宝可梦
（[模拟神秘礼物](gift_simulated.md#the-gifts)；
`gui/views/event_gifts.py`），按时间排序，可搜索；输入数字可查找卡片 ID 或初训家的训练家 ID，不论是否带前导零，悬停在卡片上时会同时显示这两个 ID。点击会为设置训练师排队一份新副本；一次托管会话中最多可交易六份礼物。副本会保留与之一起创建的训练师。

如果礼物指定了接收者的语言，而没有存档达到该语言，则会显示一个非法标记
（[保存一个已达到的卡片](gift_simulated.md#saves-a-card-reached)）。为接收玩家（默认）创建的礼物会为控制台的存档重新创建此类礼物
（[为接收玩家创建](gift_simulated.md#made-for-the-receiving-player)）；当没有排队的礼物符合条件时，开关会被禁用，且没有传递 `--for-receiver` 参数。HOME 礼物以琥珀色突出显示，并采用 [HOME 跟踪器设置](#the-home-tracker-setting)
（[交易提供的副本](gift_simulated.md#the-copy-a-trade-offers)）。

## 私人日志

设置“隐藏日志中的个人信息”（默认启用）会屏蔽显示和复制的日志
（`pokeldn/app/redact.py`）：

| 屏蔽内容 | 显示为 |
|---|---|
| 路径中的主目录 | `~` |
| iOS 应用容器 | `<app>` |
| MAC 地址中的设备一半 | `**:**:**` |
| `ot_name`、`ht_name`、`OT`、`nickname`、`trainer`、`player`、`name` 之后的引号值（除 `POKELDN`、`PKLDN` 外） | `***` |
| `TID`、`SID`、`trainer_id` 之后的值 | `***` |
| 一个已见的训练师名称，以及设置中的一个，作为整个单词 | `***` |

会话记录（`captures/`）不会被屏蔽。链接本地地址保持不变。

## 弹出窗口

运行、子进程和应用可以在任何页面上打开弹出窗口（`pokeldn.popup`，插件 API 1.2）。

| 类型 | 回调 |
|---|---|
| `acknowledge(title, text)` | `on_ack` |
| `confirm(title, text, agree, disagree)` | `on_agree`、`on_disagree`、`on_dismiss` |
| `choose(title, text, options)` (1.7，2 到 8 个选项) | `on_choice(index)`、`on_dismiss` |

选项：`id`（重新打开一个已打开的 id 会替换它并丢弃其回调）和 `tone`（`info`、
`warning`、`error`）。打开返回 id；回调在答案线程上运行，除非设置了 `set_dispatcher(dispatch)`。`cancel(id)` 关闭一个。32 个未回答的弹出窗口会引发 `RuntimeError`。如果没有应用（`available()` 为 false），弹出窗口会是一个 `[pop-up]` 输出行。

`runner.Process(..., popups=app.popups)` 设置 `POKELDN_POPUPS=1`；子进程在 stdout 上写入 `[popup]` 和 JSON，并在 stdin 上读取 `[popup] {"id", "n", "answer"}`（`pokeldn.app.runner.child`）；`n` 使对替换的弹出窗口的晚期答案不会触发任何操作。`pokeldn.app.popups.Manager` 保留它们，`gui.popups.Dialogs` 绘制它们。应用自身的弹出窗口报告更新失败、插件禁用和为设置训练师发送接收者礼物（[交易](gift_simulated.md#the-trade)）。

## 运行状态

运行在等待时，会话面板会显示「正在等待主机」及等待时间；60 秒仍无主机时，会询问主机是否停留在步骤所指的画面。加入成功后显示「主机已连接」。开发板后端在无线电首次主持或扫描时打印一次 `[link] waiting`，随后在每个站点或连接变化时打印 `[link] joined` 和 `[link] left`（`pokeldn.ldn.show_link`，仅限应用启动的运行；无线电插件不打印）。

「停止并开始」会先等待当前启动器退出，然后启动按下按钮时所选的工具。在关闭过程中浏览到其他工具，不会改变这次选择。

### 运行失败时

`pokeldn.app.failure` 读取运行日志并指出一个原因，以及对应的修复页面：

| 原因 | 匹配内容 | 按钮 |
|---|---|---|
| 开发板断开 | `[esp32] The board's USB connection failed`、`the board left USB` | 开发板 |
| 端口被占用 | `Resource busy`、`Access is denied`、errno 13 | 开发板 |
| 固件不匹配 | `board speaks protocol N, host speaks M` | 开发板 |
| 开发板无响应 | 对 HELLO 无答复，端口设备已消失 | 开发板 |
| 缺少密钥 | `prod.keys has no NAME`（`ldn.MissingKey`） | 设置 |
| 加入失败 | `the board could not join` | |
| 无主机 | 有 `[link] waiting` 但从未出现 `[link] joined`，且未完成交换 | |
| 其他情况 | 回溯信息且退出码非零 | 复制日志 |

第一条匹配的行决定原因。玩家主动停止的运行，或已完成一次交换的运行，不会报告。神秘礼物信标（`Tool.joins` 为 false）永远不会归咎于主机。

### 重试失败的交换

若开启设置中的「重试失败的交换」，一次因可重试原因（开发板断开、加入失败、无主机）结束的交换运行，会在 15 秒后带着尚未交换的队列中的宝可梦再开一轮，最多连续三次；完成一次交换的运行会重置计数。「不要重试」会取消等待；点「开始」或选择其他工具也会取消。

## 设置搜索

设置页顶部的输入框只显示标题或说明中包含所输入文字的卡片（不区分大小写），并归在各自的分区标题下。搜索在高级设置隐藏时也会覆盖它们。游戏工具的「全部选项」标签页有自己的选项搜索。

## 键盘快捷键

在 macOS 上用 Cmd，其他系统用 Ctrl：

| 按键 | 操作 |
|---|---|
| 1 到 6 | 游戏、开发板、仓库、GTS、手柄、文档 |
| , | 设置 |
| Enter | 会话面板的「开始」，或「停止并开始」（在可按下时） |
| . | 停止 |

## 更大文字

设置中的「更大文字」会将所有文字放大 15%（`gui/theme.py`，`text_scale`），在启动时读取。最浅的文字颜色 `#98989D` 在其所在的最浅表面上仍保持 4.8:1 的对比度。

## 性能

界面必须在弱 GPU 或软件渲染器的电脑上，以及在慢速 CPU 上保持流畅。

| 代价 | 规则 |
|---|---|
| Flet 1.1 的桌面客户端用 Impeller 渲染（Flutter 3.47 的默认）；在弱 GPU 上比 Flet 1.0 所用的渲染器 Skia 更慢 | 桌面应用在启动客户端前设置 `FLET_NO_IMPELLER=true`，随后改用 Skia 渲染 |
| 背景模糊会在每次重绘时对整个区域重新计算，包括菜单行的悬停 | 只有浮在滚动内容之上的玻璃才模糊（`t.glass(floating=True)`，工具栏凹口）；位于裸棋盘格上的面板使用平面的 `GLASS_ON_GRID`，即模糊后棋盘格的平均色 |
| 未调用 `update()` 的事件处理函数会落入 Flet 的自动更新，即在 Python 中对整页做 diff（游戏页面约 800 个控件：在 M4 上需 5 到 60 ms） | 没有改动、或已自行更新改动内容的处理函数会调用 `ft.context.disable_auto_update()`：未命中快捷键时的页面按键处理、尺寸和滚动处理，以及文本框的 `on_change` |
| 即使没有处理函数，Flet 也会把窗口焦点和主题变化发给 Python，每次都以整页 diff 结束 | 页面的生命周期和亮度处理函数会禁用自动更新；调整大小仅在布局变化时更新 |
| 控件的 `update()` 会 diff 其整棵子树，因此改滚动淡出的渐变或一处内边距会走遍整个工具主体（8 到 13 ms） | `t.update_own(control)` 只发送该控件自身及其子控件的属性，0.3 ms；更深的改动等到下一次普通更新 |
| 在宽度为 0 时构建的字段网格会在第一次尺寸事件时重新布局，并走一遍其子树 | `Flow` 一开始就使用上次测量过的、相同瓦片尺寸网格的宽度 |
| 更新或插件更新检查会用整页更新重绘侧栏 | 它只更新侧栏本身 |
| 工具字段的 `on_change` 每按一键就触发一次 | 值会立即存储；设置保存和会话面板重绘在最后一次按键的 0.25 秒后运行（`GamesView.settle`） |
| 会话面板刷新会重建检查清单和操作按钮，并组装隐藏的启动器命令 | 检查清单和按钮在内容未变时会被复用，命令预览只在可见时组装 |
| 校验精灵图并查找可见边界时，若清理改变了字节，可能解码两次 | 缓存用同一次解码完成这两步，并保存清理后的旧 PNG，以便下次启动复用其索引边界 |
| Flet 每 10 ms 采样一次滚动和尺寸事件，每次都是发往 Python 的消息 | 带淡出的列表每 100 ms 采样一次 |
| 宝可梦的「更多选项」会向 PKHeX 查询其合法特性、球种和遭遇（朱／紫和剑／盾在 M4 上需 0.6 到 0.9 秒），并一次绘制四个各 700 行的招式框：单次补丁 2,700 个控件 | 选择种类时会在面板关闭期间预先读取这些数据；不少于 100 行的可搜索下拉框（`t.LAZY_FROM`）先只绘制当前值，窗体显示后再由 `t.fill` 按每个框一次补丁发送完整列表。「更多选项」一次只增加 145 个控件。若列表在输入框首次获得焦点时才到达，会重建该字段并丢掉已键入的内容 |
| 一次补丁里的长列表（122 只宝可梦的银行：1,800 个控件；图鉴网格；GTS 列表；带四个各 700 行招式列表的「更多选项」）会由窗口在同一帧内完成布局，导致界面卡住，且同一帧发送的骨架不会显示 | `draw_in_steps` 按每帧一片绘制列表，其余部分用 `skeleton*` 形状占位，并保持在页面自身的布局中；「更多选项」每帧替换骨架的两部分，并以每帧一个框填充其长列表（`one_per_frame`） |
| 控制器开发板的轮询在应用整个生命周期内每 6 秒运行一次 | Windows 在进程内询问 cfgmgr32（`board.present_usb_ids`）；PowerShell CIM 查询是回退方案 |

`tools/gui_patch_profile.py LOG` 会运行界面，并记录每次补丁的耗时、控件数量以及每个事件。

## 进度

运行会打印 `[progress] DONE TOTAL UNIT TITLE`（`pokeldn.progress.show`，API 1.7；`UNIT` 是 `bytes` 或 `items`），以绘制一个带有数量、30 秒速率和剩余时间的进度条，每个标题每秒最多四行。`[save]` 行绘制相同的进度条。

## 更新

启动时，应用会询问 `api.github.com/repos/Decryptu/pokeldn/releases/latest`（5 秒超时）。如果 `vX.Y.Z` 标签高于 `pokeldn.__version__`，则会添加一个更新条目，提供立即更新或下载。

立即更新（`pokeldn.app.update`）会下载平台存档和 `SHA256SUMS` 到 `update/`，拒绝校验和不匹配，解压缩（`ditto -x -k`，`tarfile` `data` 过滤器，`zipfile`），并启动 `pokeldn --apply-update NEW TARGET PID VERSION`（`gui/updating.py`）。助手等待旧应用退出（在 Windows 上等待其进程），将打包应用自带的条目（`pokeldn.exe`、`_internal`、`Contents`，以及新存档的每一个顶层名称）移到该文件夹旁边的 `.<name>.old`，再把新条目复制进去并打开；文件夹中的其他条目保持原位，任何失败都会恢复旧应用。新应用会读取 `update/outcome.json` 一次。校验和可以检测损坏，但不能验证发布。

| 情况 | 行为 |
|---|---|
| 预发布、草稿、奇数标签 | 不提供 |
| 无网络 | 检查现在说 GitHub 没有回答 |
| 设置中关闭更新 | 没有启动请求 |
| 没有存档或 `SHA256SUMS`、源代码检查、应用转移、不可写文件夹（macOS、Linux） | 仅下载 |
| Windows，`C:\Program Files` | 立即更新在 UAC 后面（`ShellExecuteExW` `runas`） |
| Windows，另一个驱动器的根（`D:\pokeldn`） | 立即更新无 UAC：交换仅在应用旁边添加文件夹，这允许用户在卷的根下操作。0.34.0 之前的版本会用文件探测根，在那里请求 UAC，标准用户的更新会在“Windows 没有给予 pokeldn 更改 D:\ 的权限”时停止；从此类版本中，下一版本需要手动下载一次 |
| Windows，映射或 `subst` 驱动器 | 保留驱动器号；助手在两种拼写下找到旧应用的进程；在 UAC 后面，助手获取字母所代表的文件夹，因为在用户会话中映射的字母在提升的进程中是看不见的 |
| 应用文件夹中含有打包应用并不自带的条目（exe 旁边保留的 `Received` 或 `Bank` 文件夹，桌面上散放的 `pokeldn.exe` 和 `_internal`） | 立即更新；只替换应用自身的条目。到 0.66.8 为止的版本在此处仅提供下载；从这类版本升级到下一版本时，需要手动下载一次 |
| 一个会话、闪存或清理正在运行 | 要求先完成 |

`scripts/check_update.py ARCHIVE FOLDER` 测试打包应用的更新是否与 127.0.0.1 兼容；
`POKELDN_UPDATE_URL` 替换端点（`tests/test_app_update.py`）。macOS 是否在 `/Applications` 中请求应用管理权限没有被测量。

## 复制一次交换

交换上的复制按钮会把同一只宝可梦插入为下一次交换。生成的宝可梦会按相同选择再生成一次，因此副本有自己的 PID；晶灿钻石／明亮珍珠会拒绝存档中已有其 PID 的提供。来自文件的宝可梦会按字节原样复制。

## 文件拖放

| 目标 | 接受 |
|---|---|
| 交易的宝可梦 | 宝可梦文件或 Showdown `.txt`；额外内容会填满下一个交易 |
| 添加交易 | 每个文件一个交易 |
| 礼物卡 | `.pokegift`、`.wc8`、`.wc3` |
| 板级固件卡 | pokeldn `.bin` |
| 任何路径字段 | 文件，或其文件夹 |

Flet 1.0.2 的客户端不接受拖放；`scripts/build_client.py` 使用 `gui/flet_drop`（[desktop_drop](https://pub.dev/packages/desktop_drop)）构建 Flet 客户端，进入 `gui/client/<platform>`，使用 Flutter 版本 `python -m flet_cli.cli --version --json`，macOS 部署目标为 12.0。如果没有它，`gui/main.py` 会运行 Flet 自己的客户端，没有拖放功能。

## 文档页面

文档页面显示应用指南和此网站上的每个可导航页面；搜索匹配章节，每个单词都必需，标题匹配第一个（`gui/views/docs.py`）。

## 未发布的标题

一个标题在 Switch 发布之前显示，只在游戏、银行和文档中显示，来自源代码检查（`pokeldn/app/preview.py`）。`POKELDN_PREVIEW=1` 会在任何地方显示它，`0` 会隐藏它。它的文档页面设置 `nav_exclude` 和 `search_exclude`。

## 从源代码运行

安装 Python 3.13 和 .NET 10 SDK：

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r gui/requirements.txt
dotnet build -c Release services/pkhex -warnaserror
python scripts/build_client.py    # 可选：文件拖放；需要 Flutter
python gui/main.py
```

Raspberry Pi OS 添加 piwheels 作为包索引，piwheels 的 `flet_web-1.0.2-py3-none-any.whl`（25 KB）缺少 PyPI 的 wheel（27 MB）中携带的 `flet_web/web` 客户端；应用然后会回答 `RuntimeError: Web root path not found`。单独从 PyPI 安装该包：
`python -m pip install --force-reinstall --no-cache-dir --index-url https://pypi.org/simple flet-web==1.0.2`。
没有 Linux arm64 发布；Raspberry Pi 从源代码运行应用。

源代码检查没有固件镜像。下载固件在板级页面会从最新版本获取所有镜像，使用 `SHA256SUMS`，并仅在所有镜像匹配时写入。

## 构建桌面应用

在激活 ESP-IDF v6.1 的情况下，将每个镜像构建到 `gui/firmware`，然后打包：

```sh
mkdir -p gui/firmware
OUT="$PWD/gui/firmware"
cd firmware/esp32
for t in esp32:radio esp32s2:radio-s2 esp32s3:radio-s3 esp32c3:radio-c3 esp32c6:radio-c6; do
  chip=${t%%:*}; name=${t#*:}
  idf.py -B build/$chip -D SDKCONFIG="$PWD/build/$chip/sdkconfig" set-target $chip
  idf.py -B build/$chip -D SDKCONFIG="$PWD/build/$chip/sdkconfig" build
  idf.py -B build/$chip merge-bin -o "$OUT/pokeldn-$name.bin"
done
export POKELDN_BLE=1   # Bluetooth images for the iOS app (hardware_esp32.md, Bluetooth)
DEF="sdkconfig.defaults;sdkconfig.defaults.ble"
for t in esp32:ble esp32c6:ble-c6; do
  chip=${t%%:*}; name=${t#*:}
  idf.py -B build/$name -D SDKCONFIG="$PWD/build/$name/sdkconfig" -D SDKCONFIG_DEFAULTS="$DEF" set-target $chip
  idf.py -B build/$name -D SDKCONFIG="$PWD/build/$name/sdkconfig" -D SDKCONFIG_DEFAULTS="$DEF" build
  idf.py -B build/$name merge-bin -o "$OUT/pokeldn-radio-$name.bin"
done
unset POKELDN_BLE
for t in esp32:E32R40T esp32:IDEASPARK19 esp32s3:SZPI; do   # the colour screen boards (hardware_esp32.md, The screen)
  chip=${t%%:*}; name=$(echo ${t#*:} | tr A-Z a-z)
  POKELDN_DISPLAY=${t#*:} idf.py -B build/$name -D SDKCONFIG="$PWD/build/$name/sdkconfig" set-target $chip
  POKELDN_DISPLAY=${t#*:} idf.py -B build/$name -D SDKCONFIG="$PWD/build/$name/sdkconfig" build
  idf.py -B build/$name merge-bin -o "$OUT/pokeldn-radio-$name.bin"
done
cd ../pad
for t in esp32:pad esp32s3:pad-s3; do
  chip=${t%%:*}; name=${t#*:}
  idf.py -B build/$chip -D SDKCONFIG="$PWD/build/$chip/sdkconfig" set-target $chip
  idf.py -B build/$chip -D SDKCONFIG="$PWD/build/$chip/sdkconfig" build
  idf.py -B build/$chip merge-bin -o "$OUT/pokeldn-$name.bin"
done
cd ../..
python scripts/build_client.py
python scripts/build_unicorn.py   # 需要 CMake
python scripts/pack_app.py
```

冻结应用检查验证每个镜像，`flet_drop` 客户端和 Unicorn 被捆绑。版本是 `pokeldn.__version__`，通过 `.github/release-notes.md` 增加，其第一行必须是 `# pokeldn X.Y.Z`（`tests/test_release.py`）。`v*` 标签发布九个文件和 `SHA256SUMS`；只有带连字符的标签是预发布版本。

应用是 PyInstaller 的单文件夹构建（`pokeldn.app`；一个 `pokeldn` 文件夹，`_internal` 在其他地方）：在 M4 上，游戏页面在 0.7 秒内打开，运行在 0.08 秒内启动。`scripts/pack_app.py` 在 Flet 的 `--onefile` 之后传递 `--onedir`，并设置 `LSBackgroundOnly`，这样只有查看器才有 Dock 图标。

| 部分 | 大小 | 保持小巧的方法 |
|---|---|---|
| Flet 查看器 | 31 MB（macOS 上 9.4 MB xz） | 没有可选扩展，一个架构，`--split-debug-info` |
| Unicorn | 3 MB | 仅 ARM 和 ARM64 引擎 |
| PKHeX 助手 | 16 MB | 完全修剪 |
| Python | 8 MB | 排除 web、image、test 和语法模块；macOS 上 `strip -x` |

打包陷阱：

- 修剪禁用反射 JSON；`JsonSerializerIsReflectionEnabledByDefault` 恢复它。`DynamicDependency` 保留 PKHeX.Core 的 Gen 3 活动表。
- macOS 查看器存档是 xz 命名 `flet-macos.tar.gz`；`gui/flet_client.py` 以压缩检测打开它，并删除标记为 `pokeldn-drop` 的过时 `~/.flet/client` 文件夹。
- 永远不要修剪可执行文件或 PKHeX 助手：两者在 Mach-O 图像之后都携带一个存档。
- `scripts/pack_flet.py` 保留查看器的权限；如果没有 `com.apple.security.files.user-selected.read-write`，选择 `prod.keys` 会引发 `ENTITLEMENT_NOT_FOUND`。
- 在 Linux 上，`pokeldn/app/paths.py` 恢复用户的 `LD_LIBRARY_PATH`（捆绑的 `libstdc++` 会破坏 Fedora 的 EGL），并设置 `FLET_LINUX_DISTRO`。
- 在带有 XWayland 的 Wayland 会话中（已设置 `DISPLAY`），`paths.py` 会设置 `GDK_BACKEND=x11`（除非用户已设置）：在某些驱动下，查看器在 Wayland 下会记录 `Failed to create OpenGL context` 并显示黑色空白窗口。`GDK_BACKEND=wayland` 可覆盖此设置。
- Unicorn 在 Control Flow Guard 下会中止，错误代码为 `0xC0000409`
（[unicorn#2281](https://github.com/unicorn-engine/unicorn/issues/2281)）；打包器清除 `pokeldn.exe` 中的 `GUARD_CF`（`0xC160` 到 `0x8160`）。永远不要在冻结检查中启用 `faulthandler`。
- 在 Windows 上，`pokeldn.exe` 属于 GUI 子系统（subsystem 2），不会打开控制台窗口。每次运行、烧录和辅助进程都用管道启动 `pokeldn.exe` 本身，这样日志能回到应用，关闭的 stdin 可以终止它。从任一者启动的控制台程序都会自己打开一个窗口，除非传入 `CREATE_NO_WINDOW`：使用 `**NO_WINDOW`（`pokeldn/windowless.py`）；`tests/test_windowless.py` 会检查 `bin/`、`pokeldn/` 和 `gui/` 中的每一次启动。

### 应用图标

`gui/AppIcon.icon` 是一个 Icon Composer 文档，是 macOS 和 iOS 图标的唯一源。`actool`（Xcode 26）将其编译成 `Assets.car` 和 `AppIcon.icns`；`scripts/pack_app.py` 将两者放入 `pokeldn.app` 和 Flet 查看器中，并设置 `CFBundleIconName`。macOS 26 从目录中绘制分层图标；macOS 12 到 15 绘制其平铺版本，这些版本位于苹果的图标网格上（瓦片跨度 102 个 128 像素）。Windows 采用 `gui/assets/icon.ico`，Linux 采用 `gui/assets/icon.png`，两者都是全出血：这两个平台都不在图标中添加内边距。
