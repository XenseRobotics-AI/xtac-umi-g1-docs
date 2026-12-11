# 从夹爪概览

从夹爪（Follower）装在机器人末端，由电机驱动开合，执行主夹爪采集的动作。本章介绍用 `xense.taccap` SDK（[TacCap-Gripper](https://github.com/XenseRobotics-AI/taccap-gripper)）控制从夹爪，背包版与 PC 版通用。

两款型号用法相同，差异在各页注明：

- **RS00**（当前款）：SDK **0.5.2**，夹爪固件 **1.3.3**。
- **EL05**（早期款，现有设备继续支持）：SDK **0.5.1**，夹爪固件 **1.3.1**。

标注「0.4.4 起」的功能需要 0.4.4 及以上。

![XTac UMI G1 从夹爪](../assets/product/follower-scene-front.webp){ width="720" }

## 和主夹爪的区别 {#vs-leader}

| | 主夹爪 | 从夹爪 |
|---|---|---|
| 用途 | 手持采集 | 装在机器人末端执行开合与夹持 |
| 电机 | 无 | RobStride RS00（当前款）或 EL05（早期款） |
| 供电 | USB Type-C | USB Type-C + **24V** |
| IMU | 有 | 有（固件 1.2.17 / SDK 0.4.5 起） |
| 编码器 / 按键 | 有 | 无 |
| 行程标定 | 手动标定 | 上电自动标定 |
| 序列号末位字母 | `m` | `s` |
| 夹爪固件 | RS00 配对时 1.3.3（SDK 0.5.2）；EL05 配对时 1.3.1（SDK 0.5.1） | RS00：1.3.3（SDK 0.5.2）；EL05：1.3.1（SDK 0.5.1） |

主、从夹爪固件镜像各自独立编号；SDK 0.5.2 附带的两份均为 **1.3.3**，SDK 0.5.1 附带的均为 **1.3.1**。

![从夹爪五视图](../assets/product/follower-five-views.webp){ width="720" }

## 序列号 {#sn}

以 `TCGU01A24A0001s` 为例：

- **最后一个字母**表示角色：`m` = 主夹爪，`s` = 从夹爪。刷固件时按它选镜像。
- 角色字母前**流水号的末位**（例中为 `1`）：单数 = 左，双数 = 右。
    - EL05：机械上不分左右，软件据此区分两只。
    - RS00：左右两只是不同型号（齿轮镜像安装，开合方向相反），须装到对应一侧。

## 电机 {#motor-model}

| 型号 | 持续堵转额定 | 速度量程 |
|---|---|---|
| RS00（当前款） | 3.6N·m | 33rad/s |
| EL05（早期款） | 1.1N·m | 50rad/s |

**持续堵转额定**是爪子顶住物体时可持续保持的力矩，也是默认夹持力和上限。

## 安全须知 {#safety-model}

- 固件 1.2.12 起内置**运动安全包络**（力矩上限、过热降额），任何程序都无法绕过。**更旧的固件没有这层保护**，顶住硬物时会拉垮 24V 电源导致夹爪松手，使用前须[升级](firmware.md#mcu-ota)到随 SDK 附带的版本。
- 停止控制、程序退出或 USB 断开时，夹爪会松开，夹持物会掉落。
- 上电后夹爪自动开合一次完成标定（约 10 秒），期间不要放物体或发命令。

## 接下来 {#next}

<span id="install"></span><span id="miniforge"></span><span id="apt"></span><span id="clone"></span><span id="env"></span><span id="build"></span><span id="host"></span><span id="discover"></span><span id="self-check"></span><span id="motion-check"></span>

1. 安装接线：[夹爪连接与序列号 → 从夹爪安装与连接](../common/gripper.md#follower-install)
2. 安装 SDK 与自检：[准备与自检](setup.md)
3. [运动控制](control.md)
4. 编写程序：[API 与示例](api.md)
5. 升级固件：[固件与电机升级](firmware.md)
6. [从夹爪故障排查](troubleshooting.md)
7. 机器人模型：[XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description)（URDF、Xacro、MJCF、USD，支持 ROS 2），两款区别见[夹爪模型](../common/coordinates.md#gripper-model)
