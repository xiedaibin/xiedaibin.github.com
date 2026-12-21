---
layout: post
title: "CentOS 7 虚拟机断电后无 IP（`ens33` DOWN / `network` 启动失败）排查与修复手册"
categories: [技术]
tags: [CentOS, RHEL, NetworkManager, VMware, ESXi, Docker, Linux, SSH]
---


> 适用环境：CentOS 7 / RHEL 7（VMware ESXi / Workstation 虚拟机，含 Docker 宿主机场景）
> 复盘案例：内网 `192.168.1.201`（`cldata`）异常断电重启后网卡无法激活

---

## 一、故障现象

1. VMware 虚拟机异常断电后重新开机，系统无 IP 地址，SSH 无法连接。
2. 在虚拟机控制台执行 `ip -br a`，物理网卡 `ens33` 状态为 **`DOWN`** 且无 IPv4 地址。
3. 执行 `systemctl restart network` 或 `ifup ens33` 均报错失败。
4. 即使再次重启虚拟机，故障依然复现，网络不会自动恢复。
5. 使用底层命令 `ip link set ens33 up && ip addr add ...` 可临时拉通网络，但无法解决重启自启问题。

---

## 二、根因定位：到底是什么参数变成了 `false`？

### 核心文件与参数

- **状态文件**：`/var/lib/NetworkManager/NetworkManager.state`
- **异常参数**：`[main]` 段下的 **`NetworkingEnabled=false`**（正常应为 `NetworkingEnabled=true`）

正常文件内容如下：

```ini
[main]
NetworkingEnabled=true
WirelessEnabled=true
WWANEnabled=true
```

### 真实日志证据（`/var/log/messages`）

开机时 `NetworkManager` 读取了持久化状态文件，直接禁用了全局网络：

```text
NetworkManager[939]: <info> manager: Networking is disabled by state file
NetworkManager[939]: <info> manager: (ens33): new Ethernet device (/org/freedesktop/NetworkManager/Devices/2)
NetworkManager[939]: <info> audit: op="connection-activate" uuid="b5c46f32-bb75-4717-8b87-82d8b45a98c7" name="ens33" result="fail" reason="No suitable device found for this connection (device lo not available because device is strictly unmanaged)."
```

### 为什么会导致“重启后仍是 `false`”且“`systemctl restart network` 起不来”？

1. **状态持久化**：`NetworkManager.state` 是磁盘持久化文件。异常断电/挂起/休眠或状态文件写入异常时，一旦 `NetworkingEnabled` 被置为 `false`，后续每次重启 `NetworkManager` 都会忠实读取该状态，继续关闭整机网络。
2. **托管权联动失败**：CentOS 7 默认同时启用了 `NetworkManager` 和传统 `network` 服务。只要 `ifcfg-ens33` 中没有显式写 `NM_CONTROLLED=no`，执行 `systemctl restart network` 时，`ifup` 仍会把网卡激活请求转交给 `NetworkManager`。此时因为全局网络被禁用，`ens33` 处于 `unmanaged` 状态，`NetworkManager` 直接拒绝激活，导致 `network.service` 启动失败。

---

## 三、快速修复 SOP（30 秒定位与根治）

### 第 1 步：一键确认是否命中本故障

在虚拟机控制台执行：

```bash
nmcli networking
cat /var/lib/NetworkManager/NetworkManager.state
```

如果输出 `disabled` 且文件中为 `NetworkingEnabled=false`，即 100% 命中本问题。

### 第 2 步：一键根治（推荐）

```bash
# 开启 NetworkManager 全局网络（会自动将 state 文件写回 NetworkingEnabled=true 并激活 ens33）
nmcli networking on
```

执行后，日志会立即出现 `manager: enable requested`，随后 `ens33` 自动从 `unmanaged` 切换为 `managed` 并完成激活。

### 备选方式：手工修正状态文件

如果 `nmcli` 无响应，可直接修改状态文件并重启网络服务：

```bash
sed -i 's/NetworkingEnabled=false/NetworkingEnabled=true/' /var/lib/NetworkManager/NetworkManager.state
systemctl restart NetworkManager
systemctl restart network
```

### 第 3 步：验证（确保重启后不再复发）

```bash
# 1. 确认全局开关为 enabled
nmcli networking

# 2. 确认 ens33 状态为 已连接 / connected
nmcli device status

# 3. 确认状态文件已持久化为 true
cat /var/lib/NetworkManager/NetworkManager.state

# 4. 确认 IP 与默认路由正常
ip -br a
ip route
```

---

## 四、应急技巧：控制台 3 条命令先拉通 SSH

当 VMware 控制台不便排查或需要同事远程接管时，可先绕过 `network` / `NetworkManager` 临时恢复网络连通（将 `ens33`、IP、网关替换为实际值）：

```bash
ip link set ens33 up
ip addr add 192.168.1.201/24 dev ens33
ip route add default via 192.168.1.1
```

SSH 连通后再远程执行上述第 1~3 步完成永久修复。

---

## 五、附：CentOS 7 虚拟机断电无 IP 速查对照表

如果 `nmcli networking` 返回的是 `enabled`，按下面对照表排查其余常见原因：

| 现象 | 可能原因 | 快速验证与修复 |
|---|---|---|
| `nmcli networking` 显示 `disabled` | **`NetworkingEnabled=false`**（本文案例） | `nmcli networking on` |
| `ip -br a` 显示 **`NO-CARRIER`** | VMware 虚拟网卡未连接或桥接选错物理口 | 检查 VMware 网络适配器勾选「已连接」「启动时连接」，固定桥接有线网卡 |
| `ens33` 变成 `ens34` / `ens192` | VM 克隆/迁移导致网卡名或 MAC 改变 | 修改 `/etc/sysconfig/network-scripts/ifcfg-*` 匹配新网卡名，删掉旧 `HWADDR`/`UUID` |
| 网卡为 `DOWN` 但无报错 | 配置文件中 `ONBOOT=no` | 改为 `ONBOOT=yes` 后 `systemctl restart network` |
| 日志报 `some other host already uses address` | 局域网 IPv4 冲突（ARP 检测触发） | 排查局域网占用该 IP 的设备 |
| 装 Docker 后 `network` 反复启动失败 | `NetworkManager` 与 `network` 双服务冲突 | 服务器环境可统一关闭 `NetworkManager` 或统一用 `nmcli` 管理 |

---

## 六、长期预防建议

1. **避免双网络服务混用（服务器推荐）**
   - 方案 A（推荐用于无桌面、固定静态 IP 的 CentOS 7 服务器）：在 `/etc/sysconfig/network-scripts/ifcfg-ens33` 中显式指定 `NM_CONTROLLED=no`，或直接禁用 `NetworkManager`（`systemctl disable --now NetworkManager`），完全交由 `network.service` 管理，彻底规避 `NetworkManager.state` 状态位异常问题。
   - 方案 B（保留 `NetworkManager`）：日常统一使用 `nmcli` 管理连接，不再混用 `systemctl restart network`。
2. **宿主机与虚拟机电源保护**
   - 物理宿主机配置 UPS 及自动优雅关机脚本；异常断电恢复后，同时检查 MySQL 等有状态容器日志，确认无 InnoDB 损坏。
