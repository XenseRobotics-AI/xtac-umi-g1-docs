# Pico4 头显与追踪器配置 {#34}

追踪器装在夹爪顶部提供 6-DoF 位姿，头显上的 XTac UMI XR 把位姿发给采集单元。

- **出厂已配好**：开发者模式、电源策略、XR、追踪器绑定与追踪模式。只有恢复出厂或换头显后才需重做，日常从[网络连接](#pico-network)开始。
- **每次采集**：接线 → 短按追踪器电源键至蓝灯亮 → 在 XR 中[连接](#pico-toolkit-ui) → [对齐坐标系](#pico-frame)。

## 开箱与系统更新 {#pico-unbox}

1. 撕掉前面板保护贴、控制器胶条和镜片贴纸，长按电源键开机。

    ![前面板传感器条上的保护贴](../assets/pico4/unbox-film.webp){ width="560" }

2. 连上 WiFi，在 设置 → 系统升级 中升级到 Pico OS **5.15.8 或更高**（约 1.9GB）。升级完成后再绑定追踪器、安装 XR。

    ![系统升级页面（截图为早期的 5.15.5.U）](../assets/pico4/system-update.webp){ width="560" }

## 开发者模式与电源策略 {#pico-system}

1. **开发者模式**：设置 → 关于本机，连续点击「软件版本号」，在出现的「开发者选项」中打开「USB 调试」。

    <div class="tc-pair" markdown>

    ![连续点击软件版本号](../assets/pico4/devmode-tap-version.webp)

    ![开发者选项 → 打开 USB 调试](../assets/pico4/devmode-usb-debug.webp)

    </div>

2. **电源策略**（仅企业版）：开发者选项 → 企业设置 → 系统设置 → 电源策略，依次设置：
    1. 系统休眠：永不
    2. 灭屏：永不
    3. 电量及充电状态图标：常驻显示

    ![电源策略最终设置](../assets/pico4/power-step4-final.webp){ width="480" }

!!! warning "先改休眠，再改灭屏"
    休眠为默认值时，灭屏的「永不」不会生效。改完重新进入确认两项均为「永不」。否则头显休眠会挂起 XR：背包版中断当前录制，PC 版的世界系会重置。

## 安装 XTac UMI XR {#pico-app}

| 项目 | 版本 |
|---|---|
| 当前版本（原生头显应用） | **5.1** |
| 大分辨率（每眼 2560×1920 / 3248×2464）、60fps、头显 200Hz IMU、头显麦克风、头显 H.265（收集端 0.6.0 起） | **5.1** |
| 旧的 UE 版（0.4.9 为标准版） | 仍可在旧采集端上使用；无以上功能 |

- APK 向[技术支持](reference.md#support)获取。背包版先升级背包再升级 XR：原生 5.1 需 Collector 0.6.0-rc.3 及以上，旧版 Collector 会拒收它上报的相机设置。
- 原生 5.1 包名 `com.xense.xtacumi`，安装后可与旧 UE 版并存，使用原生版。
- 头显视频（自 Collector 0.5.0 起）：双目每眼 **1280×960** 或右眼单目 **1920×1440**，30fps；XHE 项目可选每眼 2560×1920、3248×2464 与 60fps，见[项目设置](../backpack/monitor-record.md#project-task)。
- 头显编码：头显自行编码，原样录制；编码按项目的「头显视频编码」（H.264 / H.265），头显不支持所选编码时由背包编码。
- 头显麦克风：XHE 录制时自动录音，需允许 XR 使用麦克风。录下四路麦克风各自的原始声音（48kHz、16 bit），需原生 5.1。

安装或升级：

1. USB 连接头显与电脑，把 APK 复制到头显 `Download/` 目录。

    ![把 apk 拷进 Pico 的 Download 目录](../assets/pico4/install-step1-copy.webp){ width="480" }

2. 在头显中打开「文件管理」→「Download」。

    ![文件管理 → Download](../assets/pico4/install-step2-filemanager.webp){ width="480" }

3. 点击 APK →「安装」，完成后出现在「资源库」中。

    ![确认安装](../assets/pico4/install-step3-confirm.webp){ width="480" }

升级原生 5.1 也可在头显里面板点「检查更新」经 OTA 更新，见[原生头显应用](#pico-native)。

**版本记录**

- **5.1（2026-12，原生头显应用）**：取代 UE 版。四路麦克风、头显 200Hz IMU、每眼 2560×1920 / 3248×2464 与 60fps、编码码率上限 60 Mbps/眼、起始位姿引导、面板内 OTA 更新。见[原生头显应用](#pico-native)。
- **0.4.9（2026-12-10，UE 版）**：支持头显直出 H.264；带宽不足时优先上报位姿；启动不再弹出地面边界确认；刷新率固定 90Hz（低电量时保持 72Hz）。
- **0.4.6**：位姿上报更稳定。
- **0.4.4（2026-11-26）**：改进位姿、IMU 采集与追踪器时间同步，上报频率约 60Hz。

## 网络连接 {#pico-network}

背包版只能有线连接；PC 版默认有线，无线仅用于调试。

!!! warning "正式采集不要用无线"
    WiFi 延迟会造成位姿卡顿、抖动和丢帧，事后无法排查。

头显设置（两种形态相同）：

- **网络设置**：开发者选项 → 企业设置 → 基础设置 → 网络设置，设为 Host 设备。
- **USB 连接**：开发者选项 →「USB 连接」选「传输文件」。拔插 USB 后需重选，选不了就重启头显。

<div class="tc-pair" markdown>

![企业设置 → 基础设置 → 网络设置：将头戴设置为 Host 设备](../assets/pico4/network-host.webp)

![USB 连接选择传输文件](../assets/pico4/usb-shared-network.webp)

</div>

=== "背包版"

    1. 用头显连接线（双 Type-C）连接头显侧面 Type-C 口与背包 `PICO` 口，见[开箱、接线与供电](../backpack/unbox-connect.md#order)。
    2. 背包开机，位姿服务随 Collector 自动启动。
    3. 打开 XTac UMI XR，自动连接背包（连接方式「XTac」，`192.168.100.1`）。

=== "PC 版"

    1. 每次采集前在电脑上启动 `runService.sh`，见[启动 XenseVR PC Service](../pc/host-setup.md#35)。
    2. 用 Type-C 线直连头显与数采主机。
    3. 打开 XTac UMI XR，连接方式选「USB网络」→「连接」，网络状态显示「连接成功」（主机 `192.168.58.1`，见[打开 App 后的界面](#pico-toolkit-ui)）。

    无线调试：头显与主机接入同一网络，连接方式选「WiFi网络」，在「PC IP」填写主机 IP 后连接。

    !!! warning "有线连接时关闭主机 WiFi"
        主机 WiFi 会与头显共享网络争用路由，导致追踪器连不上或位姿不稳。

## 绑定运动追踪器 {#pico-tracker-bind}

首次使用或更换追踪器时，把 PICO Motion Tracker 绑定到头显。

配对前扫描追踪器背面二维码取得完整 SN，按「单左双右」装到夹爪（见[序列号与左右识别](gripper.md#sn)）。

| 扫这里 | 扫出来是这样 |
|---|---|
| ![追踪器背面的二维码](../assets/pico4/tracker-sn-qr.webp){ width="300" } | ![左追踪器的扫描结果](../assets/pico4/tracker-sn-left.webp){ width="320" }<br>`G` 前是 `1`，单数 → 装左夹爪 |

1. 打开「体感追踪器」App，点右上角图标进入配对界面。

    ![右上角进入配对界面](../assets/pico4/tracker-pair-entry.webp){ width="440" }

2. 长按追踪器电源键约 6 秒，至指示灯蓝红交替闪烁。
3. 点「开始配对」。成功后追踪器出现在「我的追踪器」中，标「已连接」。
4. 两只都配对后，列表显示「已配对 2 个」。

    ![体感追踪器 App：已配对 2 个](../assets/pico4/tracker-bind.webp){ width="440" }

- **短按开机，长按配对**：日常短按开机，此时 App 搜不到。
- **重新绑定**：仅在更换追踪器或头显、恢复出厂、配错时需要；先在列表项 ⓘ 中解除配对。

!!! warning "追踪器须保持在头显视野内"
    长时间被身体、桌沿或另一只手遮挡会丢失跟踪，位姿跳变或卡住。

### 读取追踪器 SN {#pico-tracker-sn}

完整 SN（如 `PC2310MLL3200496G`）用于区分左右和识别追踪器，只能从背面二维码读取。「体感追踪器」App 中的短编号（如 `Tracker 150399`）和 XR Network 面板中的 SN（属于头显）都不是它。

=== "背包版"

    连接后在控制台「实时监控」页逐个晃动夹爪，确认左右没装反。

=== "PC 版"

    ```python
    import xensevr_pc_service_sdk as xrt

    xrt.init()
    print(xrt.get_motion_tracker_serial_numbers())   # 例:['PC2310MLL3200496G', ...]
    ```

    - 需要追踪器已开机、XR 显示[「连接成功」](#pico-toolkit-ui)、主机已启动 [PC Service](../pc/host-setup.md#35)，否则返回空列表。
    - 可用 `--robot.tracker_serial=<SN>` 指定 SN，跳过[自动匹配](../pc/host-setup.md#33)。

## 追踪模式 {#pico-tracker}

在头显打开「体感追踪」→ 设置 →「追踪模式」，选「独立追踪」并确定。

出厂默认的「全身动捕」把追踪器当作人体部位输出全身姿态；「独立追踪」直接输出每只追踪器（即夹爪）的 6-DoF 位姿，本系统必须用这一模式。

<div class="tc-pair" markdown>

![体感追踪设置：追踪模式](../assets/pico4/tracker-mode1-setting.webp)

![选独立追踪并确定](../assets/pico4/tracker-mode2-pick.webp)

</div>

## 打开 App 后的界面 {#pico-toolkit-ui}

在资源库打开 XTac UMI XR，进入「XENSE XR 控制台」，连接相关设置在左侧：

| 项目 | 说明 |
|---|---|
| 追踪模式 | 应为「独立追踪」，见[追踪模式](#pico-tracker) |
| Pico硬件版本 | 应为「企业版」 |
| 网络状态 | 「连接成功」后采集单元才收到位姿 |
| 连接方式 | 「XTac」：背包版（`192.168.100.1`，默认）；「USB网络」：PC 版有线（`192.168.58.1`）；「WiFi网络」：PC 版无线。连接中不能切换 |
| PC IP | 仅「WiFi网络」需要填写主机 IP |
| 连接 / 断开 | 连上后按钮变为「断开」 |

XR 下次启动时自动按上次方式连接；手动断开后需重新点「连接」。

![XTac UMI XR 控制台：连接方式选 XTac，连接成功](../assets/pico4/xr-console-xtac.webp){ width="560" }

## 原生头显应用（5.1） {#pico-native}

自 5.1 起 XTac UMI XR 为原生 PICO 应用，打开后直接进入全屏透视画面，没有 2D 设置页。画面里叠着常驻状态栏和操作面板，用右手柄射线 + 扳机点按。旧 UE 版 0.4.9 的「XENSE XR 控制台」不再需要。

- **状态栏**：常驻画面顶部，显示渲染、相机、推流、Tracker 数量与电量、头显电量；点它「收起 / 展开」下面的面板。
- **面板**：连接方式选「XTac 背包」（默认，`192.168.100.1`），「连接」后变「断开」；「USB 网络」「指定 IP」供 PC 版或调试。连上后核对「已连接」、相机路数、Tracker 为「独立追踪」。
- **起始位姿引导**：每只手在画面里显示一个 6D 区间框和一个夹爪虚影。双手进入框内、朝向与虚影一致时框和虚影变绿，越界为琥珀色、拿不到位姿为灰色。面板「头显」卡可开关「起始位姿」；录制中（XHE 项目）自动隐藏并显示「起始位姿·录制中」。区间与背包[开录初始位姿检查](../backpack/monitor-record.md#initial-pose)的位置范围相同，朝向只在头显上引导。
- **系统设置**：应用会自动设好并保持：自动休眠、熄屏为永不；Tracker 模式为独立追踪；追踪频率 60Hz；头部位姿 6DoF 打开；安全边界默认关（面板「头显」卡「安全边界」可开关）。这些是系统级设置，退出应用后保持。
- **面板内更新**：面板右下角「检查更新」→ 下载、校验 →「安装 vX」，装完自动重新打开；连着背包时需再点一次确认，录制中不能更新。
- **兼容性**：需 Collector 0.6.0-rc.3 及以上；先升级背包再安装或更新头显应用。

=== "背包版"

    - **核对位姿**：控制台「实时监控」页应同时显示头显和左右夹爪。
    - **录制按钮未就绪**：
        - 「Pico 未就绪」：头显未连接，或位姿、时钟同步数据缺失或超时；
        - 「Tracker 未就绪」：追踪器不在视野内，或静止超过 5 秒。
    - **录制中断开**：录制立即停止，见[录制中头显断联](../backpack/monitor-record.md#pico-disconnect)。

=== "PC 版"

    - **连不上**：检查[网络](#pico-network)接线，并关闭电脑 WiFi。
    - **确认主机收到数据**：用 `/opt/apps/roboticsservice/` 下的 `ConsoleDemo` 或 `python -m lerobot.robots.taccap_gripper.check_tracker`，应能读到带 `sn` 的位姿。

## 启动与坐标系对齐 {#pico-frame}

位姿以世界坐标系为参考，定义见[坐标系](coordinates.md)。

=== "背包版"

    每次开始录制时，头显按重力方向重置世界系，每条录制各自独立；重置失败则拒绝开录。采集期间重启 XR 不影响数据。

    - **开录时面向作业区正前方**：这一刻头显的水平朝向即录制的前向。
    - 导出数据的原点见[坐标系 · 导出数据的原点](coordinates.md#episode-origin)。

=== "PC 版"

    面向机器人正前方启动 XTac UMI XR，再[连接](#pico-toolkit-ui)。世界系在启动瞬间固定。

    !!! danger "启动时面向机器人正前方；同一数据集内不要重启 XR"
        世界系 X 轴由启动朝向决定。重启会改变原点和方向，同一数据集内参考系不一致，且数据中看不出异常。
