# 版本与升级

版本号以设备读数为准：采集单元与夹爪固件看控制台 系统 → [设备信息](system.md#device-info)，头显看 Pico 设置，平板看系统设置。

## 版本基线 {#baseline}

按 XTac UMI Collector 0.6.0-rc.1（候选版）配套，升级任一组件后对照核对。

| 组件 | 版本与兼容要求 | 在哪看 / 怎么升 |
|---|---|---|
| 平板 OS（REDMI Pad 2 SE） | 建议 3.0.303 及以上 | 平板 设置 → 我的设备 |
| 数采背包 OS 固件 | RK3588 V1.2.3；TF 卡复制需 **V1.3.1-rc.2**（仅新设备出厂预装） | 出厂预装，见[系统镜像](#system-image) |
| XTac UMI Collector（采集单元） | 0.6.0-rc.1 | 控制台 系统 → [设备信息](system.md#device-info)；见[导入升级包](#bundle) |
| Pico OS | **5.15.8** 及以上（必须） | 头显 设置 → 通用 → 关于；见 [Pico4 头显与追踪器](../common/pico4.md#pico-system) |
| XTac UMI XR（头显应用） | **0.4.6** 及以上；XHE 项目头显直出 H.264 需 **0.4.9** 及以上；头显麦克风录音与头显 H.265 需新版 XR（待发布） | 头显应用库；见[安装或升级 XTac UMI XR](../common/pico4.md#pico-app) |
| 主夹爪固件 | **1.3.3** 及以上 | 控制台 系统 → [设备信息](system.md#device-info)；见[夹爪固件](#gripper-firmware) |
| 从夹爪固件 | **1.3.3** 及以上 | 见[从夹爪固件](../follower/firmware.md#check-version) |

- 1920×1080 腕部采集需要对应分辨率的鱼眼标定。
- PC 版见[配套要求](../pc/versions.md#required)。

## 升级 {#upgrade}

三类文件不能混用：

| 更新对象 | 文件 | 操作入口 |
|---|---|---|
| Collector 应用（采集软件与控制台） | `.tar.zst` 升级包 | 系统 → 系统更新，见[导入升级包](#bundle) |
| 数采背包系统 | `.img` 系统镜像 | 联系技术支持，见[系统镜像](#system-image) |
| 夹爪固件 | `.bin` 固件 | 系统 → 夹爪配置，见[夹爪固件](#gripper-firmware) |

![系统更新页](../assets/backpack/update.webp)

### 升级顺序 {#order}

1. 停止录制，上传或导出全部录制并检查副本。
2. 对照[版本基线](#baseline)核对夹爪固件，低于要求时先[升级](#gripper-firmware)。
3. [导入 Collector OTA 包](#bundle)。纳管模式需同步升级 Core，先向技术支持确认版本；直接调用设备 API 的下游先检查[接口变更](#api-compatibility)。

旧客户端传入的 `v2` 格式名称映射为 XHE。

### 导入升级包 {#bundle}

!!! danger "升级前务必上传或导出全部录制数据"
    将数据保存到设备外并确认副本可读。升级至 0.5.4 后不能降级，旧版本无法读取新版数据。

<!-- TODO: 0.5.4 OTA 包文件名、大小、SHA256 与发布日期 -->
向[技术支持](../common/reference.md#support)获取 aarch64 OTA 包。此包仅更新 Collector 应用，RK3588 系统保持 V1.2.3。新项目默认 XHE，需要 Training MCAP 或 LeRobot 时[新建项目](monitor-record.md#project-task)选 V1。

1. 停止录制并完成备份。
2. 系统 → 系统更新，点击「上传固件包」，选择 `.tar.zst` 文件，点击「上传并校验」。
3. 在「待应用版本」卡核对版本为 0.5.4。
4. 点击「应用更新并重启」并确认，提示「更新已应用」即完成；超时则刷新页面。
5. 在[设备信息](system.md#device-info)确认版本，用短样本检查录制、回放和导出。

校验未通过时设备拒绝该包，原因见「上次错误」，当前版本照常运行。

### 回滚 {#rollback}

- OTA 安装失败时应用自动回滚到升级前版本。持续无法访问见[升级故障排查](troubleshooting.md#update)。
- 无手动回滚入口，低于当前版本的升级包会被拒绝。

### 背包系统镜像 {#system-image}

现有设备的背包系统保持 **V1.2.3**，升级 Collector 用[应用 OTA](#bundle)，无需刷镜像。新设备出厂预装 **V1.3.1-rc.2**，支持 [TF 卡复制](system.md#tf-card)；现有设备暂不支持升级到该系统。整机镜像（`.img`，适用 XENSE-3588Q）向技术支持获取并在指导下刷写。

- 控制台「上传固件包」只接受 `.tar.zst`，**不要在该入口上传 `.img`**。
- 刷写前将数据备份到设备外；镜像刷写不保留数据，也不能自动回退。

### 夹爪固件 {#gripper-firmware}

在 系统 → [夹爪配置](system.md#gripper) 页下方「夹爪固件升级」中刷写，无需电脑。固件文件见 PC 版[固件 OTA 升级](../pc/versions.md#ota)。

1. 停止录制，确认没有进行中的开合标定。
2. 选择目标夹爪（左 / 右）和 `.bin` 文件，点击「上传并刷写」并确认。
3. 提示「固件已刷写完成，设备正在重启」后，待夹爪重启，**重新拔插主夹爪 USB 线**，否则可能丢失数据。
4. 在[设备信息](system.md#device-info)核对版本；显示「未标定」时在[夹爪配置](system.md#gripper)重新标定。

从夹爪按[独立升级流程](../follower/firmware.md#mcu-ota)操作，刷写后重新拔插 24V 电源线，无需拔插 USB。

夹爪固件 1.3.3 下 IMU 为 200Hz，见[技术参数](../product/specs.md#specs)。刷写可「中止」，失败可重刷，不会损坏夹爪。

!!! danger "按主从角色选择固件，刷写中不要断电"
    主夹爪（SN 末位为 `m`）用 `tc-gu-01-master-<版本>.bin`（如 `tc-gu-01-master-1.3.3.bin`），从夹爪（SN 末位为 `s`）用 `tc-gu-01-slave-<版本>.bin`，与左右无关。选错固件会导致夹爪无法启动，需返厂恢复；写入中断电或拔线也会损坏固件。

## 各版本要点 {#history}

只列近期版本；更早版本的内容在升级后首次进入控制台时显示。

### 0.6.0-rc.1（2026-12-11，候选版） {#v060-rc1}

!!! warning "升级前请确认"
    - **回退未验证**：0.6.0 在设备数据库中新增字段，升级后不保证能回退到 0.5.4。
    - **TF 卡**：TF 卡复制需要背包系统 V1.3.1-rc.2，仅新设备出厂预装。V1.2.3 系统会把无法识别的卡重新分区并格式化为 ext4，不要在这些设备上插入存有数据的卡。

1. **录制加密**：预置平台公钥的设备，每条 XHE 录制写盘时即加密，设备上只能下载、上传或复制密文，不能回放或导出；只能使用 XHE 项目。未预置公钥的设备与以前相同。见[录制加密](system.md#encryption)。
2. **头显麦克风**：XHE 录制自动录下头显麦克风（Opus，原样写入 `/audio/head`），需新版 XR（待发布）；旧版 XR 不录音，其余照常。见 [XHE 数据格式](xhe-format.md#topics)。
3. **头显 H.265**：新建 XHE 项目时可在高级选项选「头显视频编码」H.264 或 H.265。
4. **TF 卡复制**：XHE 项目可开启「录制后复制到 TF 卡」，复制后读回校验，支持「安全释放」。见 [TF 卡](system.md#tf-card)。
5. **视频颜色**：录制和导出的 H.264 / H.265 写明色彩描述，修正浏览器、VLC 等播放器中的颜色偏移。

### 0.5.4（2026-12-10） {#v054}

**固件要求**：主、从夹爪固件须为 **1.3.3 或更高版本**，升级 Collector 前先刷好，见[版本基线](#baseline)。

1. **XHE 0.3**：设备上文件名为 `<录制编号>.g1.xhe.mcap`，下载或上传时为 `<录制编号>.xhe.mcap`。下游工具需支持 0.3，见 [XHE 数据格式](xhe-format.md)。
2. **时间戳更准**：按实际到达时间记录并保存设备时钟换算；腕部与视触觉时间戳统一为曝光中点。
3. **录制内容**：记录每路相机的曝光、白平衡等参数。
4. **头显直出**：XHE 项目的头显画面可由头显编码 H.264 原样保存，需 XTac UMI XR 0.4.9 及以上（先升级背包）；不开放头显 H.265。
5. **预览与丢帧**：修复录制和上传时预览卡顿及其导致的丢帧。
6. **3D 显示**：浏览器不支持 WebGL 时只有 3D 视图显示提示。
7. **COS 按设备分目录**：路径为 `桶 / 路径（可留空）/ 项目名 / 出厂 SN / 模式前缀-任务名-日期 /`，新建配置默认开启；读不到出厂 SN 时拒绝上传。见[上传配置](system.md#upload)。

### 0.5.3（2026-12-02） {#v053}

1. **XHE 0.2**：`.xhe.mcap` 改用 XHE 0.2，下游工具需支持，见 [XHE 数据格式](xhe-format.md)。
2. **头显去畸变内参**：修正录制中的相机内参顺序。
3. **流式编码锁定导出编码**：开启「流式编码」的项目，导出视频编码固定为项目默认。
4. **DEB 手动安装**：手动升级总会替换为新程序。

### 0.5.2（2026-12-01） {#v052}

1. **夹爪 IMU 对时**：双向对时，IMU 相对追踪器偏差从 16–28ms 降到约 3ms；主夹爪固件 1.3.0 起 200Hz，1.3.2 起支持 IMU V3（原始计数）。
2. **诊断包**：加入前两次启动的日志，见[设备信息](system.md#device-info)。
3. **单条录制上传接口**：`POST /api/episodes/{id}/upload`，请求体 `{"upload_backend_id": "..."}`，上传单条 `.xhe.mcap` 原件，不改变任务上传进度与归档状态。仅 standalone 模式。

### 0.5.1（2026-11-27） {#v051}

1. **S3 寻址方式**：可选 Path-style 或 Virtual-hosted-style；已有配置保持 Path-style。见[上传配置](system.md#upload)。

### 0.5.0（2026-11-25） {#v050}

<span id="api-compatibility"></span>

!!! danger "升级前请确认"
    1. **破坏性更新**：升级后**无法回退到 0.4.7**，旧版无法读取新版数据和缓存。
    2. **API / 纳管**：删除 `GET /api/episodes/{id}/export/training-mcap`，新增 `/api/auto-upload`，项目配置新增录制格式、流式编码、腕部相机规格、默认视频编码等字段。直接调用接口的脚本需同步调整；纳管模式需同步升级 Core。

    升级前将全部录制备份到设备外，见[导入升级包](#bundle)。

**固件要求**：主、从夹爪固件须为 **1.3.1 或更高版本**，升级 Collector 前先刷好，见[版本基线](#baseline)。

- **录制和回放**：新项目默认 XHE、双夹爪与头显双目鱼眼、High 导出质量；封存后可在「项目」页回放，按任务下载或上传原始文件。见[回放和导出](projects-export.md#playback)。
- **训练数据交付**：LeRobot 或 Training MCAP 需新建 V1 项目，可选 H.265 或 MJPEG。见[导出格式](projects-export.md#formats)。
- **自动上传和网络**：连接网线后空闲自动上传，失败重试；S3 断点续传；WiFi 自动重连。见[上传配置](system.md#upload)。
- **相机选择**：腕部 640×480 或 1920×1080（1080p 需对应标定）；头显分辨率按采集模式设置。见[项目采集配置](monitor-record.md#project-task)。
- **采集检查**：头显采集帧率低于 **28fps** 拒绝开录；XHE 每路跳帧不超过 **2%** 才通过封存检查；录制盘达 70% 阻止新录制。见[开录条件](monitor-record.md#record-gates)与[封存检查](monitor-record.md#record-stop)。
- **数据内容**：记录头显 PUI 版本；优化左手末端位姿换算与触觉色彩校正。

### 0.4.7（2026-11-05） {#v047}

1. **夹爪固件须先升到 1.2.7**：先在 0.4.6 上刷固件，再导入 0.4.7，见[升级顺序](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/backpack/update/#order)。
2. **USB 设备断连即停录**，见[录制中 USB 设备断连](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/backpack/monitor-record/#usb-disconnect)。
3. **帧率偏低提示**，见[停止后](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/backpack/monitor-record/#record-stop)。
4. **语音播报**：可选播报位置；新增四句，见[语音播报](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/backpack/gripper/#voice-cues)。
5. **开录包围盒**与越界方向提示，见[开录初始位姿检查](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/backpack/monitor-record/#initial-pose)。
6. **Tracker 电量**显示。
7. **清理残留数据**，见[设备信息](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/backpack/system/#device-info)。
8. **项目与任务**：名称搜索；禁止重名。
9. **导出时间对齐**：升级后已有导出需重新导出。
10. **取消手动回滚**，保留失败自动回退，见[回滚](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/backpack/update/#rollback)。
11. **配套头显应用**：XTac UMI XR 0.3.9。
12. **原始 MCAP 下载**（工程模式），见[下载原始录制](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/backpack/projects-export/#raw-mcap)。

### 0.4.6（2026-10-27） {#v046}

1. **开录初始位姿检查**，见[开录初始位姿检查](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/backpack/monitor-record/#initial-pose)。
2. **开录前自动重置坐标系**并核对左右 tracker。
3. **新建项目新增**「头显佩戴方式」与「导出质量」，见[选项目与任务](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/backpack/monitor-record/#project-task)。
4. **导出位姿以每条开录时的头显为原点**，见[坐标系 · 导出数据的原点](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/common/coordinates/#episode-origin)；左手 TCP 改用镜像约定（`tcp_frame_convention = mirrored-v1`）。
5. **升级后需重新导出**，新旧导出不要混用。
6. **导出与上传**：操作前勾选录制；上传前确认清单；新增腾讯云 COS 后端。
7. **诊断包**一键下载。
8. **其他**：语言切换移到系统页侧栏；位姿视图增加轨迹拖尾。
9. **配套头显应用**：XTac UMI XR 0.3.6。

### 0.4.3（2026-09-29） {#v043}

1. 控制台支持中英文界面。
2. 录制结束时确保写盘；失败注明原因。
3. 电脑与手机端显示失败原因。
4. 质量统计区分四种状态。
5. 项目、任务占用不计已归档录制。
6. 顶栏磁盘读数改为实测百分比。

### 0.4.2（2026-09-28） {#v042}

1. 录制中头显断开或数据约 3 秒未更新时停录并判为失败。
2. 语音播报可选中英文，区分 Tracker 与头显掉线。
3. 分别显示「Pico 未就绪」「Tracker 未就绪」。
4. 回放去掉触觉差分叠加。
5. 条数多时页面更流畅。
6. 数据格式不变。

### 0.4.1（2026-09-22） {#v041}

1. 自动同步头显的单目 / 双目、分辨率与图像源，开录前再核对。
2. 新建项目可选头显鱼眼原图或去畸变画面。

旧版升级说明见[升级与 OTA](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/backpack/update/)，遇到问题联系[支持](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/common/reference/#support)。
