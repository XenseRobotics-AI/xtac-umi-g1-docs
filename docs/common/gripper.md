# 夹爪连接与序列号

两种形态夹爪相同，接线与识别分标签页写。另见[技术参数](../product/specs.md#specs)、[安全与合规](../product/safety.md#gripper)、[维护保养](maintenance.md)、[夹爪按键、指示灯与语音](../backpack/gripper.md)（背包版）。

## 主夹爪连接与使用 {#install}

=== "左主夹爪"

    ![左主夹爪示意图](../assets/hardware/master-left.webp){ width="360" }

=== "右主夹爪"

    ![右主夹爪示意图](../assets/hardware/master-right.webp){ width="360" }

主夹爪通过 USB Type-C 供电与通信。

### 连接前检查

- 左 / 右主夹爪、两根 USB 锁紧线、数采终端（数采背包或数采主机，见[采集主机配置要求](../pc/install.md#host-spec)）。
- 不用 9V/12V 快充适配器直连主夹爪。
- Type-C 锁紧端完好，接口内无异物。
- 视触觉传感器表面无污渍、划伤、松动。

### 连接步骤

![主夹爪连接关系简图](../assets/hardware/master-connection.webp){ width="560" }

1. Type-C 通讯线接主夹爪本体，**旋紧锁紧螺钉**。
2. 另一端接数采终端：背包版左爪接 `UMI-L`、右爪接 `UMI-R`；PC 版接数采主机 Type-C 或 Type-A 口。

![主夹爪连接](../assets/hardware/master-connect.webp){ width="480" }

### 上电与识别

=== "背包版"

    - 指示灯绿色常亮（待机）。
    - 控制台右上角「路相机」在线数等于总数，夹爪侧共 6 路（2 路腕相机 + 4 路视触觉）。
    - 「实时监控」页有左右鱼眼与四路触觉画面。
    - 离线相机在 系统 → 设备信息 页标为「（离线）」。

=== "PC 版"

    用 `lsusb` 核对 UVC 设备数：双夹爪 6 个（2 个腕部相机 + 4 个视触觉传感器），单臂 3 个。

    ```bash
    lsusb
    ```

    ![双夹爪接好后的 lsusb 输出](../assets/hardware/lsusb.webp){ width="720" }

    每个红框是一只主夹爪：

    | 框内字样 | 是什么 | 每只主爪 |
    |---|---|---|
    | `Xense Robotics ... GSPS01…` | 视触觉传感器 | 2 个 |
    | `Sunplus ... XCA…` | 腕部鱼眼相机 | 1 个 |

    - **分左右**：看序列号末位（见[序列号与左右识别](#sn)），图中 `…0069`/`…0071` 是左，`…0070`/`…0072` 是右。
    - **数量不对**：检查线缆锁紧与 USB 接触，仍不对见[硬件异常](../pc/troubleshooting.md#hardware)。

主夹爪须先做开合标定，才能输出归一化开度：

- **背包版**：控制台 系统 → 夹爪配置 页（闭合写零点 → 全开写最大行程）。
- **PC 版**：见[夹爪标定](../pc/calibration.md#41)。未标定会被拒连，双夹爪两侧都要标。
- 固件、SDK 与仓库版本须配套，见[必须升级到最新版本](../pc/versions.md#required)。

## 从夹爪安装与连接 {#follower-install}

![从夹爪示意图](../assets/hardware/follower-gripper.webp){ width="360" }

从夹爪装在机器人末端，不分左右。

### 安装前检查

- 机器人已停机并处于安全姿态。
- 法兰、螺钉、安装方向、末端负载符合项目要求。
- 24V 适配器、Type-C 通信线与锁紧结构完好。
- 走线避开关节、夹爪运动区和障碍物，留足余量，运动中不被拉扯或缠绕。

### 法兰安装

=== "法兰安装"

    ![从夹爪法兰安装](../assets/hardware/follower-flange-1.webp){ width="420" }

=== "法兰尺寸"

    ![从夹爪法兰安装尺寸](../assets/hardware/follower-flange-2.webp){ width="420" }

转接件孔位、安装坐标系与夹爪模型（URDF / MJCF / USD）见 [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description)；RS00 与 EL05 两款从夹爪的区别见[夹爪模型](coordinates.md#gripper-model)。

### 电源与通信连接

![从夹爪连接关系简图](../assets/hardware/follower-connection.webp){ width="560" }

1. 接本体端 24V 电源适配器。
2. Type-C 锁紧线带螺钉端接本体，**旋紧锁紧螺钉**。
3. 另一端接数采终端，在软件中确认通信正常。
4. 运动前按[从夹爪 → 安装与自检](../follower/setup.md#install)自检；首次低速运行，确认无干涉。

![从夹爪连接](../assets/hardware/follower-connect.webp){ width="480" }

## 供电与连接要求 {#power}

| 项目 | 主夹爪 | 从夹爪 |
|---|---|---|
| 供电 | USB Type-C 总线供电，DC 5V/500mA，无需单独电源 | 24V 电源适配器，Type-C 只做通信 |
| 线缆 | 配套锁紧线：夹爪端 Type-C，另一端 Type-C 或 Type-A | Type-C 通信线 + 24V 电源线 |
| 接线顺序 | 先接夹爪端并旋紧螺钉，再接数采终端 | 先接 24V 电源，再接 Type-C 并旋紧螺钉 |
| 拔线顺序 | 先拔数采终端端，再松螺钉拔夹爪端 | 先拔数采终端端，再断 24V，最后松螺钉拔夹爪端 Type-C |

- 拔线前先停止采集、录制、机器人运动和回放。
- 整套系统上下电：背包版见[接线与拔线顺序](../backpack/unbox-connect.md#order)，PC 版见[上电与下电顺序](../pc/quickstart.md#power-on)。
- 异常重启或无法识别时立即停止，见[硬件异常](../pc/troubleshooting.md#hardware)。

## 序列号与左右识别 {#sn}

序列号流水号末位**单数 = 左，双数 = 右**。

- 适用于夹爪、视触觉传感器、腕相机与 Pico 追踪器。
- **PC 版**：采集软件自动分侧（见[设备发现规则](../pc/host-setup.md#33)），手动核对用 `lsusb` 看末位。
- **背包版**：控制台 系统 → 设备信息 页有各夹爪的左右徽章与 SN。
