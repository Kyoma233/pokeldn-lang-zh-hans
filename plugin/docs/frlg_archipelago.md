---
title: Archipelago Multiworld
parent: FireRed and LeafGreen
nav_order: 9
---

# 火红／叶绿 Archipelago 多世界

`pokeldn` 通过游戏原生的 RFU/LDN 无线层，把运行火红或叶绿（12 个地区版本中的任意一个）的 Switch 桥接到 Archipelago MultiServer。通过神秘礼物安装的常驻模组在地图上驱动 RFU 客户端，而 `bin/frlg_ap_host.py` 充当 RFU/LDN leader（`PKAP`）和 WebSocket 客户端。

## 组件

| 组件 | 路径 | 作用 |
|---|---|---|
| 常驻模组 | `examples/mods/archipelago/mod.c`, `pokeldn/frlg/data/mods/archipelago.pokemod` | 在主机上运行（3 个 ROM 块，13 个选项）；扫描 `PKAP`，同步 120 个检查点，发放道具／治疗／陷阱／DeathLink，并提供可选的 AP 便利优化与带种子的随机化 |
| 目录与线路协议 | `pokeldn/frlg/archipelago/catalog.py`, `protocol.py` | 共享的 120 个地点／63 个道具目录（`BASE_ID = 0x46520000`）以及 14 字节 UNI 数据包封装 |
| WebSocket 客户端与模拟 | `pokeldn/frlg/archipelago/ws_client.py` | 后台 `asyncio` Archipelago MultiServer 客户端，以及进程内的 `MockAPServer` |
| RFU/LDN 桥接、命令行与追踪器 | `pokeldn/frlg/archipelago/bridge.py`, `tracker.py`, `bin/frlg_ap_host.py` | 把 `HostSession`（`RFULeader(skip_parent_ni=True)`）桥接到 WebSocket 客户端，提供交互式终端命令，以及可选的 `--web-port` 实时 HTTP 追踪器 |
| 追踪器页面 | `pokeldn/frlg/archipelago/web/`, `scripts/gen_tracker_font.py` | 以整数倍缩放绘制的像素风城镇地图、训练家卡、背包和无线画面：`art.js` 保存全部图片，脚本绘制 `pixel.woff2` |
| APWorld | `pokeldn/frlg/archipelago/apworld/pokeldn_frlg/` | 独立的 `pokeldn_frlg.apworld`（`Pokemon FRLG (pokeldn)`） |

## 主机内存映射

- **持久状态（`SaveBlock2 + 0xE00`，48 字节）**：全部 12 种卡带上未使用的 `filler_B20`。
  保存魔数 `"PAP1"`（`0x31504150`）、`seed_hash`、`recv_idx`、`death_seq`、`my_death_seq`、
  `item_checks`、`hidden_checks`、`goal_sent`，以及 256 位的地点位掩码 `checked[32]`。
- **RFU 缓冲区（`0x0203FC80..0x0203FCFF`，EWRAM 顶部）**：70 字节的 parent UNI 接收缓冲区
  （`rx`）、14 字节的 child UNI 发送缓冲区（`tx`），以及 30 字节的 FRLG 字符映射通知标签
  （`label` + `label_mask`）。

## RFU 连接与线路协议

常驻模组使用卡带的 `rfu_LMAN` 协议栈（`swi 0x40` 打开适配器电源，`TYPE_UNI = 0x10`，
在 MSC 回调中调用 `rfu_LMAN_REQ_sendData`，对槽位 0 调用 `rfu_UNI_readySendData(0)`）。UNI 接收
缓冲区在 `RFU_CONNECT` 期间、`CHILD_NI` 结束之前就绪，因此主机发出的第一个 parent UNI 帧
不会触发 `ERR_RECV_BUFF_OVER`（`0x701`）。主机运行 `RFULeader(skip_parent_ni=True)`。

每一帧携带一个 14 字节的 child UNI 槽位（`magic = 0xA901`）和一个 14 字节的 parent Row 0 槽位
（`magic = 0xA902`）：

| 方向 | cmd | 名称 | 载荷 |
|---|---|---|---|
| Child -> Host | `0x01` | `C_HELLO` | `seed_hash(u32)`, `recv_idx(u16)`, `flags(u8)`, `death_seq(u8)` |
| Child -> Host | `0x02` | `C_CHECK_PAGE` | `page(u8: 0..3)`，`checked[32]` 的 8 字节切片（64 位） |
| Child -> Host | `0x03` | `C_ACK_ITEM` | 应用道具后的 `recv_idx(u16)` |
| Child -> Host | `0x04` | `C_DEATH` | 全灭时的 `my_death_seq(u8)` |
| Child -> Host | `0x05` | `C_GOAL` | 目标已完成 |
| Child -> Host | `0x06` | `C_TELEMETRY` | `map_section(u8)`, `party_count(u8)`, `badges_mask(u8)`, `dex_caught(u8)`, `money(u32)`, `toast_seq(u8)` |
| Host -> Child | `0x00` | `H_STATUS` | `flags(u8)`（位 0 表示 AP 在线，位 1-2 表示目标模式，位 3 表示目标完成），`total_recv(u16)`, `total_checked(u16)`, `death_seq(u8)`, `seed_hash_lo(u16)` |
| Host -> Child | `0x01` | `H_GIVE_ITEM` | `wire_kind(u8)`, `index(u16)`, `pad(u8)`, `wire_id(u16)`, `wire_param(u16)` |
| Host -> Child | `0x02` | `H_ITEM_TEXT` | `chunk(u8: 0..2)`，FRLG 字符映射标签的 10 字节（共 30 字节） |
| Host -> Child | `0x03` | `H_DEATH_LINK` | `death_seq(u8)` |
| Host -> Child | `0x04` | `H_TOAST` | `toast_seq(u8)` 将 30 字节的 `H_ITEM_TEXT` 标签显示为游戏内通知 |

发放是至多一次且幂等的：主机针对 `console_recv_idx` 循环发送 3 个标签分块和 `H_GIVE_ITEM`，
直到主机上的游戏应用该道具、递增 `ApSave.recv_idx`，并通过 `C_ACK_ITEM` 或 `C_HELLO` 报告
`recv_idx + 1`。

## 地点、道具与目标

- **120 个地点**（`ap_id = 0x46520000 + bit`）：8 个徽章（`0..7`）、8 个剧情里程碑（`8..15`）、
  8 个图鉴捕获里程碑（`16..20`、`112..114`）、6 个固定头目／传说检查点（`21..26`）、
  5 个秘传学习器 NPC（`27..31`）、32 个地图上的道具球（`32..63`）、10 个关键 NPC 礼物（`64..73`）、8 个道馆馆主
  招式学习器礼物（`74..81`）、14 个额外的关都 NPC／固定检查点（`82..95`）、16 个隐藏道具（`96..111`），以及
  5 个七之岛／通关后检查点（`115..119`）。全部事件标志 ID 均已根据
  `pokefirered/include/constants/flags.h` 核对。
- **道具种类**：`KIND_BAG_ITEM (1)`、`KIND_BADGE (2)`、`KIND_MONEY (3)`、`KIND_POKEMON (4)`、
  `KIND_TRAP (5)`（中毒、麻痹、火箭队罚款、灼伤、睡眠、冰冻）、`KIND_KEY_FLAG (6)`
  （跑步鞋、全国图鉴、神秘船票、极光船票）、`KIND_HEAL (7)`（全队回复）。
- **目标**：`0` 冠军（名人堂 `0x82C`）、`1` 八枚徽章（`0x820..0x827`）、`2` 图鉴捕获 50
  种、`3` 击败超梦（`0x2BC`）。

## 用法

通过神秘礼物安装模组（神秘礼物 → 神秘卡片 → 朋友）：

```bash
# Retail Switch over ESP32:
POKELDN_RADIO=esp32:auto ./.venv/bin/python -u bin/frlg_mg_host.py \
    --live --keys prod.keys --mod pokeldn/frlg/data/mods/archipelago.pokemod

# Patched Switch emulator over LAN:
./.venv/bin/python -u bin/frlg_mg_host.py --over-ip auto --mod pokeldn/frlg/data/mods/archipelago.pokemod
```

运行 Archipelago 桥接：

```bash
# Local emulator + built-in MockAPServer + live browser tracker:
./.venv/bin/python -u bin/frlg_ap_host.py --over-ip auto --mock-server --web-port 8765

# Retail Switch + Archipelago server:
POKELDN_RADIO=esp32:auto ./.venv/bin/python -u bin/frlg_ap_host.py \
    --live --keys prod.keys --server archipelago.gg:38281 --slot Red
```

生成玩家 YAML 或 `.apworld`：

```bash
./.venv/bin/python bin/frlg_ap_host.py --write-yaml Red.yaml --slot Red --goal champion
./.venv/bin/python bin/frlg_ap_host.py --build-apworld pokeldn_frlg.apworld
```

桥接运行期间的交互式终端命令：`/status`、`/goal`、`/items`、`/checks`、
`/missing`、`/give <item>`、`/toast <msg>`、`/death [cause]`、`/help`，或任意 Archipelago 聊天／
`!hint <item>` 行。
