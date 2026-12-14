# 故障排查

多数连接问题来自 `brltty`、串口权限或 ModemManager。先完成[主机配置 · 首次使用必做](host-setup.md#first-use)，并跑一次[自检](quickstart.md#self-check)。

## 反馈问题请附上完整日志 {#logs}

日志位于 `~/xenselogs/session_<时间戳>.log`，每次运行一份，反馈时附上整个文件。仅保留最近 15 份；目录用 `XENSE_LOG_DIR` 修改，屏幕日志级别用 `XENSE_LOG_LEVEL` 调整。

## 环境与安装

??? failure "`setup_env.sh --install` 启动即报 `needs system packages that are not installed`"
    按输出中的命令安装缺少的系统包，清单见[系统依赖包](install.md#apt)。`libusb-dev` 与 `v4l-utils` 缺失只告警，同样要装。

??? failure "`import xensesdk` / `import xensevr_pc_service_sdk` / `import xense.taccap` 失败"
    `mamba activate xense-taccap` 后重跑 `./setup_env.sh --install`，逐项验证见[安装验证](install.md#25)。

??? failure "`torchcodec` 加载失败 / 视频编码报错"
    `torchcodec`、PyTorch 或 PyAV（须为 `15.1.0`）版本不符。重跑 `setup_env.sh --install` 自动校正；带 `libsvtav1` 的系统 FFmpeg 需单独安装。

## 硬件异常 {#hardware}

记录序列号、连接方式、报错信息与现场照片；上下电时注意防静电。

!!! danger "异味、冒烟、明显发热、结构破损或线缆破皮"
    立即断电并停止使用。

??? failure "软件无法识别主夹爪 / `lsusb` 设备数量不符"
    `lsusb` 应列出双夹爪 6 个 UVC 设备（4 个 `Xense Robotics ... GSPS01…` 触觉 + 2 个 `Sunplus ... XCA…` 腕相机），单夹爪 3 个，见[序列号与左右识别](../common/gripper.md#sn)。数量不符时检查线缆锁紧与左右接法，换 USB 口或线缆。主夹爪只用配套 Type-C 线供电（DC 5V/500mA），不能接 9V/12V 快充。

??? failure "图像黑屏 / 无图像"
    用 `lsusb` 确认设备已识别，重启软件，再重新上电。

??? failure "图像有污点 / 模糊"
    用无尘布清洁传感器表面，见[维护保养](../common/maintenance.md)。划伤或凹陷需更换传感器。

??? failure "从夹爪不上电 / 通信异常"
    检查 24V 适配器与接口；先接 24V，再接 Type-C 并锁紧，见[供电与连接要求](../common/gripper.md#power)。走线避开运动区域。

??? failure "绑定从夹爪时报 `从爪固件版本过低,必须升级后才能使用本 SDK` / `Follower firmware too old`"
    从夹爪固件低于 1.2.5 会被拒绝连接，1.2.5–1.2.10 会提示升级。刷写 SDK 附带的从夹爪镜像，然后**拔下 24V 电源线，约 2 秒后插回**。只接一只从夹爪时：

    ```bash
    python third_party/taccap-gripper/python/examples/ota_update.py slave
    ```

    多只见[固件 OTA 升级](versions.md#ota)。

??? failure "刷写固件时报 `firmware file not found`"
    参数被当作镜像文件名但找不到，如不带版本号的 `tc-gu-01-master.bin` / `tc-gu-01-slave.bin`，或在 SDK 0.4.6 及更早版本写了 `slave left` / `master left`（0.5.0 起支持）。正确写法：

    - 全部刷写：`ota_update.py --all`；
    - 该角色只接一只：`ota_update.py master` / `ota_update.py slave`；
    - 指定某一只：`ota_update.py slave left`，或报错中 `shipped images` 列出的文件名加左右，如 `ota_update.py tc-gu-01-slave-1.3.3.bin left`。

    见[固件 OTA 升级](versions.md#ota)。

## 串口权限与设备发现

??? failure "`connect()` 报 `No leader gripper discovered for the <side> side.`"
    通常是当前用户不在 `dialout` 组（底层报错 `IoError: SerialBus: open(...): Permission denied`）。执行 `sudo usermod -aG dialout "$USER"`，重新登录后重新插拔夹爪，见[串口权限](host-setup.md#31)。

??? failure "`Device or resource busy`（热插拔后立即启动时；容器内 `/dev/ttyACM*` 报 busy 同理）"
    串口被 ModemManager、`brltty` 或未退出的脚本占用。关闭占用程序；[卸载 brltty](host-setup.md#brltty)（容器需在宿主机上操作）；ModemManager 临时等约 3 秒，永久方案见[关闭 ModemManager 抢占](host-setup.md#32)。之后重新插拔夹爪。

??? failure "修复权限后 `firmware_sn` 仍为空 / `role=Unknown`"
    保存底层报错，换线缆和 USB 口复测；仍为空请联系技术支持。

??? failure "报错指出某个 hub / 序列号"
    装配不符合"单左双右"。按报错指出的设备或 hub 检查接线，规则见[设备发现](host-setup.md#33)。

??? failure "腕相机 / 视触觉传感器无法打开、`video ... busy`"
    关闭占用相机的服务；执行 `sudo usermod -aG video "$USER"` 并重新登录。每次失败的相机不同时见下方 USB 带宽一节。

### USB 带宽不足 {#usb-bandwidth}

!!! warning "双夹爪装机当天即测量带宽"
    这是双夹爪最常见的故障，取决于夹爪所接的物理端口，见 [USB 带宽预算](host-setup.md#usb-budget)。

??? failure "某一路相机无法打开（`Cannot open camera N`），且每次失败的不是同一路"
    USB 总线预算约 384 Mbit/s，超出时最后打开的一路失败。

    **确认**：用 `lsusb -t` 数每条 `480M` 总线上的相机，六个共用一条很可能超出。启动时在另一终端看内核日志，出现 `Not enough bandwidth for altsetting N` 即确诊：

    ```bash
    sudo dmesg -w | grep --line-buffered -iE "uvcvideo|bandwidth|disconnect"
    ```

    也可分两组运行，各自正常、同时运行失败即为带宽问题：

    ```bash
    # 只开触觉(关掉腕相机)
    lerobot-teleoperate --robot.type=bi_taccap_gripper --robot.id=0 \
        --robot.left_enable_wrist_camera=false --robot.right_enable_wrist_camera=false \
        --robot.enable_tracker=false --fps=30 --display_data=true

    # 只开腕相机(关掉触觉)
    lerobot-teleoperate --robot.type=bi_taccap_gripper --robot.id=0 \
        --robot.enable_tactile=false \
        --robot.enable_tracker=false --fps=30 --display_data=true
    ```

    **解决**：

    - 确认腕相机为默认 `MJPG`，而非 `YUYV`（`--robot.wrist_camera_fourcc`）。
    - 增加 USB 主控制器而不是 hub（如 Thunderbolt / USB4 扩展坞）；接好后 `lsusb -t` 应多出一行 `480M` root_hub。
    - 临时可关闭腕相机录制；同一数据集不要混用两种配置。

??? question "实际超出多少？"
    在一台只有一条 `480M` 总线的双夹爪主机上实测：

    | 开哪些相机 | 预留 | 结果 |
    |---|---|---|
    | 只开四路触觉（两侧 `_enable_wrist_camera=false`） | 242 Mbit/s | 正常 |
    | 只开两路腕相机（`--robot.enable_tactile=false`） | 够用 | 正常 |
    | 六个全开（默认） | 6 × 60.4 = 362 Mbit/s | 失败 |

    预留量由固件 UVC 描述符决定，采集程序无法修改。自行读取：

    ```bash
    # I:* 是当前生效的 altsetting;类名在这个文件里是小写的 (video)
    sudo grep -E "^(T:|I:\*.*video|E:.*Isoc)" /sys/kernel/debug/usb/devices
    ```

    每个 video 接口 `E:` 行的 `MxPS=` 对应预留 `MxPS × 8000 × 8` bit/s，按总线求和后与约 384 Mbit/s 比较。

??? question "更换 USB 口、调低 `tactile_fps`、设置 `uvcvideo quirks=128` 是否有效？"
    均无效：同一控制器下的端口共用一条 USB 2.0 总线；`--robot.tactile_fps` 不改变 USB 数据流；`uvcvideo quirks=128` 覆盖不到 MJPEG 腕相机。

## Pico4 追踪器与位姿

??? failure "无位姿 / 追踪器无法连接 / 位姿不稳"
    最常见是电脑 WiFi 与头显有线网络冲突，关闭电脑 WiFi（见[网络连接](../common/pico4.md#pico-network)）。其余按[上电顺序](quickstart.md#power-on)逐项确认，必要时运行 `python -m lerobot.robots.taccap_gripper.check_tracker`。

??? failure "位姿参考系在 episode 之间漂移"
    采集期间重启了 XTac UMI XR，世界原点被重置。重启后的数据作为新数据集，见[坐标系对齐](../common/pico4.md#pico-frame)。

??? failure "采集间隙位姿中断 / 头显自动灭屏"
    在电源策略中先将「系统休眠」、再将「灭屏」设为「永不」，见[系统设置](../common/pico4.md#pico-system)。

??? failure "追踪模式中无法选择追踪器 / PC Service 无法发现该 SN / 配对界面搜不到追踪器"
    追踪器未绑定到当前头显。长按追踪器电源键约 6 秒至蓝红交替闪烁，在「体感追踪器」App 中点「开始配对」，见[绑定追踪器](../common/pico4.md#pico-tracker-bind)。

??? failure "XTac UMI XR 始终无法连接（未连接或连接失败）"
    有线选「USB网络」，WiFi 选「WiFi网络」并填「PC IP」，再点「连接」；确认电脑 WiFi 已关。见[网络连接](../common/pico4.md#pico-network)与[打开 App 后的界面](../common/pico4.md#pico-toolkit-ui)。

??? failure "头显显示「连接成功」，PC 端却收不到位姿"
    启动 [XenseVR PC Service](host-setup.md#35)，再用 `/opt/apps/roboticsservice/` 中的 `ConsoleDemo` 或 `python -m lerobot.robots.taccap_gripper.check_tracker` 检查能否读到带 `sn` 的位姿。读不到时确认两枚追踪器已开机并[绑定](../common/pico4.md#pico-tracker-bind)。

??? failure "追踪器左右匹配错误 / PC 服务枚举不稳定"
    用 `--robot.tracker_serial=<SN>` 固定指定，或核对序列号是否符合单左双右，见[追踪器序列号](../common/pico4.md#pico-tracker-sn)。

## 头显相机 {#head-camera}

??? failure "报 `... always records the headset ...` 或 `... does not record the headset ...`"
    去掉 `--robot.enable_head_camera`。录头显用 `--robot.type=xtac_umi_g1`，不录用 `--robot.type=bi_taccap_gripper`，见[头显相机](recording.md#56)。

??? failure "录制头显时一直停在等待首帧"
    PC Service 须 ≥ v0.2.0，且头显 App 正在推流。依次检查：

    ```bash
    # 1) 服务 deb 版本:需要 ≥ 0.2.0
    dpkg -s xensevr-pc-service | grep -E '^(Version|Architecture):'
    # 2) 是否带相机接口
    python -c "import xensevr_pc_service_sdk as xrt; print(hasattr(xrt, 'has_pico_camera_frame'))"
    ```

??? failure "`AttributeError: module 'xensevr_pc_service_sdk' has no attribute 'has_pico_camera_frame'`"
    加载的是 v0.2.0 之前的接口。用 `dpkg -s xensevr-pc-service | grep -E '^(Status|Version):'` 查版本，然后：

    - 更新到发布 tag（见[仓库与子模块更新](versions.md#repo-update)）后重跑 `./setup_env.sh --install`。
    - 仍为 `False` 时，用 `python -c "import xensevr_pc_service_sdk as x; print(x.__file__)"` 确认实际加载的模块。
    - `Status` 不是 `install ok installed`（如残留 `deinstall ok config-files`）时重新安装。

??? failure "日志反复出现左右眼偏差（skew）告警"
    左右眼时间差超过 `--robot.head_camera_pair_max_skew_ms`，相关帧可能不同步。降低主机负载（如 `--robot.head_camera_eyes=left` 只录一只眼），或排查[网络连接](../common/pico4.md#pico-network)。

??? failure "`head_camera_width/_height` 报尺寸不支持，或 connect 时报首帧尺寸不符"
    仅支持 `640x480`（默认）、`1024x768`、`1280x960`，且须与头显实际输出一致。默认不加这两个参数；头显分辨率改过时联系[技术支持](../common/reference.md#support)，见[头显相机](recording.md#56)。

## 采集与录制

??? failure "命令运行后立即退出：`--robot.id is required`"
    补上工位号，如 `lerobot-record --robot.type=bi_taccap_gripper --robot.id=0 ...`，见 [`--robot.id` 与硬件清单](recording.md#robot-id)。

??? failure "续录时硬件与数据集记录不一致"
    `--resume` 时更换了夹爪或传感器，不是错误：硬件清单新建 epoch，日志输出 `... recorded as a new epoch in .../hardware.json`。如为误插，停止录制并换回原设备。

??? failure "续录报 `refusing to resume it`"
    `--robot.id` 与数据集记录不一致。用原 `--robot.id` 续录，或换 `--dataset.repo_id` 新建数据集。

??? failure "录制中途异常退出，报 `ValueError: You must add one or several frames`"
    集间存盘时按下的**方向右键**被保留，导致下一集零帧。升级到 `0.0.7` 及以上。可用[会话日志](#logs)中的键盘时间戳排查。

??? failure "每集复位后打印 `[stale_frames]`，或出现相机采集卡顿告警"
    某路相机卡顿时，录入的是**重复的旧图像**（帧率不受影响）：

    ```text
    [stale_frames] episode 3 [left_tactile_left] 45/1800 frames served stale (2.5%): 25 gap(s), longest 21 frame(s)
    ```

    - **单帧**重复属正常。
    - 有**长连续段**的 episode 应弃用，常见于多路相机同时编码时 GPU 编码器占满。
    - 持续出现时按 [USB 带宽不足](#usb-bandwidth) 排查，或减少相机路数。

??? failure "日志出现 `[slow_frame] ... overrun=`"
    某帧超出帧预算（30fps 时 33.3ms），与 Rerun 无关。行末 `top_obs=` 列出最慢的传感器；偶发不影响数据。持续指向同一路相机时按 [USB 带宽不足](#usb-bandwidth) 排查；没有 NVIDIA 显卡见[没有 NVIDIA GPU 的主机怎么录](recording.md#no-gpu)。完整记录在[会话日志](#logs)。

??? failure "录制中途停止，提示 `Device lost mid-recording`"
    相机或夹爪编码器掉线，已录部分已保存；该集末尾约 1~2 秒为旧值，整条弃用。检查螺钉、走线与 USB 口（反复出现见 [USB 带宽不足](#usb-bandwidth)），再 `--resume` 续录，见[录制](recording.md#52)。

??? failure "无独立显卡的主机上，录制开始即报编码器无法打开"
    `lerobot-record ... --dataset.vcodec=libsvtav1 --dataset.streaming_encoding=false`，见[没有 NVIDIA GPU 的主机怎么录](recording.md#no-gpu)。

??? failure "编码器处理不及时，日志出现丢帧告警"
    出现 `Encoder queue full … dropped N frame(s)` 时，加大 `--dataset.encoder_threads`、使用 `--dataset.vcodec=auto`，或调整 `--dataset.encoder_queue_maxsize`，见[流式编码](recording.md#54)。

??? failure "夹爪开度不正确 / 闭合时不为 0"
    运行 `python third_party/taccap-gripper/python/examples/calibrate.py left`（或 `right`）重新标定，见[夹爪标定](calibration.md#41)。

??? failure "标定报 `encoder-max calibration needs command set >= V2.1`"
    固件过旧（leader < 1.2.0）。先升级 SDK，再按[固件 OTA 升级](versions.md#ota)刷固件，然后重跑 `calibrate.py`。

## 数据与磁盘

??? failure "采集变慢 / 磁盘写满"
    双夹爪原始视频吞吐可达约 280MB/s。先录几条实测体积与丢帧，定期 `df -h` 检查，见[存储规划](dataset.md#storage-planning)。

## Docker 交付镜像 {#docker}

本节仅适用于 [Docker 交付镜像](install.md#docker)。容器内串口 busy 见上文 `Device or resource busy`。

??? failure "`could not select device driver ... gpu` / 容器内看不到显卡"
    NVIDIA Container Toolkit 未装好或未重启 Docker。用 `docker run --rm --gpus all ubuntu:22.04 nvidia-smi` 检查；不行则重装 Toolkit 并 `sudo systemctl restart docker`。宿主机驱动需 ≥ 570.144。`install_customer.sh` 会自动安装 Toolkit。

??? failure "`Unknown runtime specified nvidia`，`docker compose` 无法启动"
    `compose.yaml` 使用 `runtime: nvidia`（见[容器里的图形界面](install.md#docker-gui)），须先注册：

    ```bash
    sudo nvidia-ctk runtime configure --runtime=docker
    sudo systemctl restart docker
    docker info --format '{{json .Runtimes}}'     # 输出里要能看到 nvidia
    ```

??? failure "容器内 Rerun 无法启动：`Failed to create surface for any enabled backend` / Vulkan adapter 错误，但 `nvidia-smi` 正常"
    - 以宿主机桌面用户执行 `xhost +si:localuser:root`，确认 `$DISPLAY` 非空。
    - `compose.yaml` 须用 `runtime: nvidia`，而非 `gpus: all`（后者没有 Vulkan，`vulkaninfo` 报 `INCOMPATIBLE_DRIVER`）；runtime 未注册时按上一条处理。
    - 确认容器内 `vulkaninfo --summary` 能识别显卡。

??? failure "`pull access denied ... 'docker login'`，或修改 `LEROBOT_IMAGE_TAG` 后拉取的仍是旧镜像"
    镜像公开，无需登录。在 `docker compose` 所在目录用 `docker compose config --images` 查看镜像名，检查 `.env` 中的 `LEROBOT_IMAGE`（默认 `ghcr.io/xenserobotics-ai/xense-taccap-lerobot`），再 `docker compose pull`，见[钉死镜像版本](install.md#docker-pin)。

??? failure "进入容器时打印 `groups: cannot find name for group ID <n>`"
    无害，可忽略。

??? failure "`0.0.5` 及更早镜像：`mamba activate` 报 `Shell not initialized`；开始录制即退出，报 `FileNotFoundError: 'spd-say'`；导出的 `.mp4` 报 `Permission denied`"
    `0.0.6` 起已修复，请升级镜像（见[钉死镜像版本](install.md#docker-pin)）。继续用旧镜像时：

    - 环境已自动激活；手动切换前先执行 `eval "$(mamba shell hook --shell bash)"`。
    - 录制时加 `--play_sounds=false`。
    - 视频文件仅 root 可读，按[数据放在哪](install.md#docker-data)以 root 复制并 `chown`，不要用 `--user`。

??? failure "宿主机能看到触觉传感器，容器内找不到"
    用 `docker compose run --rm xense-taccap` 进入容器，`ls /dev/v4l/by-id/*GSPS*` 检查节点。为空时在宿主机重新插拔 USB hub，再执行 `sudo udevadm settle --timeout=20`。

??? failure "容器重启后重新读取传感器配置，启动变慢"
    `xensesdk-cache` volume 被删除。保留该 volume，见[数据放在哪](install.md#docker-data)。

---

仍未解决时，准备完整报错、自检输出（`scan_grippers` 的 side / role / firmware_sn）、版本与复现命令，按[支持与反馈](../common/reference.md#support)反馈。
