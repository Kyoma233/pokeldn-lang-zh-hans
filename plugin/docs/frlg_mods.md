---
title: Mods
parent: FireRed and LeafGreen
nav_order: 3
---
# 模组

模组是在 Switch 上的火红或叶绿中运行的程序。应用的**模组**页面会发送
随应用附带的模组（DOOM、Linux、Kanto 3D、[游荡的宝可梦](frlg_gift.md#roaming-pokemon)、
[Minecraft](frlg_gift.md#minecraft)、Bad Apple!!、[便利优化](#quality-of-life)、[Nuzlocke](#nuzlocke)、
[随机化](#randomizer)、[Survivors](#survivors)、Kanto by Night、Pocket Nurse）以及任意 `.pokemod` 文件。插件扩展的是应用（[插件](plugins.md)）；模组在游戏中运行。

## 使用模组

1. 备份存档（你的存档），然后在游戏中存档。
2. 选择一个模组，若有选项则设置选项，然后点击“开始”。在主机上：神秘礼物，神秘卡片，朋友，然后选择 POKELDN。
3. 从它的页面所指的位置启动：真新镇的妈妈，或玩家家中的电脑、游戏机或电视（[电脑、游戏机和电视](frlg_gift.md#the-pc-the-game-console-and-the-tv)）。

模组写入的是正在运行的游戏副本，从不写入游戏文件，关闭游戏后即消失。软复位（A、B、START 和 SELECT）之后，原先开启的小型模组会自行恢复。被中断的传输会从已经写入的部分继续。要更改主机上某个模组的选项，再次发送它即可。

**添加模组**或拖入的 `.pokemod` 会把文件保存在 `Documents/pokeldn/Mods`。应用会显示制作者和内容，并在保留前询问。模组是其作者编写的代码：它可以更改存档。应用的检查能发现损坏或不安全的文件，但不能发现恶意意图。

**调整**是该页面的第二个标签页，存放游戏增强和小型游戏改动。

### 同时使用多个模组

主机上最多可以同时开启八个小型模组。一些较大的模组共用同一块内存：

| | 小型模组 | Linux | DOOM | Kanto 3D | 游荡的宝可梦 | Minecraft | Bad Apple!! |
|---|---|---|---|---|---|---|---|
| ROM 区块 | `0x718` 到 `0x7F7` | `0x800` 到 `0x9D9` | `0x9DA` 到 `0xBFF` | `0xF40` 到 `0xF6F` | `0xF80` 到 `0xF81` | `0xF90` 到 `0xFFF` | 从 `0xF40` 起 |

Kanto 3D、游荡的宝可梦和 Minecraft 都从垂直空白开始，一次只能有一个：最后发送的那个生效。前两个可以与小型模组一起使用，顺序不限。Minecraft 把世界存在小型模组的内存中（`0x0203F780`）：在 Minecraft 和小型模组之间请关闭游戏。

调整或增强会取代 Kanto 3D、游荡的宝可梦或 Minecraft。能与它们搭配的是该模组的一个选项，默认关闭：

| 模组 | 选项 |
|---|---|
| 游荡的宝可梦 | [异色连锁](frlg_gift.md#roaming-pokemon) |
| Kanto 3D、Minecraft | 无野生宝可梦 |

自制 ROM 占用 `0x718` 到 `0xBFF`，因此既不能与小型模组、Linux 一起使用，也不能与 DOOM 一起使用。菜单把脚本放在 `0x0203F768` 的神秘卡片会使用小型模组的内存，不能与它们一起使用。在小型模组之后发送的增强会让该模组停止，直到从它的启动位置再次开启。

## 便利优化

每项改动都有自己的开关。

| | |
|---|---|
| 随处奔跑 | 在获得跑步鞋之前也可以，室内也可以 |
| 无需学会秘传招式 | 背包中有对应的秘传学习器并且拥有对应徽章即可；飞翔和闪光在队伍菜单中 |
| 询问是否使用另一个除虫喷雾 | 一个用完且背包中还有时 |
| 中毒停在 1 HP | 在地图上 |
| 随处使用电脑盒子 | 在地图上按 R 或 L |
| 即时显示文本 | |
| 异色连锁 | 默认关闭。获胜加 1，捕获加 2；换成另一种类则重新开始，逃走则结束。该种类的异色概率随后从 1/1024 提高到 1/64（连锁 30）。按 L 显示连锁；若 L 会打开电脑，则改按 R。未知图腾除外 |
| 显示招式效果 | 显示在属性旁边；不考虑特性 |
| 能力变化与天气 | 在对战菜单中按 SELECT，每只宝可梦显示一次，天气显示一次 |
| 捕获也获得经验值 | 与获胜时得到的相同 |
| 经验值倍率 | x0.5 到 x4 |
| 全队获得经验值 | 未参战的成员获得一半或全部 |
| 招式学习器可以重复使用 | |
| 无需交换即可进化 | 升级进化；若交换进化需要携带道具，则携带该道具 |

## Nuzlocke

玩家拥有宝可梦后，它会询问“Start a NUZLOCKE?”。从那时起：

- 每个区域遇到的第一只野生宝可梦是那里唯一可以捕获的：对其他野生宝可梦，背包会拒绝使用精灵球。
  已经捕获过的家族和异色宝可梦不计入，除非关闭相应选项。礼物、交换和一次性对战始终不受限制。
- 倒下的宝可梦在对战后会被移到最后一个有空位的盒子，盒子名为 GRAVES。任何活力碎片都不能让它复活，
  从该盒子取出的宝可梦也会回到那里。
- 捕获的宝可梦会获得昵称，不再询问。
- 全部倒下时，这一轮结束。
- 在地图上按 L 可以查看该区域是否还有它的宝可梦、损失了多少只，以及等级上限。

等级上限（默认关闭）会在下一任道馆馆主、然后是四天王的最高等级处停止获得经验值。固定对战模式（默认关闭）会让游戏的选项保持为“固定”。

这一轮记录在存档中：SaveBlock1 的 `0x3A94` 处 24 字节，以及 `0x35E0` 处每个已捕获物种的一位，这些位置游戏从不使用。没有该模组时规则不生效，再次发送模组后这一轮会继续。

## 随机化

种子（0 到 9999）和选项决定一切：相同的种子和选项，在同一版本的任何卡带上、无论何时发送模组，都会得到相同的游戏。

| | |
|---|---|
| 抽取的宝可梦范围 | 前 151 只，或全部 386 只 |
| 野生宝可梦 | 区域内每个物种替换为一只，强度相近；未知图腾保持不变 |
| 最初的伙伴 | 三只能够进化、种族值总和在 240 到 340 之间的宝可梦；劲敌保留他选走的那只并让它进化 |
| 礼物和一次性对战 | 传说的宝可梦仍给出传说的宝可梦；幽灵嘎啦嘎啦保持不变 |
| 游戏内交换 | 对方要求的那只生活在某条道路上 |
| 训练家的队伍 | 等级和道具不变 |
| 捡到的道具 | 地上的、隐藏的或别人给的；重要物品、秘传学习器和大师球保持不变 |
| 商店 | 精灵球和伤药保持不变；招式学习器只在出售招式学习器的商店中 |
| 升级学会的招式 | 最初的几个招式总会造成伤害 |
| 进化 | 进化为前 151 只中更强的一只；交换进化改为 36 级，随时间进化的改为亲密度进化 |
| 种族值 | 同样的六个数值换一种顺序，同一家族使用同一种顺序 |
| 属性 | 同一家族相同 |
| 招式的属性、威力和命中率 | |

最后三项默认关闭。宝可梦能学会哪些招式学习器不会改变。已经捕获的宝可梦保留其招式；下次重新计算能力时，其能力值会按新数值计算。

在妈妈那里关闭该模组会恢复游戏原本的表格。

## Survivors

火红和叶绿里的一个独立小游戏，玩法类似 Vampire Survivors：队伍中的第一只宝可梦对抗一波波野生宝可梦，持续十分钟，然后迎战头目。在地图上同时按 L 和 R 可以打开它（也可选为 L 和 SELECT，或不使用按键），对它的提问回答“是”也可以打开。这只宝可梦的等级、能力值和属性决定开局状态和第一个招式；它本身和队伍都不会受到影响。

| | |
|---|---|
| 十字键 | 移动；招式会自动放出 |
| A 或 B | 从敌人中间冲过去 |
| START | 暂停、查看构筑、放弃 |
| SELECT | 升级时换一批卡片 |

- **升级**：出现三张或四张卡片，内容是新招式、持有物，或把已有的一项升到更高一级。越稀有的给得越多。招式和持有物各最多四个。
- **进化**：升到 8 级的招式，如果持有对应道具，会在下一个打开的球里进化。
- **地面上的东西**：精灵球（第一个免费，之后每个都要更多金币）、神龛（站在里面可获得加成、召来强敌，或用更强的敌人换更多金币）、树果，以及会召来所有宝石的磁铁。箭头会指向最近的一个。
- **头目**：分别在 2:30、5:00 和 7:30 出现，最后一个在 10:00。打败它之后，可以就此停下，也可以继续对抗越来越强的敌人。

| 招式 | 进化所需 | 进化为 |
|---|---|---|
| 火花 | 木炭 | 大字爆炎 |
| 飞叶快刀 | 先制之爪 | 花瓣舞 |
| 泡沫 | 神秘水滴 | 冲浪 |
| 电击 | 磁铁 | 打雷 |
| 滚动 | 硬石头 | 原始之力 |
| 浊雾 | 吃剩的东西 | 剧毒 |
| 骨头回力镖 | 速度增强剂 | 骨棒乱打 |
| 精神波 | 焦点镜 | 暗影球 |

打通一个地点会开放下一个地点，并首次给予一件道具：

| 地点 | 最终头目 | 道具 |
|---|---|---|
| 1号道路 | 卡比兽 | 神奇糖果 |
| 月见山 | 大岩蛇 | 月之石 |
| 宝可梦塔 | 耿鬼 | 吃剩的东西 |
| 双子岛 | 急冻鸟 | ＰＰ多项提升 |
| 华蓝洞窟 | 超梦 | 大师球 |

一局还会最多给出 5000 元。选项 **Items and money for your game** 会关闭这些道具和金钱。一局得到的金币可以购买永久升级，按 SELECT 会把它们全部退回。

金币、升级、最佳时间和已打通的地点记在存档中：SaveBlock1 的 `0x3AAC` 处 40 字节，这些位置游戏从不使用。玩家在游戏中存档后才会保留。画面和音乐都来自卡带本身。

## 制作模组

**制作模组**会在 `Mods/Projects` 中写入一个文件夹，里面有一个能用的模组：`mod.toml`、`mod.c` 和 `pokeldn.h`。修改
`mod.c`，点击**生成**，它就会加入你的模组。**导出 .pokemod** 会给出用于分享的文件。从源码检出时同样可以：

```bash
python -m pokeldn.frlg.mods.kit new my-mod --name "My mod" --icon heart --color pink
python -m pokeldn.frlg.mods.kit build my-mod
python -m pokeldn.frlg.mods.kit check my-mod-1.0.pokemod
```

生成需要 GNU Arm 工具（[主机上的代码](gifts.md#desktop-app)），以及 clang 或 `arm-none-eabi-gcc`。
连接到应用的助手也可以编写并生成模组（[AI 助手](ai_assistants.md)）。

`examples/mods` 存放随应用附带的小型模组源码：`nurse` 最短，`night` 改变颜色，`qol`、`nuzlocke` 和 `randomizer` 使用选项和钩子，`survivors` 会占用整个画面来运行它自己的游戏。自己的模组需要另一个 `id`：随应用附带的那些已经被占用。

### mod.c

```c
#include "pokeldn.h"

struct Memory { u32 held; };

void mod_frame(void) {                  /* every frame */
    struct Memory *memory = STATE(struct Memory);
    u32 held = keys_held(), pressed = held & ~memory->held;
    memory->held = held;
    if (!is_free()) return;
    take_keys(KEY_R);
    if (pressed & KEY_R) {
        game->specials[SPECIAL_HEAL_PARTY]();
        say(_("Your party is healed!"));
    }
}
```

- `mod_frame` 在游戏的垂直空白中断中运行，位于游戏自身的工作之后。把它控制在几千条指令以内。
- `mod_talk(u32 yes)` 是可选的：玩家回答模组的提问后运行一次。
- 绘制大量精灵的模组，应把重要的精灵放在 OAM 的前面：屏幕的一行大约只能容纳 1210 像素的精灵，排在后面的会在这一行消失（[这条规则](frlg_rom.md)）。
- `game->` 保存模组所发送卡带的游戏函数和地址。一次生成适用于全部十二个卡带。
- 全局变量不能改变。`STATE(struct ...)` 提供 100 字节，在游戏开始时清零，代码每多 112 KiB 再多 128 字节。存档在内存中的位置会移动：每次都重新读取 `*game->save1`。
- `_("...")` 是用游戏文字写的文本；`\n` 是换行，`\p` 是新的文本框，`{PLAYER}` 是玩家的名字，`{STR_VAR_1}` 和
  `{STR_VAR_2}` 是 `game->text_1` 和 `text_2` 保存的内容。`say()` 显示它，且只在 `is_free()` 时显示。
- `ask(text, then)` 询问是或否，然后调用 `then`；选择“是”时 `*game->script_result` 为 1。
- `party_mon(place)` 和 `of_party(place, MON_...)` 读取队伍。
- `option(key)` 是玩家为某个[选项](#options)选择的值。
- `take_keys()` 让游戏看不到新的按键。否则 R 和 L 会打开帮助。

`pokeldn.h`（`pokeldn/frlg/data/mods/pokeldn.h`）列出了全部可用内容。

### 钩子

`HOOK(name)` 围绕游戏自身的某个函数运行，不在垂直空白中断中：

```c
HOOK(running_disallowed) {              /* the game asks whether running is forbidden here */
    if (call->after) call->result = 0;
}
```

它运行两次：在函数之前（`call->after` 为 0），此时可以更改 `call->r[0]` 到 `r[3]` 中的参数，或设置
`call->result` 和 `call->done` 使该函数不运行；以及在函数之后，此时可以更改 `call->result`。
`call->original` 是不带钩子的原函数。多个模组可以钩住同一个函数：它们按槽位顺序运行。名称共 34 个，连同参数列在 `pokeldn.h` 中。

### mod.toml

```toml
schema = 1
id = "my-mod"
name = "My mod"
version = "1.0"
author = "me"
summary = "One line for the list"
description = "More, for the mod's own page."
icon = "heart"
color = "pink"
screenshots = ["one.png"]
controls = [{ press = "R", does = "Heal your party" }]

[program]
kind = "resident"
source = "mod.c"
question = "Turn My mod on?"
```

| 键 | 取值 |
|---|---|
| `id` | 2 到 40 个小写字母、数字和连字符；更新时保持不变 |
| `name`、`summary` | 分别为 20 和 90 个字符 |
| `version` | 数字和点 |
| `icon` | 图标库中的名称：**制作模组**的选择器会显示全部图标；来自 [Pixelarticons](https://pixelarticons.com)（MIT） |
| `color` | `blue`、`teal`、`green`、`yellow`、`orange`、`red`、`pink`、`purple` 或 `silver` |
| `place` | `person`（默认）、`pc`、`console` 或 `tv` |
| `cartridges` | 它能运行的游戏代码；省略时为全部十二个 |
| `screenshots` | 最多 6 个 PNG 文件，每个不超过 1 MB，边长不超过 2048 像素 |
| `controls` | 最多 12 个 |
| `author`、`description`、`homepage`、`license`、`minutes` | 可选 |

`[program]`：

| `kind` | 程序 |
|---|---|
| `resident` | 小型模组：由工具包生成的 C，最多 896 KiB，与游戏一起运行 |
| `rom` | 完整的 Game Boy Advance 自制 ROM（`file = "program.gba"`），最多 4.9 MB；游戏会重启进入它 |
| `gift` | 一个 `.pokegift` |

`question`、`on`、`off` 和 `gone` 是游戏显示的文字，每项两行，每行 36 个字符。

### 选项

玩家在发送前于模组页面上设置的内容，最多 16 个：

```toml
[[options]]
key = "run"
label = "Run anywhere"
help = "From the start, and indoors too"
default = true
group = "On the map"

[[options]]
key = "rate"
label = "EXP rate"
values = ["x1", "x2", "x4"]
default = "x2"

[[options]]
key = "seed"
label = "Seed"
min = 0
max = 9999
```

C 中的 `option(run)` 为 0 或 1，`option(rate)` 是在 `values` 中的位置，`option(seed)` 是那个数字。`help` 和 `group` 是
可选的。从命令行：`bin/frlg_mg_host.py --mod my-mod-1.0.pokemod --mod-options run=off,rate=x4`。

看起来会使用存档内存的 ROM 会被拒绝：在 Switch 上，那个窗口就是火红或叶绿的存档。请生成不带存档的自制程序。自身代码似乎会使用该区域的小型模组会被接受，并显示红色警告；游戏自己的存档函数不算在内。

## .pokemod 文件

一个 ZIP，包含 `mod.toml`、程序、源码、截图，以及有的话还有 `README.md` 和 `LICENSE`。最多
32 个文件，每个 6 MB，总共 12 MB，使用普通文件名且不含文件夹。不会解压任何内容。同一个文件夹会得到相同的
字节。

### 通过来源分享

插件来源（[来源](plugins.md#sources)）可以列出模组。模组页面会在**来自你的来源**下显示它们。

```bash
python scripts/plugin_source.py my-mod-1.0.pokemod -o pokeldn-source.json --name "My mods" \
    --download "https://github.com/me/my-mods/releases/download/{id}-{version}/{file}"
```

## 小型模组如何运行

一个槽位是十二个卡带上都为 `0xFF` 的 28 个 ROM 区块（112 KiB），以及 `0x0203F780` 处的 128 字节。更长的模组
会连续占用多个槽位。工具包把代码链接两次，相隔 `0x100000`，以找出哪些字是地址；应用再把
它们移到模组得到的槽位。主机先读取槽位：已经在那里的模组保留原位置，新的模组占用
第一个空闲槽位。

| 槽位内 | |
|---|---|
| `+0x000` | `PKMD`、入口、内存地址、模组的字（其 id 的 CRC-32） |
| `+0x020` | 该卡带的 `struct Game` |
| `+0x240` | 选项，每个两字节 |
| `+0x280` | 脚本和 `asm/field/mod-hook.s` |
| `+0x400` | 代码 |

`mod-hook.s` 被复制到 `0x03002980`，并接管垂直空白向量。它先调用找到的处理程序，然后调用每个已开启的模组。
启动第二个模组不会把它安装两次。

### 钩子如何工作

区块 `0x7F8` 保存 `asm/field/mod-hooks.s`，以及每个可挂钩函数的一条 64 字节入口。函数的
开头指令会变成跳到其入口的跳转，入口调用已开启模组的处理程序，然后执行
被跳转替换掉的那些指令。`pokeldn/frlg/mods/addresses.py` 保存十二个卡带的函数和变量，由
`tools/frlg/mod_addresses.py` 找出。

`tests/test_mods.py` 在模拟 CPU 上对十二个卡带运行钩子、槽位和会话。小型模组在 mGBA 中于
法版和英版火红上运行。Kanto by Night 和 Pocket Nurse 可在零售 Switch 上使用。
