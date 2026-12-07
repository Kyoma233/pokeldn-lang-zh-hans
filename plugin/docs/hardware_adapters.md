---
title: Adapters
parent: Hardware and setup
nav_order: 3
---

# Wi-Fi 适配器

Linux 主机可直接以 root 驱动一块支持 AP 的 Wi-Fi 网卡，代替 [ESP32 无线电](hardware_esp32.md)。此路径为旧方案。

| 症状 | 原因 |
|---|---|
| AP 启动时出现虚拟机式 USB 断开 | USB 模式切换（见下） |
| 静默主机 | 未设置 `accept_decrypted_ccmp` |
| `dmesg` 中 `failed to get tx report from firmware` | 主机自身拆卸 |

## 经 ldnd 在 Windows 上使用 USB Wi-Fi

Windows 可通过 unlimitedcoder2 的 [ldnd 0.0.5](https://gist.github.com/unlimitedcoder2/af2f09694563c6a6cd3d3e9ec45750bd) 用外置 USB Wi-Fi 适配器加入和主持。ldnd 在 Linux 内核库中运行适配器的 Linux 驱动，并通过命名管道 `\\.\pipe\ldnd` 把该内核的套接字借给 pokeldn，因此捆绑的 LDN 库可以像在 Linux 网卡上一样扫描、加入和主持。Switch 密钥仍来自 pokeldn 的「设置」。

在应用中打开**插件**，在**无线模块**下选择 **USB Wi-Fi 适配器（Windows）**。其卡片会引导完成设置：

1. 下载 ldnd.exe、[Zadig](https://zadig.akeo.ie/) 和一份 [linux-firmware](https://gitlab.com/kernel-firmware/linux-firmware/-/tags) 发行包。把 ldnd.exe 放到 pokeldn 数据文件夹下的 `ldnd` 文件夹（`%APPDATA%\pokeldn\ldnd`；**打开 ldnd 文件夹**会打开它），并把 linux-firmware 解压到那里。更新不会改动该文件夹。放在别处也可以：在卡片上选择 ldnd.exe 和固件文件夹即可。
2. 在 Zadig 中选择 **Options, List All Devices**，选中该适配器，用 **Replace Driver** 换成 WinUSB，然后重新插入适配器。在设备管理器恢复原驱动之前，Windows 无法再用该适配器连接普通 Wi-Fi。
3. 在卡片上选择适配器。pokeldn 会列出使用 WinUSB 的 USB 设备，以及仍在使用其 Windows 驱动的网络适配器（会标明这一点）；也可以直接输入其 USB ID（`VID:PID`，与 Zadig 显示的一致）。

开启 **会话需要时替我启动 ldnd.exe** 后，在会话上按「开始」会在管道尚未打开时启动 `ldnd.exe --usb VID:PID --firmware DIR`，会话最多等待 30 秒让 ldnd 打开适配器。卡片上的 **启动 ldnd.exe** 则是手动做同样的事，**显示其输出**会显示 ldnd 打印的内容；输出也会保存在 `logs\ldnd.log`，并写入正在进行的会话日志。ldnd.exe 会在各会话之间保持运行，并随 pokeldn 一起退出。在 pokeldn 外部启动的 ldnd 会按原样使用。

在 PowerShell 中，先自行启动 ldnd，再在运行任意游戏的常规启动器前选择它：

```powershell
ldnd.exe --usb 0BDA:B812 --firmware linux-firmware-20260810
$env:POKELDN_RADIO = 'ldnd:'
python bin/swsh_gift_host.py --keys C:\Switch\prod.keys --species 25 --level 25
```

空参数选用 `\\.\pipe\ldnd`；冒号后可跟其它管道名（ldnd 的 `--socket`）。`POKELDN_LDND_WAIT` 是运行等待管道出现的秒数。

ldnd 同一时间只服务一个连接，并保留某次运行创建的接口：下一次运行会复用或替换它们，并移除该适配器上先前运行留下的其它接口。加入方站点的 IP 流量经 pokeldn 的用户态 IPv4 栈传递，桥接到站点接口的数据包套接字；pokeldn 通过 nl80211 关闭站点的 802.11 节能，和在 Linux 网卡上用 `iw` 一样。主持使用与 Linux 网卡相同的 AP、monitor 和 `ldn-tap` 安排，因此下方的[主机模式](#host-modes)同样适用于 ldnd 下的这些驱动。启动器侧关联至少允许 90 秒，因为 USB 驱动首次设置大约可能需要 30 秒。

离线测试通过其线格式驱动脚本化的 ldnd。带零售主机的 Windows 适配器在此后端尚未测试。

## 已测网卡

| 型号 | 类型 | 驱动 | 在测试主机上的结果 |
|---|---|---|---|
| TP-Link Archer T3U（`2357:012d`） | 外置 USB | `rtw88_8822bu` | 可靠；参考适配器 |
| ALFA AWUS036ACHM | 外置 USB | `mt76x0u` | 可靠 |
| Realtek RTL8821CE | 内置 PCIe | `rtw88_8821ce` | 可靠 |
| AMD RZ616 | 内置 M.2 | `mt7921e` | 约一半速度，有时退出前死锁 |
| MT7601U | 外置 USB | `mt7601u` | 原版驱动无 AP 模式；需钉住的 `mt7601u-ap` DKMS 模块（[树莓派主机](hardware_raspberry_pi.md)） |
| Intel AX200 | 内置 M.2 | `iwlwifi` | 失败：无法分配 IP |
| Atheros AR9271 | 外置 USB | `ath9k_htc` | 失败：通常无法分配 IP |

## 主机模式

`--skip-encryption` 跳过 LDN 的 Python CCMP 步骤，改由 mac80211 或硬件应用一次 CCMP；空中流量仍加密。Archer T3U（`config/host.toml` 中 `skip_encryption = true`）与 ALFA AWUS036ACHM 需要它。

`--accept-decrypted-ccmp` 用于在硬件解密明文周围仍保留 CCMP 头与 MIC 的监听驱动，如 Archer T3U 的 `rtw88_8822bu`；转发明文到 `ldn-tap` 前会剥掉 MIC。ALFA 交付标准帧，请保持关闭。

| 适配器 | 主机配置 |
|---|---|
| TP-Link Archer T3U | 跟踪的 `config/host.toml` 配置；无 Wi-Fi 标志 |
| ALFA AWUS036ACHM | `--phy phyN --skip-encryption --no-accept-decrypted-ccmp` |

`phy = "auto"` 仅解析单个 `rtw88_8822bu` USB `2357:012d` 设备，零个或多个都会失败。显式 `--phy phyN` 始终优先；仅用于一次性调试，因为每次重新枚举编号会变。启动会打印检测到的配置、收发模式，以及标志与已验证配置不符时的警告。

## TP-Link Archer T3U

`rtw88_8822bu` 自内核 6.11 起进入主线并列出此 USB id。确认内核已绑定：

```bash
modinfo rtw88_8822bu | grep -i 2357
lsusb | grep -i 2357
iw dev
```

### 让 NetworkManager 别管适配器本身

NetworkManager 会占用热插拔接口（`wlx...`）并开始后台扫描；信道切换会在接口出现后不久关掉无线电（测得约 11 秒）：

```text
rtw88_8822bu 3-1:1.0: write register 0x81c failed with -71
usb 3-1: USB disconnect, device number 2
```

排除适配器与 LDN 接口：

```text
# /etc/NetworkManager/conf.d/zz-ldn-unmanaged.conf
[keyfile]
unmanaged-devices=interface-name:ldnclient;interface-name:ldn;interface-name:ldn-mon;interface-name:ldn-tap;interface-name:wlx*;interface-name:wlan*
```

文件名须排在最后（`zz-`）：有的发行版会有更后的文件设 `unmanaged-devices=none`。重载 NetworkManager；`nmcli device status` 须显示适配器为 `unmanaged`，`NetworkManager --print-config | grep unmanaged` 须含该列表。若不含 `ldnclient`，NetworkManager 会抢走加入时创建的接口、把 wpa_supplicant 指过去，加入以 `[Errno 114] Match already configured` 失败。

更多 USB 3 模式切换与其它陷阱见上游英文原文。
