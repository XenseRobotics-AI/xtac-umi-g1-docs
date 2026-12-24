# 项目、回放与导出

在控制台「项目」页[回放](#playback)、导出和删除录制。

## 项目页 {#projects}

层级为 **项目 → 任务 → 录制条目**。每条录制显示帧数、数据量与[质量](#quality)。

![项目页](../assets/backpack/project-list-live.webp)

| 位置 | 操作 |
|---|---|
| 页头 | 新建项目、按项目 / 任务名称搜索（不区分大小写）、按状态筛选 |
| 项目行 | 采集配置、新建任务、编辑（改名 / 上传后端 / 彻底删除） |
| 任务行 | 设为目标（录制落入此任务）、导出、编辑（改任务 / 彻底删除任务） |
| 录制条目 | 回放、删除；加密录制为「下载密文」「下载清单」「上传密文」，见[加密录制](#encrypted) |

新建项目与任务的字段见[选项目与任务](monitor-record.md#project-task)。

## 回放 {#playback}

在平板或电脑上点录制条目行尾的「回放」，无需下载或导出。手机版没有回放入口。

- XHE 项目须等条目通过[封存检查](monitor-record.md#record-stop)。
- 已归档的录制不能回放。

1. 「在线播放」：相机画面、位姿和夹爪开合度同步播放，可拖动进度条。
2. 「录制信息」：时长、帧数、数据量和通道信息。
3. 「返回项目」：回到项目页。

![旧版控制台回放界面，底部显示播放进度条和录制信息入口](../assets/backpack/playback-live.webp)

!!! warning "回放与预览、导出不能同时进行"
    三者共用硬件编解码器，占用时会被拒绝并提示占用方（相机断开后 15 秒内仍视为占用）。在实时监控页点击「关闭推流」或等导出结束后重试。

### 质量标记 {#quality}

「质量」列汇总每条录制的检查结果（XHE 项目见[停录后的封存检查](monitor-record.md#record-stop)）：

| 显示 | 含义 |
|---|---|
| 未发现异常 | 数据正常 |
| 统计中 | 正在录制 |
| 未完成统计 / 暂无统计 | 录制失败或较早的录制，无完整统计 |
| 录制失败 / 录制异常 / Pico 录制故障 | 录制中途出错，或头显在录制中故障 |
| 滞后 N / 断 N / 坏 N | 丢帧、设备掉线或坏帧次数 |
| 帧率偏低 … | 帧率偏低的相机 |
| 缺少 N 路相机 / N 路相机无帧 / 缺少 N 路传感器 | 应有的数据路缺失或无帧 |
| 追踪丢失 N 次 / 追踪失效 N ms | 追踪器丢失次数和累计时长 |

有标记的录制先回放确认，不可用则删除。缺路或零帧的录制无法导出。

## 导出 {#export}

在任务行点「导出」，打开「导出任务数据」：

<div class="tc-pair" markdown>

![导出对话框：预检与选录制](../assets/backpack/export-precheck-live.webp)

![导出对话框：去向、格式与上传设置](../assets/backpack/export-options.webp)

</div>

1. **预检**：通过时显示「预检通过，可导出或上传」；否则按列出的阻塞项处理后点「重新导出」。
2. **选录制**：勾选录制（表头复选框全选），之后才能下载、上传、归档或删除。
3. **选去向**：「下载到设备」或「上传到远端」。
4. **选格式**：XHE 项目为原始 XHE；需要 LeRobot 或 Training MCAP 时须在创建项目时选 V1。MCAP 文件名随格式变化。
5. **开始**：点「下载 …」或「上传 …」。进度为 预检 → 转码 → 构建 → 打包 / 上传 → 完成，关闭对话框不影响。
6. **加密录制**：不在导出范围内，预检会提示被排除的条数，见[加密录制](#encrypted)。
7. **导出提示**：开录时双手不在[初始范围](monitor-record.md#initial-pose)内的条目会提示「N 条录制开录时双手位置不在设定范围内」并列出编号，不影响导出。

### 下载到设备 {#download}

浏览器下载 ZIP。XHE 项目可按任务或从历史项目多选录制，ZIP 内为原始 `.xhe.mcap`：设备、下载和上传的文件名均为 `<录制编号>.g1.xhe.mcap`，内容不变。

勾选「下载完成后自动删除背包上的数据」可释放空间，「删除范围」二选一：

- **原始录制和导出包**（默认）：删除原始文件和本次压缩包。
- **仅原始录制**：保留压缩包，可再次下载。

只在压缩包完整下载后删除。删除方式同[归档](#archive)。

### 上传到远端 {#upload}

选择[上传后端](system.md#upload)（或点「＋ 新建上传后端…」），可勾选「上传完成后自动归档（删除本地源，只留元数据）」。未配置后端时使用设备保存的全局凭据。

- **上传内容**：XHE 项目每条录制一个 `<录制编号>.g1.xhe.mcap`（与设备上的文件名一致；0.6.0 之前上传的为 `<录制编号>.xhe.mcap`）；V1 项目按所选格式上传 LeRobot 数据集或每条一个 `.train.mcap`。
- **远端目录**：`项目名称 / 前缀-任务名-日期 /`，同一天追加到同一目录。腾讯云 COS 可加一级桶内路径前缀；「按设备分目录」在项目名称后加一级出厂 SN。已有旧版上传记录的任务沿用原目录。
- **确认清单**：打包后在「确认本次上传文件」中核对文件数、总大小和列表，点「确认上传」开始传输。
- **进度**：显示当前组与文件序号、已传字节、速度、当前组剩余时间和重试次数。失败自动重试，S3 支持断点续传；中途失败时远端 LeRobot 数据集保持上一批的完整状态。XHE 上传逐条记账：每条远端确认后即记下，中途取消或断网后再次上传只传剩下的（提示「已上传并记录 k 条，其余 m 条下次上传时继续」）。
- **续传同一数据集**：视频编码须与远端一致。

| 后端 | 支持的格式 |
|---|---|
| ModelScope | LeRobot 数据集、MCAP；自动建仓库 `账号名/项目名称`，可选私有（推荐）或公开 |
| S3 对象存储 | LeRobot 数据集、MCAP |
| 腾讯云 COS | LeRobot 数据集、MCAP |
| FTP / FTPS、NFS 网络存储 | LeRobot 数据集、MCAP |
| STS | 仅 MCAP |

「MCAP」在 XHE 项目中指原始 `.xhe.mcap`（XHE 项目只上传此格式），在 V1 项目中指 `.train.mcap`。

**发布到 ModelScope** 即用 ModelScope 后端上传。私有或公开只在首次建仓库时生效；公开后只能在 ModelScope 网页控制台撤回。

## 导出格式 {#formats}

V1 项目导出 LeRobot 或 Training MCAP。XHE 项目直接生成 `.xhe.mcap`（XHE 0.3），默认不生成 `.train.mcap`。

- 保留各路原生帧率与全部读数（触觉 60fps；夹爪 IMU 200Hz），按实际到达时间记录。
- 附带相机成像参数（如曝光、白平衡）、设备时钟到主机时钟的换算、设备与版本信息和相机内参。
- 可用 Foxglove 直接打开；读取工具需支持 0.3。旧版录制仍可回放和导出。

### LeRobot 数据集 {#lerobot}

标准 LeRobotDataset v3.0，30fps，含 `meta/`、`data/`、`videos/`，见 [LeRobotDataset v3.0 官方文档](https://huggingface.co/docs/lerobot/lerobot-dataset-v3)。

| 采集模式 | `robot_type` | 视频路数 | 状态 / 动作维度 |
|---|---|---|---|
| 双爪 | `bi_taccap_gripper` | 6 | 20 |
| 双爪 + 头显双目 | `xtac_umi_g1` | 8 | 29 |
| 双爪 + 头显右单目 | `xtac_umi_g1` | 7 | 29 |

另附 `meta/taccap_extrinsics.json`（追踪器外参）和 `meta/xumi_collection_devices.json`（采集设备与导出版本）。

- **位姿原点**：状态与动作中的头显、左右 TCP 位姿以每条开录时的头显为原点（「双爪」模式为录制时的世界系），见[坐标系 · 导出数据的原点](../common/coordinates.md#episode-origin)。
- **6-D 旋转 `r1..r6`**：同 PC 版，取旋转矩阵 R（世界 ← 本体）的前两列，`r1..r3` 为本体 X 轴、`r4..r6` 为本体 Y 轴，第三列为二者叉积，见[每帧记录内容](../pc/recording.md#53)。
- **数据集级声明**：`meta/info.json` 写明 `tcp_frame_convention`（当前为 `mirrored-v1`：左手 TCP 是右手约定绕自身 X 轴转 180°，相比同轴约定 `r4..r6` 反号、`r1..r3` 不变）和 `headset_mount`（`head` / `neck`）。一个数据集只能有一种佩戴方式，混合导出会报错。
- **追踪器置信度 `observation.tracker_confidence`**：逐帧 2 维（`left_tracker.confidence`、`right_tracker.confidence`），取该帧位姿所用追踪器样本的置信度，不计入状态与动作。导出不剔除轨迹，由训练侧决定是否掩掉不可信帧。

    | 值 | 含义 |
    |---|---|
    | 0 | 在头显视野内、静止，位置可信 |
    | 1 | 正常追踪 |
    | 2 | 出了头显视野，只有方向、没有位置，该帧 TCP 位姿不可信 |
    | 3、4 | 设备判定追踪异常 |
    | `-1` | 未知：录制时头显应用未上报置信度 |

- **不能与 0.4.3 及更早的导出混用**：位姿原点和左手 TCP 约定已变，按上述两个字段区分。

### MCAP {#mcap}

V1 项目选「V1 训练 MCAP」（可在新建项目时设为默认），每条录制导出一个 `<录制编号>.train.mcap`，以左腕相机为参考按训练时间轴对齐。内容与 [LeRobot 数据集](#lerobot)同源，可用 Foxglove 打开。

#### 时间轴 {#mcap-timeline}

- **训练网格**：取左腕鱼眼每帧的真实时刻（名义 30fps，不严格等间隔），只保留各路数据都覆盖的时段，并去掉第一帧。
- **训练行与图像**：每个网格点一条，`log_time` 与 `publish_time` 均等于网格时刻。
- **传感器**：夹爪编码器、IMU、头显与追踪器位姿等保留原生频率和原始时间戳。
- **网格 → 源帧**：每个网格点选用的各路源帧（含原始帧号）记录在 `episode` 元数据的 `training_alignment_v1` 与 `training_alignment_selection_v1`。

#### 话题 {#mcap-topics}

| 话题 | 消息类型 | 编码 | 说明 |
|---|---|---|---|
| `/train/state` | `taccap.train.State` | JSON | 每个网格点的观测状态，与 LeRobot 的 `observation.state` 逐元素相同 |
| `/train/action` | `taccap.train.Action` | JSON | 动作，与 LeRobot 的 `action` 相同（`action[i]` = `state[i+1]`） |
| `/train/tracker_confidence` | `taccap.train.TrackerConfidence` | JSON | 左右追踪器置信度，取值同 [LeRobot 的 `observation.tracker_confidence`](#lerobot) |
| `/camera/{left,right}/{fisheye,tactile_1,tactile_2}/<编码>` | `foxglove.CompressedVideo`（H.264 / H.265）或 `foxglove.CompressedImage`（MJPEG） | protobuf | 腕部鱼眼、左指 / 右指视触觉，每个网格点一帧 |
| `/camera/head/{left,right}/<编码>` | 同上 | protobuf | 头显画面：「双爪 + 头显双目」两路，「双爪 + 头显右单目」只有 `right` |
| `/mcu/{left,right}/encoder` | `taccap.mcu.Encoder` | JSON | 夹爪开合：`position_rad`（rad）、`velocity_rad_s`（rad/s）、`opening`（0–1 归一化开合度）、`timestamp_us`（设备时钟，µs） |
| `/mcu/{left,right}/imu` | `taccap.mcu.Imu` | JSON | 夹爪 IMU：`accel_mg`（mg）、`gyro_cdps`（0.01°/s）、`mag_cut`（0.01µT）、`temp_cc`（0.01°C） |
| `/pico/pose` | `taccap.pico.Pose` | JSON | 头显与追踪器的原始位姿 |
| `/pico/head/pose`、`/pico/{left,right}/ee/pose` | `foxglove.PoseInFrame` | JSON | 供 Foxglove 显示的头显与左右末端位姿 |
| `/tf` | `foxglove.FrameTransforms` | JSON | 供 Foxglove 显示的坐标变换 |
| `/events/device_status`、`/events/device_connection` | — | JSON | 设备状态与连接事件 |
| `/events/operator_tag`、`/events/subtask_state` | — | JSON | 按键标记与子任务事件 |

- `<编码>` 为 `h264`、`h265` 或 `mjpeg`，由项目的导出视频编码决定，不二次编码。
- 相机路数同 LeRobot（6 / 8 / 7 路）。
- 状态与动作每条消息同时提供按部位嵌套（`left_tcp{x,y,z,r1..r6}`、`left_gripper.pos`、`right_tcp`、`right_gripper.pos`，头显模式另有 `head{…}`）和扁平数组 `values[]`（顺序同 LeRobot）两种写法，位姿约定同 [LeRobot 数据集](#lerobot)。
- 文件不压缩，不含 `/tf_static` 和附件。

#### 元数据记录 {#mcap-metadata}

| 名称 | 主要内容 |
|---|---|
| `xense_train_mcap` | `format_version`（`1`）、`nominal_encoder_fps`（`30`）、`timing`（`reference_camera_timestamps`）、`rows`、`state_dim`、`robot_type`、`tcp_frame_convention`、`headset_mount`、`dimension_names`（逗号分隔的维度名）、`state_action_mapping` |
| `episode` | `episode_id`、`project_id`、`task_id`、`task_name`、`prompt`（语言指令）、`capture_mode`、`started_at_ms`、左右夹爪行程标定、相机标定、采集设备与版本、网格对齐表等 |
| `xumi_lerobot_episode` | `xumi_collection_devices`（采集设备）与 `taccap_extrinsics`（追踪器外参），同 LeRobot 的 `meta/` 附带文件 |
| `xense_lerobot_video_stats` | 各路视频的帧数统计（有则写） |

#### 与原始记录的区别 {#mcap-vs-raw}

| | 原始记录 | 导出的 `.train.mcap` |
|---|---|---|
| 位置 | 背包数据盘；工程模式下可[按单条下载](#raw-mcap) | 下载或上传到远端 |
| 频率 | 设备原生频率：视触觉 60fps，腕部鱼眼 30fps，夹爪开合 100Hz，IMU 200Hz | 图像与状态 / 动作对齐到左腕鱼眼帧时刻（名义 30fps）；传感器保留原生频率 |
| 图像 | 原始画面，未矫正 | 按项目设置矫正 |

#### 压缩包结构 {#mcap-zip}

ZIP 不压缩，路径为 `<项目名称>/<前缀>-<任务名>-<YYMMDD>/<录制编号>.train.mcap`。前缀：「双爪」为 `taccap-g1`，头显模式为 `xtac-umi-g1`。日期为录制开始时的北京时间，跨天的任务分多个目录。

## 下载原始录制 {#raw-mcap}

XHE 项目的原始文件通过[任务导出](#export)获取，见 [XHE 数据格式](xhe-format.md)。以下步骤用于下载旧版 V1 的单条原始录制，供技术支持或数据分析。

1. 在技术支持指导下开启工程模式。
2. 在「项目」页点录制的「导出原始 MCAP」，浏览器下载该条 `.mcap`（电脑、手机均可）。

- 仅限已就绪、或已上传但保留本地源文件的录制；须在[归档](#archive)前下载。
- 下载的是设备原件，不转码、不矫正、不做 30Hz 重采样。

## 加密录制 {#encrypted}

[启用录制加密](system.md#encryption)的设备上，每条录制保存为密文 `<录制编号>.g1.xhe.mcap.encrypt` 和设备签名的清单 `<录制编号>.manifest.json`（旧版本录的为 `<录制编号>.xhe.encrypt.mcap`，照常处理，不改名）。设备不解密，只能原样取出：

| 操作 | 说明 |
|---|---|
| 下载密文 | 录制行的「下载密文」下载 ZIP（`<录制编号>-encrypted.zip`），密文和清单都在里面 |
| 打包下载 | 在任务「导出」中勾选一条或多条录制，选「下载到设备」，下载一个 ZIP（`<任务 id>-encrypted.zip`）；包内为 `<项目名>/<任务名>/` 下的密文和清单，默认跳过已下载过的录制。整包发完才记为已下载，中断可重试 |
| 上传密文 | 在任务「导出」中勾选录制，选「上传到远端」和上传配置（需支持密文，STS 不支持）；点「准备上传」核对目录、文件、大小和归档选项，确认后开始。已上传的跳过 |
| 有线自动上传 | 项目绑定上传配置并打开项目和设备两级「有线自动上传」后，连接有线网络会自动上传所有待上传的密文和清单，无需逐次确认；录制中不启动，检测到开录会中止 |
| 复制到 TF 卡 | 项目开启「录制后复制到 TF 卡」时自动复制，见 [TF 卡](system.md#tf-card) |

- 不能回放，也不能导出 LeRobot 或 MCAP；任务导出只包含明文录制，预检提示被排除的加密录制条数。
- 不能在录制行逐条上传；逐条下载或打包下载均可。
- 密文和清单须一起交给平台解密，缺清单的录制无法确认来源。
- 归档和删除时清单随密文一起删除。
- 历史页在加密项目和任务旁显示锁标识；加密录制请使用加密项目（新建项目时按设备加密状态固定，见[录制加密](system.md#encryption)）。

### 解密加密录制 {#decrypt}

加密录制由平台的离线解密工具（Windows / Linux 桌面程序，`taccap-decryptor`）解密，向[技术支持](../common/reference.md#support)获取：

1. 准备好平台私钥（PKCS#8 PEM，不带口令）、可选的设备公钥目录（烧录时收回的 `device-keys/`）和输出目录。
2. 选择要解密的数据：设备导出的 ZIP 包、存放录制的文件夹，或单条 `.encrypt` 文件，点「扫描」查看每条将解密、跳过或无法处理及原因。
3. 点「开始解密」。结果写到 `<输出目录>/<原相对目录>/<录制编号>.g1.xhe.mcap`，并生成 `decrypt-report.csv`。

配置了设备公钥目录时逐条验证：清单签名者是登记过的设备、签名有效、硬件序列号与登记一致、密文大小和 SHA-256 与清单一致，任何一项不过不解密。未配置时只逐块校验密文完整性，结果标为「未验证来源」，仅用于来源已经确认的数据。

## 归档 {#archive}

归档**删除设备上的原始文件，只保留记录**，之后不能回放、重新导出或下载原始 MCAP。

在导出对话框勾选录制后点「归档」，或上传时勾选「上传完成后自动归档」。从未上传或下载过的录制需额外确认。

## 删除 {#delete}

删除不可恢复，记录一并删除；远端副本不受影响。

- **单条**：录制行点「删除」。
- **多条**：在导出对话框勾选后点「彻底删除」。
- **整个项目或任务**：编辑菜单中点「彻底删除」，输入名称确认。
