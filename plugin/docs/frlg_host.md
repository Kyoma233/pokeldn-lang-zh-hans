---
title: Host implementation
parent: FireRed and LeafGreen
nav_order: 7
---

# 主机端实现

火红／叶绿的交换主机与神秘礼物主机共用
[FRLG 连接代码](https://github.com/Decryptu/pokeldn/tree/main/pokeldn/frlg/link)。

## 交换与退出房间生命周期

最后一次交换后，在控制台上选择 **CANCEL** 并确认 **YES**。只有
双方都取消时，房间才会结束 [trade.c:1716]。

如果 `--hold-after-trade N` 在控制台取消之前到期，控制台会显示无线连接
错误。按 A 可回到柜台，重新载入的存档中已包含完成的交换
[link.c:1540-1560]。

## 零售控制台离开时序

在 13 次零售火红主机交换中，控制台在其第一个
`READY_CLOSE_LINK` 后 0.1 秒发送 `D`，并在其后 0.5 到 4.0 秒内离开 LDN。因此，关闭后的宽限期
在正常关闭期间不会到期。

## 多个对等端

主机只服务一台 Switch。更多对等端需要各自独立的 Pia 状态，以及面向
多名玩家的 RFU 策略。
