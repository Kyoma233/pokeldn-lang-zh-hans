---
title: Code organization
---

# 代码组织

命令行与桌面版应用共用 [`pokeldn/app/catalog.py`](https://github.com/Decryptu/pokeldn/blob/main/pokeldn/app/catalog.py) 中的工具目录。
`bin/` 中的启动器负责参数解析与会话编排。各游戏包负责线路格式与状态机。`pokeldn/ldn/` 中共用的 LDN 与 Pia 传输与具体游戏无关。
[`services/pkhex/`](https://github.com/Decryptu/pokeldn/tree/main/services/pkhex) 为两种界面构建并校验宝可梦。

## 宝可梦准备

交换前，PKHeX 会检查最终提供的宝可梦。导入的宝可梦会保留其初训家，除非用户明确要求更改。见[初训家](gui.md#original-trainer)与 [HOME tracker 设置](gui.md#the-home-tracker-setting)。

在火红／叶绿中，未知图腾的字母由 PID 决定。PKHeX 的 Method H 生成器会忽略异色请求，其相遇数据把庚罗石室 1% 的栏位记为 Z，游戏里给出的却是 !（[wild_encounter.c](https://github.com/pret/pokefirered/blob/master/src/wild_encounter.c)）。构建器会自行抽取七禾遗迹的栏位。PKHeX 的合法性检查接受这个 !。

### 选择遇到

选择一个遇到，可把搜索限定在某个地点、类别和游戏版本，或某一张礼物卡。选择器会显示等级范围、最初遇到的物种以及是否可异色。
未作选择的构建会在可用的遇到中搜索合法匹配。

### Showdown 套装

粘贴一个 Showdown 套装即可填写一份提供。交换队列按顺序接受多个套装。可跳过的不支持选项会产生一条备注。无法读取的套装和不合法的请求会被拒绝。

### 交换回

「送回去」（`--trade-back`）会在每个排队交换之后追加一次返回交换。在提示时再次交换，即可收回同一条记录，包括控制台对其施加的任何进化。此模式
用于本地交换。

一台模拟的法文火红交换出凯西，收回时变成了合法的胡地。一台模拟的盾把武道熊师换给大岩蛇，再用大岩蛇换回武道熊师，然后按 B 离开。

### 主机显示的宝可梦

「保存主机显示的宝可梦」（`--save-shown FOLDER`）会在交换确认前写入主机显示的记录。应用把这些文件保存在 `Shown` 中，与收到的交换和银行分开。

### 结束运行

主机通常在控制台于交换后离开时停止。火红／叶绿主机在控制台于交换前离开时也会
停止。加入方跟随控制台的会话。朱／紫、
传说 阿尔宙斯和传说 Z-A 在一个没有交换的席位之后可以继续搜索。

时间限制（主机用 `--seconds`，加入方的席位用 `--hold`）从最后一笔完成的
交换开始计算，因此它关闭的是空闲的会话，而不会关闭仍在交换的队列。

用 `--hold-after-trade N` 在最后一笔排队交换后 N 秒离开。

## 验证

[CI 工作流](https://github.com/Decryptu/pokeldn/blob/main/.github/workflows/check.yml)
定义了构建与测试命令。
