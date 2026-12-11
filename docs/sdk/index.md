# SDK 与二次开发

`xense.taccap`（仓库 [TacCap-Gripper](https://github.com/XenseRobotics-AI/taccap-gripper)）是 XTac UMI G1 夹爪的开发包，提供 Python 与 C++ 接口，用于读取主夹爪、控制从夹爪。本页按 SDK 0.5.1 编写。

## 能做什么 {#scope}

| | 主夹爪 | 从夹爪 |
|---|---|---|
| 读开合 | 编码器，0..1 开度 | 电机位置，0..1 开度 |
| 其他数据 | IMU、按键 | 电机速度、力矩、温度 |
| 控制 | — | 阻抗控制（默认）、力位控制 |
| 共有 | LED、腕部相机、鱼眼内参、固件升级 | 同左；另有电机固件升级与版本查看 |

- 视触觉图像由 `xensesdk` 采集，不在本 SDK 中；SDK 0.4.4 起附带查看视触觉的[示例](#tactile)。
- 遥操作、抓取策略、数据录制属于上层应用。
- 从夹爪的控制器、状态读取与示例脚本见[从夹爪 → API 与示例](../follower/api.md)。

## 使用须知 {#notes}

- 所有电机命令都经夹爪主控板转发，主控板上的运动安全包络任何程序都无法绕过。
- 一只夹爪同时只能由一个程序、一个控制器使用。
- 日志位于 `~/.taccaplogs/`（可用环境变量 `TACCAP_LOG_DIR` 修改），每次运行一个文件。反馈问题时附上对应日志。

!!! danger "扫描会中断其他程序"
    `scan_grippers()` 和所有示例脚本启动时会停掉其他程序的夹爪数据流，正在夹持的从夹爪会卸力。数采或控制运行时不要扫描或运行示例脚本；自己的程序只在启动时扫描一次。

## 安装 {#python}

**推荐使用数采环境**：按[安装](../pc/install.md)装好数采仓库 `xense-taccap-lerobot` v0.1.6 即带有 SDK 0.5.1（子模块 `third_party/taccap-gripper`，含源码和示例脚本）。验证：

```bash
cd third_party/taccap-gripper
python -c "import xense.taccap as t; print(t.hello())"
```

应输出 `taccap-gripper OK; version 0.5.1`。版本不对时更新子模块并重跑 `./setup_env.sh --install`，见[仓库与子模块更新](../pc/versions.md#repo-update)。

### 单独安装（背包版或不用数采仓库） {#standalone}

按[从夹爪 · 安装 SDK 与主机配置](../follower/setup.md#install)安装：Miniforge → `v4l-utils` → 下载 SDK → 创建 mamba 环境 → 编译安装 → 主机配置。主、从夹爪步骤相同。

### 硬件自检 {#self-check}

```bash
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.side, g.role, g.firmware_sn)"
```

每只夹爪一行：主夹爪为 `Role.Leader`（序列号以 `m` 结尾），从夹爪为 `Role.Follower`（以 `s` 结尾）。从夹爪继续见[准备与自检](../follower/setup.md#self-check)；串口权限等问题见[主机配置](../pc/host-setup.md#first-use)。

### 集成到 C++ / ROS 2 工程 {#cpp}

把 SDK 源码作为 CMake 子目录引入，链接 `taccap_core`：

```cmake
set(TACCAP_BUILD_PYTHON   OFF CACHE BOOL "" FORCE)
set(TACCAP_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
add_subdirectory(path/to/TacCap-Gripper taccap-gripper-build)
target_link_libraries(my_target PRIVATE taccap_core)
```

在单独安装时创建的 `taccap` 环境中编译，其中已含全部编译依赖。C++ 接口与 Python 同名，位于 `xense::taccap` 命名空间。ROS 2 夹爪模型（URDF / Xacro）见 [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description)，用法见[夹爪模型](../common/coordinates.md#gripper-model)。

## API 要点 {#api}

示例为 Python，完整说明用 `help()` 查看，例如 `help(t.FollowerGripper)`。

```python
import xense.taccap as t
```

### 设备发现 {#discovery}

```python
for e in t.scan_grippers():
    print(e.side, e.role, e.firmware_sn, e.mcu_device)
```

多只夹爪时，按左右和主从选出目标，再用其 `mcu_device` 打开：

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

`normalize_position=True` 要求主夹爪已完成行程标定，见[夹爪标定](../pc/calibration.md#41)。

### 从夹爪：控制 {#follower}

见[从夹爪 → API 与示例](../follower/api.md)。

<span id="motor-primitives"></span>
电机底层接口绕过控制器保护，不要直接调用，见[电机底层接口](../follower/api.md#motor-primitives)。

### 腕部相机与鱼眼矫正 {#camera}

腕部相机默认不打开。需要时：

```python
g = t.FollowerGripper(ep.mcu_device, wrist_video="/dev/v4l/by-id/<相机>-video-index0",
                      open_cameras=True, undistort_wrist=True,
                      wrist_width=1920, wrist_height=1080)   # 不写时为 640×480、30fps
g.wrist_camera.start(lambda f: print(f.frame_index))
```

画面默认为 RGB。只看画面可直接用示例 `wrist_camera.py`。`close()` 释放相机后可立即用其他分辨率重新打开（0.5.0 起）。

<span id="fisheye-fallback"></span>
鱼眼内参存储在每只夹爪中。缺少对应分辨率的标定时，SDK 按设备标定状态报错或明确提示使用参考值。读取内参：

```python
cal, is_reference, reason = g.calibration.resolve_fisheye_for(1920, 1080)   # 按相机分辨率
```

- **按分辨率存放**：固件 1.3.1 为 640×480 与 1920×1080 分别存储标定，互不覆盖；`undistort_wrist=True` 按实际分辨率选用。旧设备升级后保留原 640×480 标定，1920×1080 槽为空，首次使用 1080p 前须完成该分辨率标定。
- **只有另一种分辨率的标定**：打开时报错，提示标定该分辨率或改用已标定的分辨率，不会静默改用参考内参。
- **参考内参**：`is_reference` 为真表示该分辨率未标定、使用参考内参，只适合看画面，不能替代设备实际标定。需要在矫正图上按像素测量时，写入该夹爪自己的标定：`python python/examples/fisheye_cal.py set-fisheye right --from-npz cam.npz --width 1920 --height 1080`（从夹爪加 `--follower`；`--width` / `--height` 必填）。`fisheye_cal.py show` 查看两种分辨率的内参。矫正后画面偏心属正常，不要修改内参中的 `cx`。详见[鱼眼标定读不到时会怎样](../pc/recording.md#fisheye-fallback)。

## 示例脚本 {#scripts}

脚本位于 SDK 源码的 `python/examples/`，在 SDK 源码目录运行（数采环境为 `third_party/taccap-gripper`，单独安装为 `TacCap-Gripper`）。

夹爪用 `left`、`right` 或完整序列号指定，只接一只时可省略；同侧同时接主从夹爪时用完整序列号。参数见 `--help`。

| 脚本 | 用途 | 影响 |
|---|---|---|
| `calibrate.py` | 主夹爪行程标定，流程见[夹爪标定](../pc/calibration.md#41) | 改写夹爪 |
| `leader_normalized_position.py` | 读取主夹爪开度 | 只读 |
| `fisheye_cal.py` | 查看 / 写入鱼眼内参 | `show` 只读，其余改写夹爪 |
| `read_intrinsics.py` | 导出腕部相机内参 | 只读 |
| `wrist_camera.py` | 腕部相机查看器 | 只读 |
| `tactile_sensor.py` | 视触觉传感器查看器（SDK 0.4.4 起） | 只读 |
| `rerun_viewer.py` | 夹爪状态、腕部相机、视触觉同屏查看（SDK 0.4.4 起） | 只读 |
| `ota_update.py` | 夹爪固件升级 | **刷写固件** |
| `motor_ota_update.py` | 电机固件升级 | **刷写固件** |

```bash
python python/examples/calibrate.py right
python python/examples/leader_normalized_position.py right
python python/examples/wrist_camera.py --list                  # 列出相机及其序列号
python python/examples/wrist_camera.py <相机序列号> --undistort   # 矫正后的画面
```

从夹爪的脚本（自检、键盘控制、阻抗与力位控制等）见[从夹爪 → 示例脚本](../follower/api.md#examples)。

<span id="firmware"></span>
固件升级：主夹爪见[固件 OTA 升级](../pc/versions.md#ota)，从夹爪见[固件与电机升级](../follower/firmware.md)。

### 视触觉传感器 {#tactile}

SDK 0.4.4 起附带。视触觉图像由 `xensesdk` 读取，单独安装的 `taccap` 环境已包含。

```bash
python python/examples/tactile_sensor.py --list     # 每个传感器装在哪只夹爪、哪一侧手指
python python/examples/tactile_sensor.py left       # 左夹爪的两个传感器
python python/examples/tactile_sensor.py left --finger right --outputs rectify,difference
```

- `left` / `right` 指**夹爪**，由同一 USB 集线器上的夹爪决定，查看时夹爪须插着。手指由传感器序列号末位区分：奇数为左，偶数为右。
- 每个传感器一列，依次为校正图像、标记点位移（marker flow）、差分图像和深度，方向和颜色与数采录制一致。
- **启动时不要碰凝胶**：差分图像和力以启动时刻为无接触基准；按 `c` 重新取基准（同样先松开）。

### 全链路检查 {#full-chain}

SDK 0.4.4 起附带，用 [Rerun](https://rerun.io) 在同一时间轴上显示一只夹爪的全部数据：夹爪状态（开度、速度、力矩、温度、状态位）、腕部相机、两个视触觉传感器（图像、标记点位移箭头、合力曲线）。

```bash
python python/examples/rerun_viewer.py left                  # 只看，不动电机
python python/examples/rerun_viewer.py left --save rig.rrd --duration 20   # 存成文件
```

- 绿色箭头为标记点位移，从初始位置指向当前位置，画法同 `xensesdk` 的 `drawMarkerMove`，**1:1 不放大**，长度即位移像素数。无接触时只显示绿点。
- 从夹爪边开合边查看：用键盘控制台的 `--rerun`，见[从夹爪 → 全链路检查](../follower/control.md#full-chain)。
- 相机与视触觉同时开启时，所有相机须用 MJPEG，见 [USB 带宽预算](../pc/host-setup.md#usb-budget)；腕部相机被其他程序占用时加 `--no-wrist`。

!!! warning "PC 版数采环境只能看图像"
    数采环境不含视触觉推理引擎，标记点位移、合力和深度会报 `No module named 'onnxruntime'`。在数采环境中，`rerun_viewer.py` 和 `gripper_console.py --rerun` 加 `--no-force`，`tactile_sensor.py` 加 `--outputs rectify,difference`。单独安装的 `taccap` 环境无此限制。

## 从旧版本迁移 {#migrate}

完整变更见 SDK [CHANGELOG](https://github.com/XenseRobotics-AI/taccap-gripper/blob/v0.5.1/CHANGELOG.md)。以下从 SDK 0.4.3 起记录迁移要点。

**0.4.3 → 0.4.4**（接口不变）

- 新增[视触觉](#tactile)与[全链路检查](#full-chain)示例。
- `environment.yml` 新增 `xensesdk` 与 `rerun-sdk`，NumPy 固定为 2.2.4（`xensesdk` 要求）。已有 `taccap` 环境执行 `mamba env update -f environment.yml --prune`，再重跑 `uv pip install -e . --no-build-isolation`。
- 日志和报错改为英文，匹配中文报错文本的脚本须更新，例如固件低于 1.2.11 的提示现为 `is below 1.2.11`。
- EL05 电机固件随 SDK 附带，`motor_ota_update.py` 不指定镜像时按夹爪记录的电机型号自动选择。

**0.4.4 → 0.4.5**（原有接口不变）

- 附带固件升至主夹爪 1.2.7 / 从夹爪 1.2.17，请[升级固件](../follower/firmware.md#mcu-ota)。IMU / 编码器设备时间戳改为 1MHz 时基，SDK 0.4.5 已适配；自行解析设备时间戳的程序须同步修改。
- 新增分时交换 `start_exchange()`：主机与夹爪轮流收发，避免重叠丢帧；需要 1.2.7 / 1.2.17 固件，主夹爪在旧固件上回退为普通推送。
- 从夹爪可以输出 IMU。
- 设备扫描期间释放 GIL，不再阻塞同进程的其他线程。

**0.4.5 → 0.4.6**（接口不变）

- 丢弃从夹爪固件 1.2.17 在收发重叠时重发的重复数据帧，控制器不再多走一步、按键不再多报一次。丢弃次数见 `g.transport.stats.duplicate_data_dropped`；分时交换模式不受影响。

**0.4.6 → 0.5.0**（2026-11-23，原有接口不变）

- 附带固件升至主夹爪 / 从夹爪 **1.3.1**，请[升级固件](../follower/firmware.md#mcu-ota)。SDK 按固件能力自动适配，1.2.7 / 1.2.17 上照常运行。
- 腕部相机支持 1920×1080：`LeaderGripper` / `FollowerGripper` 新增 `wrist_width`、`wrist_height`、`wrist_fps`，默认仍为 640×480、30fps。
- 鱼眼内参按分辨率存放和选用，见[腕部相机与鱼眼矫正](#camera)。只有另一种分辨率的标定时打开报错；`fisheye_cal.py set-fisheye` 必须带 `--width` / `--height`。
- `ForcePositionController.set_target(开度, grip=True)`：将目标标记为预期接触位置，夹爪停在目标附近时按夹持力夹紧，可用于薄物体夹持；不传时行为不变。
- 起步和制动加速度可配置，端点运动更平顺。
- 主夹爪固件 1.2.7 起，IMU 和编码器设备时间戳为 1MHz 时基，约 71 分钟回绕；字段格式不变但语义改变，须使用配套 SDK 及软件。
- 固件 1.3.1 起，IMU 加速度与角速度（6 轴）最高 1125Hz 上报，磁力计最高 100Hz；高频 IMU 须用分时交换 `start_exchange()`。1125Hz 是固件上报上限，录制与交付数据的采样率取决于采集流程。从夹爪电机状态按请求频率刷新，分时交换可在下发目标的同时获取电机状态与 IMU。从夹爪新增加速度计和陀螺仪校准、磁力计采集，优化初始化及回零。
- `close()` 释放腕部相机，关闭后可立即重新打开。
- 刷固件可用 `ota_update.py slave left` 按角色加左右选择夹爪。

**0.5.0 → 0.5.1**（2026-11-25，向后兼容，附带固件不变）

- `find_left()` / `find_right()` 可按角色过滤：`find_left(role=t.Role.Follower)`（C++ 为 `find_left(Role::Follower)`）。不传角色时仍返回该侧最先扫到的一只，不论主从；同侧同时接主从夹爪时可能选错并打印警告。只打开某一角色时请传 `role`。
- 示例中的视触觉查看器（`tactile_sensor.py` 等）修正左右镜像，现与背包版、数采驱动一样顺时针旋转 90°。仅影响示例，SDK 输出不变。
