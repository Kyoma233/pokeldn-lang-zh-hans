---
title: Mystery Gift files
---

# 神秘礼物文件

`.pokegift` 文件存储完整的 Mystery Gift 分发数据，用于 FireRed/LeafGreen 或 Sword/Shield，或 FRLG ARM 控制台载荷，包含目标游戏和本地记录。

## Desktop app

游戏的神秘礼物页面有带搜索和分组的现成**礼物**、剑／盾上的**官方活动**、用于表单的**创建**，以及**我的礼物**。保留到我的礼物、添加文件或拖入的文件会把礼物放入 `Documents/pokeldn/Gifts`。游戏增强和改动位于[模组](frlg_mods.md)页面的“调整”下。

你的存档中的“读取”提供 Trainer ID（TID）和 Secret ID（SID）、训练师详情和游玩时间，以及最后保存的队伍的性格、IV 和 EV，同时保持存档完整（[Reading the save](frlg_rom.md#reading-the-save)）。

`.wc3` 和 `.wc8` 文件即使以 `{` 开头也作为二进制读取。自定义副本将预设复制到表单中，当表单可以表达时：所有 Sword/Shield 预设，以及仅由无条件表单步骤组成的 FRLG 卡片。

控制台代码需要 `arm-none-eabi-as`（PATH、Homebrew 或 Arm 的 Windows 文件夹），或预构建的 `.bin`：

| system | command |
|---|---|
| macOS | `brew install arm-none-eabi-binutils` |
| Fedora | `sudo dnf install arm-none-eabi-binutils-cs` |
| Debian, Ubuntu and derivatives | `sudo apt install binutils-arm-none-eabi` |
| Windows | `winget install Arm.ArmGnuToolchain` |

检查离线运行在模拟控制台上运行代码（`pokeldn/frlg/rom/custom_code.py`），如 Start 和 save 所做的，拒绝故障或从不返回 1 的代码。

Sword/Shield 表单构建 Pokemon（Gigantamax 可选）、蛋、最多六种物品、服装（[Clothing](swsh_gift.md#clothing)、每性别六件）、Battle Points 或金钱，布局为 [record a retail Sword redeemed](swsh_gift.md#a-card-delivered-to-a-retail-console)。

保存礼物文件写入包含所有卡带变体的 `.pokegift`，不需要板或密钥。控制台的游戏代码选择变体；文件中缺少的卡带在发送前被拒绝。

## Command line

两个礼物启动器都接受 `--gift-file FILE`；在 Sword/Shield 上 `--record` 是别名。`--export-gift FILE` 保存选定的礼物并在使用广播之前退出。

```bash
./.venv/bin/python bin/frlg_mg_host.py --gift celebi --export-gift celebi.pokegift
./.venv/bin/python bin/frlg_mg_host.py --news berry --export-gift news.pokegift
./.venv/bin/python bin/swsh_gift_host.py --species 25 --level 25 --export-gift pikachu.pokegift
./.venv/bin/python -m pokeldn.gifts inspect celebi.pokegift
```

FRLG 礼物文件定义卡标志 ID、脚本、问卷和拒绝消息一起。Payload 覆盖如 `--flag-id`、`--questionnaire` 和 `--hunt-*` 与其一起被拒绝；广播、训练师和卡带选择选项仍然适用。

### Console code

内置载荷导出其响应设置：

```bash
./.venv/bin/python bin/frlg_mg_host.py --buffer-script save-dump --dump-size 64 \
  --export-gift save-dump.pokegift
```

原始 ARM 代码与显式卡带目标一起打包：

```bash
arm-none-eabi-as -march=armv4t -mcpu=arm7tdmi -o payload.o payload.s
arm-none-eabi-objcopy -O binary -j .text payload.o payload.bin
./.venv/bin/python -m pokeldn.gifts import --game frlg --code payload.bin \
  --build BPRF --name "Custom payload" --expect 66 -o custom.pokegift
```

最小的 `payload.s` 写入 66 到响应参数并在一次调用中完成：

```asm
.syntax unified
.arm
.text
.global _start
_start:
    mov r3, #66
    str r3, [r0]
    mov r0, #1
    bx lr
```

代码是位置无关的 ARMv4T，字对齐，最多 1024 字节，每次调用一次，参数为 `r0 = &param`, `r1 = gSaveBlock2Ptr`, `r2 = gSaveBlock1Ptr`，直到返回 1（[Console code](frlg_rom.md)）。没有 `--expect` 接受任何答案；字节缓冲响应需要 `--dump-size N`。

接收者在 FRLG Mystery Gift 工具中打开文件或传递 `--gift-file`；`--dump-file PATH` 选择返回转储的位置。打包仅检查结构和大小：在实时运行前用 `buffer_script.emulate_repeating` 运行新载荷。

### Native formats

转换器导入 WC8、FRLG `.wc3` 和 `pokemon-gen3-mysterygift-tool` 的卡/脚本对；`.wc3` 和 `.wc8` 也可以直接打开。

FRLG 脚本没有绝对地址（仅 `vgoto`/`vmessage` 相对于 `setvaddress` [scrcmd.c:171]，物品通过 `callstd`）服务于其布局的所有卡带。一个有 `goto`、`call`、`message`、`callnative` 或其他绝对指针的脚本需要 `--build`，直接打开时被拒绝。

```bash
./.venv/bin/python -m pokeldn.gifts import --game swsh --record event.wc8 -o event.pokegift
./.venv/bin/python -m pokeldn.gifts import --game frlg --wc3 "FL - Item AuroraTicket (FRE).wc3" -o aurora.pokegift
./.venv/bin/python -m pokeldn.gifts import --game frlg --card WonderCard.bin \
  --script Script.bin --name "Event gift" -o event.pokegift
./.venv/bin/python -m pokeldn.gifts export celebi.pokegift --build BPRF --out-dir native-gift
./.venv/bin/python -m pokeldn.gifts export celebi.pokegift --wc3 --build BPRJ --out-dir native-gift
./.venv/bin/python bin/frlg_mg_host.py --gift celebi --console-build BPRJ --export-gift celebi.wc3
```

保存到 `.wc3` 或 `.wc8` 路径写入本地文件。`.wc3` 保存一个卡带；不同变体需要 `--build`。其元数据除了图标外均为零，图标重复卡片的。每个接受的国际画廊文件都以相同卡片、脚本和图标字节往返。

国际 `.wc3` 是 1420 字节（`0x58C`）：

| offset | size | content |
| --- | --- | --- |
| `0x000` | 336 | CRC16 of the card, 2 pad bytes, the 332-byte `struct WonderCard` |
| `0x150` | 80 | save-side card metadata; not read |
| `0x1A0` | 1004 | CRC16, 2 pad bytes, `struct RamScriptData` (magic 51, map group, map number, object id, 995-byte script), 1 pad byte |

画廊文件的脚本 CRC 覆盖 1000 字节；游戏的覆盖 999 [script.c:488]；导入接受任一。`--icon N`（应用中的 Card icon）设置 `iconSpecies`（卡片偏移 2），0 到 411；0 不绘制 [mystery_gift_show_card.c:466]。

日文 `.wc3` 文件是 1252 字节（`0x4E4`）：卡结构是 164 字节，其 CRC 包装是 168 字节，元数据从 `0x0A8` 开始，1004 字节的 RAM 脚本结构从 `0x0F8` 开始。日文文件服务于 `BPRJ` 和 `BPGJ`，国际文件服务于十种拉丁卡带。1000 到 1019 之外的标志 ID 被拒绝 [mystery_gift.c:241]。

本地对（卡加 1004 字节脚本）不能携带邮票、拜访训练师、Mystery Event 脚本、问卷门或 Wonder News；导出拒绝它们。导入检查两个 CRC。

## Version 2

用 `python -m pokeldn.gifts inspect FILE` 查看各个变体，
用 `python -m pokeldn.gifts export --help` 查看原生导出选项。
[编解码器](https://github.com/Decryptu/pokeldn/blob/main/pokeldn/gifts.py)
会校验该包。读取器仍接受版本 1。版本 2 增加了 FRLG 控制台代码。
组件哈希只能检测损坏。
