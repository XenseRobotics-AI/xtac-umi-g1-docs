# 术语表与支持

两种形态共用的术语、反馈渠道、相关仓库与版本配套表。PC 版 `RobotConfig` 见 [RobotConfig 配置项](../pc/recording.md#robotconfig)。

## 术语表 {#glossary}

| 术语 | 含义 |
|---|---|
| **XTac UMI G1** | 穿戴式 UMI 数采夹爪，两种形态共用；见[认识 XTac UMI G1](../product/g1.md) |
| **数采背包** | 背包版的采集单元（XTac UMI 数采背包）：RK3588 计算节点，连接夹爪与头显，运行 XTac UMI Collector；见[认识数采背包](../backpack/index.md) |
| **XTac UMI Collector** | 数采背包上的采集软件，负责录制、回放、导出与设备管理；当前发布版 0.5.4，以系统页为准 |
| **控制台** | Collector 的浏览器界面（实时监控、项目、系统等页面），平板、手机或电脑连上背包后打开 |
| **项目 / 任务 / episode** | 背包版数据层级：项目下建任务，任务带 LeRobot 语言指令，一次开录到停录为一条 episode |
| **MCAP** | 按 topic 存多路时序数据的文件格式，用于背包版录制与导出：XHE 项目原始录制 `.xhe.mcap`，V1 项目原始录制与导出的 `.train.mcap` |
| **XHE** | Xense Human-Experience，Collector 0.5.0 起新建项目的默认录制格式，每条录制写成一个只含原始层的 `.xhe.mcap`；见 [XHE 数据格式](../backpack/xhe-format.md) |
| **V1** | 0.5.0 之前的录制格式，新建项目时可选；仅 V1 项目能导出 LeRobot 数据集与 Training MCAP，见[导出格式](../backpack/projects-export.md#formats) |
| **OTA bundle** | 背包版 Collector 升级包（`.tar.zst`），在控制台 系统 → 系统更新 页上传、校验、应用并重启，失败时自动回退；PC 版夹爪固件 OTA 见[固件升级](../pc/versions.md#ota) |
| **SoftAP** | 数采背包常驻 WiFi 热点，SSID `xense-<序列号后 6 位>`，仅 5GHz，网关 `192.168.44.1`；不依赖现场网络的兜底入口 |
| **TacCap** | 包名 `xense.taccap`、设备类型 `taccap_gripper` 与背包机身标签中的名称（Tactile Capture）；产品名为 XTac UMI G1 |
| **UMI** | Universal Manipulation Interface，手持式主夹爪数采范式 |
| **Leader / Follower** | 主夹爪 / 从夹爪；序列号 patch `m` = leader，`s` = follower |
| **V2.1**（固件） | 固件**命令集**版本，不是构建号（leader `≥ 1.2.0` / follower `≥ 1.1.0` 及更高版本均支持），也不是帧格式（V1.8）。行程标定命令由 V2.1 引入 → [三套编号](../pc/versions.md#v21) |
| **单左双右** | 4 位序列号最后一位：奇→左，偶→右；夹爪、传感器与追踪器通用，见[序列号与左右识别](gripper.md#sn) |
| **GSPS** | 视触觉传感器（左右指各一），序列号 `GSPS01...` |
| **XC** | 腕部 UVC 相机，序列号 `XC...` |
| **XTac UMI XR** | Pico4 头显上的 VR 客户端 APP（原名 XenseVR-Toolkit），把头显与追踪器位姿发给采集单元；PC 版在其启动时建立世界坐标系，背包版每次开录时重置；见 [Pico4 头显与追踪器配置](pico4.md) |
| **XenseVR PC Service / 运行时** | 采集单元上接收头显位姿的服务，XTac UMI XR 的对端（服务名未随 APP 改名）：PC 版需在数采主机上手动启动，背包版内置于 Collector |
| **tcp** | Tool Center Point，末端执行器位姿（`tcp.x/y/z` + 6D 旋转 `r1..r6`），坐标系见[坐标系](coordinates.md) |
| **6D rotation** | 旋转矩阵 R（世界 ← 本体）的**前两列**：`r1..r3` = 第一列 = 本体 X 轴在世界系下的方向，`r4..r6` = 第二列 = Y 轴；第三列为叉积，可算回 → [约定详解](../pc/recording.md#53) |
| **shifted-frame** | 移位帧配对：t-1 观测配 t 动作 |
| **self-driven** | 自驱动：设备自身产出观测与演示动作，无独立遥操端 |

## 支持与反馈 {#support}

- 先查故障排查：[PC 版](../pc/troubleshooting.md)（含常见问题）、[背包版](../backpack/troubleshooting.md)。
- 文档内容、链接或示例问题：提交至[文档仓库 Issues](https://github.com/XenseRobotics-AI/xtac-umi-g1-docs/issues)。
- 硬件、固件、缺件或返修：联系售后团队并提供设备 SN。

反馈时请附带：

- 完整报错原文，以及对应的日志：
    - PC 版：该次运行的完整日志 `~/xenselogs/session_<时间戳>.log`（不要只贴末尾几行），见 [PC 版故障排查](../pc/troubleshooting.md#logs)。
    - 背包版：控制台 系统 → [设备信息](../backpack/system.md#device-info) 点击「导出诊断」，附下载的加密 ZIP 并注明报错大致时间。控制台无法访问或下载失败时，附报错截图；顶栏「系统日志」面板截图可作补充。
- 设备身份：背包版提供控制台 系统 → 设备信息 页的设备 SN、采集单元版本与每只夹爪的 SN / 固件版本；PC 版提供 `scan_grippers` 的 side / role / firmware_sn 输出及[如何查版本](../pc/versions.md#check-versions)中命令的输出。
- 背包系统升级或启动问题：附背包 OS 版本或上次刷写的镜像名称，不清楚请注明；Collector 版本不能代替 OS 版本。
- 复现步骤：完整命令或控制台操作、单夹爪 / 双夹爪、是否启用追踪器。
- 录制问题：附项目 / 任务 / episode 编号；技术支持需要原始数据时，按[下载原始录制](../backpack/projects-export.md#raw-mcap)提供。
- 相机或硬件装配问题：附设备连接与异常画面照片。

## 参考资料 {#references}

除夹爪模型外，下表仓库均属 PC 版；除 `xensesdk`（许可证未声明）外均开源。背包版采集软件不开源，不在此列。

| 资源 | 地址 | 说明 |
|---|---|---|
| 数采主仓库 `xense-taccap-lerobot` | <https://github.com/XenseRobotics-AI/xense-taccap-lerobot> | PC 版采集软件，附带设备说明与 CHANGELOG |
| 夹爪 SDK `TacCap-Gripper` | <https://github.com/XenseRobotics-AI/taccap-gripper> | 子模块 `third_party/taccap-gripper/`；SDK 文档在 `docs/` |
| 追踪器 PC 服务 `XenseVR-PC-Service` | <https://github.com/XenseRobotics-AI/xensevr-pc-service> | 非子模块，以 `.deb` 安装到 `/opt/apps/roboticsservice`，见[一键安装](../pc/install.md#24) |
| 视触觉传感器 SDK `xensesdk` | <https://github.com/XenseRobotics/xensesdk> | [文档站](https://docs.xenserobotics.com/) |
| 夹爪模型 `XTac-UMI-Description` | <https://github.com/XenseRobotics-AI/xtac-umi-description> | 主夹爪（左 / 右）与从夹爪（RS00 当前款、EL05 早期款）的 URDF、Xacro、MJCF、USD 模型，含从夹爪法兰转接件；支持 ROS 2 与纯 Python；当前 v0.4.0，见[夹爪模型](coordinates.md#gripper-model) |
| 本地可视化工具 `xense-lerobot-viewer` | <https://github.com/XenseRobotics-AI/xense-lerobot-viewer> | 开源，在浏览器中查看本地 LeRobot 数据集 |

## 文档版本与配套软件 {#doc-version}

文档版本号独立于软件与固件，标在页脚。下表为各文档版本的配套软件版本，改动见[文档更新记录](release-notes.md)。当前最新发布版为 Collector 0.5.4、XTac UMI XR 0.4.9、TacCap SDK 0.5.2（随附主从夹爪固件 1.3.3；EL05 从夹爪仍按 SDK 0.5.1、固件 1.3.1）、`xense-taccap-lerobot` 0.1.6 与 `lerobot-xense` 0.5.1。升级前核对[背包版兼容要求](../backpack/versions.md#baseline)或 [PC 版兼容要求](../pc/versions.md#required)。

| 文档版本 | xense-taccap-lerobot（PC 版数采） | XTac UMI XR（头显应用） | XTac UMI Collector（背包版采集单元） | TacCap-Gripper SDK（夹爪 SDK） |
|---|---|---|---|---|
| v0.1.5 | v0.1.6 | 0.4.9 | 0.5.4 | 0.5.2（EL05 从夹爪 0.5.1） |
| v0.1.4 | v0.1.6 | 0.4.6 | 0.5.0 | 0.5.1 |
| v0.1.3 | v0.1.6 | 0.3.9 | 0.4.7 | 0.4.6 |
| v0.1.2 | v0.1.5 | 0.3.6 | 0.4.6 | 0.4.5 |
| v0.1.1 | v0.1.1 | 0.3.3 | 0.4.3 | 0.4.3 |
| v0.1.0 | v0.1.0 | 0.3.2 | 0.4.3 | 0.4.1 |

夹爪固件随 SDK 附带（0.5.1 含主夹爪、从夹爪 1.3.1），不单列。各组件升级见 [PC 版 · 版本与升级](../pc/versions.md) 与 [背包版 · 版本](../backpack/versions.md)。

## 本手册范围 {#scope}

本手册覆盖从数采夹爪硬件到数据落盘：背包版到 XHE MCAP 录制及 V1 的 Training MCAP、LeRobot 导出，PC 版到 `LeRobotDataset`。模型训练、推理与部署不在范围内，见对应工程的文档。
