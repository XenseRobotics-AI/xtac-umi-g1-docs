# 术语表与支持

PC 版 `RobotConfig` 见 [RobotConfig 配置项](../pc/recording.md#robotconfig)。

## 术语表 {#glossary}

| 术语 | 含义 |
|---|---|
| **XTac UMI G1** | 穿戴式 UMI 数采夹爪，两种形态共用；见[认识 XTac UMI G1](../product/g1.md) |
| **数采背包** | 背包版的采集单元：RK3588 计算节点，运行 XTac UMI Collector；见[认识数采背包](../backpack/index.md) |
| **XTac UMI Collector** | 数采背包上的采集软件；当前发布版 0.6.0，本文档对应 0.6.0 |
| **控制台** | Collector 的浏览器界面，连上背包后在平板、手机或电脑上打开 |
| **项目 / 任务 / episode** | 背包版数据层级：项目下建任务（带语言指令），一次开录到停录为一条 episode |
| **MCAP** | 按 topic 存时序数据的文件格式：XHE 项目原始录制 `.xhe.mcap`，V1 项目导出 `.train.mcap` |
| **XHE** | Xense Human-Experience，Collector 0.5.0 起的默认录制格式，每条录制一个 `.xhe.mcap`；见 [XHE 数据格式](../backpack/xhe-format.md) |
| **V1** | 0.5.0 之前的录制格式，新建项目时可选；仅 V1 能导出 LeRobot 与 Training MCAP，见[导出格式](../backpack/projects-export.md#formats) |
| **OTA bundle** | Collector 升级包（`.tar.zst`），在 系统 → 系统更新 页上传应用，失败自动回退；PC 版夹爪固件 OTA 见[固件升级](../pc/versions.md#ota) |
| **SoftAP** | 背包自带 WiFi 热点，SSID `xense-<序列号后 6 位>`，仅 5GHz，网关 `192.168.44.1` |
| **TacCap** | 包名 `xense.taccap`、设备类型 `taccap_gripper` 与机身标签中的内部名（Tactile Capture），即 XTac UMI G1 |
| **UMI** | Universal Manipulation Interface，手持式主夹爪数采范式 |
| **Leader / Follower** | 主夹爪 / 从夹爪；序列号 patch `m` = leader，`s` = follower |
| **V2.1**（固件） | 固件**命令集**版本，不是构建号或帧格式（V1.8）；行程标定命令由它引入 → [三套编号](../pc/versions.md#v21) |
| **单左双右** | 序列号末位奇→左、偶→右，见[序列号与左右识别](gripper.md#sn) |
| **GSPS** | 视触觉传感器（左右指各一），序列号 `GSPS01...` |
| **XC** | 腕部 UVC 相机，序列号 `XC...` |
| **XTac UMI XR** | Pico4 头显上的 APP（原名 XenseVR-Toolkit），把位姿发给采集单元；5.1 起为原生头显应用，见 [Pico4 头显与追踪器配置](pico4.md) |
| **XenseVR PC Service / 运行时** | 采集单元上接收位姿的服务：PC 版需手动启动，背包版内置于 Collector |
| **tcp** | Tool Center Point，末端位姿（`tcp.x/y/z` + `r1..r6`），见[坐标系](coordinates.md) |
| **6D rotation** | 旋转矩阵 R（世界 ← 本体）的**前两列**：`r1..r3` = 本体 X 轴，`r4..r6` = Y 轴；第三列为叉积 → [约定详解](../pc/recording.md#53) |
| **shifted-frame** | 移位帧配对：t-1 观测配 t 动作 |
| **self-driven** | 设备自身产出观测与动作，无独立遥操端 |

## 支持与反馈 {#support}

- 先查故障排查：[PC 版](../pc/troubleshooting.md)（含常见问题）、[背包版](../backpack/troubleshooting.md)。
- 文档内容、链接或示例问题：提交至[文档仓库 Issues](https://github.com/XenseRobotics-AI/xtac-umi-g1-docs/issues)。
- 硬件、固件、缺件或返修：联系售后并提供设备 SN。

请附带：

- 完整报错原文与日志：
    - PC 版：完整的 `~/xenselogs/session_<时间戳>.log`，见 [PC 版故障排查](../pc/troubleshooting.md#logs)。
    - 背包版：系统 → [设备信息](../backpack/system.md#device-info) →「导出诊断」的加密 ZIP，注明报错时间；无法导出时附截图。
- 设备身份：背包版为 设备信息 页的设备 SN、采集单元版本与各夹爪 SN / 固件版本；PC 版为 `scan_grippers` 输出及[如何查版本](../pc/versions.md#check-versions)的命令输出。
- 背包升级或启动问题：背包 OS 版本或上次刷写的镜像名（不是 Collector 版本）。
- 复现步骤：命令或控制台操作、单 / 双夹爪、是否启用追踪器。
- 录制问题：项目 / 任务 / episode 编号；需要原始数据时按[下载原始录制](../backpack/projects-export.md#raw-mcap)提供。
- 相机或装配问题：连接与异常画面照片。

## 参考资料 {#references}

除夹爪模型外均属 PC 版；除 `xensesdk`（许可证未声明）外均开源。背包版采集软件不开源。

| 资源 | 地址 | 说明 |
|---|---|---|
| 数采主仓库 `xense-taccap-lerobot` | <https://github.com/XenseRobotics-AI/xense-taccap-lerobot> | PC 版采集软件与 CHANGELOG |
| 夹爪 SDK `TacCap-Gripper` | <https://github.com/XenseRobotics-AI/taccap-gripper> | 子模块 `third_party/taccap-gripper/`；SDK 文档在 `docs/` |
| 追踪器 PC 服务 `XenseVR-PC-Service` | <https://github.com/XenseRobotics-AI/xensevr-pc-service> | 非子模块，以 `.deb` 安装到 `/opt/apps/roboticsservice`，见[一键安装](../pc/install.md#24) |
| 视触觉传感器 SDK `xensesdk` | <https://github.com/XenseRobotics/xensesdk> | [文档站](https://docs.xenserobotics.com/) |
| 夹爪模型 `XTac-UMI-Description` | <https://github.com/XenseRobotics-AI/xtac-umi-description> | 主夹爪（左 / 右）与从夹爪（RS00）的 URDF、Xacro、MJCF、USD 模型；当前 v0.4.2，见[夹爪模型](coordinates.md#gripper-model) |
| 本地可视化工具 `xense-lerobot-viewer` | <https://github.com/XenseRobotics-AI/xense-lerobot-viewer> | 在浏览器中查看本地 LeRobot 数据集 |

## 文档版本与配套软件 {#doc-version}

文档版本号标在页脚，独立于软件版本；改动见[文档更新记录](release-notes.md)。当前最新发布版：Collector 0.6.0、XTac UMI XR 原生 5.1、TacCap SDK 0.5.2（随附主从夹爪固件 1.3.3）、`xense-taccap-lerobot` 0.1.6 与 `lerobot-xense` 0.5.1。升级前核对[背包版兼容要求](../backpack/versions.md#baseline)或 [PC 版兼容要求](../pc/versions.md#required)。

| 文档版本 | xense-taccap-lerobot（PC 版数采） | XTac UMI XR（头显应用） | XTac UMI Collector（背包版采集单元） | TacCap-Gripper SDK（夹爪 SDK） |
|---|---|---|---|---|
| v0.1.6 | v0.1.6 | 5.1（原生） | 0.6.0 | 0.5.2 |
| v0.1.5 | v0.1.6 | 0.4.9 | 0.5.4 | 0.5.2 |
| v0.1.4 | v0.1.6 | 0.4.6 | 0.5.0 | 0.5.1 |
| v0.1.3 | v0.1.6 | 0.3.9 | 0.4.7 | 0.4.6 |
| v0.1.2 | v0.1.5 | 0.3.6 | 0.4.6 | 0.4.5 |
| v0.1.1 | v0.1.1 | 0.3.3 | 0.4.3 | 0.4.3 |
| v0.1.0 | v0.1.0 | 0.3.2 | 0.4.3 | 0.4.1 |

夹爪固件随 SDK 附带，不单列。升级见 [PC 版 · 版本与升级](../pc/versions.md) 与 [背包版 · 版本](../backpack/versions.md)。

## 本手册范围 {#scope}

覆盖从夹爪硬件到数据落盘（背包版到 XHE MCAP 及 V1 导出，PC 版到 `LeRobotDataset`），不含模型训练、推理与部署。
