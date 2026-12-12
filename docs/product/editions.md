# 产品线与配置对比

两种配置使用同一套夹爪与头显，数据定义一致。背包版开箱即用，适合规模化现场采集；PC 版开源，适合需要二次开发的科研与算法团队。

## 两种配置的差别

| | 背包版 · XTac UMI 数采背包 | PC 版 · XTac UMI G1 开发套件 |
|---|---|---|
| 计算 | 数采背包 | 自备 x86 工作站，建议配 NVIDIA 显卡 |
| 操作界面 | 浏览器控制台（平板） | 终端 + Rerun 预览 |
| 头显连接 | Type-C 接背包，仅有线 | Type-C 接工作站，默认有线 |
| 录制控制 | 夹爪按键或控制台 | `lerobot-record` 命令行 |
| 采集模式 | 双爪，可加头显双目或右单目画面 | 单爪 / 双爪，可加头显画面 |
| 落盘格式 | 每条示范一个 MCAP | LeRobotDataset v3 |
| 导出与上传 | 按任务导出 LeRobot v3 / MCAP，下载或上传 ModelScope、S3、FTP、NFS 等 | 推送 Hugging Face Hub |
| 升级 | 控制台导入升级包 | 更新仓库或镜像 |
| 二次开发 | 不开源 | 开源（Apache-2.0），可改代码、接自定义机器人 |
| 适合谁 | 数采工厂与现场采集团队 | 科研与算法团队 |

## 箱内清单与接线 {#kit}

=== "背包版"

    | 物品 | 数量 | 规格与说明 |
    |---|---|---|
    | XTac UMI G1 主夹爪 | 2 | 左右各一，按序列号末位区分：单数左、双数右 |
    | 主夹爪连接线 | 2 | 双 Type-C，1.5m；夹爪端锁紧，另一端接背包 `UMI-L` / `UMI-R` |
    | Pico4 Ultra 企业版头显 | 1 | 含手柄与追踪器（装在主夹爪顶部） |
    | 追踪器充电底座 | 1 | 一拖三 |
    | 头显连接线（Pico → Pack） | 1 | 双 Type-C，1.5m，头显接背包 `PICO` 口 |
    | 数采背包 | 1 | 计算节点，自带 5GHz 热点（默认关闭） |
    | 腰带组件 | 1 | 佩戴数采背包 |
    | 12V 电源适配器 | 1 | 12V 3A，线长 1.5m，接背包 `DC` 口 |
    | 充电宝 | 1 | 20000mAh，45W |
    | 12V PD 电源线 | 1 | 0.3m，充电宝接背包 `DC` 口 |
    | 平板电脑 | 1 | 6GB + 128GB，含保护套，作为控制台 |
    | Type-C 充电插头 | 1 | PD 快充，100W |

    固定工位用适配器，移动采集用充电宝：

    === "适配器供电（固定工位）"

        ![适配器供电接线：头显接 PICO 口，左右夹爪接 UMI-L / UMI-R，适配器接 DC](../assets/product/backpack-wiring-adapter-diagram.webp)

    === "充电宝供电（移动采集）"

        ![充电宝供电接线：左右主夹爪与头显接数采背包，充电宝接背包 DC 口](../assets/product/backpack-wiring-powerbank-diagram.webp)

    - 接线：[适配器供电](../backpack/unbox-connect.md#adapter)、[充电宝供电](../backpack/unbox-connect.md#powerbank)
    - 供电安全：[数采背包与供电](safety.md#backpack-power)
    - 打开控制台：[平板插 USB](../backpack/network.md#tablet)，无平板时用[背包热点](../backpack/network.md#softap)

=== "PC 版"

    | 物品 | 数量 | 规格与说明 |
    |---|---|---|
    | XTac UMI G1 主夹爪 | 2 | 左右各一，按序列号末位区分：单数左、双数右 |
    | 主夹爪连接线 | 2 | Type-C 转 Type-A，USB 2.0，3m；夹爪端锁紧 |
    | Pico4 Ultra 企业版头显 | 1 | 含手柄与追踪器（装在主夹爪顶部） |
    | 追踪器充电底座 | 1 | 一拖三 |
    | 头显连接线 | 1 | 双头 Type-C，1.5m，头显接主机 |

    选配从夹爪时另附：

    | 物品 | 数量 | 规格与说明 |
    |---|---|---|
    | XTac UMI G1 从夹爪 | 2 | 左右各一，装在机器人末端 |
    | 24V 电源适配器 | 2 | 24V 2.5A，线长 4.5m，带磁环，每只从夹爪一个 |
    | 束线带 | 1 | 3m，沿机械臂整理线缆 |

    主机自备，见[采集主机配置要求](../pc/install.md#host-spec)。接线：

    - **主夹爪 × 2**：分接两条 USB 总线，见 [USB 带宽预算](../pc/host-setup.md#usb-budget)。
    - **头显 × 1**：Type-C 接主机，见[网络连接](../common/pico4.md#pico-network)。

    上电顺序与首次采集见 [PC 版一页速通](../pc/quickstart.md#power-on)。

## 常见问题

??? question "两种配置的数据能混合训练吗"

    可以，均为 LeRobotDataset v3；合并前对照各自的 `meta/info.json`。

??? question "背包版能二次开发吗"

    仅限轻量定制（导出数据、上传配置、采集设置）。要改采集逻辑或接自己的机器人，选 PC 版。

??? question "PC 版一定要 NVIDIA 显卡吗"

    建议配。无显卡也能录，但存盘慢、易掉帧，见[主机配置要求](../pc/install.md#host-spec)与[没有 NVIDIA GPU 的主机怎么录](../pc/recording.md#no-gpu)。

??? question "头显是必需的吗"

    背包版必需。PC 版只录夹爪数据时可不用。

??? question "手机能当背包版的控制台吗"

    可以，浏览器即可打开，见[网络与控制台入口](../backpack/network.md)。

??? question "背包版需要联网吗"

    采集不需要。上传 ModelScope、S3 需外网；FTP / NFS 只需同一局域网。

## 售后

- **缺件或配件损坏**：联系售后补发，勿用其他线缆或电源替代。
- **使用中遇到问题**：先查故障排查，仍未解决按[支持与反馈](../common/reference.md#support)联系售后。
