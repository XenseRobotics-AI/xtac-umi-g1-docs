# 坐标系

两种形态的位姿都来自同一套 Pico4 头显与追踪器，坐标系定义相同；只有查看位姿的界面分「背包版 / PC 版」标签页写。

## 世界坐标系 {#world}

世界坐标系由头显建立，是右手系，重力对齐：

| 轴 | 方向 |
|---|---|
| 原点 | 建立（或重置）那一刻头显所在的位置 |
| X 轴（红） | 设备前向，沿头显前部相机安装面法线指向前方 |
| Y 轴（绿） | 设备左向 |
| Z 轴（蓝） | 设备上向 |

![世界坐标系](../assets/pico4/world-frame-origin.webp){ width="420" }

建立的时机两种形态不同，见[启动与坐标系对齐](pico4.md#pico-frame)：

- **背包版**：每次按下开始录制，背包让头显以这一帧为准，按重力方向重置世界坐标系。每条录制各有自己的世界系，采集期间重启 XTac UMI XR 不影响数据；开录时面朝作业区正前方。
- **PC 版**：XTac UMI XR 启动瞬间建立并冻结，之后转头、走动都不会带动它；重启会重新建系，原点和方向都会变。所以要朝机器人正前方启动，同一数据集采集期间不重启。
- 数据集里所有位姿都以它为参考：PC 版落盘末端 TCP 位姿 `tcp.x/y/z` 加 6D 旋转 `r1..r6`（旋转矩阵前两列，约定见[每帧记录内容](../pc/recording.md#53)）；背包版 XHE 文件在这个世界系（`world`）下记录头显与追踪器本体的位姿，追踪器到 TCP 的外参写在 `/tf_static`，见 [XHE 数据格式 · 坐标系](../backpack/xhe-format.md#frames)；V1 项目导出数据的原点见下一节。

## 导出数据的原点（背包版） {#episode-origin}

背包版从 XTac UMI Collector 0.4.6 起，导出的 LeRobot 数据集与训练 MCAP 里，状态与动作的位姿不再直接用上面的世界系，而是**每条录制各自以开录时的头显为原点**：

| 轴 | 方向 |
|---|---|
| 原点 | 这条录制第 0 帧的头显位置（挂脖时是胸前的头显位置） |
| X 轴 | 第 0 帧头显的水平朝向 |
| Y 轴 | 向左，与 X 正交 |
| Z 轴 | 竖直向上 |

- **原因**：每次开录前头显重置世界坐标系时，Pico 只把朝向和高度归零，水平位置仍可能残留几厘米到几十厘米。这样处理后同一数据集里每条的起点一致，不受这个残留和 XTac UMI XR 重启的影响。
- **变换**：先平移到第 0 帧头显位置，再绕竖直轴转到头显当时的水平朝向。只去掉平移和偏航，头显的俯仰、侧倾保留；是刚体变换，双手间距和相对姿态不变。
- **开录时面朝作业区正前方**：那一刻头显的水平朝向就是这条录制的 X 轴。[开录初始位姿检查](../backpack/monitor-record.md#initial-pose)用的也是这个参考系。
- **作用范围**：只作用于 V1 项目导出的状态与动作。XHE 文件、背包上的原始录制、回放和实时视图仍用录制时的世界系；`meta/xumi_collection_devices.json` 记录了每条的锚点（录制系里的位置、偏航与时刻），可换算回录制系。
- **不适用**：「双爪」模式不录头显位姿，导出不做这个变换；PC 版不受影响，仍用上面的世界系。

## 采集时的位姿视图 {#world-view}

=== "背包版"

    控制台「实时监控」页的位姿视图实时显示左右爪与头显的位姿，下方是左右爪开合角度（rad / deg / 开合百分比）。夹爪闭合时角度约 0.02rad，再施加一定的力可以到零。开录前逐个摇晃夹爪，确认左右位姿各自跟着动；不动或跳变先查[追踪器绑定](pico4.md#pico-tracker-bind)与视野遮挡。

=== "PC 版"

    `--display_data=true` 会在 Rerun 里开出 `/world` 3D 视图：夹爪以带标签的椭球 + 三轴画在实时 `tcp.*` 处，拖出一条轨迹面包屑。

    - 场景按 `FLU` 声明，初始视角朝 +X，世界轴标 `+X forward / +Y left / +Z up`。
    - 面包屑保留最近 90 个采样点（30fps 下约 3 秒），越旧越淡。
    - 头显相机开启时，头显以更小的琥珀色 `HEAD` 标记画进同一个 `/world`，不带轨迹。
    - `--show_trajectory` 默认开启，`false` 关闭；`--robot.enable_tracker=false` 时自动跳过。
    - 夹爪平放时 EE 标记应在两指中点、三轴呈 X 前 / Y 左 / Z 上，否则追踪器装错了。
    - 标量面板里的 `tracker pose` 是追踪器原始位姿，仅供查看；落盘的是 `tcp.*`。

## 局部坐标系 {#local}

头显本体坐标系（XHE 里的 `head`）的三轴与世界系同一约定：X 前（前部相机安装面法线方向）、Y 左、Z 上，右手系。原点是 PICO SDK 定义的头显 Head 点，位于两只前置 RGB 相机连线中点的正后方约 6.9cm，与相机大致同高。实测 Pico4 Ultra 企业版的两只前置相机在这个坐标系里约为左 (6.9, 3.2, −0.2)cm、右 (6.9, −3.2, −0.2)cm；每台头显略有差异，以 XHE 录制里 `head` → `head_{left,right}_optical` 的实际值为准。

夹爪的局部坐标系、末端（EEF）定义、追踪器安装位置与从夹爪法兰接口，以 [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) 为准（URDF / MJCF / USD 与坐标系说明），型号与要点见下方[夹爪模型](#gripper-model)。PC 版落盘的 `tcp.*` 即该定义下的夹爪末端；需要自定义时见 [RobotConfig 配置项](../pc/recording.md#robotconfig)。

## 夹爪模型 {#gripper-model}

[XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) **v0.4.0** 提供主夹爪（左 / 右）与从夹爪的 URDF、Xacro、MJCF、USD 模型。从夹爪有两款，链接与关节名相同：

| | RS00 从夹爪（当前款） | EL05 从夹爪（早期款，现有设备继续支持） |
|---|---|---|
| 指部电机 | RobStride RS00，持续堵转力矩 3.6N·m | RobStride EL05，最大输出力矩 1.1N·m |
| 左右 | 左右分开建模，每个接口都要指定 `side` | 左右共用一个模型 |
| ROS 2 包 | `taccap_slave_rs00_description` | `taccap_slave_description` |
| Python 模块 | `taccap_description.slave_rs00` | `taccap_description.slave` |
| 质量（不带 / 带转接件） | 0.930 / 0.965kg | 0.750 / 0.785kg |
| EEF（相对 `taccap_base_link`，米） | `[0.03485, 0, 0.2092578]` | `[0.036575, 0, 0.2009217]` |
| 与主夹爪的偏差 | 见下方，遥操作需要补偿 | 0.1mm 以内 |

- RS00 从夹爪的质量分布：本体 199g、电机 397g、每根手指 158g、相机 18g、转接件 35g。转接件材质为 `taccap_al6061_t6_anodized`。
- RS00 的两根手指铰链在 `taccap_base_link` 下的位置：左指 (12.85, +19.925, 56.85) mm，右指 (7.85, −19.925, 56.85) mm。
- 带转接件的模型以 `taccap_mount_link` 为根，它在 `taccap_base_link` 下方 12mm。
- 主夹爪的 `<side>_follower_link` 与从夹爪的 `taccap_base_link` 重合。

!!! warning "RS00 从夹爪与主夹爪不对齐"
    在 `<side>_follower_link` 下（从夹爪减主夹爪），RS00 从夹爪的 EEF 偏 (−1.725, 0, +8.336) mm，腕部相机偏 (−1.80, 0, +8.35) mm。遥操作把主夹爪位姿重定向到 RS00 从夹爪时必须补偿这段偏差。EL05 从夹爪与主夹爪对齐，不需要补偿。

**腕部相机原点**：v0.4.0 起所有型号统一为镜头光心，位于球罩窗口轴线上、窗口圈后方 22.7mm（镜头外表面后方 25.7mm）。

| 型号 | 父系 | v0.4.0 起（米） | v0.4.0 之前（米） |
|---|---|---|---|
| RS00 从夹爪 `taccap_camera_link` | `taccap_base_link` | `[-0.02465, 0, 0.06685]` | —（v0.4.0 新增） |
| EL05 从夹爪 `taccap_camera_link` | `taccap_base_link` | `[-0.02275, 0, 0.0585]` | `[-0.02275, 0, 0.06125]` |
| 主夹爪 `<side>_camera_link` | `<side>_base_link` | `[-0.02285, 0, 0.047]` | `[-0.02285, 0, 0.04975]` |

EL05 从夹爪和主夹爪的相机原点都沿 −Z 移动了 2.75mm，光学系跟着移动，轴向不变。旧位置是相机电路板上的占位点。只有 URDF / MJCF / USD 里的坐标系移动了：背包版 XHE 录制里的腕部相机外参（`{left,right}_tcp` → `{left,right}_wrist_optical`）一直使用镜头光心这个点，已录数据不需要修正；在真实相机上标定的外参也不受影响。

**安装**。只用 Python 时不需要 ROS：

```bash
pip install git+https://github.com/XenseRobotics-AI/xtac-umi-description.git@v0.4.0
```

```python
from taccap_description import master, slave, slave_rs00

slave_rs00.get_urdf_path(side="left", with_mount=True)   # RS00，必须指定 side
slave.get_urdf_path(with_mount=True)                     # EL05
master.get_urdf_path(side="right")
```

`slave_rs00` 还提供 `get_xacro_path()`、`get_mjcf_path(side=...)`、`get_usd_path(side=...)` 与 `get_config_path(side=...)`。

ROS 2（Humble / Jazzy）：

```bash
cd ~/ws/src && git clone --branch v0.4.0 https://github.com/XenseRobotics-AI/xtac-umi-description.git
cd ~/ws && rosdep install --from-paths src --ignore-src -y
colcon build && source install/setup.bash
ros2 launch taccap_slave_rs00_description display.launch.py side:=left with_mount:=true
```

把 RS00 从夹爪接到机械臂上：

```xml
<xacro:include filename="$(find taccap_slave_rs00_description)/urdf/taccap_g1_slave_rs00_macro.xacro"/>
<xacro:taccap_g1_slave_rs00 side="left" prefix="left_" with_mount="false"/>
```

EL05 从夹爪用 `$(find taccap_slave_description)/urdf/taccap_g1_slave_macro.xacro` 里的 `<xacro:taccap_g1_slave prefix="right_" with_mount="false"/>`。

**RViz 颜色**：RViz2 用一个链接的第一个材质给它的所有可视件上色。v0.4.0 起各包的 `display.launch.py` 把多出来的可视件挂到固定子链接 `<link>__visual<N>` 上，所以能按材质分色显示。把这些宏嵌进自己的机器人模型时，可以复用 launch 文件里的 `one_visual_per_link()`。
