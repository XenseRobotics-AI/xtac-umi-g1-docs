# 坐标系

两种形态的位姿来自同一套 Pico4 头显与追踪器，坐标系定义相同；查看位姿的界面分标签页写。

## 世界坐标系 {#world}

世界坐标系由头显建立，为重力对齐的右手系：

| 轴 | 方向 |
|---|---|
| 原点 | 建立（或重置）时头显所在位置 |
| X 轴（红） | 设备前向，沿头显前部相机安装面法线指向前方 |
| Y 轴（绿） | 设备左向 |
| Z 轴（蓝） | 设备上向 |

![世界坐标系](../assets/pico4/world-frame-origin.webp){ width="420" }

建立时机见[启动与坐标系对齐](pico4.md#pico-frame)：

- **背包版**：每次开始录制时，头显按重力方向重置世界系。每条录制各自独立，采集期间重启 XTac UMI XR 不影响数据。开录时面朝作业区正前方。
- **PC 版**：XTac UMI XR 启动瞬间建立并固定，重启后原点和方向都会变。启动时面朝机器人正前方，同一数据集内不重启。
- **数据中的位姿**：
    - PC 版落盘末端 TCP 位姿 `tcp.x/y/z` 与 6D 旋转 `r1..r6`（旋转矩阵前两列，见[每帧记录内容](../pc/recording.md#53)）。
    - 背包版 XHE 文件在世界系（`world`）下记录头显与追踪器本体位姿，追踪器到 TCP 的外参在 `/tf_static`，见 [XHE 数据格式 · 坐标系](../backpack/xhe-format.md#frames)。
    - V1 项目导出数据的原点见下一节。

## 导出数据的原点（背包版） {#episode-origin}

自 XTac UMI Collector 0.4.6 起，导出的 LeRobot 数据集与训练 MCAP 中，状态与动作的位姿**以每条录制开录时的头显为原点**：

| 轴 | 方向 |
|---|---|
| 原点 | 该条录制第 0 帧的头显位置（挂脖时为胸前的头显位置） |
| X 轴 | 第 0 帧头显的水平朝向 |
| Y 轴 | 向左，与 X 正交 |
| Z 轴 | 竖直向上 |

- **原因**：头显重置世界系时只把朝向和高度归零，水平位置可能残留几厘米到几十厘米。以开录头显为原点后，同一数据集各条起点一致，不受残留和 XR 重启影响。
- **变换**：平移到第 0 帧头显位置，再绕竖直轴转到其水平朝向。只去掉平移和偏航，保留俯仰、侧倾；刚体变换，双手间距和相对姿态不变。
- **开录朝向**：开录时头显的水平朝向即该条的 X 轴，[开录初始位姿检查](../backpack/monitor-record.md#initial-pose)也用此参考系。
- **作用范围**：仅 V1 项目导出的状态与动作。XHE 文件、原始录制、回放和实时视图仍用录制时的世界系；`meta/xumi_collection_devices.json` 记录每条的锚点（录制系中的位置、偏航与时刻），可换算回录制系。
- **不适用**：「双爪」模式不录头显位姿，不做此变换；PC 版仍用世界系。

## 采集时的位姿视图 {#world-view}

=== "背包版"

    控制台「实时监控」页的位姿视图实时显示左右爪与头显位姿，下方为左右爪开合角度（rad / deg / 开合百分比）。夹爪闭合时约 0.02rad，再加力可到零。开录前逐个摇晃夹爪，确认左右位姿各自跟随；不动或跳变时检查[追踪器绑定](pico4.md#pico-tracker-bind)与视野遮挡。

=== "PC 版"

    `--display_data=true` 在 Rerun 中打开 `/world` 3D 视图：夹爪以带标签的椭球与三轴画在实时 `tcp.*` 处，并显示轨迹。

    - 场景按 `FLU` 声明，初始视角朝 +X，世界轴标 `+X forward / +Y left / +Z up`。
    - 轨迹保留最近 90 个采样点（30fps 下约 3 秒），越旧越淡。
    - 头显相机开启时，头显以较小的琥珀色 `HEAD` 标记画在同一 `/world` 中，不带轨迹。
    - `--show_trajectory` 默认开启，设为 `false` 关闭；`--robot.enable_tracker=false` 时自动跳过。
    - 夹爪平放时 EE 标记应位于两指中点，三轴为 X 前 / Y 左 / Z 上；否则追踪器装错。
    - 标量面板中的 `tracker pose` 是追踪器原始位姿，仅供查看；落盘的是 `tcp.*`。

## 局部坐标系 {#local}

头显本体坐标系（XHE 中的 `head`）三轴约定与世界系相同：X 前（前部相机安装面法线方向）、Y 左、Z 上，右手系。原点是 PICO SDK 定义的头显 Head 点，位于两只前置 RGB 相机连线中点正后方约 6.9cm，与相机大致同高。实测 Pico4 Ultra 企业版两只前置相机在此坐标系中约为左 (6.9, 3.2, −0.2)cm、右 (6.9, −3.2, −0.2)cm；各台略有差异，以 XHE 录制中 `head` → `head_{left,right}_optical` 的实际值为准。

夹爪局部坐标系、末端（EEF）定义、追踪器安装位置与从夹爪法兰接口以 [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) 为准（URDF / MJCF / USD 与坐标系说明），见下方[夹爪模型](#gripper-model)。PC 版落盘的 `tcp.*` 即该定义下的夹爪末端；自定义见 [RobotConfig 配置项](../pc/recording.md#robotconfig)。

## 夹爪模型 {#gripper-model}

[XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) **v0.4.0** 提供主夹爪（左 / 右）与从夹爪的 URDF、Xacro、MJCF、USD 模型。从夹爪有两款，链接与关节名相同：

| | RS00 从夹爪（当前款） | EL05 从夹爪（早期款，现有设备继续支持） |
|---|---|---|
| 指部电机 | RobStride RS00，持续堵转力矩 3.6N·m | RobStride EL05，最大输出力矩 1.1N·m |
| 左右 | 左右分别建模，每个接口都要指定 `side` | 左右共用一个模型 |
| ROS 2 包 | `taccap_slave_rs00_description` | `taccap_slave_description` |
| Python 模块 | `taccap_description.slave_rs00` | `taccap_description.slave` |
| 与主夹爪对齐 | 不对齐，遥操作需要补偿 | 对齐 |

- 主夹爪的 `<side>_follower_link` 与从夹爪的 `taccap_base_link` 重合；带转接件的模型以 `taccap_mount_link` 为根。
- **腕部相机原点**：所有型号均为镜头光心，位于球罩窗口轴线上、窗口圈后方 22.7mm。
- 质量、末端（EEF）、铰链位置等参数见[坐标系、法兰与命名说明](https://github.com/XenseRobotics-AI/xtac-umi-description/blob/v0.4.0/docs/TACCAP_FLANGE_FRAMES-zh.md)。

!!! warning "RS00 从夹爪与主夹爪不对齐"
    遥操作把主夹爪位姿重定向到 RS00 从夹爪时，必须补偿两者末端与腕部相机的位置偏差，数值见上面的说明文档。EL05 从夹爪与主夹爪对齐，不需要补偿。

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
