# XHE 数据格式 {#xhe}

XHE（Xense Human-Experience）是 Collector 0.5.0 起的默认录制格式：每条录制一个 `.xhe.mcap` 文件，只含原始层（设备原始数据，不对齐、不推算）。本页定义 XTac UMI G1（UMI 夹爪）的原始层，依据 XHE 规格 0.3，对应 Collector 0.6.0。与 V1 项目导出格式的区别见[项目、回放与导出](projects-export.md)。

- **获取**：在[任务导出](projects-export.md#export)中下载 ZIP 或上传到远端。
- **范围**：TCP 位姿、开合度、30Hz 对齐等派生量不在文件中，按[常用换算](#derive)自行计算。

## 文件约定 {#file}

| 项目 | 约定 |
|---|---|
| 一集一个文件 | 一次录制（开始到停止）一个 MCAP，导出和上传交付的即是原件 |
| 文件名 | 本机、下载和上传均为 `<录制编号>.g1.xhe.mcap`（0.6.0 之前上传的为 `<录制编号>.xhe.mcap`）。加密录制见[下文](#encrypted) |
| 只记原始数据 | 按设备上报原样记录。唯一的变换是把头显 SDK 坐标轴换到 `world`；不计算 TCP 位姿和开合度，不做对齐 |
| 原生频率 | 相机 30fps（XHE 可选 60fps）、视触觉 60fps、夹爪编码器 100Hz、夹爪 IMU 200Hz（夹爪固件 1.3.3，或夹爪固件 1.3.4 起原生按芯片 FIFO 逐条记录，默认 1125Hz，见[夹爪 IMU](#imu-gripper)）、头显与追踪器的速度/加速度 200Hz（原生头显应用 5.1 起每条读数各自成条；旧版头显应用每个位姿帧一条）、位姿按头显上报频率（原生头显应用 100Hz）；一个样本一条消息，不丢、不补、不重采样，视频通道元数据 `time_mapping: native` |
| 消息编码 | 一律 protobuf，每个话题一种类型。优先用 [Foxglove 标准类型](https://docs.foxglove.dev/docs/visualization/message-schemas/introduction)，其余用 `xhe.*`（见[消息定义](#messages)）；消息定义存于 MCAP schema 记录 |
| 视频 | H.264 或 H.265，码流原样，一条消息一帧，无 B 帧；每路首帧为带参数集的关键帧（IDR），之后按固定帧数间隔，相邻关键帧不超过 2 秒。腕部与视触觉由采集端编码为 H.264，间隔 2 秒（30fps 相机每 60 帧，60fps 视触觉每 120 帧）。头显相机可由头显自行编码（H.264 或 H.265，按项目的「头显视频编码」，码流原样写入），此时 `xhe.capture.streams` 中该路带 `encoded_by`，通道元数据 `codec` 为实际编码。头显画面尺寸按项目设置：双目每眼 1280×960（XHE 可选 1920×1440、2560×1920、3248×2464），右眼单目 1920×1440（XHE 可选 2560×1920、3248×2464），帧率 30 或 60fps（XHE，3248×2464 只支持 30fps） |
| 压缩 | 文件整体不压缩 |
| 层 | 每个通道的元数据都有 `layer`，XHE 录制中均为 `raw` |
| 缺失值 | 设备未报的字段不设（proto3 `optional`，读取时查 presence）；整条样本缺失则无该消息。不用 0、-1、NaN 占位 |

### 加密录制 {#encrypted}

[启用录制加密](system.md#encryption)的设备上，XHE 文件在写盘前分块加密（AES-256-GCM），设备上不保留明文：

| 文件 | 内容 |
|---|---|
| `<录制编号>.g1.xhe.mcap.encrypt` | 密文，解密后即本页定义的 XHE 文件（0.6.0-rc.3 及更早录的为 `<录制编号>.xhe.encrypt.mcap`，照旧） |
| `<录制编号>.manifest.json` | 设备签名的清单，用于平台验证来源和完整性 |

两份文件须一起交给平台，用离线解密工具解密，见[解密加密录制](projects-export.md#decrypt)。

<!-- TODO: 头显直出码流的关键帧间隔由头显的编码器决定，没有实测数据；拿到一集头显 H.264/H.265 录制后确认实际间隔，再补进“视频”一行。 -->

## Profile {#profile}

元数据 `xhe.schema` 的 `profile` 记录本条录制所用设备，并决定必有话题；同一记录中 `version` 为 `0.3`、`product` 为 `xtac-umi-g1`。XTac UMI G1 一律为软同步（`soft`）。

| 控制台采集模式 | `profile` | 组成 |
|---|---|---|
| 双爪 | `umi` | 2 只夹爪，每只 1 路腕部鱼眼 + 2 路视触觉 + 编码器 + IMU；追踪器由头显定位，不录头显相机，头显位姿可选 |
| 双爪 + 头显双目 | `umi.pico-stereo` | `umi` + 头显双目（每眼 1280×960，XHE 可选 1920×1440、2560×1920 或 3248×2464）+ 头显位姿 |
| 双爪 + 头显右单目 | `umi.pico-mono` | `umi` + 头显右目（1920×1440，XHE 可选 2560×1920 或 3248×2464）+ 头显位姿 |

## 话题 {#topics}

命名规则为 `/<模态>/<位置>/<部件>/<流>`。`{left,right}` 表示左右各一个话题；「—」表示该 profile 无此话题。必有话题共 29（`umi`）、38（`umi.pico-stereo`）、35（`umi.pico-mono`）个，含每路的 `…/calibration`、`…/frame_info` 与 `<话题>/sample_info`。

**相机与视触觉**

| 话题 | 消息类型 | `umi` | `pico-stereo` | `pico-mono` | 频率 | 说明 |
|---|---|---|---|---|---|---|
| `/camera/{left,right}/wrist/video` | `foxglove.CompressedVideo` | 必有 | 必有 | 必有 | 30fps | 腕部鱼眼，未矫正；640×480 或 1920×1080，按项目设置 |
| `/camera/head/{left,right}/video` | `foxglove.CompressedVideo` | — | 必有 | — | 30 或 60fps | 头显双目鱼眼，每眼 1280×960（XHE 可选 1920×1440、2560×1920、3248×2464） |
| `/camera/head/video` | `foxglove.CompressedVideo` | — | — | 必有 | 30 或 60fps | 头显右目鱼眼，1920×1440（XHE 可选 2560×1920、3248×2464） |
| 每路相机的 `…/calibration` | `foxglove.CameraCalibration` | 必有 | 必有 | 必有 | 每集 1 条 | 内参，见[相机内参](#calibration) |
| 每路相机的 `…/frame_info` | `xhe.FrameInfo` | 必有 | 必有 | 必有 | 与视频逐帧对应 | 逐帧信息，见[逐帧信息](#timing) |
| `/tactile/{left,right}/{finger_left,finger_right}/video` | `foxglove.CompressedVideo` | 必有 | 必有 | 必有 | 60fps | 视触觉图像，采集端已矫正并校色，默认 700×400；没有内参 |
| 每路视触觉的 `…/frame_info` | `xhe.FrameInfo` | 必有 | 必有 | 必有 | 60fps | 逐帧信息，与图像逐帧对应 |

**位姿与运动**

| 话题 | 消息类型 | `umi` | `pico-stereo` | `pico-mono` | 频率 | 说明 |
|---|---|---|---|---|---|---|
| `/pose/{left,right}/tracker` | `foxglove.PoseInFrame` | 必有 | 必有 | 必有 | 原生 | 夹爪上追踪器本体的位姿，父系 `world`，子系 `{left,right}_tracker`；不是 TCP |
| `/pose/{left,right}/tracker/tracking` | `xhe.TrackingState` | 必有 | 必有 | 必有 | 同位姿 | 每个位姿样本的跟踪状态，追踪器置信度 0–4 在 `device_confidence` |
| `/pose/head` | `foxglove.PoseInFrame` | 可选 | 必有 | 必有 | 原生 | 头显位姿，父系 `world`，子系 `head`；`umi` 下头显报了就写 |
| `/pose/head/tracking` | `xhe.TrackingState` | 可选 | 必有 | 必有 | 同位姿 | 头显位姿的跟踪状态 |
| `/velocity/{left,right}/tracker` | `xhe.Twist` | 可选 | 可选 | 可选 | 原生 | 追踪器线速度与角速度，头显 SDK 原值换到 `world` |
| `/velocity/head` | `xhe.Twist` | 可选 | 可选 | 可选 | 原生 | 头显速度 |
| `/acceleration/{left,right}/tracker` | `xhe.Accel` | 可选 | 可选 | 可选 | 原生 | 追踪器线加速度与角加速度，头显 SDK 原值换到 `world` |
| `/acceleration/head` | `xhe.Accel` | 可选 | 可选 | 可选 | 原生 | 头显加速度 |
| `/tf_static` | `foxglove.FrameTransforms` | 必有 | 必有 | 必有 | 每集 1 条 | 全部固定外参，见[静态变换](#tf) |

速度与加速度按头显 SDK 读数写：SDK 不报的分量不写（零向量视为未报，不补零）；整条缺失则不发消息，并在该设备的 `unavailable` 中列出（`velocity.linear`、`velocity.angular`、`acceleration.linear`、`acceleration.angular`）。头显 App 不带 SDK 运动数据时无这些话题。

**夹爪**

| 话题 | 消息类型 | `umi` | `pico-stereo` | `pico-mono` | 频率 | 说明 |
|---|---|---|---|---|---|---|
| `/gripper/{left,right}/state` | `foxglove.JointStates` | 必有 | 必有 | 必有 | 100Hz | 编码器读数：一个关节 `{left,right}_gripper`，`position`（rad）与 `velocity`（rad/s）为实测值 |
| `/imu/{left,right}/gripper` | `xhe.Imu` | 必有 | 必有 | 必有 | 200Hz 或原生 1125Hz | 夹爪 IMU，`frame_id = {left,right}_gripper_imu`；标称频率见通道元数据 `rate_hz`，见[夹爪 IMU](#imu-gripper) |

### 夹爪 IMU {#imu-gripper}

夹爪 IMU 按夹爪固件能力有两种模式，都写 `/imu/{left,right}/gripper`（`xhe.Imu`，`frame_id = {left,right}_gripper_imu`）：

| | 固定频率（夹爪固件 1.3.3） | 原生（夹爪固件 1.3.4 起） |
|---|---|---|
| 样本 | 固件从 1125Hz 芯片 FIFO 挑样凑 200Hz | 芯片 FIFO 每条记录各上报一次 |
| 频率 | 200Hz | 1125Hz / 分频（1–11，默认 1，即 1125Hz）；通道元数据 `rate_hz` 为标称值，实际以每条样本的时间为准 |
| 低通 | 约 197 / 246Hz（陀螺 / 加计） | 分频 1 时同左；分频越大越低 |
| 丢样 | 不计数 | 样本数记入 `quality.imu_lost_samples` / `quality.encoder_lost_samples`，见下 |

- **是否启用**：按固件能力应答决定，不看版本号；旧固件照旧走 200Hz。采集端出错会自动重开，重开仍不稳定时退回 200Hz。
- **样本数量**：原生模式下每个夹爪 IMU 约每秒 1125 条（约 5.6 倍），录制后统计 `quality.imu_lost_samples` 为按采集时间缺口估算的丢失条数，历史页显示「夹爪 IMU 丢样 N 条」。该项是告警，不判录制失败。
- **轴向**：夹爪固件 **1.3.4.6 起 IMU 三轴方向改变**，采集端照原样写入、不换算。旧固件读数 `(x, y, z)` 换成新方向为 `(−z, −x, y)`；新旧录制用设备信息中的夹爪固件版本区分。左右夹爪须刷同一版固件。
- **安装位置**：只有夹爪固件 1.3.4.6 及以上且该侧有 IMU 时，`/tf_static` 才写入 `{side}_tcp → {side}_gripper → {side}_gripper_imu`（URDF 设计值，非逐台标定）；此前固件的 IMU 轴向是芯片自身轴向，写这份变换会错，因此不写。见[静态变换](#tf)。
- **标定元数据**：夹爪固件支持时，通道元数据 `calibration` 记录录制开始时的夹爪 IMU 标定（连上夹爪、开流之前读一次，开录时冻结）。夹爪固件 1.3.3 及更早不支持，不写这个键，录制照旧；读不到只告警，不影响连接和开录。JSON 结构见下。

`calibration` 的 JSON：

| 键 | 说明 |
|---|---|
| `revision` | 设备存储标定的修订号；**0 不代表没有标定**，是否有用户标定看 `offset.valid` |
| `offset` | `{gyro, accel, valid}`：`gyro`、`accel` 为零偏（芯片轴）；`valid` 表示设备存储的用户零偏标定有效，否则只有芯片出厂标定 |
| `mag` | `{hard_iron, soft_iron}`：硬铁、软铁补偿（设备轴）；只有磁标定有效时写 |
| `model` | `{flags, bias, slope, temperature, matrix}`：残差补偿模型（设备轴、SI）；`flags` 列出有模型的项（`accel`、`gyro`、`temperature`），有 `temperature` 时另有 `slope` 与温度范围 `temperature: [low, high]`；没有残差项时不写 |

- **补偿是否已生效**：零偏与磁力计补偿已经作用在样本里，读取时不要再补一次；残差补偿（`model`）**没有**作用在样本里。
- **重新标定**：重新标定后要重新连接夹爪才会读到新值。

**样本伴随话题**：每个原始传感器话题都有 `<话题>/sample_info`（`xhe.SampleInfo`），与原话题逐条对应、时间戳相同，记录设备对该样本上报的时钟、计数和状态位。

| 话题 | 消息类型 | `umi` | `pico-stereo` | `pico-mono` |
|---|---|---|---|---|
| `/gripper/{left,right}/state/sample_info`、`/imu/{left,right}/gripper/sample_info` | `xhe.SampleInfo` | 必有 | 必有 | 必有 |
| `/pose/{left,right}/tracker/sample_info` | `xhe.SampleInfo` | 必有 | 必有 | 必有 |
| `/velocity/{left,right}/tracker/sample_info`、`/acceleration/{left,right}/tracker/sample_info` | `xhe.SampleInfo` | 可选 | 可选 | 可选 |
| `/pose/head/sample_info` | `xhe.SampleInfo` | 可选 | 必有 | 必有 |
| `/velocity/head/sample_info`、`/acceleration/head/sample_info` | `xhe.SampleInfo` | 可选 | 可选 | 可选 |

**头显麦克风**

| 话题 | 消息类型 | `umi` | `pico-stereo` | `pico-mono` | 频率 | 说明 |
|---|---|---|---|---|---|---|
| `/audio/head` | `foxglove.RawAudio`（四路麦克风）或 `foxglove.CompressedAudio`（旧版头显应用） | 可选 | 可选 | 可选 | 每块 1 条（20ms） | 头显麦克风，原样写入，不解码；时间戳为块内首个采样的时刻。两种类型不会出现在同一条录制里 |
| `/audio/head/sample_info` | `xhe.SampleInfo` | 可选 | 可选 | 可选 | 同上 | 头显时钟时间、首个采样序号、接收时间与时间来源 |

- **何时有**：XHE 录制且头显应用支持录音时写入；旧版头显应用或开录被拒（如无麦克风权限）时没有，原因记在 `xhe.capture` 的 `audio` 中。
- **四路麦克风**（原生头显应用 5.1）：头显录下四个麦克风（`UNPROCESSED`）各自的原始声音，48kHz、16 bit、每块 4 声道交错 PCM（`format = pcm-s16`），`foxglove.RawAudio` 的 `number_of_channels = 4`。声道与头显上哪个麦克风的对应关系未定义；没有自动增益，人声比单声道小；每分钟约增加 23 MB。读取时按消息类型分别处理。
- **单声道 Opus**（旧版头显应用，或四路打不开时）：Opus 包原样写入 `foxglove.CompressedAudio`（`format = opus`），48kHz 单声道、每包 960 个采样（20ms）、32kbps。
- **流参数**：在通道元数据中，`sample_rate`、`channels`、`frame_samples`、`bitrate`（仅 Opus）、`input`；四路 PCM 时为 `channels = 4`、`frame_samples = 960`。
- **时间**：头显单调时钟经与头显相机相同的双向换算到主机时间轴（`time_source = device_two_way`）；换算不可用时用接收时刻（`receive`）。

**其他可选话题**

| 话题 | 消息类型 | 频率 | 说明 |
|---|---|---|---|
| `/devices/status` | `xhe.DeviceStatus` | 变化时 | 各设备的连接与电量 |
| `/events/operator` | `xhe.Event` | 稀疏 | 操作员标记：录制中单击右夹爪按键，写入同一时刻的两条事件，`kind` 为 `operator_tag` 与 `subtask_start` |
| `/time/mapping/<domain>` | `xhe.ClockMapping` | 稀疏 | 采集端实际使用的设备时钟到主机时间轴的换算，开录时一条，换算变化时再写一条；`<domain>` 为 `mcu_left`、`mcu_right`（夹爪 MCU）和 `pico`（头显，旧版头显 App 为 `pico_wall`） |

### 相机内参 {#calibration}

- **腕部**：`fisheye62`（Foxglove 鱼眼模型，`D` = k1、k2、k3、k4、p1、p2）。夹爪固件中的 OpenCV 鱼眼标定 k1–k4 原样写入，p1 = p2 = 0，镜头模型相同。画面为原始畸变图。
    - 取夹爪中与采集分辨率对应的标定（640×480 与 1920×1080 分开存，不互相换算）；无该分辨率标定时，这一侧没有 `…/calibration`，并在 `xhe.devices` 中记 `unavailable: calibration.<采集尺寸>`。
    - 通道元数据 `source` 标明来自单机标定（`per_unit`）或机型默认值（`model_default`）。
    - 标定不是 4 参数鱼眼或画面已矫正时也不写内参，原因记在 `unavailable`。
- **头显**：`kannala_brandt`（OpenCV fisheye：fx、fy、cx、cy、k1–k4）。
    - 头显上报 PICO equiDis62 模型，采集端在画面视场内把 k1–k4 最小二乘拟合到其径向曲线，舍弃两个切向项。上报模型、系数和拟合误差记在通道元数据 `reported_distortion_model`、`reported_distortion_coefficients`、`kannala_brandt_refit`，原厂参数存为附件。
    - 上报模型不是 equiDis62 时按原样写。
    - 四个针孔参数的读取顺序（鱼眼画面 `fx_fy_cx_cy`，去畸变画面 `cx_cy_fx_fy`）记在 `reported_intrinsics_order`。
- **视触觉**：图像已矫正，没有 `…/calibration`。

### 逐帧信息 {#timing}

`…/frame_info` 与视频逐帧一一对应，一条消息一帧：

- **腕部相机与视触觉**：`frame_index`（源帧序号，从 0 起）、`capture_time`（UVC 时间戳拟合到主机时间轴的采集时刻，与图像时间戳相同；拟合失败的帧不设）、`receive_time`（主机出队时刻）、`device_time`（UVC 原始时间戳）、`time_source`（拟合成功为 `device_pts`，退回缓冲区时间为 `receive`）。开录时为固定手动曝光（V4L2 `exposure_auto` = 手动）时，每帧另写设定值 `exposure_us`；否则 UVC 相机无逐帧曝光，不写，并在该设备的 `unavailable` 中列 `exposure`。
- **头显相机**：`frame_index`、`receive_time`、`device_time`（头显上报的拍摄时刻）、`time_source`（`device_two_way` 或 `receive`）。拍摄时刻经双向对时换算到主机时另写 `capture_time`（与图像时间戳相同）；开录时对时失败、整集退回收到时刻时没有 `capture_time`。头显相机没有逐帧曝光。

时间戳对应的曝光时刻记在通道元数据 `exposure_reference`，UMI 一律为 `midpoint`。

## 坐标系与静态变换 {#frames}

| 坐标系 | 含义 |
|---|---|
| `world` | 每条录制独立的世界系，Z 轴向上、右手系；按下开始录制时，头显按该帧的重力方向重置（见[坐标系](../common/coordinates.md#world)）。不同录制的 `world` 不保证相同 |
| `head` | 头显位姿的子系，原点与轴向见[局部坐标系](../common/coordinates.md#local) |
| `{left,right}_tracker` | 夹爪上追踪器的本体系 |
| `{left,right}_tcp` | 夹爪末端（TCP） |
| `{left,right}_gripper_imu` | 夹爪 IMU 的传感器系，轴向按传感器原样 |
| `<相机>_optical` | 相机光学系：X 右、Y 下、Z 前；`<相机>` 为话题中的位置与部件以 `_` 连接，如 `left_wrist_optical`、`left_finger_left_optical`、`head_left_optical`、`head_optical` |

<span id="tf"></span>
`/tf_static` 在录制开始时写一条，含以下变换（`T_parent_child`，米，四元数 x、y、z、w）：

| 父系 → 子系 | `umi` | `pico-stereo` | `pico-mono` | 来源 |
|---|---|---|---|---|
| `{left,right}_tracker` → `{left,right}_tcp` | 必有 | 必有 | 必有 | 每台夹爪的追踪器到 TCP 外参，取录制开始时的值 |
| `{left,right}_tcp` → `{left,right}_wrist_optical` | 必有 | 必有 | 必有 | 夹爪模型设计值（非逐台标定），原点为镜窗外表面顶点（相机视点），与 [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) v0.4.2 的 `*_camera_optical_link` 一致（见[夹爪模型](../common/coordinates.md#gripper-model)） |
| `{left,right}_tcp` → `{left,right}_gripper` → `{left,right}_gripper_imu` | 可选 | 可选 | 可选 | 夹爪 URDF 设计值；仅夹爪固件 1.3.4.6 及以上且该侧有 IMU 时写，见[夹爪 IMU](#imu-gripper) |
| `head` → `head_{left,right}_optical` | — | 必有 | — | 头显上报的相机外参，换算到 `head` 系 |
| `head` → `head_optical` | — | — | 必有 | 同上 |

!!! note "0.6.0-rc.6 之前的录制"
    `{left,right}_tcp → {left,right}_wrist_optical` 在 0.6.0-rc.6 改为上面 v0.4.1 的值：原点从 TCP 后方 14.0 cm 移到 11.7 cm，朝向和高度不变。0.6.0-rc.5 及更早录制的相机位置比新录制靠后 **2.3 cm**，旧录制不改写。与旧录制一起用时把平移 `(−0.1396717, 0, 0.059425)` m 换成 `(−0.1167217, 0, 0.059425)` m，未改写的旧录制以文件中的 `/tf_static` 为准。

## 消息定义 {#messages}

**Foxglove 标准类型**：`CompressedVideo`、`CameraCalibration`、`PoseInFrame`、`FrameTransforms`、`JointStates`，字段见 [Foxglove 文档](https://docs.foxglove.dev/docs/visualization/message-schemas/introduction)。

**`xhe.*` 自定义类型**（`optional` 字段可能不设，读取时查 presence）：

`xhe.FrameInfo`：一路相机或视触觉的逐帧信息，与图像消息一一对应。

| 号 | 字段 | 类型 | 说明 |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | 等于对应图像的时间戳 |
| 2 | `frame_index` | optional uint64 | 源帧在本路原始录制中的序号，从 0 起 |
| 3 | `capture_time` | optional Timestamp | 源帧采集时刻（主机时间轴），等于 `timestamp`；无法换算时不设 |
| 4 | `receive_time` | optional Timestamp | 主机收到（出队）源帧的时刻 |
| 5 | `device_time` | optional uint64 | 设备原始时钟（UVC PTS 或头显上报的拍摄时刻）；时钟与单位见通道元数据 `device_clock` |
| 6 | `repeated` | optional bool | 本帧重复上一帧的源帧（仅用于重排过时间的通道；UMI 不写） |
| 7 | `trigger_index` | optional uint64 | 触发该帧曝光的硬件同步脉冲序号；UMI 无硬件触发，不写 |
| 8 | `exposure_us` | optional uint32 | 设备报的曝光时长；只在固定手动曝光时写 |
| 9 | `time_source` | optional string | 时间的来源：`device_pts`、`device_two_way`、`receive` 等 |

`xhe.SampleInfo`：设备对一个样本的上报，用于时间溯源，与 `<话题>/sample_info` 逐条对应。

| 号 | 字段 | 类型 | 说明 |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | 等于配对消息的时间戳 |
| 2 | `receive_time` | optional Timestamp | 调用返回、内容完整进入主机进程的时刻 |
| 3 | `device_time` | optional uint64 | 设备原始时钟；时钟与单位见通道元数据 `device_clock` |
| 4 | `sequence` | optional uint64 | 设备样本计数（夹爪编码器与 IMU） |
| 5 | `flags` | optional uint32 | 设备上报的状态位（编码器状态字、IMU 有效位）；含义见通道元数据 `flags` |
| 6 | `query_begin_time` | optional uint64 | 查询型设备（PICO SDK）的查询窗口起点；时钟见通道元数据 `query_clock` |
| 7 | `query_end_time` | optional uint64 | 查询窗口终点 |
| 8 | `time_source` | optional string | 同 `FrameInfo`；例：夹爪走双向对时为 `device_two_way`，单向换算为 `device_one_way` |

`xhe.TrackingState`：一个跟踪本体的跟踪状态，与位姿消息一一对应。

| 号 | 字段 | 类型 | 说明 |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | 等于对应位姿的时间戳 |
| 2 | `child_frame_id` | string | 被跟踪的本体 |
| 3 | `state` | optional State | `TRACKING`（1，位姿有效）、`LIMITED`（2，降级）、`LOST`（3）、`INITIALIZING`（4）；追踪器由通道元数据 `state_map` 从设备码换算，头显位姿不写 |
| 4 | `valid` | optional bool | 预留字段，目前不写 |
| 5 | `quality` | optional double | 预留字段，目前不写 |
| 6 | `device_status` | optional int32 | 设备原生状态码（头显位姿） |
| 7 | `device_confidence` | optional int32 | 设备原生置信度（PICO 追踪器 0–4） |

`xhe.Imu`：传感器坐标系 `frame_id` 下的惯性测量，字段名沿用 ROS `sensor_msgs/Imu`。

| 号 | 字段 | 类型 | 说明 |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | 采样时刻 |
| 2 | `frame_id` | string | 传感器坐标系 |
| 3 | `linear_acceleration` | optional Vector3 | m/s² |
| 4 | `angular_velocity` | optional Vector3 | rad/s |
| 5 | `magnetic_field` | optional Vector3 | T |
| 6 | `temperature` | optional double | °C |
| 7 | `linear_acceleration_raw` | optional Vector3i | 设备原始计数 |
| 8 | `angular_velocity_raw` | optional Vector3i | 同上 |
| 9 | `magnetic_field_raw` | optional Vector3i | 同上 |
| 10 | `temperature_raw` | optional sint32 | 同上 |

计数到物理量的系数见通道元数据（`accel_scale`、`gyro_scale` 等），物理量 = 原始计数 × 系数。

`xhe.Twist` / `xhe.Accel`：本体 `child_frame_id` 在 `frame_id` 系下表达的速度 / 加速度（`frame_id = world` 即世界系下的量）。

| 号 | 字段 | 类型 | 说明 |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | 采样时刻 |
| 2 | `frame_id` | string | 表达所用的坐标系 |
| 3 | `child_frame_id` | string | 运动的本体 |
| 4 | `linear` | optional Vector3 | Twist：m/s；Accel：m/s² |
| 5 | `angular` | optional Vector3 | Twist：rad/s；Accel：rad/s² |

`xhe.Event`：离散事件。

| 号 | 字段 | 类型 | 说明 |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | 事件时刻（按键取按下） |
| 2 | `kind` | string | `operator_tag`、`subtask_start` |
| 3 | `source` | optional string | 来源，如 `right_gripper` |
| 4 | `label` | optional string | 标签：`tag`，或 `Subtask N` |
| 5 | `metadata` | repeated KeyValuePair | 其余内容（`subtask_id`、`sequence`、`side`、`key_id` 等），值一律是字符串 |

`xhe.DeviceStatus`：设备的慢变状态，变化时写一条。

| 号 | 字段 | 类型 | 说明 |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | 变化时刻 |
| 2 | `device_id` | string | 对应 `xhe.devices` 中的设备 |
| 3 | `connected` | optional bool | 是否连接 |
| 4 | `battery_level` | optional int32 | 设备原生电量值 |

`xhe.ClockMapping`：采集端实际使用的设备时钟到主机时间轴的换算。

| 号 | 字段 | 类型 | 说明 |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | 换算生效时刻（主机时间轴） |
| 2 | `method` | string | 换算方法：`two_way_min_rtt`（夹爪 MCU）、`two_way_rtt_gated`（PICO） |
| 3 | `offset_ns` | optional int64 | 锚点处的主机时间 − 设备时间 |
| 4 | `drift_ppb` | optional int64 | 设备时钟的速率偏差，ppb |
| 5 | `reference_ns` | optional uint64 | `offset_ns` 与 `drift_ppb` 所锚定的设备时间（ns） |
| 6 | `rtt_ns` | optional uint64 | 所依据样本的往返时延 |
| 7 | `residual_ns` | optional int64 | 拟合残差或不确定度；UMI 不写 |
| 8 | `trigger_index_offset` | optional int64 | 硬件触发方法用；UMI 不写 |
| 9 | `trigger_reference` | optional string | 硬件触发方法用；UMI 不写 |
| 10 | `latency_compensation_ns` | optional int64 | 收到时刻拟合法减去固定延迟时用；UMI 不写 |

换算是 `host = reference_ns + offset_ns + (device − reference_ns) × (1 + drift_ppb / 1e9)`，没有 `drift_ppb` 时为 `host = device + offset_ns`。

`xhe.Vector3i`：`x`、`y`、`z`，均为 sint32。

## 元数据记录 {#metadata}

MCAP Metadata 记录只存字符串，结构化值存为 JSON 字符串（下表标「JSON」）。采集端写五条记录：

`xhe.schema`（采集时写，之后不改）

| 键 | 必填 | 说明 |
|---|---|---|
| `version` | 是 | 规格版本，`0.3` |
| `profile` | 是 | `umi`、`umi.pico-stereo` 或 `umi.pico-mono`，见 [Profile](#profile) |
| `product` | 是 | 产品名 `xtac-umi-g1` |

`xhe.episode`

| 键 | 必填 | 说明 |
|---|---|---|
| `episode_id` | 是 | 这次录制的唯一 ID |
| `collector_device_id` | 是 | 录制所用的采集单元，等于 `xhe.devices` 中 `host` 条目的 `device_id`（主机烧录的产品序列号） |
| `project_id`、`task_id` | 是 | 所属项目与任务 |
| `started_at_ns`、`duration_ns` | 是 | 开始时刻（Unix 纳秒）与时长 |
| `task_name`、`prompt` | 否 | 任务名与指令，有值时写 |

UMI 不写规格中的 `operator_id`、`scene_id`、`success`、`primary_hand`、`quality_score`、`contact_frac_*` 等可选键。

`xhe.capture`

| 键 | 必填 | 说明 |
|---|---|---|
| `capture_mode` | 是 | 采集模式 |
| `sync_mode` | 是 | UMI 为 `soft`：各路按各自时钟采集、按时间对齐，偏差不在文件中修正 |
| `streams` | 是 | JSON：每路视频的 `source_name`（采集时的源通道）、`width`、`height`、`fps`、`codec`（`h264` / `h265`）、`container`（`video`）；头显自己编码的还有 `encoded_by` |
| `settings_fingerprint` | 是 | 采集设置的指纹 |
| `host_clock` | 是 | JSON：本文件的主机时间轴——`offset_ns`（加在单调时钟上的墙钟偏移，整集不变）、`measured_at_ns`（测定时刻）、`wall_source`（墙钟来源，`ntp` 或 `rtc`）、`ntp_synced`（当时是否已校时，可为 null）；文件中所有主机时间 = 单调时钟 + `offset_ns` |
| `settings` | 否 | JSON：`settings_fingerprint` 所据的项目采集设置，按实际生效的值写 |
| `skipped_checks` | 否 | JSON 列表：操作员跳过的开录检查（`pico_tracking_state`、`pico_initial_pose`）；空列表表示全部已执行 |
| `camera_controls` | 否 | JSON：腕部相机与视触觉开流后读回的全部 V4L2 控制项，键为视频话题，值为 `{api: "v4l2", controls: {<控制名>: {value, unit?, label?, auto?, inactive?}}}`；录制中不可改，因此为集级别记录。头显相机无法读回，无条目 |
| `audio` | 否 | JSON：键为 `/audio/head`，值含 `source`（`pico_microphone`）、`packets`、`lost_packets`、`samples`、`end_received`、`complete`，以及头显上报的 `device_samples`、`device_sent_packets`、`device_dropped_packets`、`device_error` 和开录失败时的 `start_error`；`complete` 为 true 表示全部收到、无丢包。四路 PCM 时仍用同一结构，`samples` 为目标采样块数 |
| `headset_mount`、`export_quality` | 否 | 头显佩戴方式、导出质量 |

`xhe.devices`

| 键 | 必填 | 说明 |
|---|---|---|
| `devices` | 是 | JSON 列表，每台参与采集的设备一条，内容为录制开始时设备的上报 |

每台设备的字段：`device_id`（必填，序列号；通道元数据的 `device_id` 指向它）、`kind`（必填：`host`、`gripper`、`tracker`、`headset`、`camera`、`tactile_sensor`）、`position`（`left`、`right`、`head`、`left_wrist`、`left_finger_left` 等）、`model`（必填）、`serial_number`（必填）、`firmware`（必填，JSON：名称 → 版本）、`software`（JSON）、`parent`、`vendor`、`identity`（JSON）、`bus`（JSON）、`unavailable`（设备报不出的必填项）。

- **`model` 写型号代码，不写序列号**：腕部鱼眼为 `IMX385`（USB 桥为 Sunplus、序列号以 `XC` 开头时按图像传感器写），视触觉为序列号开头的型号代码（如 `GSPS01`），夹爪 `xtac-umi-g1`，头显 `pico4u`，追踪器按序列号奇偶为 `left-tracker` / `right-tracker`，主机为设备树中的板卡型号（如 `Xense-3588Q`）。读不到时记入 `unavailable`，不写空字符串。
- **UMI 每条录制必须列出**：主机 1、夹爪 2、腕部相机 2、视触觉 4、头显 1、追踪器 2。
- **固件**：主机 `system_image`、`bsp`；夹爪 `gripper`（如 `1.3.3.0`）；相机与视触觉 `usb_release`（USB 描述符的 `bcdDevice`，4 位十六进制不带 `0x`，如 `0394`）；头显 `system`、`pui`；追踪器没有固件要求，`firmware` 为空。
- **软件**：主机 `collector`、`collector_commit`、`taccap_core`、`os`、`kernel`、`rockchip_mpp`、`rga`；头显 `capture_app`。
- **`unavailable`** 可能的项：`model`、`serial_number`、`firmware.<名称>`、`software.<名称>`、`calibration.<原因>`（该路没有内参，如 `calibration.1920x1080`）、`exposure`（相机报不出逐帧曝光）、`velocity.linear` 等（SDK 不报的运动量）。

`xhe.calibration`（录制开始时冻结，为设备当时使用的值）

| 键 | 必填 | 说明 |
|---|---|---|
| `grippers` | 是 | JSON：每侧一条 `{side, gripper_open_rad, source}`；`gripper_open_rad` 为从闭合到全开的编码器行程 |
| `tracker_to_tcp` | 否 | JSON：每侧一条 `{side, tracker, translation, rotation, source, version}`，与 `/tf_static` 中对应变换相同（`translation` 米，`rotation` 为 x、y、z、w）；`tracker` 为该侧追踪器在 `xhe.devices` 中的 `device_id`，`version` 为外参格式版本。读取时以 `/tf_static` 为准 |

**通道元数据**（字符串键值）：

| 适用通道 | 键 |
|---|---|
| 所有通道 | `layer`（必填） |
| 视频（`CompressedVideo`） | `width`、`height`、`codec`、`nominal_fps`、`role`、`source_name`、`time_mapping`；视触觉另有 `tactile_type`（`image`） |
| 相机与视触觉的 `…/frame_info` | `device_id`、`device_clock`、`exposure_reference`（UMI 恒为 `midpoint`）、`capture_time_source`；固定手动曝光时另有 `exposure_source` |
| 相机内参 | `source`；头显相机另有 `reported_intrinsics_order`、`reported_distortion_model`、`reported_distortion_coefficients`、`kannala_brandt_refit` |
| 原始传感器通道及其 `…/sample_info` | `device_id`（必填，对应 `xhe.devices`）、`device_clock`、`flags`、`query_clock` |
| IMU | `accel_scale`、`gyro_scale`、`mag_scale`、`temperature_scale`、`rate_hz`；夹爪 IMU 另有 `calibration`（JSON，见[夹爪 IMU](#imu-gripper)） |
| 位姿 | `source`、`primary`、`world_frame`（恒为 `world`）、`child_frame` |
| 速度与加速度 | `source` |
| 跟踪状态 | `state_map`（JSON：设备码 → `TrackingState.State`；只有追踪器有） |
| `/devices/status` | `battery_scale`（JSON：追踪器 → 电量满量程 10） |
| `/tf_static` | `sources`（每对坐标系的外参从哪来） |

**附件**：

- `tactile/{left,right}/{finger_left,finger_right}/rectify.json`：采集端矫正视触觉图像所用的参数。
- `tactile/{left,right}/{finger_left,finger_right}/color_grid.json`：同一路视触觉的校色网格。
- `calibration/headset_camera_parameters.json`：头显 App 上报的相机参数原文（内参、外参、畸变、原始键），有则写；`…/calibration` 话题是其结构化副本。

## 时间与单位 {#conventions}

| 项目 | 约定 |
|---|---|
| 时间戳 | `log_time` = 消息的 `timestamp` = 事件时刻（主机时间轴，Unix 纳秒）；`publish_time` = 消息写入录制文件的时刻（由原生录制转出时沿用原值）；设备时钟与收到时刻见 `…/frame_info` 与 `…/sample_info` |
| 三种时间 | 事件时刻为采样时刻或曝光中点；`receive_time` 为内容完整进入主机进程的时刻；写入时刻为 `publish_time`。正常顺序为 `log_time` ≤ `receive_time` ≤ `publish_time` |
| 单位 | m、rad、N、Nm、ns；字段名带单位后缀的除外（`_us`、`_mm` 等） |
| 四元数 | x、y、z、w |
| 变换 | `T_parent_child` = 子系在父系中的位姿，p_parent = T · p_child；链式 `T_world_left_tcp = T_world_left_tracker · T_left_tracker_left_tcp` |
| 设备 ID | 主机为烧录的产品序列号（如 `TCGU01A44A0053B`）；其余设备为各自序列号 |

## Collector 0.6.0 与规格 0.3 的差异 {#collector-060}

<span id="collector-054"></span>

- **头显麦克风先于规格写入**：`/audio/head` 按 `foxglove.CompressedAudio`（单声道 Opus）或 `foxglove.RawAudio`（四路 PCM）写入，规格 0.3 尚未收录这两种类型。

- **夹爪单向对时无换算记录**：夹爪退回单向换算（固件不支持双向对时或未进入交换模式）时不写 `/time/mapping/mcu_<side>`，样本 `time_source` 为 `device_one_way`；双向对时的录制有此记录。
- **夹爪标定少两个键**：`xhe.calibration.grippers` 只写 `side`、`gripper_open_rad`、`source`，不写规格中的 `gripper_closed_rad`、`calibrated_at`。
- **夹爪 IMU 通道元数据少三个键**：不写 `accel_range`、`gyro_range`、`factory_calibration_applied`。`rate_hz` 为请求的采样率（200，或原生模式的 1125 / 分频），实际频率以数据为准。
- **夹爪 IMU 安装位姿只在固件 1.3.4.6 及以上写入 `/tf_static`**：更早固件不写，见[夹爪 IMU](#imu-gripper)。
- **夹爪 IMU 标定元数据 `calibration`**：写 `/imu/{side}/gripper` 的通道元数据 `calibration`（JSON，结构见[夹爪 IMU](#imu-gripper)），规格 0.3 未列该键；夹爪固件不支持时不写。
- **腕部鱼眼无逐帧曝光**（设备限制）：非固定手动曝光时不写 `exposure_us`，相机 `unavailable` 中列 `exposure`；开录时的曝光模式和值见 `xhe.capture.camera_controls`。

规格中可选、0.6.0 不写的内容：`/time/clock/<domain>`（用伴随话题的 `receive_time`、`device_time` 与 `/time/mapping/<domain>` 代替）、`/imu/head` 与 `/imu/{left,right}/tracker`（规格中标为未接入）、`/pose/head_<source>`、每路的 `…/image`，以及 `xhe.episode` 中[元数据记录](#metadata)未列出的键。

!!! warning "对外分享前去掉设备信息、处理人脸"
    `xhe.devices` 与通道元数据含设备序列号，腕部与头显画面未做人脸打码。提供给第三方或公开发布前，删除或替换这些信息并处理画面。

## 常用换算 {#derive}

- **夹爪开合度**（0 = 闭合，1 = 全开）：`opening = position / gripper_open_rad`，`position` 取自 `/gripper/{side}/state`，`gripper_open_rad` 取自 `xhe.calibration` 同侧条目。
- **TCP 位姿**：`T_world_tcp = T_world_tracker · T_tracker_tcp`。`T_world_tracker` 取自 `/pose/{side}/tracker`，`T_tracker_tcp` 取自 `/tf_static` 中 `{side}_tracker` → `{side}_tcp`。TCP 线速度 `v_tcp = v_tracker + ω × (p_tcp − p_tracker)`，角速度与追踪器相同。
- **对齐到统一网格**：需要 30Hz 等统一网格时，按 `log_time` 插值或取最近帧。

## 读取 {#read}

**Foxglove**：直接打开 `.xhe.mcap`，可识别视频、位姿和 `/tf_static`，显示坐标系选 `world`。

**Python**：

```bash
pip install mcap mcap-protobuf-support numpy scipy
```

```python
import json
import numpy as np
from mcap.reader import make_reader
from mcap_protobuf.decoder import DecoderFactory
from scipy.spatial.transform import Rotation as R

def to_mat(translation, rotation):
    m = np.eye(4)
    m[:3, :3] = R.from_quat([rotation.x, rotation.y, rotation.z, rotation.w]).as_matrix()
    m[:3, 3] = [translation.x, translation.y, translation.z]
    return m

with open("episode.g1.xhe.mcap", "rb") as f:
    reader = make_reader(f, decoder_factories=[DecoderFactory()])

    meta = {m.name: dict(m.metadata) for m in reader.iter_metadata()}
    print(meta["xhe.schema"]["version"], meta["xhe.schema"]["profile"])
    grippers = {g["side"]: g for g in json.loads(meta["xhe.calibration"]["grippers"])}

    # 追踪器到 TCP 的外参
    tf = {}
    for _, _, _, msg in reader.iter_decoded_messages(topics=["/tf_static"]):
        for t in msg.transforms:
            tf[(t.parent_frame_id, t.child_frame_id)] = to_mat(t.translation, t.rotation)
    t_tracker_tcp = tf[("left_tracker", "left_tcp")]

    # 左腕相机的逐帧信息：采集时刻与设备时间戳
    for _, _, message, info in reader.iter_decoded_messages(topics=["/camera/left/wrist/frame_info"]):
        print(message.log_time, info.frame_index, info.time_source, info.device_time)

    # 左夹爪开合度
    for _, _, message, msg in reader.iter_decoded_messages(topics=["/gripper/left/state"]):
        opening = msg.joints[0].position / grippers["left"]["gripper_open_rad"]
        print(message.log_time, opening)

    # 左夹爪 TCP 位姿
    for _, _, message, msg in reader.iter_decoded_messages(topics=["/pose/left/tracker"]):
        t_world_tcp = to_mat(msg.pose.position, msg.pose.orientation) @ t_tracker_tcp
        print(message.log_time, t_world_tcp[:3, 3])
```
