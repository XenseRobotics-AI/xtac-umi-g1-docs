# 技术参数

接线见[夹爪连接与序列号](../common/gripper.md)，配置对比见[产品线与配置对比](editions.md)。

## 主夹爪 {#specs}

| 参数 | 规格 |
|---|---|
| 结构 | 二指夹爪，左右各一只 |
| 外形尺寸 | 145 × 186 × 170mm |
| 重量 | 约 370g |
| 负载 | 最大 2.5kg |
| 开合行程 | 0–150mm（每台以标定结果为准） |
| 视触觉传感器 | 2 个（左右指各一），见[视触觉传感器](#sensor) |
| 腕部鱼眼相机 | 视场角 190°，支持 640×480 和 1920×1080，均为 30fps |
| IMU | 9 轴：加速度与角速度最高 1125Hz、磁力计 100Hz（经 [SDK](../sdk/index.md#migrate)）；背包版录制 200Hz（夹爪固件 1.3.3），夹爪固件 1.3.4 起原生 IMU 默认 1125Hz 逐条记录 |
| 开合编码器 | 100Hz |
| 接口与供电 | USB Type-C（锁紧接头），DC 5V / 500mA 总线供电，无内置电池 |
| 工作温度 | 0–50°C |

### 视触觉传感器 {#sensor}

千觉 GS-PS 视触觉传感器，见[产品页](https://www.xenserobotics.com/product/367/detail/23)。

| 参数 | 规格 |
|---|---|
| 成像方式 | 三色光 |
| 传感面积 | 623mm² |
| 柔性层厚度 | 2–5mm |
| 图像分辨率 | 640 × 480 |
| 采样频率 | 60Hz |
| 量程 | 0–25N |
| 合力精度 | 0.2N |
| 变形场精度 | 0.1mm |
| 感知模态 | 三维形貌、六维合力、三维分布力、滑移检测 |

背包版 XHE 录制矫正、校色后的 700×400 图像，60fps；对齐后的 LeRobot 数据集为 30fps。

## 从夹爪 {#follower}

| 参数 | 规格 |
|---|---|
| 结构 | 二指夹爪，装在机器人末端 |
| 外形尺寸 | 见[夹爪模型](../common/coordinates.md#gripper-model) |
| 电机 | RobStride RS00 |
| 持续堵转力矩 | 3.6N·m |
| 左右 | 左右为不同型号（齿轮镜像安装） |
| 开合角度 | 0–70° |
| 控制方式 | 阻抗控制（默认）、力位控制 |
| 接口与供电 | USB Type-C 通信 + 24V 电源适配器（24V 2.5A） |
| 配套 SDK 与夹爪固件 | TacCap-Gripper SDK 0.5.2，固件 1.3.3 |
| 工作温度 | 0–50°C |

使用见[从夹爪](../follower/index.md)；法兰接口、坐标系与三维模型见 [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description)。

### 头显图像规格 {#headset-video}

| 模式 | 分辨率与帧率 | 说明 |
|---|---|---|
| **双目（每眼）** | **1280×960 @ 30 fps** | 左右眼各录一路。这是基础档位，Collector 0.6.0 RC1/RC2 的长测已验证。[长测报告](https://applink.feishu.cn/client/chat/open?openChatId=oc_bfe404446d330a5904f00cb73eee0abb&position=246) |
| **右眼单目** | **1920×1440 @ 30 fps** | 只录右眼一路。这个数字来自截图中的旧规格，是否从 Collector 0.5.0 起支持，暂未核实。[新版兼容说明](https://applink.feishu.cn/client/chat/open?openChatId=oc_bfe404446d330a5904f00cb73eee0abb&position=353) |
| **XHE 可选每眼** | **1920×1440 @ 60 fps**、**2560×1920 @ 30/60 fps**、**3248×2464 @ 30 fps** | 选用 **XHE 项目 + Collector 0.6.0-rc.3 或更新版本 + 原生头显 App 5.1 系列**。高分辨率或 60 fps 档位要求头显视频使用 H.264/H.265。选双目时，表中分辨率和帧率按每眼计。**3248×2464 最高 30 fps**。[Collector 档位与兼容要求](https://applink.feishu.cn/client/chat/open?openChatId=oc_bfe404446d330a5904f00cb73eee0abb&position=353) · [头显双目实测](https://applink.feishu.cn/client/chat/open?openChatId=oc_bfe404446d330a5904f00cb73eee0abb&position=354) |

## 定位与同步 {#tracking}

| 参数 | 规格 |
|---|---|
| 位姿来源 | Pico4 Ultra 企业版头显 + 运动追踪器，6-DoF |
| 位姿上报 | [XTac UMI XR](../common/pico4.md#pico-app) 原生 5.1（100Hz；追踪器 100Hz，SDK IMU 200Hz） |
| 空间定位精度 | < 3mm |
| 多设备时间同步 | 5ms |
| 坐标系 | X 前、Y 左、Z 上，见[坐标系](../common/coordinates.md) |

## 数采背包 {#backpack}

背包版的采集单元，见[认识数采背包](../backpack/index.md)。

| 参数 | 规格 |
|---|---|
| 处理器 | RK3588 |
| 存储 | eMMC 系统盘 + 1TB NVMe 数据盘（录制与导出）；TF 卡槽可自动备份录制（需系统 V1.3.1-rc.2），见 [TF 卡](../backpack/system.md#tf-card) |
| 满盘规则 | 数据盘占用达 70% 时禁止新录制 |
| 导出数据量 | LeRobot 数据集约 0.5GB/小时 |
| 供电 | 12V 3A 电源适配器，或 20000mAh 充电宝经 12V PD 电源线供电 |
| 功耗 | 约 20W |
| 充电宝续航 | 约 3–3.5 小时 |
| 网络 | 有线网口；WiFi（5GHz）；自带 5GHz 热点 |
| 接口 | `UMI-L` / `UMI-R`（主夹爪）、`PICO`（头显）、`DC IN`、`HOST1` / `HOST2`（USB）、网口、TF 卡槽、`HDMI`、耳机口，见[接口说明](../backpack/unbox-connect.md#ports) |
| 工作温度 | 0–40°C |
| 使用环境 | 室内；不防水，避免淋雨、溅水与多尘 |

标签说明见[认机看标签](../backpack/network.md#label)。
