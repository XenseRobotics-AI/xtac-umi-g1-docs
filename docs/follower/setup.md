# 准备与自检

投入使用前依次完成以下四步。接线见[从夹爪安装与连接](../common/gripper.md#follower-install)，**USB Type-C 和 24V 都要接上**。

## 1. 安装 SDK 与主机配置 {#install}

每台运行 SDK 的电脑做一次，背包版与 PC 版相同。系统要求 Ubuntu 22.04 或 24.04（x86_64）。

已装 PC 版数采环境（`xense-taccap-lerobot` v0.1.6）的电脑：其 SDK 子模块为 v0.5.1，按[仓库与子模块更新](../pc/versions.md#repo-update)更新到 v0.5.2，然后跳过第 1–5 步，从[第 6 步](#host)开始。

### 第 1 步：安装 Miniforge（mamba） {#miniforge}

`mamba --version` 能打印版本号则跳过。否则：

```bash
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh
```

一路回车，提示时输入 `yes`。装完**重新打开终端**。

### 第 2 步：安装系统软件包 {#apt}

```bash
sudo apt update
sudo apt install -y git curl v4l-utils
```

### 第 3 步：下载 SDK {#clone}

```bash
cd ~
git clone --branch v0.5.2 https://github.com/XenseRobotics-AI/taccap-gripper.git
cd TacCap-Gripper
```

示例脚本在此目录中，**不要删除**。

### 第 4 步：创建 mamba 环境 {#env}

```bash
mamba env create -f environment.yml
mamba activate taccap
```

需要几分钟。之后**每个新终端都先执行 `mamba activate taccap`**，命令行开头出现 `(taccap)` 即已激活。

### 第 5 步：编译安装 SDK {#build}

在 `TacCap-Gripper` 目录、`taccap` 环境中执行：

```bash
uv pip install -e . --no-build-isolation
python -c "import xense.taccap as t; print(t.hello())"
```

应输出 `taccap-gripper OK; version 0.5.2`。

!!! warning "编译报错或版本不对"
    - 先 `mamba activate taccap` 再安装，`--no-build-isolation` 不能省。
    - 版本不是 0.5.2：打开新终端，只执行 `mamba activate taccap` 后重试。

### 第 6 步：主机配置（缺一项就连不上） {#host}

执行[主机配置 · 首次使用必做](../pc/host-setup.md#first-use)中的三项（背包版同样适用），然后**注销并重新登录**，接好夹爪后确认：

```bash
dpkg -l brltty | grep ^ii                    # 没有输出 = brltty 已卸载
groups | grep -o -E "dialout|video"          # 应同时打印 dialout 和 video
udevadm info -q property -n /dev/ttyACM0 | grep ID_MM_DEVICE_IGNORE   # 应为 ID_MM_DEVICE_IGNORE=1
```

后续命令均在 SDK 源码目录（`TacCap-Gripper`，PC 版数采环境为 `third_party/taccap-gripper`）、已激活的环境中运行。

## 2. 找到设备 {#discover}

上电后等夹爪自动开合一次并停下（约 10 秒），再运行：

```bash
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.side, g.role, g.firmware_sn)"
```

从夹爪显示 `Role.Follower`，序列号以 `s` 结尾：

```text
Side.Left Role.Follower TCGU01A24A0001s
```

示例脚本用 `left`、`right` 或完整序列号指定夹爪，只接一只时可省略。

!!! warning "主从夹爪接在同一台电脑上时，用完整序列号"
    `left` / `right` 不区分主从，可能报错或把主夹爪当从夹爪打开。

!!! danger "不要在数采或控制程序运行时扫描"
    扫描（包括示例脚本启动时）会中断其他程序，正在夹持的从夹爪会卸力。

## 3. 自检 {#self-check}

```bash
python python/examples/follower_status.py left
```

脚本只读，不驱动电机。需要检查的几行：

```text
[fw] FirmwareVersion(1.3.3.0)
...
[归一化] g.position() = 0.9183
...
[故障] 电机 0x00000000  锁存 0x00000000  固件 0x00000000
...
  299 帧 / 3.01 s = 99.5 Hz
  固件状态时间戳推进 3005 ms,墙钟 3006 ms  OK
```

| 检查项 | 正常 | 不正常时 |
|---|---|---|
| `[fw]` | 1.3.3 | [升级固件](firmware.md#mcu-ota) |
| `[归一化]` | 0 到 1 之间 | 报 `not calibrated`：清空爪子周围，断电重启 |
| `[故障]` | 全 0 | 见[故障排查](troubleshooting.md#fault) |
| `[开流读]` | 约 100Hz，显示 `OK` | 断电重启后重试，仍异常见[故障排查](troubleshooting.md#self-check) |

## 4. 运动自检 {#motion-check}

```bash
python python/examples/gripper_console.py left
```

!!! danger "会驱动真实电机"
    清空爪子周围，手指远离夹爪，随时准备拔掉 24V。

| 检查项 | 正常 |
|---|---|
| 顶部 `envelope:` | 末尾为 `ENFORCED`；显示 `未生效` 时先[升级固件](firmware.md#mcu-ota) |
| `Act[0-1]` | 按 `o` 接近 1，按 `c` 接近 0；`N/A` 表示未标定，断电重启 |
| `Torq(+闭合)` | 空载接近 0；指间挡一支笔按 `c`，稳定在 3.6N·m |
| `Temp(C)` | 接近室温；超过 90°C 固件自动降低力矩 |
| `State` | 运动中为 `EN`；`FAULT` 等见[故障排查](troubleshooting.md#fault) |

`q` 退出，按键见[用键盘控制](control.md#first-motion)。各项正常即可投入使用，接下来见[运动控制](control.md)。
