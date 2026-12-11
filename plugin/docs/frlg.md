---
title: FireRed and LeafGreen
nav_order: 4
has_children: true
---

# 火红／叶绿

Switch 版火红／叶绿是在模拟器中运行的原版 GBA ROM，叠有两层连接：

| 层 | 归属 | 文档位置 |
|---|---|---|
| LDN 与 Pia | 模拟器侧，与所有 Switch 作品共用 | [无线层](ldn.md) |
| GBA 连接：RFU 帧、席位、块发送 | ROM 侧 | 本系列页面 |

[pret/pokefirered](https://github.com/pret/pokefirered) 在 `REVISION >= 0xA` 时是游戏层协议的权威来源。法文卡带回报软件版本 `0x0A`，游戏代码为 `BPRF`（火红）与 `BPGF`（叶绿）。主机端还携带英、德、意、西、日五组卡带的 ROM／RAM 地址，共十二种卡带；玩家在朋友列表中选中 pokeldn 后，神秘礼物会根据游戏代码选用其一。覆盖范围见 [零售验证](frlg_rom_map.md#retail-verification) 与 [卡带映射](frlg_rom_map.md#the-international-revision-0x0a-cartridges)。

若主机在关联后约三秒离开，且 Pia 会话已完成，则收到的是不含 6、9、12 Mbit/s 的关联响应（见 [frlg_link.md](frlg_link.md)「广播的速率集」）。缺少 Pia 类型 2 加入响应会出现同样症状。

## 已可用

在零售硬件上，两种卡带均可：主机双向提供神秘礼物、作为主机或加入方交换、联盟房间完整连接对战、奇妙新闻、缆线俱乐部斗技场，以及来访的对战塔训练家。

通过礼物连接的两套解释器，主机可向游戏发送代码：读写内存、按构建把 ROM 映射为具名函数并带八个参数调用，以及用游戏自己的 `CreateMon` 把主机选定的宝可梦写入队伍。RNG 可端到端预测；瞄准闪光遭遇每次尝试只需按一次 A。

访客与封装层的接口见 [主机上的代码](frlg_rom.md#coverage)，封装层扫描管线到第一阶段见 [封装层自己的扫描管线](frlg_rom.md#the-wrappers-own-scan-pipeline)。
