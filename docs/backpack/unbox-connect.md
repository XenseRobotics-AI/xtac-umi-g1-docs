# 开箱、接线与供电

接好夹爪、头显和电源，主夹爪指示灯绿色常亮后，到[网络与控制台入口](network.md)打开控制台。

## 开箱核对 {#unbox}

箱内物品见[产品线与配置对比](../product/editions.md)。接线前核对：

1. **主夹爪**：一左一右（序列号末位单数为左、双数为右，见[序列号与左右识别](../common/gripper.md#sn)）；Type-C 锁紧接头完好，接口内无异物。
2. **背包机身标签**：印有 SN、热点名与密码、设备名，不要撕掉，见[认机看标签](network.md#label)。
3. **头显**：已按 [Pico4 头显与追踪器](../common/pico4.md) 配置完成。

## 背包接口 {#ports}

![数采背包接口位置示意图](../assets/product/backpack-ports-drawing.webp){ width="900" }

| 编号 | 接口 | 位置 | 用途 |
|---|---|---|---|
| ① | `DC IN` | 后面板 | 12V 供电输入，接配套 12V 3A 适配器或充电宝 |
| ② | 网口 | 后面板 | 有线网，出厂 DHCP，可在系统页改静态 IP |
| ③ | TF | 后面板 | TF 卡槽，录制备份到 TF 卡（需系统 V1.3.1-rc.2），见 [TF 卡](system.md#tf-card) |
| ④ | `HDMI` | 后面板 | 视频输出，日常不用 |
| ⑤ | 耳机 | 后面板 | 3.5mm 耳机口 |
| ⑥ | `UMI-L` | 左侧 | 左主夹爪，Type-C 锁紧线，兼供电 |
| ⑦ | `UMI-R` | 右侧 | 右主夹爪，Type-C 锁紧线，兼供电 |
| ⑧ | `PICO` | 前面板 | Pico4 Ultra 头显，Type-C，打开 XR 自动连接 |
| ⑨ ⑩ | `HOST1` / `HOST2` | 前面板 | USB 主机接口，接平板等设备 |

### 腰带 {#belt}

![腰带固定结构示意图](../assets/product/backpack-belt-drawing.webp){ width="720" }

腰带固定背包和充电宝。走线留余量，不要遮挡散热区域。

## 接线与拔线顺序 {#order}

1. **夹爪**：Type-C 锁紧线带螺钉的一端接夹爪并旋紧，另一端左爪接 `UMI-L`、右爪接 `UMI-R`。
2. **头显**：用头显连接线（Pico → Pack）接背包 `PICO` 口。
3. **上电**：DC 口接适配器或充电宝。夹爪指示灯绿色常亮即待机（见[夹爪按键、指示灯与语音](gripper.md#buttons-leds)），再连接背包热点打开控制台；热点不可用时见[平板插 USB](network.md#tablet)。

拔线顺序相反：先停止录制，再拔背包端，最后拔夹爪端。插拔时注意防静电。

!!! warning "先锁紧夹爪端，再接背包端"
    螺钉未旋紧会使夹爪掉线（日志反复出现 `mcu ... disconnected / reconnected`），该条数据作废。

## 供电方式选择 {#power}

| | 适配器供电 | 充电宝供电 |
|---|---|---|
| 适用场景 | 有插座的固定工位 | 移动采集 |
| 电源 | 12V 3A 电源适配器，接市电 | 箱内充电宝（20000mAh，45W） |
| 接背包 DC 口的线 | 适配器直连 | 0.3m 12V PD 电源线，用充电宝的 12V 输出 |

背包供电不足以抵消头显功耗，头显电量仍以约 1–2W 净消耗下降。开工前充满头显，采集中留意电量图标（见[电源策略](../common/pico4.md#pico-system)）。

### 适配器供电 {#adapter}

![适配器供电接线：左右夹爪接背包两侧，头显 Type-C 接 PICO 口，适配器接 DC 口](../assets/product/backpack-wiring-adapter.webp)

12V 3A 适配器接背包 `DC` 口，再插市电。

### 充电宝供电 {#powerbank}

![充电宝供电接线：左右夹爪接背包两侧，头显接 PICO 口，充电宝经 0.3m 12V PD 电源线接 DC 口](../assets/product/backpack-wiring-powerbank.webp)

用 0.3m 12V PD 电源线把充电宝接到背包 `DC` 口。背包功耗约 20W，续航约 3–3.5 小时，见[技术参数](../product/specs.md#backpack)。

!!! warning "采集中不要往充电宝上加设备"
    部分充电宝接入第二台设备时会切断原有输出，背包随即断电。

## 头显接背包 {#pico-link}

- 头显只能有线接背包，打开 XTac UMI XR 即自动连接（「XTac」，`192.168.100.1`）。
- 追踪精度下降或与背包断开时，XR 与控制台监控页显示图标，见 [XTac UMI XR 界面](../common/pico4.md#pico-toolkit-ui)。
- 开录时面朝作业方向，头显以此重置[世界坐标系](../common/pico4.md#pico-frame)。

!!! danger "录制中不要碰头显连接线"
    松动即停止并作废当前录制，见[录制中头显断联](monitor-record.md#pico-disconnect)。

## 上电后核对 {#verify}

打开控制台后核对，任一不对就检查接线：

1. **相机路数**：顶栏「相机路数」在「双爪」模式应为 6 / 6。少一路通常是夹爪线未锁紧或未插到底。
2. **夹爪指示灯**：绿色常亮为正常；红色爆闪为夹爪自检异常；红色常亮为夹爪掉线。
3. **采集模式**：项目的[采集模式](system.md#capture-mode)与实际接法一致。头显连上后位姿视图应随手移动，见[画面与位姿检查](monitor-record.md#checks)。

上电无反应或头显时断时续，先换线、换口；仍不行见[故障排查](troubleshooting.md#power)。
