---
title: Mystery Gift
parent: FireRed and LeafGreen
nav_order: 2
---

# 神秘礼物

火红／叶绿的神秘礼物（好友模式）可接收神秘卡片、投递脚本、神秘新闻、来访的对战塔训练家，以及直接进入队伍的宝可梦，无需宝可梦中心。神秘事件 VM 与原生 ARM 代码位于 [主机上的代码](frlg_rom.md)。

## 会话流程

主机端客户端以 `{CLI_RECV, MG_LINKID_CLIENT_SCRIPT}, {CLI_COPY_RECV}` 启动 [mystery_gift_scripts.c:15]，并执行接收到的任意 `MysteryGiftClientCmd` 数组 [mystery_gift_client.c:87]。

    主机加入  ->  SEND_PLAYER_IDS  ->  LinkPlayer 区块交换  ->  一个待机屏障
      服务端 -> CLIENT_SCRIPT (sClientScript_SendGameData, 32 B)
      客户端 -> GAME_DATA     (MysteryGiftLinkGameData, 96 B)   -- 校验通过，比对卡片标志
      服务端 -> CLIENT_SCRIPT (sClientScript_SaveCard, 48 B)
      服务端 -> CARD          (struct WonderCard, 332 B)
      服务端 -> RAM_SCRIPT    (1024 B：投递字节码，零填充)
      客户端 -> READY_END     (1024 B)
    关闭链路握手  ->  断开连接

### 帧规则

- 大小为 0 表示 1024 [mystery_gift_link.c:55]；`SVR_COPY_SAVED_RAM_SCRIPT` 从不设置 `ramScriptSize` [mystery_gift_server.c:275]，因此 RAM 脚本与 READY_END 均为完整的 1024 字节消息。CRC 覆盖填充后的缓冲区。
- 区块传输无确认：除非接收端槽位为 `RECV_STATE_READY`，否则 `SEND_BLOCK_INIT` 被忽略 [link_rfu_2.c:1146]。`MysteryGiftTiming.inter_block_gap_frames` 为 36；区块丢失会导致主机永久等待。客户端跨多帧处理的载荷会占用槽位那么久：服务端发送此类消息时带上 `after`，即主机发完最后一个区块后仍保持忙碌的帧数。下一条消息的头部区块可能落在该时段内；宿主会扣住第二个区块，直到主机空闲。
- 主机发送时的停顿遵循 [镜像规则](frlg_link.md#row-one-of-the-parents-table-is-the-consoles-own-command-mirrored-back)。

## 运行方法

    (对方) 神秘礼物 -> 神秘卡片 (接收) -> 好友 (Ami)，停留在搜索画面
    (你)  POKELDN_RADIO=esp32:auto ./.venv/bin/python -u bin/frlg_mg_host.py --live --phy auto \
               --keys PROD_KEYS --gift beast-cutscene --flag-id 1005
    (对方) 主机出现时加入；若出现替换卡片提示则选 YES

无线电设置：[ESP32 无线电](hardware_esp32.md)。每次运行一台主机；主机离开 LDN 即停止 ([主机实现](frlg_host.md))。`tests/test_mystery_gift_flow.py` 与 `tests/test_mystery_gift_end_to_end.py` 建模了主机的接收路径。

`--save-to-board` 将礼物存入 ESP32 开发板并退出；板子由任意 USB 充电器供电，随后为每台加入的主机单独重放该会话，使用各卡带自带的字节 ([主机镜像](hardware_esp32.md#a-host-image))。

    (你)  POKELDN_RADIO=esp32:auto ./.venv/bin/python -u bin/frlg_mg_host.py --live \
               --keys PROD_KEYS --gift celebi --save-to-board

## 链路可携带的内容

22 条客户端指令 [include/mystery_gift_client.h:18] 中有三条会执行实体操作：

| 指令 | 主机行为 |
|---|---|
| `CLI_SAVE_RAM_SCRIPT` (17) | 存储一个字段脚本；下次 NPC 交互时运行 |
| `CLI_RUN_MEVENT_SCRIPT` (15) | 运行神秘事件字节码脚本 (17 操作码 VM) |
| `CLI_RUN_BUFFER_SCRIPT` (21) | `func = (void *)gDecompressionBuffer; func(&param, gSaveBlock2Ptr, gSaveBlock1Ptr)`；最多 1024 字节 ARM 代码 |

## 仅有的一个 RAM 脚本槽位

主机只能持有神秘卡片或绑定的 RAM 脚本，二者不可兼得。`ValidateSavedWonderCard` 最终调用 `ValidateRamScript` [mystery_gift.c:186]，要求具备 `RAM_SCRIPT_MAGIC`、地图为 `MAP_UNDEFINED` 且 `objectId == 0xFF` [script.c:538]；字段脚本仅在与该对象交谈的坐标处运行 [field_control_avatar.c:458]。`CLI_SAVE_RAM_SCRIPT` 写入 MAP_UNDEFINED/0xFF [script.c:578]；神秘事件 VM 的 `initramscript` 写入真实坐标。绑定脚本时卡片仍留在存档，但菜单隐藏它，且 GameData 上报 `flagId` 为 0 [mystery_gift.c:349]。

下一张神秘卡片会重新绑定槽位，卡片随之重现；缓冲脚本则不改动槽位。卡片重写 SaveBlock1 +0x32E0 (卡片) 与 +0x361C (RAM 脚本)，共一个扇区，不涉及 SaveBlock2。

存档本身也可携带同一对数据：`pokeldn/frlg/save/save_inject.py` 将有效卡片与 RamScript 写入原始存档 (`inject_gift`、`build_ram_script_struct`)，因此通过神秘卡片导入的存档无需实时主机即可在其 NPC 处运行脚本。脚本的 `callnative` 操作码可调用客体 ARM，`resident-save` 礼物即利用此机制绑定妈妈的加载器。

`ramScript.checksum` 为 1000 字节上的 `CalcCRC16WithTable`，即 999 字节声明数据加一字节零填充 [script.c:500] (`CalculateRamScriptChecksum` `0x0806D43C` BPRE, `0x0806D5A0` BPRF)。CRC 覆盖 999 字节的槽位，在首次与其对象交谈时会被清空 [script.c:526]。

## 礼物目录

`--gift NAME`；`--help` 列出标志 ID（1000..1019）。只有持有的卡片才重要：相同的 ID 意味着「已持有此卡片」（`MysteryGift_CompareCardFlags`）。已持有该卡片的主机会直接接收神秘事件礼物，不再弹出提示。

| 礼物 | 作用 |
|---|---|
| `beast-cutscene-share` | 可重复的传说三兽过场动画；默认演示卡片 |
| `celebi` | 合成的 50 级时拉比卡片 |
| `porygon-tm-gift` | 一张多边兽卡片、一段皮皮动画、TM29 念力然后 TM46 偷窃 |
| `solrock-stamp` / `lunatone-stamp` | 同一枚印章拉力卡片的两半 |
| `altering-cave` | 官方更改洞穴活动，移植版 |
| `wish-egg`, `pokepark-egg`, `pc-japan-egg` | 官方分发蛋 |
| `event-pokemon` | 一只第三世代分发宝可梦，直接进入队伍 |
| `starter-egg` | 九只初始伙伴之一的蛋，由 `random` 抽取 |
| `rare-berries` | 一颗谜之果、一颗岚沙果、一颗星星果，各一枚 |
| `national-dex` | `EnableNationalPokedex`（特殊 367），除非 `FLAG_SYS_NATIONAL_DEX`（`0x840`）已置位 |
| `rare-candy` | 五颗升级糖果 |
| `box-swablu`, `box-zigzagoon`, `box-skitty`, `surf-pichu` | 宝可梦 Box 红宝石＆蓝宝石赠送蛋 |
| `nature-mint`, `pc-anywhere` 及另外 42 张 | GB-Link Team 卡片 |
| `battle-count-card` | 官方对战计数卡片 |
| `visiting-trainer` | 一位对战塔训练家，识别码 26（仅火红） |
| `mystery-event-probe` | `givenationaldex; setstatus 42; checksum`，虚拟机自检 |
| `mystery-event-celebi` | `givepokemon`：一只 30 级时拉比携带邮件，直接进入队伍 |
| `mystery-event-npc` | `initramscript`：将一个场地脚本绑定到真新镇的胖大叔 |
| `rng-seed-reader`, `rng-rate-probe`, `rng-shiny-hunt`, `rng-mon-hunt`, `rng-mon-hunt-both`, `rng-mon-hunt-log` | 见 [RNG](frlg_rng.md) |

### 传说三兽

送货员赠送岚沙果、躁躁果和一颗大师球，随后发起一场可重复的 65 级战斗：妙蛙种子存档对应水君，杰尼龟存档对应炎帝，小火龙存档对应雷公。

### 多边兽 TM 礼物

一张多边兽图标卡片和玩家右侧三格处的皮皮精灵，在两个独立检查点分别给予 TM29 然后 TM46。默认标志 ID 1007；查看器显示 `flag_id % 100`。

### 印章拉力

两个活动共享一张 `SUN AND MOON RALLY` 卡片（奈克洛兹玛图标、两个印章槽、标志 ID 1006），顺序不限。每个印章给予一只 30 级太阳岩或月亮岩；集齐两者给予一只 50 级时拉比。

| 状态 | 含义 |
|---|---|
| `VAR_MYSTERY_GIFT_1` | 时拉比完成光标 |
| `VAR_MYSTERY_GIFT_2 = 0/1/2` | 太阳岩缺失／进行中／已领取 |
| `VAR_MYSTERY_GIFT_3 = 0/1/2` | 月亮岩缺失／进行中／已领取 |
| `FLAG_MYSTERY_GIFT_DONE` | 拉力完成 |

```text
matching = 存档标志 ID == 分发标志 ID 且 最大印章数 == 2 且 图标物种 == CLAYDOL
if no card:                安装共享卡片 + 送货脚本 + 选定印章，运行激活
else if not matching:      提供丢弃提示；接受后，按上述安装
else if 印章物种或 ID 已存在:   HAS_STAMP
else if 两个槽位均非空:           NO_ROOM_STAMPS
else:                      保存印章，运行激活，STAMP_RECEIVED
```

激活是一个神秘事件包装器。`IsStampInMetadata` [mystery_gift.c:272] 拒绝冲突印章；`CLI_SAVE_STAMP` 仅写入 `cardMetadata.stampData` [mystery_gift.c:307]。

### 更改洞穴

官方脚本 [data/mystery_event_msg.s:325] 将 `VAR_ALTERING_CAVE_WILD_SET`（0x4024，SaveBlock1 + 0x1048）加 1，在 10 处回绕；值 9 及以上读取表 0 [wild_encounter.c:192]。

| 变量 | 物种 | | 变量 | 物种 |
|---|---|---|---|---|
| 0 | 超音蝠 | | 5 | 长尾怪手 |
| 1 | 咩利羊 | | 6 | 坚果哑铃 |
| 2 | 铁甲蛹 | | 7 | 惊角鹿 |
| 3 | 黑暗鸦 | | 8 | 图图犬 |
| 4 | 熊宝宝 | | | |

### 分发蛋

三个日本分发，来自 GB-Link-Switch-LDN 的 `web/js/gift/official.js`。卡片用 `random` [scrcmd.c:455] 抽取一枚蛋；该蛋获得分发的招命中之缘标记和遇见地点 0xFF。队伍满员会在抽取前拒绝。

| 卡片 | 蛋 |
|---|---|
| `wish-egg`（纽约宝可梦中心） | 幸运蛋、睡睡蛋、蛋蛋、大葱鸭、袋兽、舌舔；均知晓许愿 |
| `pokepark-egg`（宝可梦公园市场幻想） | 沙奈朵、龙虾小兵、太阳珊瑚、波波、帕奇利兹、皮丘、帕奇利兹、可达鸭、尾立、旋转球、跳跳猪、蓝蓝路、尾立、吼吼鲸、 Wynaut |
| `pc-japan-egg`（日本宝可梦中心） | 喇叭芽（摇摆舞）、喵喵（花瓣舞）、走路草（吸取种子）、蚊香蝌蚪（甜甜之吻） |

### 所有 GBA 版本共享的卡片

`wonder_card_events.gba_cards(rules)` 构建火红、叶绿和绿宝石共同提供的卡片：`master-ball`、`rare-candy`、三个分发蛋、`starter-egg`、`rare-berries`、`national-dex`、`battle-count-card` 和四个宝可梦 Box 蛋。对战计数和全国图鉴卡片从 `rules`（`GameRules`）获取特殊指令和标志编号；其余卡片在任一版本的编号下均可编译。`pokeldn.frlg.gift.builder.GBA_CARDS` 和 `EVENT_PRESETS` 是应用程序的预设，[绿宝石的礼物](rse_gift.md)也列出了它们。

| 宝可梦 Box 蛋 | 招式 [PKHeX EncountersWC3] |
|---|---|
| 蓝天飞龙 | 啄击、咆哮、气合斩 |
| 之字斑马 | 撞击、咆哮、摇尾巴、极速移动 |
| 向尾喵 | 咆哮、撞击、摇尾巴、金钱攻击 |
| 皮丘 | 电击、魅惑、冲浪 |

每枚蛋均为命中之缘，遇见地点 `0xFF`，由 `GiveEgg` 写入。

### 活动宝可梦

`--gift event-pokemon --event-pokemon NAME` 发送一只由 PKHeX.Core 制作、合法性检查通过的第三世代分发宝可梦，在卡片保存时通过神秘事件 `givepokemon` 送达。队伍满员返回状态 3，卡片可再次接收。默认为 WISHMKR 基拉祈。

`NAME` 为 `EncounterGift3` 中的训练家名和物种（非蛋、非日本、按其 PID/IV 方法）：`WISHMKR Jirachi`、`CHANNEL Jirachi`、`RUBY Zigzagoon`、`SAPHIRE Zigzagoon`、`Aura Mew`、`MYSTRY Mew`、`DOEL Deoxys`、`SPACE C Deoxys`、`ROCKS Metang`、所有 `10 ANIV` 物种，以及欧版 `10ANNIV`、`10JAHRE`、`10ANNI` 和 `10ANIV` 发布；`--language` 选择语言。可转移到 GBA 的 GameCube 礼物来自 PKHeX 的斗技场和 XD 表，按物种查找：`MATTLE Ho-Oh`、`DUKING Plusle`、`Colosseum Pikachu`、`AGETO Celebi`（均为日版）、`XD Eevee`、`XD Chikorita`、`XD Cyndaquil`、`XD Totodile` 和 `XD Lugia`。

两个 PKHeX 生成陷阱，在 `services/pkhex` 中处理：

- `SAPHIRE Zigzagoon`（`BACD_RBCD`）从 `RUBY` 的固定种子 `0x00D5` 生成，失败 `PIDTypeMismatch`；辅助程序扫描 256 个八位种子，其中 103 个有效。
- 随机训练家 ID 和隐藏 ID 约 37% 概率导致 XD 礼物失败（「无法从任何 RNG 种子获得」）；辅助程序从两个连续的 `XDRNG` 步骤抽取，模拟 XD 建立存档。

卡片与构建无关；`tests/test_frlg_english_cartridges.py` 在每个卡带的 `RunMysteryEventScript` 中运行它。

### GB-Link Team 卡片

GB-Link Team 的自制卡片（GB-Link-Switch-LDN `cards/`，GPL-3.0）是一张神秘卡片加一个 RAM 脚本，通过 `callnative` 调用 THUMB 代码。源码在 `vendor/gblink-cards/`；`scripts/gen_team_cards.py` 构建 `pokeldn/frlg/data/team_cards.json`，逐字节复现其所有 44 个 `BPRE 1.10` 载荷，`team_cards.py` 注册每个 ID（不带 `custom-` 前缀）。`starter-egg`、`rare-berries`（道具 173-175）和 `national-dex`（`FLAG_SYS_NATIONAL_DEX` 0x840）由合成器重建。

| 分组 | 卡片 |
|---|---|
| 修改宝可梦 | `nature-mint`、`ability-capsule`、`poke-ball-changer`、`pokemon-gender`、`nickname`、`stat-judge`、`hidden-power`、`hidden-power-type`、`ev-training`、`friendship`、`pp-max`、`max-conditions`、`pokerus`、`unown-letters`、`trade-evolution`、`espeon-umbreon`、`move-tutor` |
| 每帧钩子 | `speed-2`、`speed-3`、`speed-4`、`speed-0-75`、`speed-0-5`、`fast-text`、`travel-anywhere`、`pc-anywhere`、`hm-moves`、`reusable-tms`、`physical-special-split`、`exp-share`、`shiny-hunting`、`roamer` |
| 其他 | `no-encounters`、`legendary-respawn`、`instant-eggs`、`gift-box`、`pocket-casino`、`gift-ribbons`、`trainer-ids`、`gender-swap`、`rival-name` |
| 活动宝可梦 | `box-eggs`、`colosseum-pikachu`、`ageto-celebi`、`mattle-ho-oh`（仅命令行；应用列出共享宝可梦 Box 蛋和 PKHeX 的活动副本） |

与其构建的差异：

- 所有十二个版本 `0x0A` 卡带：`vendor/gblink-cards/symbols.json` 保存每个 ROM 的 167 个地址，`tests/test_team_cards.py` 校验，每个脚本检查头部的游戏、语言和版本（[卡带映射](frlg_rom_map.md#the-international-revision-0x0a-cartridges)）。
- 重定位脚本（996 字节）和菜单列表（80 字节）位于 `0x0203F768` 和 `0x0203FB50`，低于常驻钩子的数据（[载荷可驻留位置](frlg_rom.md#where-a-payload-can-live)）。
- 钩子在 `0x03002B00` 运行并调用 `VBlankIntr`，与 pokeldn 自己的钩子一样，因此钩子卡片和游戏加速互相替换，
  链路失败也不会让游戏冻结。其状态在 `0x0203FF60`。
- 1019 以上的 ID 没有 `sReceivedGiftFlags` 位；注册表发送 1000 + id mod 20。
- `hm-moves` 和 `physical-special-split` 文本缩短以适应 995 字节。

每张卡片在 mGBA 上绑定妈妈，在所有十二个卡带上运行。在另一版本卡带上，载荷回应「This gift doesn't work with this version of the game.」（日版显示「Wrong game.」）。`colosseum-pikachu` 和 `ageto-celebi` 携带日文训练家名，在欧版卡带上显示为点。

### 对战计数卡片

`MysteryEventScript_BattleCard` [data/mystery_event_msg.s:162] 在恰好三次 `GET_CARD_BATTLES_WON`（特殊 390）时给予一瓶伤药；移植版以自己的变量为门控，因此可重复。计数器仅在 96 字节训练家卡片后的 u16 等于持有卡片的标志 ID 时递增 [union_room.c:1777]（`frlg_trade_host.py --card-flag-id N`）。

| 递增内容 | 位置 | 规则 |
|---|---|---|
| `numTrades` | 完成一次交换 [trade_scene.c:2609] | 卡片未计数过的训练家 ID |
| `battlesWon` / `battlesLost` | 通信对战 [cable_club.c:792] | 同上，每项统计 5 个 ID |

联盟房间对战不计数；仅 [斗技场](frlg_link.md#the-cable-club-colosseum) 计数。计数器位于 SaveBlock1 + 0x3434，无 CRC [mystery_gift.c:490]：

    0x3434: 0000 0000 0100 2300     交换 1，图标 35 (CARD_TYPE_LINK_STAT)

`CARD_TYPE_GIFT` 卡片即使运行特殊指令也保持为零。

### 来访训练家

`CLI_RECV_EREADER_TRAINER`（18，识别码 26）将缓冲区复制到 `gSaveBlock2Ptr->battleTower.ereaderTrainer` [mystery_gift_client.c:233]。结构体 188 字节 [global.h:286]：

    0x00 u8  unk0                  0x10 u16 greeting[6]            0x34 BattleTowerPokemon party[3]
    0x01 u8  trainerClass          0x1C u16 farewellPlayerLost[6]  0xB8 u32 checksum
    0x02 u16 winStreak             0x28 u16 farewellPlayerWon[6]
    0x04 u8  name[8]
    0x0C u8  trainerId[4]

前 46 字不全为零且 u32 为其和时有效 [battle_tower.c:1354, :1384]。`SevenIsland_House_Room1` 的老奶奶随后提供可重复的 3v3，由 `CreateBattleTowerMon` [battle_tower.c:928] 生成；无等级限制或禁用名单。火红叶绿显示五字节名字 [battle_tower.c:1343]。`--gift visiting-trainer` 同时发送卡片、RAM 脚本和训练家；持有相同卡片时仅发送训练家。

### Kanto 3D

`--kanto3d` 将实时地图上世界的三种 3D 视图（`asm/rom/kanto3d*`，75 KiB，19 个区块）写入
`0x08F40000`，安装 `asm/resident/kanto3d-hook.s`，并绑定妈妈的 RAM 脚本。关闭游戏后它即消失。
该钩子在游戏的 V-blank 处理程序之后运行，并转交给 ROM 尾部。

| 场地中的按键 | 视图 |
|---|---|
| R+B | 让镜头向后倾斜 27 度，再按为 40 度，再按恢复平面；期间游戏照常进行 |
| R+SELECT，或与妈妈对话 | 镜头俯冲到玩家的视角：第一人称 |
| R+START | 在地图上空飞行 |

| 按键 | 第一人称 | 飞行俯瞰 |
|---|---|---|
| 上、下 / 左、右 | 行走 / 转向 | 飞行 / 转向 |
| L、R | 侧移 | 侧向飞行 |
| A | 对话、阅读、使用面前的东西 | 上升 |
| B | 奔跑 | 下降 |
| SELECT | 显示或隐藏地图 | 显示或隐藏地图 |
| START | 回到场地 | 降落；玩家没有移动 |

**倾斜**（`kanto3d-tilt.h`）。场地的背景变为两个仿射背景，HBlank DMA 为每条扫描线给出各自的缩放和原点；
精灵会被投影和缩放。战斗、菜单、门、地图边缘和对话在倾斜下都能正常工作。当有东西需要它借用的资源时，倾斜会自行恢复平面：
一个其图块被它占用的窗口、DMA0 上的扫描线效果（黑暗洞穴中的光圈），以及秘传招式的切入画面或
脚本中的宝可梦图片，后两者都解压到 `gDecompressionBuffer`。脚本放开玩家后倾斜恢复。
画面相同的地图图块共用同一份：紫苑镇的组合数多于一个仿射
背景所能容纳的 227 种。用完之后，没人能站在上面或站在其前面的元图块会放到另一个
背景中，那里可容纳 144 种；此时启动需要 125 帧而不是 83 帧。仍然找不到位置的图块看起来像
编号相同的图块，否则像调色板相同的图块，绝不会是黑色。绘制一行图块会在
HBlank DMA 需要其表之前 64 行处停止；之前没有这样做时，金黄市和紫苑镇会出现单帧的乱码。

**第一人称**（`kanto3d.c`）。门、楼梯、出口垫和地图边缘由 2D 游戏在看不见的情况下走过：
跨越地图边缘时保留最后一幅画面，穿过门时屏幕保持黑色，然后恢复 3D。在另一侧开始的场景以 2D 显示，之后恢复 3D。
等待踩上某个格子的场景（`coordEvents`）或由地图自行运行的场景（`MAP_SCRIPT_ON_FRAME_TABLE`）也是如此：
玩家在那里停下，脚本交给游戏处理。

`gCamera.active` 从地图边缘起一直保持置位，直到在 2D 中走出下一步。离开 3D 时调用的 `UpdateObjectEventsForCameraUpdate`
随后会把所有人再移动一张地图的长度。没有清除它的版本会把玩家放到 1 号道路的树丛中，无法移动（在控制台上见到，见下文）。

建筑图片的下半部分直立，其余部分向后倾斜作为屋顶。
游戏只绘制正面。侧面由正面的末端图块生成（`skin_walls`）：图块保持原样，直到第一个只有墙的列，
该列沿侧面拉伸，远端则将图块镜像。所选的列是图块中颜色最常见、且横向变化最少的一列；
绿色的不算，该列底部的草会用其上方的墙覆盖。背面由它的两个末端图块加上西侧末端图块的那一列夹在中间组成，
因此没有门也没有窗。树篱和其他带镂空的图片、栅栏、树和家具在每一面都保留自己的图片，飞行俯瞰也是如此。
树是面向观察者的完整图片，地面上有它们的阴影，果实森林的黄色树也是如此，
狩猎地带的树也一样，其地图上很少能看到完整的树：树冠、树干和灌木取自不同的树；它们
下面是在树旁找到的草地，而不是旁边的码头或铺装；高草和花立在
这片草地上，最远到四格之外；开阔的水面会流动。
人物位于游戏自己保存的地图列表副本（`SaveBlock1.objectEventTemplates`）所在的位置，
若有变量则使用其变量所指的图片。

狩猎地带的圆形灌木一株株分立，不带其图片中的草地，树前的栅栏也是如此。常磐森林和
果实森林的花在 2D 中画在一片叶子网上；在这里它们有茎，根部有叶子。

正面是平的。敞开的门口（墙下行为 0x60）和道馆正面的下端，是游戏允许行走的格子，
早期版本把它们画成一格深的缺口。现在正面在那里延续。门口可以穿过；道馆的两端会挡住从外面来的人，
但会放行原本站在那里的玩家。

墙会透过树冠下方的空隙显示出来。七格以外的墙保留其侧面的阴影，
洞穴除外，那里的颜色太少，无法表现这种阴影。

凡是规则无法与从南面看到的墙区分开的，都在 `kanto3d-odd.h` 中查找：479 个元图块，
按其八个条目的哈希查找，这样图块集的编号可以共用。椅子和凳子是立着的，可以走上去；栅栏、
标牌和树篱不属于它们后面的墙；向北延伸的栏杆和岩架很薄，能看到侧面；
枯叶市码头上方的屋顶位于通道上方；玉虹市的喷泉是一幅图片。岩石，
无论在户外、洞穴还是灯火山，都是两格高的墙，后面还有更多岩石时为三格，每一面都是相同的表面，
顶部向后倾斜。玉虹市道馆的灌木一株株分立。门口的图块不算作
地面，否则与它共用砖块的墙会出现空洞。

图片的一列可容纳六块墙面。找不到位置的那一列也不会遮挡任何东西，顶部参差的
屋顶只从它坚实的地方开始遮挡：没人绘制的一行会显示出之前的画面。

地面有 54 种纹理。离玩家最近的元图块获得它们，更远的元图块共用颜色最接近者的纹理，
每走三步重新分配一次；枯叶市在 16 格范围内最多有 118 种。此前的版本
在表仍在使用时清空了它，走几步之后城镇里会显示别的地面。

*对话*（`kanto3d-talk.h`）。脚本在执行任何内容之前先被读取。如果它只是测试和
设置标志与变量、显示由文字和名字组成的文本、播放声音、让说话者转身或告知 Fame Checker，
文本就会用游戏自己的字体显示在 3D 画面之上，它所设置的内容在全部说完后通过游戏的
例程写入。其他任何脚本（商店、护士、提问、道具、移动场景、再战）都留给 2D 游戏：玩家被放到它面前，按下 A，
场地空闲后恢复 3D。神秘礼物绑定到该人物的脚本算作另一种情况。从英文版火红读出，
在所有标志都清除时，其 2103 个人物和标牌中有 1052 个在 3D 中对话；所有标志都设置时为 1109 个。日版
卡带使用另一种字体，始终在 2D 中对话。

*野生宝可梦和训练家。* 在有遭遇的地面上走一步，有十二分之一的机会离开场地进入战斗，但距上次不足
四步、处于除虫喷雾效果下，或尚未获得第一只宝可梦时不会发生。此时会反复询问 `StandardWildEncounter`
直到它开始一场战斗，因此是哪只宝可梦及其等级都由游戏决定。只会朝一个方向看
且尚未被打败的训练家，会在玩家走进其视线时发起战斗；四处张望的训练家则不会。
之后 3D 从停下的地方恢复。

*战斗*（`kanto3d-fight.h`）。游戏自己的战斗，在玩家所站的地方进行。战斗引擎会填满显存，
只留下 18 到 19 KB 的堆，因此它运行期间无法投射任何东西。地点只绘制一次，在离开第一人称时：
288x112 像素，每像素一条射线，地平线和视点位于战斗精灵所在的位置。视图
先转向八个方向中最开阔的一个；4.5 格以内的物体和八格以内的人物会被略去，
因为战斗者会站在那里。在建筑物内，视图会从近处的墙往后移，直到玩家身后的地面尽头：
否则那面墙也会被略去，从而看到房间周围的黑色。在水面上，它转向水面最多的方向。
生成野生宝可梦的图片时屏幕会闪烁，就像游戏自己的战斗开始前一样。
这幅图片变成三种调色板的 504 个图块，也就是 BG3 上战斗背景所用的量 [battle_bg.c, `LoadBattleTerrainGfx`]，控制台用 `swi 0x48` 把它写入 ROM 区块 `0xF70` 到 `0xF74`。
菜单和某些招式会擦除或替换背景，之后游戏会重新载入自己的背景：
图块映射（`0x0600D000`）的校验和可以判断那里是谁的背景，然后这幅图片会覆盖到游戏的背景之上。

玩家做选择时，镜头会真正移动：在横向移动并转动以让某个东西保持在
中间的镜头下，一行地面的偏移量与它在地平线下方的距离成线性关系，站在上面的战斗者
也是如此。HBlank DMA0 为 BG3 的每条扫描线给出偏移。选择招式时镜头向下倾斜，
出招时回到中间。使用 DMA0 的招式会占用它。招式对调色板 2 和 3
所做的改变 [`GetBattlePalettesMask`] 从两个没人看到的颜色中读出，并同样应用到第三个调色板上。

以下情况会拍摄图片：野生宝可梦、走进其视线的训练家、与之对话的训练家或道馆馆主，以及
执行到 `trainerbattle_no_intro`、`trainerbattle_earlyrival` 或 `setwildbattle` 的脚本：会在等待踩踏的场景开始之后的
620 字节内查找这些字节，对话则为 300 字节。从 2D 或倾斜的
场地、从飞行中开始的战斗，以及自行开始的场景中的战斗，使用游戏的背景。凡是
`swi 0x48` 什么也写不进去的战斗也是如此，例如普通的 mGBA：图片会先被读回。

**飞行俯瞰**（`kanto3d-fly.h`、`kanto3d-voxel.c`）。地图是一个高度场，每个元图块 8x8 格，最多 255
种不同的元图块。建筑四面有带纹理的墙和带屋檐的屋顶，树是圆顶，栅栏和标牌是薄片。
统计过的第 3 组 65 张地图中有 30 张需要超过 255 种（金黄市 555，玉虹市 496）：高度和颜色最接近的共用，
因此那里的一些细节会来自另一栋建筑。飞行中不会触发野生遭遇或训练家战斗。两种 3D 视图都会把黑暗的洞穴显示为明亮。

这些视图借用空闲场地不用的内存，并在结束后归还：堆中最大的空闲块、
`gDecompressionBuffer`、`gLink` 的 4 KiB，以及 IWRAM 中 `gRfu` 数据包队列的 `0x7A0` 字节。第一人称还占用
`gDma3Requests` 的 `0x800` 字节（在全部 12 个卡带上均为 `0x030000C8`），并把紧随其后的字节 `gDma3ManagerLocked` 保持为 1：
否则游戏的 V-blank 处理程序会把那里的内容当作复制请求执行并清除它。
倾斜占用堆的 41 KB 和 VRAM 的前 13 KiB，倾斜所用的图块保存在该块中。
栈必须保持在声音驱动之上：早期一个栈缓冲区更大的构建只在
英文卡带上崩溃，那些卡带的变量位置高 `0xB0`。另一个版本在尼比市冻结，因为编译器给
入口点和第一人称各分配了一个栈帧；现在这些视图都是 `noinline`，并由一个测试限制深度。

2026-12-23 在此版本上测量，仅在 mGBA 中，法文版火红，与前一版本相比：

- 59 个位置、四个方向的第一人称：每秒 42.7 页升至 42.95 页，最差两者都是 23。只有七个带有
  森林花朵的视图发生了变化。提升来自为速度而编译的 `span` 和绘制近处墙壁的代码。狩猎
  地带变慢了，因为能透过那里的树看到东西：12 个视图从每秒 49.5 页降至 42 页，最慢的从 36 降至 28。
- 没有未绘制的像素：236 个视图，随机行走中的 552 个，狩猎地带随机行走中的 145 个。
- 从野生宝可梦到其战斗：最后一幅画面静止 42 到 49 帧，然后闪烁 32 帧。现在从
  第一帧就开始闪烁，并在 64 帧而不是 48 帧内变暗，因为游戏在那里要用 84 帧。总时长不变。
- 24 张地图上的野生战斗，其中七场在水面上，八个道馆中的 15 名训练家：图片都被拍摄并显示。在
  尼比市道馆，战斗者身后有一条黑带；水面上的七场中有一场是在草坪上进行的；现在都不再如此。
- 观察到的栈最低点为 `0x03007774`，之前为 `0x03007768`。
- 此版本尚未在控制台上运行。

2026-12-22 在其前一版本上测量，仅在 mGBA 中，法文版火红，与前一版本相比：

- 59 个位置、四个方向的第一人称：每秒 39.2 页升至 42.7 页，最差从 19 升至 23。一页需要 414,000 个周期，
  之前为 456,000。放置墙面各列的循环现在用汇编编写（`place_run`），墙面的一个纹素对它所覆盖的
  所有行只读取一次，地面的纹素少用两条指令。
- 没人绘制的像素，通过用一种未使用的颜色填充两页来查找：这 236 个视图中有 7 个共 157 个，随机行走中的
  576 个里有 20 个共 251 个；现在两者都没有（236 个和 582 个视图）。
- 八张地图上的倾斜，站立和行走：紫苑镇曾有 72 帧和 157 帧出现黑色斑块，现在没有。红莲岛
  港口周围的黑色是地图的边缘。
- 飞行俯瞰的速度不变，30 张地图上每秒 20.7 页。
- 观察到的栈最低点为 `0x03007768`，之前为 `0x0300765C`。
- 该版本尚未在控制台上运行。

同一天在再前一个版本上测量，仅在添加了 `swi 0x48` 的 mGBA 中，使用下文控制台运行所用存档的副本：

- 第 1 到 3 组的 108 张地图上的野生战斗，随机按键直到开始一场，然后按 A 直到结束：在所有这些地图上，图片都
  被拍摄并显示，玩家也回到了场地。另有 66 张地图在 2500 帧内没有出现战斗。
- 在法文版火红上看到：小刚、走上前来的训练家、双打、西尔佛公司的劲敌、卡比兽、冲浪；背包
  和队伍再返回；精神强念、破坏光线、地震、冲浪、飞翔、日光束；一次胜利和一次全灭。全部 12 个卡带上
  1 号道路的野生战斗，日版从新游戏开始。
- 图片需要 38 到 47 帧，期间第一人称静止不动。在三个卡带的九个位置，栈保持在
  声音驱动上方 `0x180` 字节。战斗中钩子占用 V-blank 的 68 行中的 13 行。
- 12 个位置的第一人称，与前一版本相比：相同，每秒 24 到 52 页。
- 在图块多于倾斜所能容纳的城镇中（枯叶市），俯冲进入第一人称时出现四次
  约五帧的乱码：寻找位置的过程在 V-blank 中断中占用了好几帧，HBlank DMA 跑出了它的表。
  现在它分散到多帧中，并在下一步之前不再重复。每次俯冲的第一帧
  顶部都是乱的，因为扫描线表是在 V-blank 开始之后才生成的；现在它提前一帧生成。
- 该版本尚未在控制台上运行。

同一天在再前一个版本上测量，仅在 mGBA 中：

- 150 个位置的第一人称，与前一版本相比：每秒 39.5 页降至 37.1 页，最差从 22 降至 20.5。54 个位置慢了
  两页以上；差距最大的是月见山的一处，从 35.5 降至 23.5。树下看到的墙每秒耗费五页，直到改为
  只查找近到足以在那里显示出来的墙。
- 在查看的四个位置，栈保持在声音驱动上方 `0x194` 字节，之前为 `0x158`。
- 247 张地图进入并离开两种视图；354 次边界穿越、180 扇门、97 个触发器和 397 次对话：如下文。24 次随机按键
  运行结束时都能行走，但有一次停在 1 号道路的死胡同里，前一版本在那里也不能行走。
- 该版本尚未在控制台上运行。

同一天在再前一个版本上测量，仅在 mGBA 中：

- 180 个位置的第一人称，与前一版本相比：每秒 41.2 页降至 40.6 页，最差两者都是 20，八个位置
  慢了两页以上（最多从 58 到 54）。它晚四帧开始（真新镇为 80 对 76）。
- 在图片中查看了九个城镇建筑的侧面和背面。在尼比市、常青市、华蓝市和
  枯叶市，一种大型建筑的那一列穿过一扇窗，使窗户变成长窗。
- 栈保持在声音驱动上方 `0x158` 字节，之前为 `0x11C`。
- 边界、门、对话、249 张地图、十个拉丁字母卡带和飞行俯瞰的速度：如下文。在边界处画面
  保持 75 到 164 帧，穿过门时屏幕黑屏 70 到 334 帧。
- 616 次随机按键穿越：每次结束时都能行走。

同一天在再前一个版本上测量，仅在 mGBA 中：

- 法文版火红，92 个地图边界，第一人称步行 354 次穿越：每次之后玩家、存档和镜头
  一致，并且从那里 2D 可以正常工作。画面保持 70 到 147 帧，多数为 90 到 99 帧。有一帧
  顶部两行可能显示游戏正在加载。
- 180 扇门、楼梯和垫子，期间不显示任何 2D 帧：黑屏 65 到 317 帧，多数约为 170 帧。
- 踩上 97 个剧情触发器。90 个场景在屏幕上开始；另外七个位于一个房间中，从测试所站的位置
  无法走到那些格子，在 2D 中也一样。
- 在 3D 中与 397 个人物和标牌对话，然后从同一状态在 2D 中对话：标志和变量最终相同。
- 180 个位置的第一人称：前后都是每秒 41.2 页，没有一个慢了两页以上。24 个视图逐像素
  相同。它在 64 到 108 帧内开始，此前需要 92 到 165 帧。
- 第 1 到 3 组的 249 张地图：两张（1.79、1.80）永远到不了空闲场地；其余在两种视图中都能开始、绘制并返回，
  借用的内存保持原样。
- 十个拉丁字母卡带：第一人称、在 3D 中读标牌、在 1 号道路进行野生战斗，然后返回。日版卡带：仅做测试。
- 561 次穿越和门，期间乱按按键，也包括视图按键：每次结束时玩家都在存档所记录的位置，
  并且能够行走。
- 该版本尚未在控制台上运行。

在控制台上，2026-12-22，再前一个版本（14 个区块）：

- 零售版 Switch，法文版火红，经典 ESP32，信道 11，`--live --phy auto --kanto3d default`。所有区块
  均已校验，钩子状态为 0，妈妈已绑定，会话耗时 510 秒。实际游玩了第一人称。
- 在第一人称下从真新镇走到 1 号道路再回来，玩家留在了树丛中，无法移动；软复位后才出来。在 mGBA 中，
  使用相同的载荷：存档记录为 (12,39)，玩家对象为 (12,79)。
- 每个地图边缘和大多数对话都会短暂显示 2D 游戏。

2026-12-22 在该版本上测量，仅在 mGBA 中：

- 法文版火红，第 1 到 3 组的 249 张地图：三张（1.79、1.80、2.22）永远到不了空闲场地；在
  其余地图上，两种 3D 视图都能开始、绘制并返回，借用的内存保持原样。
- 第一人称，18 张地图上的 180 个随机位置和方向，与前一版本相比：平均每秒 33.5 页升至 41.1 页，
  最差两者都是 20。145 个更快，六个慢了两页以上（其中五个此前为 56 到 60，现在为 32 到 42，
  那里树充满了视野；金黄市从 30 到 27.5）。手动找到的一处位于 2 号道路，从 20 到 18。
- 穿越枯叶市的一次运行中，最长等待为 8 帧，此时正在重新分配地面纹理。
- 飞行俯瞰的速度在第 3 组的 66 张地图上相同。
- 十个拉丁字母卡带，使用法文存档：第一人称、在 3D 中读标牌、在 1 号道路进行野生战斗，
  然后返回。在所有这些卡带上，栈都保持在声音驱动上方 `0xF8` 字节或更多。日版卡带：仅做测试。
- 八张地图的人物和标牌：每一个都按其脚本的独立阅读器所判断的，在 3D 或 2D 中对话。

同一天在其前一版本上测量，仅在 mGBA 中：

- 法文版火红，第 1 到 3 组的 249 张地图：三张（1.79、1.80、2.22）永远到不了空闲场地；在
  其余地图上，两种 3D 视图都能开始、绘制并返回。法文版叶绿：四张地图上的全部视图。
- 一幅画面所用的扫描线数（228 条为一六十分之一秒），12 张地图，新模型前后对比：第一
  人称平均 290 到 313，最差 515 到 545；飞行俯瞰平均 579 到 510，最差 1049 到 632。全部 60 个飞行俯瞰视图
  都达到每秒 20 页或以上；此前有 8 个未达到。
- 从按键到进入飞行俯瞰：平均 135 到 196 帧，最差 219 到 303（玉虹市）。
- 未在 Switch 封装中、未通过 LDN、也未在控制台上运行。

2026-12-21 在再前一个版本上测量：

- 计算机上 Switch 封装中的法文版火红，通过 GDB stub 写入，按键通过打过补丁的 `REG_KEYINPUT` 地址送入：
  三个组合键、两种倾斜均为 60 fps，华蓝市的第一人称每秒 32 页，
  飞行俯瞰每秒 20 页。更早的第一人称构建通过 LDN 发送过：6 个区块约
  200 秒，整个会话 220 秒。下一版本的 10 个区块没有通过 LDN 发送。
- mGBA，法文版火红：第 1、2、3 组的每一张地图（249 张），脚本在到达时控制住玩家的地方除外。
  倾斜最多每 150 个游戏帧掉 1 帧，在红莲岛的水边为 9 帧。飞行俯瞰在 1 到
  4 秒内开始，每秒绘制 20 到 30 页。
- mGBA，其余九个拉丁字母卡带：一个房间内的全部视图。日版卡带：仅做测试。
- 未在控制台上运行。未尝试在倾斜状态下骑自行车。

### 游荡的宝可梦

`--roamers` 将 `asm/rom/roamers.c`（6.6 KiB，2 个区块）写入 `0x08F80000`，位于 Kanto 3D 之后，安装
`asm/resident/roamers-hook.s`，并绑定妈妈的 RAM 脚本。地图上最多六只野生宝可梦会在其
草地、洞穴和水中四处走动，随机遭遇停止。关闭游戏后它即消失。一次只安装一个常驻钩子：
它会替换 Kanto 3D 或跟随宝可梦的钩子。

| 内容 | 方式 |
|---|---|
| 战斗 | 走进它、在它面前按 A，或被它发现 |
| 提升攻击的性格 | 在 5 格外发现玩家，显示“!”并追赶 |
| 提升速度的性格，以及游荡的传说宝可梦 | 在 3 格外逃走 |
| 轮换 | 每只在各自的 30 到 60 秒后离开，另一只到来；菜单和战斗不计入 |
| 异色 | 呈现其颜色，出现时以及之后每 10 秒播放游戏的闪光和提示音；它永不离开，玩家走开时会在原地等待，直到地图改变 |
| 妈妈 | YES 放出它们，NO 召回它们，随机遭遇恢复 |

- 种类、等级、性格、未知图腾的字母和除虫喷雾都由游戏自己的例程根据地图的表
  [wild_encounter.c] 决定。战斗使用地图上所见的个性值生成，因此性格和是否异色就是
  所显示的那样。狩猎地带、幽灵和游荡传说宝可梦的战斗使用游戏自己的。
- 每只都是一个对象事件，本地 ID 为 `0xE0` + 槽位，高度为 14，没有任何图块具有这个高度：没有任何东西会与它碰撞或
  与它对话。它使用 OBJ 调色板 11 和 10 上的队伍图标。16 个对象事件中至少有三个保持空闲。
- 开始菜单会把它们从场地上移除再放回，因此 SAVE 不会保存它们。
- 它们在场时会设置 `sWildEncountersDisabled`。若由其他东西设置，例如 CONTINUE 之后的回顾，它
  会让它们留在场外。
- 图标没有异色调色板。每种图标颜色按该种类战斗调色板中最接近的颜色在其异色调色板中
  的变化量移动；深色轮廓保持不变。
- 在水和深草中，精灵最下面的几行会从其图块中清除，分别为 7 和 5 像素，且从不超过
  其三分之一。洞穴地面不遮挡任何东西。它们以同样的方式出现和消失。
- 状态位于 `0x0203FD00`（`struct State`）。`tools/frlg/roamers.py` 构建载荷；`--addresses` 通过代码找到每个
  卡带的函数。

2026-12-22 测量，仅在 mGBA 中：

- 12 个卡带，1 号道路：它们会出现，接触其中一只会开始其战斗，个性值相同。日版卡带
  使用复制到内存中的队伍。
- 法文版火红，有野生遭遇表的 124 张地图，随机按键，约 4300 场战斗：没有复位，没有离开其所在地面，
  没有超出地图的表。在七个未知图腾石室中没有出现，那里在锁定期间没有表；在
  1.107 和 1.108 上也没有，那里有五个可用图块；在 2.22 上也没有，那里会先开始训练家战斗。
- 步长：每帧 1 像素，逃跑时 2 像素，从不超过。
- 静止站立 150 秒：来了 18 只其他的，停留 36 到 59 秒，异色的那只一直留着。
- 从菜单 SAVE：存档保存地图自身的三个对象事件，不保存这些。
- 未尝试骑自行车。

2026-12-22 在控制台上：零售版 Switch，法文版火红，经典 ESP32（无线电 1.14.0），信道 11，`--roamers`。两个
区块已校验，钩子状态 0，妈妈已绑定，从开始托管到此时 100 秒，到关闭 110 秒。之后在控制台上游玩，
玩家报告一切正常。

### Minecraft

`--minecraft` 将 `asm/rom/minecraft.c`（15.6 KiB，4 个区块）写入 `0x08F90000`，位于游荡的宝可梦之后，安装
`asm/resident/minecraft-hook.s`，并绑定妈妈的 RAM 脚本。玩家面前的东西可以按方块挖掘和建造，
就在地图本身上。关闭游戏后它即消失；软复位会保留它，妈妈会把它带回来。一次只安装一个
常驻钩子。

| 按键 | 作用 |
|---|---|
| R | 调出快捷栏；然后用 R 和 L 选择方块。期间不会打开游戏的帮助 |
| 按住 A | 挖掘框选中的东西。在人物、标牌、机器或水面前，A 是游戏原本的功能 |
| B | 放置方块，或点燃 TNT；在水或洞上方放置时，方块成为可以行走的地面 |
| START | 合成所选的方块 |
| SELECT | 收起快捷栏：B、START 和 SELECT 恢复为游戏原本的功能 |
| 妈妈 | NO 把每张地图恢复原样，YES 放出方块 |

| 方块 | 来自 | 合成自 |
|---|---|---|
| 泥土、沙子、石头 | 地面、道路、悬崖，按那里所立之物的颜色，而不是其下地面的颜色 | 泥土：2 个树叶 |
| 原木、树叶 | 一整棵树：各 2 个 | |
| 木板、玻璃、砖块 | 栅栏、窗户、红墙 | 1 个原木得 4 个；1 个沙子；2 个泥土 |
| TNT | | 4 个沙子。它清除周围 2 格，并点燃其他 TNT |

- 一次编辑是一个格子：其下是什么（地图原本的、已清除、洞、地面）以及上面的方块。每张地图 336 次，每种方块
  携带 99 个。传送点、标牌、隐藏道具和脚本触发器不能挖掘或在其上建造，门下的格子也不行。
- 清除的格子会变成周围的地面。在户外，图块集画在草地上的东西（树、栅栏、房屋）
  会留下普通草地；其余情况优先取两个方向都延续的地面，其次才是道路的边缘。
- 栅栏通过户外图块集中的元图块识别，或通过城镇自身元图块与之共用的图块识别。
- 网格（`VMap.map`）保存地图的碰撞和一个元图块。方块画在它上面，位于图块映射中，
  使用 64 个图块和一个地图中没有任何元图块使用的调色板。它高半格。
- 控制被锁定时，网格保存地图原本的格子，因此 SAVE 不会保存任何编辑。若 SAVE 是在只有
  编辑才让玩家站得住的地方（一座桥、一棵被砍倒的树）进行的，则会从队伍上次恢复的地方继续：它会设置
  `continueGameWarp` 和 `specialSaveWarpFlags` 的第 0 位。
- 每张编辑过的地图占用 ROM 副本中一个 4 KiB 页，从 `0x08FA0000` 到末尾：96 张地图，最旧的先被放弃。在离开地图、
  收起快捷栏或询问妈妈时用 `swi 0x48` 写入。
- 第一帧之后，V-blank 的向量指向钩子在 `0x08F90100` 的副本；妈妈也会把它设到那里。它在连接房间（地图组 0）中不起作用。
- 状态位于 `0x0203F780`（`struct World`）和 `0x0203FC80`（`struct Live`）。`tools/frlg/minecraft.py` 构建
  载荷，使用 `tools/frlg/minecraft_art.py` 的图片；`--addresses` 找到每个卡带的函数。

2026-12-22 测量，在 mGBA 中：

- 12 个卡带，常青市：放置九种方块、挖一个洞、合成一个、在其上打开开始菜单（此时网格中是
  地图原本的格子）、前往 1 号道路再返回。
- 法文版火红，第 1 到 42 组中有可站立格子的每张地图，每张 900 帧随机按键：没有复位，
  64 个图块和调色板都没有被地图使用。
- 整棵树被砍倒、池塘上的桥、一个 TNT 引爆六个、336 次编辑用满后下一次被拒绝、在常青市和
  1 号道路边界两侧看到方块、一场野生战斗以及战斗后方块仍在。
- SAVE、软复位、在没有载荷的情况下 CONTINUE：在同一位置，地图为原本的格子；从桥上开始时，在
  宝可梦中心。
- 在 336 个方块中间行走：600 帧中保持了 565 帧。没有方块时：600 帧。
- 12 个卡带上的真新镇：砍倒西侧的树并挖掘两个栅栏后留下普通草地，每个
  栅栏给出木板。
- 没有特意尝试冲浪、骑自行车和狩猎地带。

2026-12-22 在控制台上：零售版 Switch，法文版火红，经典 ESP32，信道 11，`--minecraft`。4 个区块
已校验，钩子状态 0，妈妈已绑定，从开始托管到此时 160 秒，到关闭 171 秒。之后游玩时，
玩家报告运行非常好，只是被砍倒的树下留下了道路边缘，栅栏给出的是树叶。两者
都在那次运行之后修正，修正只在 mGBA 中检查过。

### 电脑、游戏机和电视

`--trigger pc`、`console` 或 `tv` 让玩家家中的某件物品启动礼物：卧室里的电脑或游戏机，
或楼下的电视（`pokeldn/frlg/gift/places.py`）。`--trigger person` 则为妈妈或送货员。不带该
选项时，Linux 在电脑上，DOOM 在游戏机上，其他每个礼物都在其人物那里。

游戏只在人物身上查找 RAM 脚本 [field_control_avatar.c `GetInteractedObjectEventScript`]。物品的脚本
是其地图事件中的一个地址，位于 ROM 中，因此 `asm/rom-point.s` 会在运行中的 ROM 副本里修改这四个字节（如果它们是
游戏原本的），改为指向写入一个在 12 个卡带上都是 `0xFF` 的区块的脚本：

| | 区块 | 其事件（法文版火红） |
|---|---|---|
| 电脑 | `0x08F10000` | `0x083B1D1C` |
| 游戏机 | `0x08F11000` | `0x083B1D10` |
| 电视 | `0x08F12000` | `0x083B1CE8` |

它会先询问；NO 运行该物品原本的脚本，因此电脑仍会打开其存储系统。YES 取决于礼物：

- 流式写入 ROM 的内容（`--doom`、`--linux`、`--kanto3d`、`--roamers`、`--minecraft`、`--bad-apple`）从那里启动。
  不使用存档中仅有的一个 RAM 脚本：妈妈或送货员保留他们原有的礼物。
- 普通礼物照常保存，该物品继续使用存档中保存的脚本，就在它所在的位置
  （`asm/field/saved-script.s`）。送货员也有这个脚本，而且总共只交付一次。

关闭游戏会让该物品恢复为游戏原本的样子。绑定在人物身上的礼物在此之后仍然保留；流式写入 ROM 的礼物则不会。

2026-12-22 在计算机上检查：对脚本化控制台的会话（`tests/test_places.py`）；然后是 mGBA、法文版
火红，存档位于房子前面，ROM 按会话结束时的状态修改，走到每一件物品前：电脑选择 NO（其存储
打开）和 YES（Linux 的提示符），游戏机选择 NO（其原本的信息）和 YES（DOOM），电视配合大师球礼物
（已给予，然后“already collected”）以及存档中没有礼物的情况。选择 NO 或拿到礼物之后玩家继续行走，存档文件
读回相同。尚未在控制台上运行。
### DOOM

`--doom` 将带有 Squashware E1M1 的 GBADoom 以 LZMA 形式写入 `0x089DA000`，即游戏未使用的 ROM
（[LZMA 流](rse_switch_build.md#the-lzma-stream)），并让卧室的游戏机启动它
（[电脑、游戏机和电视](#the-pc-the-game-console-and-the-tv)）（`pokeldn/frlg/gift/doom_transfer.py`）。游戏继续运行。如果那里的内容不是 `0x00`、`0xFF` 或 DOOM，
会话会拒绝该控制台；中断的会话会从已写入的区块继续。

| ROM 副本 | |
|---|---|
| `0x089DA400` | `asm/doom-launch.s` |
| `0x089DB000` | DOOM，549 个区块 |
| `0x08F00000` | 不写入：在每个卡带上都是 `0xFF`，DOOM 的存档访问指向这里 |

它避开了 Linux 的区块，因此在加载其中一个时仍可发送另一个。2026-12-22 之前它位于 `0x08800000`。

游戏机会问“Play DOOM?”。选择 YES 后，启动器用 `swi 0x48` 把 549 个区块复制到 ROM 副本的开头，
清除 `DoSoftReset` 会清除的 RAM 和寄存器，并软复位进入这些区块。未保存的进度
会丢失。关闭游戏并再次打开后，火红或叶绿会回来；此时 DOOM 已消失，
游戏机恢复为游戏原本的样子。使用 `--trigger person` 时由妈妈启动它；她的脚本会留在存档中，并说明
DOOM 已消失。

**存档。** GBADoom 把八个槽位存在 `0x0E000000`（0x300 字节），把设置存在 `0x0E000300`
（0x18），如同在带 SRAM 的卡带上一样。在那里，它是通向游戏闪存芯片的窗口。应用程序
会丢弃这类存储（[读取闪存](frlg_rom.md#reading-flash-a-64-kib-window-over-a-128-kib-chip)），
发送的副本也不进行这类存储：构成这些地址的每个常量都改为指向那段空白的 ROM。
DOOM 会显示“game saved”，但它的槽位仍然是空的。

2026-12-22 检查，全部在计算机上：

- 所用的区块、解码器的区块及其顺序表的区块，在十二个卡带上都是空的（从
  Switch 软件包中读取）。
- 对持有法文版火红的脚本化控制台进行完整传输：676,159 字节的 LZMA，550 个
  区块已校验，287,005 帧，按控制台的速率为 80 分钟。此后由 liblzma 查找
  匹配（[LZMA 流](rse_switch_build.md#the-lzma-stream)）：569,726 字节，243,006 帧，68 分钟，同样是
  550 个区块；尚未在硬件上运行。
- mGBA，法文版火红：妈妈的脚本（通过脚本引擎运行）、YES、NO 和“DOOM is gone”；
  启动器，其 `swi 0x48` 复制由测试框架完成，因为 mGBA 没有该功能；然后游玩 DOOM、保存并
  更改其选项。全部 128 KiB 存档芯片读回的内容与 `.sav` 相同。作为带 SRAM 的卡带，
  一次 DOOM 保存会改变捆绑 ROM 中的 93 字节，而发送的副本中没有任何变化。

同一天在零售版 Switch 上，法文版火红通过 LDN，使用经典 ESP32，信道 11：一次 98 分钟的会话中传输了 550 个区块
（683 条消息），链路像发送卡片之后那样关闭。操作者从
妈妈那里启动了 DOOM，报告运行非常好，然后关闭并重新打开了游戏。传输前和
全部结束后的存档备份：存档计数器增加了一，即传输自身的那次保存；14 个区块中除了
妈妈的 RAM 脚本（SaveBlock1 中的 `0x361C`）之外字节相同，较旧的槽位和芯片的其余部分完全一致。

### Linux

`--linux` 像 `--doom` 那样将 Linux 7.4 和 BusyBox 1.38.0 shell 写入 `0x08800000`，并让
卧室的电脑启动它（`pokeldn/frlg/gift/linux_transfer.py`）。它会询问“Start Linux?”；选择 YES 后脚本跳转到那里的程序，
该程序永不返回。它事先不会把任何东西复制到游戏之上，也不需要软复位。关闭游戏并再次打开后，
火红或叶绿会回来；此时 Linux 及其文件已消失。应用中尚未提供它
（`UNRELEASED`）。

内核为不带 MMU 的 RISC-V（RV32IMA）构建。一个 Game Boy Advance 程序（`asm/rom/linux`）
就是那颗处理器及其机器：

| ROM 副本 | |
|---|---|
| `0x08000000` | RISC-V 代码翻译成的 ARM 代码，覆盖在游戏之上 |
| `0x08800000` | 程序（32 KiB），然后是内含其文件的内核；470 个区块 |
| `0x08A00000` | Linux 的 6 MiB 内存 |

- **内存。** ROM 副本按原样读取。Linux 写入的页会先复制到 EWRAM 中 50 个位置之一；
  最旧的用 `swi 0x48` 写回。IWRAM 中每页有两个字，记录它在哪里以及其翻译在哪里。
- **处理器。** 一页 RISC-V 代码在第一次运行时翻译成 ARM（`translate.c`），并保存在 ROM
  副本中。十个客户机寄存器保存在 ARM 寄存器中。从同一寄存器连续进行的加载和存储只需查找
  一次页。少见的操作（CSR、原子操作、除法）通过解释器（`rv.c`）执行，该解释器也可以在
  计算机上运行（`tools/frlg/linux/reference.c`）。
- **设备** 是 CSR：定时器（`timer-gba.c`）、终端（`hvc_gba.c`）、电源，以及块复制和填充，
  内核的 `memcpy` 和 `memset` 从 12 字节起使用它们。
- **屏幕。** 48 列乘 20 行，16 色，上方另有 12 行用于回看。十字键在键盘上移动，A 输入，
  B 删除，START 是回车，SELECT 隐藏键盘，L 是 Shift，R 是空格。键盘隐藏时，十字键是方向键，
  A 是回车，B 是 Ctrl+C，L 加上或下用于回看。`poweroff` 之后，START 会重新启动。
- **存档。** 程序中没有任何地方生成存档芯片的地址，客户机也不能：每个地址都会
  对照 Linux 的内存检查。`swi 0x48` 只会得到 ROM 副本的区块。

**构建。** `tools/frlg/linux/build.sh` 在 Debian 容器中，根据公开的源码
（校验和在其中）、旁边的配置和 `patch_kernel.py` 生成内核镜像；`tools/frlg/linux.py --image Image` 编译
程序并写出 `pokeldn/frlg/data/linux.pklx`。Linux 和 BusyBox 是 GPL-2.0，uClibc-ng 是 LGPL-2.1；
字体是 Spleen 5x8（BSD-2-Clause，`asm/rom/linux/FONT_LICENSE`）。

2026-12-22 检查，全部在计算机上：

- 对持有法文版火红的脚本化控制台进行完整传输，通过其自己的解码器：689,534 字节的 LZMA，
  695 条消息，470 个区块已校验，124,791 帧，按控制台的速率为 35 分钟。默认情况下主机在区块之间留
  8 帧，每个区块只发送一次，与[绿宝石](rse_switch_build.md#the-lzma-stream)相同；按卡片的节奏
  则为 82 分钟。
- 带 `swi 0x48` 的 mGBA（`tools/frlg/mgba_run.py`），法文版火红：妈妈的脚本（通过脚本引擎运行）、YES 和
  “Linux is gone”；存档文件读回相同。启动后 18 秒出现提示符；`ls` 约需 2 秒。
  用按键操作键盘；管道、循环、`vi`、`less`、Ctrl+C、`poweroff`、START 和 `reboot`；连续 48 条命令，
  其间 ROM 副本中 8 MiB 的翻译代码被填满了两次。
- 模拟 Switch 上的 Switch 应用，法文版火红，程序由调试器放入 ROM 副本：
  21 秒后出现提示符，`ls -l /`，画面相同，存档文件未改变。
- 同一内核在计算机上（`tests/test_linux.py`）。

2026-12-22 传输到零售版 Switch，法文版火红，经典 ESP32 开发板，区块之间 8 帧，每个只发送一次：
一次会话中 695 条消息，470 个区块已校验，主机启动 42 分钟后妈妈的脚本已绑定，链路像
发送卡片之后那样关闭。操作者从妈妈那里启动了它：Linux 在控制台上启动。


## 神秘新闻

`struct WonderNews` [global.h:646] 大小为 444 字节：

| 偏移 | 大小 | 字段 | 备注 |
|---|---|---|---|
| 0x000 | 2 | `id` | 不得为 0，唯一检查 [mystery_gift.c:113] |
| 0x002 | 1 | `sendType` | `SEND_TYPE_DISALLOWED` 隐藏“发送” [mystery_gift.c:120] |
| 0x003 | 1 | `bgType` | `>= NUM_WONDER_BGS` 读为 0 [mystery_gift_show_news.c:110] |
| 0x004 | 40 | `titleText` | 在 224 像素窗口中居中 |
| 0x02C | 400 | `bodyText[10][40]` | 屏幕显示八行；超过索引 7 的行会开启滚动指示器 [:346] |

`IsWonderNewsSameAsSaved` 比较全部 444 字节 [mystery_gift.c:140]（`--news-id N` 让新闻变为新）。新闻与卡片互不置换。

- `build_wonder_news_app_data` 宣告活动 22 [src/data/union_room.h:406]。
- 主机回复 `MG_LINKID_RESPONSE`（ident 19）：`FALSE` 已保存，`TRUE` 已持有 [mystery_gift_client.c:210; mystery_gift_scripts.c:126]。
- 来自好友的新闻会在 `ITEM_RAZZ_BERRY` 到 `ITEM_NOMEL_BERRY` 之间随机一种树果，由 `CeruleanCity_House4` 的男子赠送，最多五颗，之后需 500 步 [mystery_gift_menu.c:1367, wonder_news.c:21]。四颗树果的奖励需要关闭无线通信路径。

`--news` (`--news berry`, `--news-id N`)。消息顺序（约 18 秒）：

    ident 16  sClientScript_SendGameData
    ident 17  MysteryGiftLinkGameData
    ident 16  sClientScript_SaveNews
    ident 23  MG_LINKID_NEWS - 444 字节分三块
    ident 19  MG_LINKID_RESPONSE - FALSE：主机已保存
    ident 16  sClientScript_NewsReceived
    ident 20  READY_END                              -> SVR_MSG_NEWS_SENT

## 问卷作为密码关卡

`SVR_CHECK_QUESTIONNAIRE` 对比四个宝可梦商店问卷词汇 [mystery_gift.c:422]；`mg_server.gate_on_questionnaire(script)` 在游戏数据前缀后插入它：

    bin/frlg_mg_host.py --gift ... --questionnaire species:55,FEELINGS/60,move:177,why

一个词可以是英文名、`species:N`、`move:N`、`GROUP/INDEX` 或原始 id。错误的短语会收到主机的 64 字节消息（`CLIENT_SCRIPT_DYNAMIC_ERROR`），且不发送任何内容。每个会话都会记录主机从 GameData 看到的主机四个词 [mystery_gift.c:361]：

    questionnaire: POKEMON/55  done [FEELINGS/60]  MOVE_1/177  why [MISC/37]

`EC_GROUP_POKEMON` 按物种索引，`EC_GROUP_MOVE_1` 按招式 id 索引；参见[法语简易聊天词汇表](frlg_rom_map.md#the-french-easy-chat-vocabulary)。

## 主机主动上报的自身信息

GameData 携带简易聊天档案与卡片统计 [mystery_gift.c:361]。`--game-data-log PATH`（`game_data_log.py`）将每个会话追加到 JSONL 账本，并打印自该主机上次以来的变化；`tools/frlg/game_data_read.py PATH` 读取它。计数器仅作为同一卡片标志 id 上的差值作为证据。

## 存档备份与恢复

神秘卡片、好友会话会将主机的整个 128 KiB 存档芯片复制到主机，或将 `.sav` 写入芯片并让游戏加载并保存它；不发送卡片。`asm/save-backup.s` 和 `asm/save-restore.s` 移植自 GB-Link Team 的 `cards/savebackup.s` 和 `cards/saverestore.s` (GPL-3.0)；主机端为 `pokeldn.frlg.gift.save_transfer`（`--save-backup FILE`、`--save-restore FILE`），应用端为 Your save 标签页（[Your saves](gui.md#your-saves)）。两者均在所有十二个卡带上运行（[存档备份与恢复](frlg_rom_map.md#save-backup-and-restore)）。

### 令牌编码

字节 `n < 0x80` 后跟 `n + 1` 个原文字节；`n >= 0x80` 后跟一个字节，重复 `n - 0x80 + 3` 次（连续 3 到 130，原文最多 128）。

### 备份

客户端脚本重复 `CLI_LOAD_TOSS_RESPONSE, CLI_RUN_BUFFER_SCRIPT, CLI_SEND_LOADED`，每个脚本最多 32 次。每轮发送最多 1 KiB 令牌，对应至多 8 KiB 芯片数据，绝不跨越 64 KiB bank 边界；芯片偏移为 `client->param = 0x5A << 24 | offset` [mystery_gift_client.c:276]，不带 `0x5A` 的 `param` 从 `first` 开始。

| 载荷字 | 偏移 | 值 |
|---|---|---|
| `first` | `0x004` | 第一轮开始的芯片偏移 |
| `send_queue` | `0x008` | `&gRfu.sendQueue.count` |

一轮在一帧内将 `0x800` 字节暂存到 `gDecompressionBuffer + 0x800`，压缩到 `+ 0x400`，并设置 `link.sendBuffer`（`param + 0x3C`）和 `link.sendSize`（`param + 0x34`）。等待 `gRfu.sendQueue.count` 变零。会话在 `CLI_MSG_BUFFER_FAILURE` 附带消息结束，因此主机不保存 [mystery_gift_menu.c:1379]。中断的备份可按游戏代码与训练家 id 恢复。

### 恢复

1. 第一条消息为 636 字节镜像；`install` 将其复制到 `gDecompressionBuffer + 0x400`，并回复 28 个扇区的 12 字节尾部（id、校验和、签名、位于 `+0xFF4` 的计数器），随后是游戏的 `gSaveCounter`。
2. 主机按 `GetSaveValidStatus` 的方式找到最新的完整扇区，将文件副本写入另一扇区，计数器为 `newest + 1`，再按文件内容写入扇区 28 到 31。
3. 先擦除目标扇区的 id-0 扇区，最后写入新的 id 0，这样芯片自身的副本会一直加载，直到新副面完整。
4. 后续消息以 `b RESIDENT + 4`（`0xEA0000FF`）开头，随后是操作码。`OP_DATA` (1) 携带扇区、写入标志、u16 偏移、u16 令牌长度与令牌，写入 4 KiB 缓冲区；扇区的最后一条消息用 `swi 0x48` 写入并校验，不匹配则置失败掩码位。一个客户端脚本最多承载 62 条数据消息、若干扇区，主机在脚本结束时一次性上报累积失败掩码。新的 id 0 单独开启一批，因此仅在其扇区其余部分读回完整后才发送。
5. `OP_FINISH` (2) 若无失败则调用 `LoadGameSave(SAVE_NORMAL)` [save.c:803]。`SAVE_STATUS_OK` 时会话以 `CLI_MSG_BUFFER_SUCCESS` 结束，主机保存加载后的游戏；否则以 `CLI_MSG_BUFFER_FAILURE` 结束，旧存档保留。

| 载荷字 | 偏移 | 值 |
|---|---|---|
| `b install` | `0x000` | 第一条消息的入口 |
| `b entry` | `0x004` | 后续每条消息的入口，位于 `gDecompressionBuffer + 0x404` |
| `load_game_save` | `0x008` | `LoadGameSave \| 1` |

主机拒绝加载副本不完整或布局不同的存档：日版 SaveBlock1 短 40 字节，从训练家自有宝可梦的语言字节（`+0x12`）读取。

`tests/test_save_transfer.py` 覆盖备份、续传、恢复与中断恢复，对脚本化主机验证。实机上，备份在法版与英版火红可用，恢复在英版火红可用（含法版存档）。主机下一次保存与文件在扇区 1 到 7 不同，这些扇区承载 `LoadGameSave` 重新生成的加密密钥。

## 编写礼物

`pokeldn.frlg.gift.gift_composer` 从 `WonderGift` 定义构建卡片与投递脚本：

```python
MEWTWO_GIFT = WonderGift(
    slug="mewtwo-encounter",
    card=WonderCardSpec(icon_species=150, title="MYSTERIOUS ENCOUNTER",
                        body=("Visit the deliveryman.",), default_flag_id=1008),
    intro_message="A powerful presence is waiting!",
    event=GiftSpec(shareable="once"),          # 或 StampRallySpec(...)
    delivery=DeliveryPlan(delivery=(
        DeliveryStage(Message("Take this."), GiveItem(1)),  # Master Ball
        DeliveryStage(ShowSprite(0, RelativeToPlayer(dx=1)), BattleLegendary(150, level=70)),
    )),
    completed_message="That mysterious encounter is over.",
)
```

编译器会为每个完成的阶段设置检查点。对可能失败的奖励，例如一只宝可梦和一件道具，
请使用单独的阶段。这样队伍或背包已满时可以停止投递，而不会
重复发放奖励。带条件的阶段可以被跳过。

### 宿命相遇标记

`GivePokemon(..., fateful_encounter=True)`（及 `GiveEgg`）发出 `setmonmodernfatefulencounter`（`0xCD`）与 `setmonmetlocation`（`0xD2`，0xFF）[data/mystery_event_msg.s:71]。首条指令不检查索引越界 [scrcmd.c:2239]；索引为赠送前的队伍人数，队伍满时跳转到失败标签。摘要行仅来自遇见地点 [pokemon_summary_screen.c:2665, 2799]；`modernFatefulEncounter` 为 Misc+0x08 的第 31 位 [include/pokemon.h:40-82]。

### `initramscript` 在编译器中

`gift_composer.build_bound_script(actions)` 与 `build_mevent_npc_script(actions=...)` 将动作编译为 `initramscript` 绑定的野外脚本。它没有阶段游标且整体重跑，因此一次性效果需要自带 `SetVar` 或条件。

### 注册与验证

```python
from pokeldn.frlg.gift.gift_registry import GIFT_REGISTRY
GIFT_REGISTRY.register_definition(MEWTWO_GIFT)
```


## 静态工具

```bash
./.venv/bin/python -m pokeldn.frlg.gift.gift_to_bin --gift beast-cutscene --flag-id 1005 --out-dir exported-gift
./.venv/bin/python -m pokeldn.frlg.save.save_inject game.sav --gift beast-cutscene --flag-id 1005
```

`gift_to_bin` 输出 336 字节神秘卡片与 1004 字节 RAM 脚本，供 `pokemon-gen3-mysterygift-tool` 使用。`save_inject` 将两者写入活动扇区，修正卡片、RAM 脚本与扇区校验和，并保存为 `<save>.gift.sav`（`--in-place` 覆盖；`--make-artifact` 在 `artifacts/` 下生成 `.ram.lst` 清单）。

## 封闭路径

### 无线通信

无线路径在 RFU 序列号关卡处被拦截：

| | 好友 | 无线通信 |
|---|---|---|
| 监听器 | `Task_ListenForCompatiblePartners` [union_room.c:3757] | `Task_ListenForWonderDistributor` [union_room.c:3799] |
| 接受的 RFU 序列号 | `{0x0002, 0x7F7D}` | `== 0x7F7D` only [link_rfu_3.c:920] |
| 选择方式 | 玩家从列表中选择 | 自动连接 |
| 可从 Switch 到达 | 是 | 否 |

`Task_CardOrNewsOverWireless` [union_room.c:2415] 仅在候选 0 的 `serialNo` 为 `0x7F7D` 时保留它，随后检查生成状态、`hasCard` 位（失败时 SE_BOO）并重新连接。Switch 桥报告 `0x0002`，且广播包无序列号字段；`svc_47` [sloopsvc.c:34] 接收 24 字节且无序列号。原生广播包：

```
50 10 | c1 cc bf bf c8 ff 00 00 | 65 ac | 00 00 00 00 | 84 15 | 00 00 00 00 00 00
TID   | uname                   | parent| 未解释       | search| 未解释
```

`record[16:18]` 处的搜索字为
`activity:7 | bit7 | version:3 | language:3 | hasCard?:1 | startedActivity:1`。

未尝试的广播包变体（场景 ID、应用版本、每个空闲偏移填 `0x7F7D`、activity、`hasCard`、bit 7）均未能从无线路径引出认证。未测试：`local_communication_id`、场景暴力枚举、组合尝试。

### e-Reader 本身

训练家塔 e-Reader 卡组通过 GBA 串口链路使用 `LINKTYPE_EREADER_FRLG`（`ereader_screen.c`），而非无线适配器。

### 极光票与神秘票

Switch 版在首次进入殿堂时 [post_battle_event_funcs.c:52, `REVISION >= 0xA`] 同时授予两张票及其 `FLAG_RECEIVED_*` 标志，因此之后收到票卡片无任何效果。卡片的 `iconSpecies` 若非 `SPECIES_NONE` 会绘制图标；超出 `SPECIES_UNOWN_B - 1` 则绘制问号 [mystery_gift_show_card.c:466, pokemon_icon.c:1102]。旧海图仅限绿宝石 [mystery_gift.c:30]。

## 陷阱

- `charmap.encode` 会丢弃未知字符（含换行）。换行符为 0xFE；`mg_server` 拒绝第三行或宽度超过 31 字符的行 [strings.c:1291]（窗口 28 格 × 4 行，[mystery_gift_menu.c:97,524]）。
- 新载荷会进入 `buffer_script.py` 的 `DUMP_SCRIPTS` 与 `DECODED_SCRIPTS` 以及启动器的 `--dump-file` 行。
