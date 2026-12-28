# 坐标系

两种形态的位姿来自同一套 Pico4 头显与追踪器，坐标系定义相同。

## 世界坐标系 {#world}

由头显建立的重力对齐右手系：

| 轴 | 方向 |
|---|---|
| 原点 | 建立（或重置）时头显所在位置 |
| X 轴（红） | 设备前向，沿头显前部相机安装面法线指向前方 |
| Y 轴（绿） | 设备左向 |
| Z 轴（蓝） | 设备上向 |

![世界坐标系](../assets/pico4/world-frame-origin.webp){ width="420" }

建立时机（见[启动与坐标系对齐](pico4.md#pico-frame)）：

- **背包版**：每次开录时重置，每条录制独立；采集期间重启 XTac UMI XR 不影响数据。
- **PC 版**：XTac UMI XR 启动时固定，重启会改变原点和方向；同一数据集内不重启。

数据中的位姿：

- PC 版落盘 TCP 位姿 `tcp.x/y/z` 与 6D 旋转 `r1..r6`（旋转矩阵前两列，见[每帧记录内容](../pc/recording.md#53)）。
- 背包版 XHE 在世界系（`world`）下记录头显与追踪器本体位姿，追踪器到 TCP 的外参在 `/tf_static`，见 [XHE 数据格式 · 坐标系](../backpack/xhe-format.md#frames)。

## 导出数据的原点（背包版） {#episode-origin}

自 Collector 0.4.6 起，V1 项目导出的 LeRobot 数据集与训练 MCAP 中，状态与动作的位姿**以每条录制第 0 帧的头显为原点**：

| 轴 | 方向 |
|---|---|
| 原点 | 该条录制第 0 帧的头显位置（挂脖时为胸前的头显位置） |
| X 轴 | 第 0 帧头显的水平朝向 |
| Y 轴 | 向左，与 X 正交 |
| Z 轴 | 竖直向上 |

- **原因**：世界系重置后水平位置可能残留几厘米到几十厘米；以开录头显为原点，各条起点一致。
- **变换**：只去掉平移和偏航，保留俯仰、侧倾；刚体变换，双手相对位姿不变。
- **开录时面朝作业区正前方**：此刻头显的水平朝向即 X 轴，[开录初始位姿检查](../backpack/monitor-record.md#initial-pose)也用此参考系。
- **不适用**：XHE 文件、原始录制、回放和实时视图仍用世界系，`meta/xumi_collection_devices.json` 记录每条的锚点（录制系中的位置、偏航与时刻），可换算回去；「双爪」模式不录头显位姿，不做变换；PC 版不受影响。

## 采集时的位姿视图 {#world-view}

=== "背包版"

    控制台「实时监控」页实时显示左右爪与头显位姿，下方为开合角度（rad / deg / 开合百分比），闭合时约 0.02rad。开录前逐个摇晃夹爪，确认左右位姿各自跟随；不动或跳变时检查[追踪器绑定](pico4.md#pico-tracker-bind)与遮挡。

=== "PC 版"

    `--display_data=true` 在 Rerun 中打开 `/world` 3D 视图，夹爪以带标签的椭球与三轴画在实时 `tcp.*` 处。

    - 场景按 `FLU` 声明，世界轴标 `+X forward / +Y left / +Z up`。
    - 轨迹保留最近 90 个采样点（30fps 下约 3 秒）；`--show_trajectory` 默认开启，设为 `false` 关闭，`--robot.enable_tracker=false` 时自动跳过。
    - 头显相机开启时，头显显示为琥珀色 `HEAD` 标记。
    - 夹爪平放时 EE 标记应在两指中点，三轴为 X 前 / Y 左 / Z 上，否则追踪器装错。
    - 标量面板的 `tracker pose` 是追踪器原始位姿，仅供查看；落盘的是 `tcp.*`。

## 局部坐标系 {#local}

头显本体坐标系（XHE 中的 `head`）三轴约定同世界系。原点是 PICO SDK 定义的 Head 点，位于两只前置 RGB 相机连线中点正后方约 6.9cm。实测 Pico4 Ultra 企业版前置相机约在左 (6.9, 3.2, −0.2)cm、右 (6.9, −3.2, −0.2)cm；各台略有差异，以 XHE 中 `head` → `head_{left,right}_optical` 的实际值为准。

夹爪局部坐标系、末端（EEF）、追踪器安装位置与从夹爪法兰以 [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) 为准，见[夹爪模型](#gripper-model)。PC 版 `tcp.*` 即该定义下的夹爪末端，自定义见 [RobotConfig 配置项](../pc/recording.md#robotconfig)。

## 夹爪模型 {#gripper-model}

[XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) **v0.4.2** 提供主夹爪（左 / 右）与 RS00 从夹爪的 URDF、Xacro、MJCF、USD 模型。RS00 从夹爪：

- 指部电机为 RobStride RS00，持续堵转力矩 3.6N·m。
- 左右分别建模，每个接口都要指定 `side`。
- ROS 2 包 `taccap_slave_rs00_description`，Python 模块 `taccap_description.slave_rs00`。
- 与主夹爪不对齐，遥操作需要补偿，见下方说明文档。

其他要点：

- 主夹爪的 `<side>_follower_link` 与从夹爪的 `taccap_base_link` 重合；带转接件的模型以 `taccap_mount_link` 为根。
- **腕部相机**：`*_camera_link` 为相机安装基准，位于球罩窗口轴线上、窗口圈后方 22.7mm；`*_camera_optical_link` 为镜窗外表面顶点，即相机视点。相机外参和仿真相机使用 `*_camera_optical_link`，背包版 XHE 录制的腕部相机外参与它一致（0.6.0-rc.6 之前的录制为旧值，见 [XHE 数据格式](../backpack/xhe-format.md#tf)）；渲染器若在其前方另加视点偏移，设为 0。
- **IMU**：主夹爪为 `<side>_imu_link`，RS00 从夹爪为 `taccap_imu_link`，固定在各自本体上、轴向与 EEF 相同；带转接件时相对本体的位姿不变。
- 质量、末端（EEF）、铰链位置等参数见[坐标系、法兰与命名说明](https://github.com/XenseRobotics-AI/xtac-umi-description/blob/v0.4.2/docs/TACCAP_FLANGE_FRAMES-zh.md)。

!!! warning "RS00 从夹爪与主夹爪不对齐"
    遥操作把主夹爪位姿重定向到 RS00 从夹爪时，必须补偿两者末端与腕部相机的位置偏差，数值见上面的说明文档。

**安装**。只用 Python 时不需要 ROS：

```bash
pip install git+https://github.com/XenseRobotics-AI/xtac-umi-description.git@v0.4.2
```

```python
from taccap_description import master, slave_rs00

slave_rs00.get_urdf_path(side="left", with_mount=True)   # RS00，必须指定 side
master.get_urdf_path(side="right")
```

`slave_rs00` 还提供 `get_xacro_path()`、`get_mjcf_path(side=...)`、`get_usd_path(side=...)` 与 `get_config_path(side=...)`。

ROS 2（Humble / Jazzy）：

```bash
cd ~/ws/src && git clone --branch v0.4.2 https://github.com/XenseRobotics-AI/xtac-umi-description.git
cd ~/ws && rosdep install --from-paths src --ignore-src -y
colcon build && source install/setup.bash
ros2 launch taccap_slave_rs00_description display.launch.py side:=left with_mount:=true
```

把 RS00 从夹爪接到机械臂上：

```xml
<xacro:include filename="$(find taccap_slave_rs00_description)/urdf/taccap_g1_slave_rs00_macro.xacro"/>
<xacro:taccap_g1_slave_rs00 side="left" prefix="left_" with_mount="false"/>
```

**RViz 颜色**：RViz2 用链接的第一个材质给其所有可视件上色。v0.4.0 起各包的 `display.launch.py` 把多余的可视件挂到固定子链接 `<link>__visual<N>` 上，从而按材质分色。把宏嵌入自己的机器人模型时，可复用 launch 文件中的 `one_visual_per_link()`。
