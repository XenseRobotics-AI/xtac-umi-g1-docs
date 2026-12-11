# 主机配置

三项一次性主机配置、设备左右分配规则，以及 XenseVR PC Service 的启动。

## 首次使用必做 {#first-use}

!!! danger "三项配置缺一不可，否则夹爪可能连不上"
    新主机首次连接夹爪（主夹爪、从夹爪或仅用 SDK）前执行：

    ```bash
    sudo apt purge -y brltty                     # 1. 卸载 brltty
    sudo usermod -aG dialout,video "$USER"       # 2. 加入 dialout / video 组
    sudo tee /etc/udev/rules.d/99-taccap-ignore-modemmanager.rules >/dev/null <<'EOF'
    # XTac UMI G1 MCUs are CH343 USB-serial (1a86:55d2); keep ModemManager off them
    ACTION=="add|change", SUBSYSTEMS=="usb", ATTRS{idVendor}=="1a86", ENV{ID_MM_DEVICE_IGNORE}="1"
    EOF
    sudo udevadm control --reload-rules && sudo udevadm trigger   # 3. 屏蔽 ModemManager
    ```

    然后**注销并重新登录**（dialout 组重登后生效），重新插拔夹爪，按下文各节验证。

## 卸载 brltty {#brltty}

`brltty`（Ubuntu 默认的盲文显示器驱动）会占用 `1a86` USB 串口，导致夹爪串口打不开。udev 规则管不到它，只能卸载。

验证：`dpkg -l brltty | grep ^ii` 没有输出。卸载后重新插拔夹爪。

## 串口权限（dialout） {#31}

夹爪 MCU 枚举为 `/dev/ttyACM*`，属 `dialout` 组。不在该组时 SDK 能列出夹爪但打不开串口，`scan_grippers()` 报 `role=Unknown`、`firmware_sn` 为空：

```text
RuntimeError: No leader gripper discovered for the left side.
# 底层实为: IoError: SerialBus: open(/dev/serial/by-id/...): Permission denied
```

!!! warning "改组后必须重新登录"
    当前终端仍是旧权限。注销重登（或执行 `newgrp dialout`）并重新插拔夹爪后再验证。

验证：运行[自检命令](quickstart.md#self-check)，`role` 为 `Leader`/`Follower`、`firmware_sn` 非空。修复权限后 `firmware_sn` 仍为空时，不能据此推断固件版本，见[故障排查](troubleshooting.md)。

## 关闭 ModemManager 抢占（udev） {#32}

夹爪 MCU 是 CH343 USB 串口（`1a86:55d2`，CDC-ACM）。每次热插拔，ModemManager（Ubuntu/GNOME 默认的蜂窝调制解调器服务）会探测新端口并占用几秒，导致连接失败：

```text
IoError: SerialBus: open(/dev/serial/by-id/usb-1a86_USB_Dual_Serial_..-if02): Device or resource busy
```

- **症状**：首次启动正常，换口后立即重启报 busy。与触觉、相机或带宽无关。
- **临时办法**：插好后等约 3 秒再启动。
- **永久修复**：[上文](#first-use)的 udev 规则，不影响真正的调制解调器。[Docker 交付镜像](install.md#docker)的 `install_customer.sh` 已安装该规则。
- **还原**：删除规则文件并重载。无蜂窝模块的专用主机也可 `sudo systemctl disable --now ModemManager`。

验证：

```bash
udevadm info -q property -n /dev/ttyACM0 | grep ID_MM_DEVICE_IGNORE   # -> ID_MM_DEVICE_IGNORE=1
mmcli -L                                                               # 夹爪不再被列出
```

## 设备自动发现与"单左双右" {#33}

所有设备按序列号和 USB 拓扑自动分到 `left`/`right`，无需手写序列号。

| 设备 | 语法 | 示例 |
|---|---|---|
| 夹爪 Gripper | `TCGU01<batch><line><seq><m\|s>` | `TCGU01A24Z0002m` |
| 触觉 Tactile | `GSPS01<batch><line><seq>` | `GSPS01A25Z0011` |
| 相机 Camera | `XC<batch><line><seq><m\|s>` | `XCA24Z0007m` |

`<seq>` 为 4 位，末位奇数 → 左，偶数 → 右，适用于夹爪、腕相机及同一夹爪上的两枚指尖触觉。`m` → 主夹爪，`s` → 从夹爪。

- **触觉**：映射到 `{side}_tactile_{left,right}`。同一夹爪 USB hub 上的两枚 GSPS 归该夹爪，侧别取夹爪固件 SN（`scan_grippers()` 输出中的 side），而非 CH343 的 `mcu_serial`。
- **追踪器**：SN 形如 `PC2310MLL3200496G`，按末尾 `G` 前的数字单左双右，此例 `6` 为右侧。头显上不显示 SN，见[读取追踪器 SN](../common/pico4.md#pico-tracker-sn)。
- **报错**：序列号不合规、每侧数量不对、两枚指尖触觉同侧、两只夹爪争用同一触觉侧别、触觉 hub 找不到夹爪，均直接报错并指明 hub/序列号。先报重复再报缺失；某侧为空时先查多出一台的另一侧。

### USB 带宽预算 {#usb-budget}

相机打不开先查带宽。每个 UVC 相机独占一份等时带宽：一条 USB 2.0 总线 480 Mbit/s，约 384 Mbit/s 可用于等时传输。双夹爪共六个相机（四路触觉 + 两路腕相机），另有笔记本自带摄像头。

```bash
lsusb -t
```

- **数相机**：每个 `480M` 的 `root_hub` 是一份预算。两条总线各挂三个较宽裕；六个挤一条需实测。
- **USB 3 口**：触觉和腕相机都是 USB 2.0 设备，插蓝色 USB 3 口仍走该控制器的 USB 2.0 总线。分流需要另一个主控制器（Thunderbolt / USB4 扩展坞自带，普通 hub 没有）。
- **报错**：内核日志出现 `Not enough bandwidth for altsetting N`，判定见[故障排查 · USB 带宽不够](troubleshooting.md#usb-bandwidth)。

## 启动 XenseVR PC Service {#35}

采集程序从 XenseVR PC Service（RoboticsService）守护进程读取追踪器位姿。头显与追踪器配置见 [Pico4 头显与追踪器](../common/pico4.md)。

```bash
/opt/apps/roboticsservice/runService.sh
```

- **Docker**：[交付镜像](install.md#docker)启动时自动拉起服务，不用追踪器时设 `START_XENSEVR_SERVICE=0` 关闭。
- **命名**：头显应用为 **XTac UMI XR**，电脑端服务为 **XenseVR PC Service**。安装包 `XenseVR-PC-Service_<版本>_amd64.deb` 装到 `/opt/apps/roboticsservice/`，Python 包为 `xensevr_pc_service_sdk`。
- **单实例**：重复启动会失败或冲突。
- **数据**：数采使用服务提供的 Tracker 位姿（以 `sn` 区分）和头部位姿（配合[头显双目画面](recording.md#56)）。
- **头显画面**：与追踪器共用同一连接，服务未启动时两者都没有。头显画面需服务 ≥ v0.2.0（见[版本基线](versions.md#required)），仅用追踪器不限版本。
- **演示程序**：服务目录附带的 `ConsoleDemo` / `RobotDemoQt` 可确认头显已发现、追踪数据正常（需与服务相同的运行环境）。

## 上电顺序 {#36}

按[一页速通 · 上电与连接](quickstart.md#power-on)执行；双夹爪插线前先看 [USB 带宽预算](#usb-budget)。
