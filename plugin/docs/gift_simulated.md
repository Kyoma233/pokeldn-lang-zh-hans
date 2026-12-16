---
title: Simulated Mystery Gifts
---

# 模拟神秘礼物

模拟神秘礼物将官方赠送宝可梦带入无需通过本地无线接收神秘礼物卡片的游戏中：游戏的交换主机以接收过礼物的训练家身份提供一份全新的合法副本，主机玩家则交换回一只宝可梦，该宝可梦会进入「已接收」。指定接收者的礼物会为主机自己的存档制作（[为接收玩家制作](#made-for-the-receiving-player)）。

桌面版的**神秘礼物 - 模拟**工具使用各游戏的本地交换主机。

## 礼物

礼物列表来自内置的 PKHeX 分发表。更新 PKHeX 可能会改变该列表。

工具按设置训练家接收礼物的方式列出每个礼物（PKHeX 的 `ConvertToPKM`）：卡片固定的原训练家和语言，否则为 Your OT，附带等级、太晶属性、异色、携带道具和开启日期（[神秘礼物 - 模拟](gui.md#mystery-gift---simulated)）。从未以设置训练家语言进入存档的 Your OT 卡片会被标记为非法。

### 卡片到达的存档

Your OT 副本将接收存档作为其原训练家，因此必须是该卡片到达过的存档。`gift_event` 回复 `refused` 并附带原因，允许时为空（`services/pkhex/Program.cs`）：

- 语言：副本使用存档的语言。卡片固定其他语言时，由 PKHeX 的 `CanHaveLanguage` 决定（`InTrainerLanguage`）。
- 版本：在 `\"only_version\"` 下，卡片拒绝其从未到达的版本（`ReachedVersion`）。HOME 的卡片（9000 起）到达过任一版本；另一张固定产地的卡片仅到达该版本；否则由 `RestrictVersion`（去吧！皮卡丘／去吧！伊布的 `IRestrictVersion`）决定。

自带训练家的卡片永不被拒绝：其副本视为交换来的宝可梦。在 PKHeX.Core 26.12.2 中，唯一被拒绝的 Your OT 卡片是去吧！皮卡丘／去吧！伊布的美录坦和美录梅塔（1501、1502），仅在简体中文下合法（`WB7.IsMainlandChinaGift`）。

### HOME 的礼物

PKHeX 的 HOME 卡片重建 HOME 分发的内容：

| 原训练家 | 图库 | 卡片 | 为接收玩家制作 |
|---|---|---|---|
| HOME | "Simulated HOME" | 去吧！皮卡丘／去吧！伊布的美录坦 (9028)、玛纳霏 (9026)、爱纽萝 (9027)、美洛耶塔 (9024)、波尔凯尼恩 (9034) | 否：按原样赠送 |
| 接收训练家的 | "Simulated (Trainer)" | 木守宫、火稚鸡、水跃鱼 (9015 到 9017)；木木枭、火球鼠、海獭 (9018 到 9020) | 是 |
| 接收训练家的，带管理员 | "Simulated (Trainer)" | 尼亚奥哈、呆火鳄、夸夸誇 (9021 到 9023)；菊草叶、火稚鸡、小锯鳄 (9031 到 9033) | 否：随设置中的训练家赠送 |
| PJCS26，日文 | "Simulated PJCS26" | 朱／紫的烈咬陆鲨 (9035) | 否：按原样赠送 |

除去吧！皮卡丘／去吧！伊布外，HOME 礼物携带 HOME 追踪器，由 [HOME 追踪器设置](gui.md#the-home-tracker-setting)决定：`empty` 下为无（仅 PKHeX 报警，但被接受），`made` 下为已制作（宝可梦 HOME 会拒绝）。每个回复都会标注它（`home_tracker`）；列表以琥珀色勾勒此类礼物，主机继承该设置（`POKELDN_HOME_TRACKER`）。

两个 HOME 礼物需要在 `services/pkhex/Program.cs` 中修复：

- 去吧！皮卡丘／去吧！伊布的美录坦 (9028) 保留 HOME 的身高体重（`WB7.IsHeightWeightFixed`、`ResetSizes`）。
- 传说 Z-A 的菊草叶、火稚鸡、小锯鳄 (9031 到 9033) 获得 HOME 的个体值，三项完美其余为 20（`WA9.HomeBaseIV`、`SetHomeIVs`）。

### 相遇日期

PKHeX 持有分发窗口的礼物，其相遇日期落在该窗口内；其余礼物则标为今天。对于去吧！皮卡丘／去吧！伊布、剑／盾和晶灿钻石／明亮珍珠，`services/pkhex/GiftDates.cs` 会把这类礼物标成其分发开始的那一天，数据来自 Serebii 的活动页（[2018](https://www.serebii.net/events/2018.shtml)、[2019](https://www.serebii.net/events/2019.shtml)、[2020](https://www.serebii.net/events/2020.shtml)、[2021](https://www.serebii.net/events/2021.shtml)、[2022](https://www.serebii.net/events/2022.shtml)、[2024](https://www.serebii.net/events/2024.shtml)、[2025](https://www.serebii.net/events/2025.shtml)、[序列号](https://www.serebii.net/swordshield/serialcode.shtml)），按种类、等级和卡片训练家 ID 匹配。页面说法不一致时，表取能对上的那一天：

| 礼物 | 页面 | 表 |
|---|---|---|
| 搭档帽子皮卡丘 (1633) | 2020 年 9 月 23 日与 29 日 | 9 月 29 日 |
| 超极巨化卡比兽 (107)，Jump Festa | 2019 年 11 月 21 日与 12 月 21 日 | 12 月 21 日 |
| 超极巨化巨炭山与拉普拉斯 (115、116)，World Hobby Fair | 2019 年 12 月 21 日与 2020 年 1 月 19 日 | 1 月 19 日 |
| 帝牙卢卡与帕路奇亚 (144) | 2022 年 8 月 25 日与 26 日 | 8 月 26 日 |

神秘礼物 - 模拟（`gift_event`）和连接交换的宝可梦制作器（`make`）在遭遇为 `MysteryGift` 时都会套用同一套日期。去吧！皮卡丘／去吧！伊布与剑／盾中的梦幻 (2001) 来自精灵球 Plus，不是有日期的分发，因此保留今天。经本地无线领取的卡片则改用控制台的日期（参见[卡片的日期](swsh_gift.md#the-cards-date)）。

## 交换提供的副本

`gift_event` 为设置训练家在游戏的每个版本上制作全新副本，直到某个合法。制作出的非法副本会获得管理员 POKELDN。招式从不重新适配，被拒绝的 PID 每版本最多重新生成八次。主机再次将副本作为赠送物检查；每次运行新 PID 会在卡片生成 PID 和加密常量的地方给出新的 PID 和加密常量。每个礼物在任一 HOME 追踪器设置下均能通过（`tests/test_pokemon_service.py`）。

主机接收：

- 卡片固定的原训练家和语言；
- 否则以主机自己的存档作为原训练家（[为接收玩家制作](#made-for-the-receiving-player)），或关闭该项时使用设置训练家；
- 无论卡片还是设置训练家，主机玩家均作为管理员。

## 为接收方制作

`--for-receiver`（应用中默认开启）会在交换过程中为主机自身的存档制作一份「你是 OT」的礼物。自带训练家的礼物按原样制作。仅凭处理者（`handled`：HOME 的尼亚奥哈、呆火鳄、夸克海豚、菊草叶、火稚鸡、小锯鳄）合法的礼物，会改用设置中的训练家，因为接收自己 OT 的存档会清除处理者，随后 PKHeX 会拒绝该数据（见[交换会重写什么](sv.md#what-a-trade-rewrites)）。应用将每份礼物作为 `--gift-event KEY`（`command._args`）传递。

### 存档归属

由接收方存档捕获的提供会带有其自身的训练家信息。
如果该提供来自另一个存档，启动器的会话身份会提供它能提供的信息。

晶灿钻石／明亮珍珠的会话从不标记性别（见[模型](bdsp_protocol.md#the-model)）；提议的宝可梦会标记，作为原始训练家或作为游戏在每次接收宝可梦时写入的处理者（见[主机对接收宝可梦的处理](bdsp_trade.md#what-the-console-does-to-a-received-pokemon)）。会话缺失的字段，若提议宝可梦的原始训练家（处理者 0）或处理者（处理者 1）与会话的名称和 ID 对匹配，则取自该宝可梦；否则取自设置。日志会记录每个此类字段（`[gift] the console's Pokemon ... cannot name the save`）。传说 阿尔宙斯和传说 Z-A 只有一个版本。后续交换中提议的捕获宝可梦优先于会话，副本会被重新制作。

`gift_event` 仅在存档的版本上制作卡片（`"only_version"`），并拒绝无此类存档接收的卡片（见[卡片到达的存档](#saves-a-card-reached)）。HOME 的草苗龟、火球鼠、波加曼属于晶灿钻石。

### 交换

交换按在线模式运行（见[在线](online.md)）：

1. 主机先提议。
2. 若宝可梦和会话均未标记存档，礼物将使用设置中的训练家；主机记录原因并弹出提示（见[弹窗](gui.md#pop-ups)），每种原因仅提示一次。
3. `gift_event` 为存档制作卡片，随后在工作线程中，副本通过主机的提议检查（`pokemon.prepare_offer`，在 HOME 追踪设置下）及其加载器。
4. 副本在主机提议后上场，并保留至交换结束。
5. 主机在主机确认后确认。

| 游戏 | 加载器 | 检查内容 |
|---|---|---|
| 去吧！皮卡丘／去吧！伊布 | `lgpe_host.boxed` | 校验和与完整性字均有效的加密 232 字节箱子结构 |
| 晶灿钻石／明亮珍珠 | `bdsp.pokemon.build_from` | 加密的 PB8 |
| 传说 阿尔宙斯 | 交换箱子的 `box_offer` | 其编辑，随后 PKHeX 对加密记录的检查（`pokemon.validate`） |
| 朱／紫 | `trade.load_offer` | 交换消息携带的 348 字节正文 |
| 传说 Z-A | `za_host.gift_offer` | 可解密的 354 字节提议；礼物绝不作为坏蛋发送 |

PKHeX 无法制作或未通过检查的副本，将按应用制作的原样发送；日志（`[gift] could not be made ...`）和弹窗会标明存档和阶段（`for_receiver.maker`）：

| 位置 | 原因显示为 |
|---|---|
| 卡片 | 存档无法接收该卡片：卡片 1502 仅在简体中文下赠送，从未赠送给英文存档 |
| PKHeX | PKHeX 从卡片 ... 制作出非法 ...：其检查的发现 |
| 提议检查 | 副本未通过主机的提议检查：... |
| 加载器 | 主机无法发送副本：... |

朱／紫、传说 阿尔宙斯和传说 Z-A 每台主机保留一个 `ReceiverGift`；去吧！皮卡丘／去吧！伊布和晶灿钻石／明亮珍珠一台主机对应一台主机。同一席位的后续交换在前一次完成后立即制作；最后一份礼物服务于之后的所有交换。

在所有五款游戏的零售主机上，礼物均以存档自身的训练家身份到达，无论主机提议的是捕获还是交换来的宝可梦。交换回主机的礼物以处理者 0 到达，视为存档自身的捕获（见[交换会重写什么](sv.md#what-a-trade-rewrites))。

## 其他游戏

火红／叶绿通过自身的神秘礼物接收活动宝可梦（见[活动宝可梦](frlg_gift.md#event-pokemon)）。剑／盾通过本地无线接收真实卡片（见[官方活动卡片](swsh_gift.md#official-event-cards)）。
