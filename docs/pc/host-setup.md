# 主机配置

## 首次使用必做 {#first-use}

!!! danger "三项配置缺一不可，否则夹爪可能连不上"
    新主机首次连接夹爪前执行：

    ```bash
    sudo apt purge -y brltty                     # 1. 卸载 brltty
    sudo usermod -aG dialout,video "$USER"       # 2. 加入 dialout / video 组
    sudo tee /etc/udev/rules.d/99-taccap-ignore-modemmanager.rules >/dev/null <<'EOF'
    # XTac UMI G1 MCUs are CH343 USB-serial (1a86:55d2); keep ModemManager off them
    ACTION=="add|change", SUBSYSTEMS=="usb", ATTRS{idVendor}=="1a86", ENV{ID_MM_DEVICE_IGNORE}="1"
    EOF
    sudo udevadm control --reload-rules && sudo udevadm trigger   # 3. 屏蔽 ModemManager
    ```

    然后**注销并重新登录**，重新插拔夹爪，按下文各节验证。

## 卸载 brltty {#brltty}

Ubuntu 默认的盲文驱动 `brltty` 会占用夹爪串口，只能卸载。验证：`dpkg -l brltty | grep ^ii` 无输出。

## 串口权限（dialout） {#31}

夹爪串口 `/dev/ttyACM*` 属 `dialout` 组。不在该组时 `scan_grippers()` 报 `role=Unknown`、`firmware_sn` 为空：

```text
RuntimeError: No leader gripper discovered for the left side.
# 底层实为: IoError: SerialBus: open(/dev/serial/by-id/...): Permission denied
```

!!! warning "改组后必须重新登录"
    注销重登（或执行 `newgrp dialout`）并重新插拔夹爪后再验证。

验证：运行[自检命令](quickstart.md#self-check)，`role` 为 `Leader`/`Follower`、`firmware_sn` 非空。仍为空时见[故障排查](troubleshooting.md)。

## 关闭 ModemManager 抢占（udev） {#32}

每次热插拔，ModemManager 会占用夹爪串口几秒，导致连接失败：

```text
IoError: SerialBus: open(/dev/serial/by-id/usb-1a86_USB_Dual_Serial_..-if02): Device or resource busy
```

- **症状**：首次启动正常，换口后立即重启报 busy。
- **临时办法**：插好后等约 3 秒再启动。
- **永久修复**：[上文](#first-use)的 udev 规则（[Docker 交付镜像](install.md#docker)的 `install_customer.sh` 已安装）。
- **还原**：删除规则文件并重载。无蜂窝模块的主机也可 `sudo systemctl disable --now ModemManager`。

验证：

```bash
udevadm info -q property -n /dev/ttyACM0 | grep ID_MM_DEVICE_IGNORE   # -> ID_MM_DEVICE_IGNORE=1
mmcli -L                                                               # 夹爪不再被列出
```

## 设备自动发现与"单左双右" {#33}

设备按序列号和 USB 拓扑自动分到 `left`/`right`。

| 设备 | 语法 | 示例 |
|---|---|---|
| 夹爪 Gripper | `TCGU01<batch><line><seq><m\|s>` | `TCGU01A24Z0002m` |
| 触觉 Tactile | `GSPS01<batch><line><seq>` | `GSPS01A25Z0011` |
| 相机 Camera | `XC<batch><line><seq><m\|s>` | `XCA24Z0007m` |

`<seq>` 末位奇数 → 左，偶数 → 右；`m` → 主夹爪，`s` → 从夹爪。

- **触觉**：映射到 `{side}_tactile_{left,right}`，归属同一 USB hub 上的夹爪，侧别随该夹爪。
- **追踪器**：按末尾 `G` 前的数字单左双右，如 `PC2310MLL3200496G` 为右侧。[读取追踪器 SN](../common/pico4.md#pico-tracker-sn)。
- **报错**：序列号不合规、每侧数量不对或触觉归属冲突时直接报错并指明 hub/序列号。某侧为空时先查另一侧是否多出一台。

### USB 带宽预算 {#usb-budget}

相机打不开先查带宽。双夹爪共六个 USB 2.0 相机（四路触觉 + 两路腕相机），每条 USB 2.0 总线约 384 Mbit/s 可用。

```bash
lsusb -t
```

- **分配**：每个 `480M` 的 `root_hub` 是一条总线。两条各挂三个较宽裕；六个挤一条需实测。
- **USB 3 口**：不增加带宽。分流需另一个主控制器（如 Thunderbolt / USB4 扩展坞，普通 hub 不行）。
- **报错**：内核日志 `Not enough bandwidth for altsetting N`，见[故障排查 · USB 带宽不够](troubleshooting.md#usb-bandwidth)。

## 启动 XenseVR PC Service {#35}

采集程序从 XenseVR PC Service 读取追踪器位姿，每次采集前启动。头显配置见 [Pico4 头显与追踪器](../common/pico4.md)。

```bash
/opt/apps/roboticsservice/runService.sh
```

- **Docker**：[交付镜像](install.md#docker)自动启动服务；不用追踪器时设 `START_XENSEVR_SERVICE=0`。
- **安装**：`XenseVR-PC-Service_<版本>_amd64.deb` 装到 `/opt/apps/roboticsservice/`。
- **单实例**：只运行一个。
- **[头显画面](recording.md#56)**：与追踪器共用此服务，需服务 ≥ v0.2.0（见[版本基线](versions.md#required)）。
- **排查**：服务目录中的 `ConsoleDemo` / `RobotDemoQt` 可确认头显与追踪数据正常。

## 上电顺序 {#36}

按[一页速通 · 上电与连接](quickstart.md#power-on)执行；双夹爪先看 [USB 带宽预算](#usb-budget)。
