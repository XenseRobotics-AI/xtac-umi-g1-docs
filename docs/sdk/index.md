# SDK 与二次开发

`xense.taccap`（仓库 [TacCap-Gripper](https://github.com/XenseRobotics-AI/taccap-gripper)）是 XTac UMI G1 夹爪的开发包，提供 Python 与 C++ 接口，用于读取主夹爪、控制从夹爪。本页按 SDK 0.5.2 编写。

## 能做什么 {#scope}

| | 主夹爪 | 从夹爪 |
|---|---|---|
| 读开合 | 编码器，0..1 开度 | 电机位置，0..1 开度 |
| 其他数据 | IMU、按键 | 电机速度、力矩、温度 |
| 控制 | — | 阻抗控制（默认）、力位控制 |
| 共有 | LED、腕部相机、鱼眼内参、固件升级 | 同左；另有电机固件升级与版本查看 |

视触觉图像由 `xensesdk` 采集，SDK 附带查看[示例](#tactile)。从夹爪接口见[从夹爪 → API 与示例](../follower/api.md)。

## 使用须知 {#notes}

- 运动安全包络在夹爪主控板上，任何程序都无法绕过。
- 一只夹爪同时只能由一个程序、一个控制器使用。
- 日志位于 `~/.taccaplogs/`（可用环境变量 `TACCAP_LOG_DIR` 修改），反馈问题时附上对应日志。

!!! danger "扫描会中断其他程序"
    `scan_grippers()` 和所有示例脚本启动时会停掉其他程序的夹爪数据流，正在夹持的从夹爪会卸力。数采或控制运行时不要扫描或运行示例脚本；自己的程序只在启动时扫描一次。

## 安装 {#python}

**推荐使用数采环境**：按[安装](../pc/install.md)装好的数采仓库 `xense-taccap-lerobot` v0.1.6 含 SDK 子模块 `third_party/taccap-gripper`（v0.5.1），按[仓库与子模块更新](../pc/versions.md#repo-update)更新到 v0.5.2 并重跑 `./setup_env.sh --install`。验证：

```bash
cd third_party/taccap-gripper
python -c "import xense.taccap as t; print(t.hello())"
```

应输出 `taccap-gripper OK; version 0.5.2`。

### 单独安装（背包版或不用数采仓库） {#standalone}

见[从夹爪 · 安装 SDK 与主机配置](../follower/setup.md#install)，主、从夹爪步骤相同。

### 硬件自检 {#self-check}

```bash
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.side, g.role, g.firmware_sn)"
```

主夹爪为 `Role.Leader`（序列号以 `m` 结尾），从夹爪为 `Role.Follower`（以 `s` 结尾）。从夹爪继续见[准备与自检](../follower/setup.md#self-check)；串口权限问题见[主机配置](../pc/host-setup.md#first-use)。

### 集成到 C++ / ROS 2 工程 {#cpp}

把 SDK 源码作为 CMake 子目录引入，链接 `taccap_core`：

```cmake
set(TACCAP_BUILD_PYTHON   OFF CACHE BOOL "" FORCE)
set(TACCAP_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
add_subdirectory(path/to/TacCap-Gripper taccap-gripper-build)
target_link_libraries(my_target PRIVATE taccap_core)
```

在 `taccap` 环境中编译。C++ 接口与 Python 同名，位于 `xense::taccap` 命名空间。ROS 2 夹爪模型见 [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) 和[夹爪模型](../common/coordinates.md#gripper-model)。

## API 要点 {#api}

完整说明用 `help()` 查看，例如 `help(t.FollowerGripper)`。

```python
import xense.taccap as t
```

### 设备发现 {#discovery}

```python
for e in t.scan_grippers():
    print(e.side, e.role, e.firmware_sn, e.mcu_device)
```

多只夹爪时按左右和主从选出目标，再用其 `mcu_device` 打开：

```python
ep = next(e for e in t.scan_grippers()
          if e.side == t.Side.Left and e.role == t.Role.Follower)
g = t.FollowerGripper(ep.mcu_device)
```

只接一只时可用 `t.find_follower()` / `t.find_leader()`。

### 主夹爪：读取 {#leader}

```python
g = t.LeaderGripper(ep.mcu_device, normalize_position=True)   # ep 按上面的方法挑出主夹爪
g.encoder.on_data(lambda s: print(s.position))   # 0 = 闭合,1 = 张开
g.imu.on_data(lambda s: print(s))
g.start_streaming(imu_hz=100, encoder_hz=100)
# ...
g.stop_streaming()
```

`normalize_position=True` 要求已完成[行程标定](../pc/calibration.md#41)。

### 从夹爪：控制 {#follower}

见[从夹爪 → API 与示例](../follower/api.md)。

<span id="motor-primitives"></span>
不要直接调用电机底层接口，见[电机底层接口](../follower/api.md#motor-primitives)。

### 腕部相机与鱼眼矫正 {#camera}

腕部相机默认不打开。需要时：

```python
g = t.FollowerGripper(ep.mcu_device, wrist_video="/dev/v4l/by-id/<相机>-video-index0",
                      open_cameras=True, undistort_wrist=True,
                      wrist_width=1920, wrist_height=1080)   # 不写时为 640×480、30fps
g.wrist_camera.start(lambda f: print(f.frame_index))
```

画面为 RGB；只看画面可用 `wrist_camera.py`。`close()` 释放相机后可立即用其他分辨率重新打开。

<span id="fisheye-fallback"></span>
鱼眼内参按分辨率（640×480、1920×1080）分别存储在夹爪中，`undistort_wrist=True` 按实际分辨率选用。读取：

```python
cal, is_reference, reason = g.calibration.resolve_fisheye_for(1920, 1080)   # 按相机分辨率
```

- **只有另一种分辨率的标定**：打开时报错，须标定该分辨率或改用已标定的分辨率。1920×1080 槽为空的设备，首次使用 1080p 前须完成标定。
- **参考内参**：`is_reference` 为真表示该分辨率未标定，只适合看画面。需要按像素测量时写入本机标定：`python python/examples/fisheye_cal.py set-fisheye right --from-npz cam.npz --width 1920 --height 1080`（从夹爪加 `--follower`）。`fisheye_cal.py show` 查看内参。矫正后画面偏心属正常，不要修改 `cx`。详见[鱼眼标定读不到时会怎样](../pc/recording.md#fisheye-fallback)。

## 示例脚本 {#scripts}

脚本位于 SDK 源码目录的 `python/examples/`（数采环境为 `third_party/taccap-gripper`）。夹爪用 `left`、`right` 或完整序列号指定，同侧同时接主从夹爪时用完整序列号；参数见 `--help`。

| 脚本 | 用途 | 影响 |
|---|---|---|
| `calibrate.py` | 主夹爪行程标定，流程见[夹爪标定](../pc/calibration.md#41) | 改写夹爪 |
| `leader_normalized_position.py` | 读取主夹爪开度 | 只读 |
| `fisheye_cal.py` | 查看 / 写入鱼眼内参 | `show` 只读，其余改写夹爪 |
| `read_intrinsics.py` | 导出腕部相机内参 | 只读 |
| `wrist_camera.py` | 腕部相机查看器 | 只读 |
| `tactile_sensor.py` | 视触觉传感器查看器 | 只读 |
| `rerun_viewer.py` | 夹爪状态、腕部相机、视触觉同屏查看 | 只读 |
| `ota_update.py` | 夹爪固件升级 | **刷写固件** |
| `motor_ota_update.py` | 电机固件升级 | **刷写固件** |

```bash
python python/examples/calibrate.py right
python python/examples/leader_normalized_position.py right
python python/examples/wrist_camera.py --list                  # 列出相机及其序列号
python python/examples/wrist_camera.py <相机序列号> --undistort   # 矫正后的画面
```

从夹爪脚本见[从夹爪 → 示例脚本](../follower/api.md#examples)。

<span id="firmware"></span>
固件升级：主夹爪见[固件 OTA 升级](../pc/versions.md#ota)，从夹爪见[固件与电机升级](../follower/firmware.md)。

### 视触觉传感器 {#tactile}

```bash
python python/examples/tactile_sensor.py --list     # 每个传感器装在哪只夹爪、哪一侧手指
python python/examples/tactile_sensor.py left       # 左夹爪的两个传感器
python python/examples/tactile_sensor.py left --finger right --outputs rectify,difference
```

- `left` / `right` 指同一 USB 集线器上的**夹爪**，查看时夹爪须插着。传感器序列号末位奇数为左手指，偶数为右手指。
- 每个传感器一列：校正图像、标记点位移（marker flow）、差分图像、深度。
- **启动时不要碰凝胶**：启动时刻为无接触基准；松开后按 `c` 重新取基准。

### 全链路检查 {#full-chain}

用 [Rerun](https://rerun.io) 在同一时间轴上显示一只夹爪的状态、腕部相机和两个视触觉传感器：

```bash
python python/examples/rerun_viewer.py left                  # 只看，不动电机
python python/examples/rerun_viewer.py left --save rig.rrd --duration 20   # 存成文件
```

- 绿色箭头为标记点位移，**1:1 不放大**，长度即位移像素数。
- 从夹爪边开合边查看：用键盘控制台的 `--rerun`，见[从夹爪 → 全链路检查](../follower/control.md#full-chain)。
- 相机与视触觉同时开启时，所有相机须用 MJPEG，见 [USB 带宽预算](../pc/host-setup.md#usb-budget)；腕部相机被占用时加 `--no-wrist`。

!!! warning "PC 版数采环境只能看图像"
    数采环境不含视触觉推理引擎，会报 `No module named 'onnxruntime'`。在数采环境中，`rerun_viewer.py` 和 `gripper_console.py --rerun` 加 `--no-force`，`tactile_sensor.py` 加 `--outputs rectify,difference`。

## 从旧版本迁移 {#migrate}

完整变更见 SDK [CHANGELOG](https://github.com/XenseRobotics-AI/taccap-gripper/blob/v0.5.2/CHANGELOG.md)。

**0.5.1 → 0.5.2**（2026-12-04，接口不变，附带固件升到主、从 **1.3.3**，命令集 V2.12）

- 修复 1125Hz IMU 丢样：回调分发队列 `dispatch_queue_frames` 默认 4096；同序号重试期间保持链路占用；从夹爪交换应答超时为 max(15 ms, 4T)。
- 固件 1.3.3 消除开流及电机使能 / 状态命令时的 IMU 断档，修复失能后电机被重新使能。
- 刷写后断电重启：从夹爪断开 24V 约 2 秒，主夹爪重新插拔 USB。

**0.5.0 → 0.5.1**（2026-11-25，向后兼容）

- `find_left()` / `find_right()` 可按角色过滤：`find_left(role=t.Role.Follower)`（C++ 为 `find_left(Role::Follower)`）。不传时返回该侧最先扫到的一只，同侧接主从夹爪时可能选错并打印警告。
- 示例视触觉查看器（`tactile_sensor.py` 等）不再左右镜像，与背包版、数采驱动一样顺时针旋转 90°。

**0.4.6 → 0.5.0**（2026-11-23，原有接口不变）

- 附带固件升到主、从 **1.3.1**，请[升级固件](../follower/firmware.md#mcu-ota)。
- 腕部相机支持 1920×1080：`LeaderGripper` / `FollowerGripper` 新增 `wrist_width`、`wrist_height`、`wrist_fps`，默认 640×480、30fps。
- 鱼眼内参按分辨率存放，见[腕部相机与鱼眼矫正](#camera)；`fisheye_cal.py set-fisheye` 必须带 `--width` / `--height`。
- `ForcePositionController.set_target(开度, grip=True)`：目标标记为预期接触位置，用于薄物体夹持。
- 起步和制动加速度可配置。
- IMU 和编码器设备时间戳为 1MHz 时基，约 71 分钟回绕。
- IMU 6 轴最高 1125Hz、磁力计最高 100Hz，高频 IMU 须用 `start_exchange()`；从夹爪新增 IMU 校准与磁力计采集。
- `close()` 释放腕部相机，可立即重新打开。
- 可用 `ota_update.py slave left` 按角色加左右选择夹爪刷写。

**0.4.5 → 0.4.6**（接口不变）

- 丢弃重复数据帧，计数见 `g.transport.stats.duplicate_data_dropped`。

**0.4.4 → 0.4.5**（原有接口不变）

- 附带固件升到主 1.2.7 / 从 1.2.17；设备时间戳改为 1MHz 时基，自行解析时间戳的程序须同步修改。
- 新增分时交换 `start_exchange()`，避免收发重叠丢帧。
- 从夹爪可以输出 IMU。
- 设备扫描期间释放 GIL。

**0.4.3 → 0.4.4**（接口不变）

- 新增[视触觉](#tactile)与[全链路检查](#full-chain)示例。
- `environment.yml` 新增 `xensesdk` 与 `rerun-sdk`，NumPy 固定为 2.2.4。已有环境执行 `mamba env update -f environment.yml --prune`，再重跑 `uv pip install -e . --no-build-isolation`。
- 日志和报错改为英文，例如固件低于 1.2.11 的提示为 `is below 1.2.11`。
- `motor_ota_update.py` 不指定镜像时，若 SDK 附带该型号镜像则按夹爪记录的型号自动选择；RS00 镜像向技术支持获取。
