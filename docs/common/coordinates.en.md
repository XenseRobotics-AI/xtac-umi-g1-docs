# Coordinate frames

Both kits take their poses from the same Pico4 Ultra headset and trackers, so the frame definition is identical.

## The world frame {#world}

A gravity-aligned, right-handed frame established by the headset:

| Axis | Direction |
|---|---|
| Origin | The headset's position when the frame was established (or reset) |
| X axis (red) | The device's forward direction, along the normal of the headset's front camera mounting face |
| Y axis (green) | The device's left |
| Z axis (blue) | The device's up |

![The world frame](../assets/pico4/world-frame-origin.webp){ width="420" }

When it is established (see [Startup and frame alignment](pico4.md#pico-frame)):

- **Backpack Kit**: reset at each recording start, so every recording is independent; restarting XTac UMI XR during collection does not affect the data.
- **Developer Kit**: fixed when XTac UMI XR starts; a restart changes the origin and orientation, so do not restart within one dataset.

Poses in the data:

- The Developer Kit writes the TCP pose `tcp.x/y/z` and the 6-D rotation `r1..r6` (the first two columns of the rotation matrix; see [What each frame records](../pc/recording.md#53)).
- Backpack Kit XHE files record headset and tracker body poses in the world frame (`world`), with the tracker-to-TCP extrinsics in `/tf_static`; see [XHE data format · Frames](../backpack/xhe-format.md#frames).

## Origin of exported data (Backpack Kit) {#episode-origin}

From Collector 0.4.6, state and action poses in LeRobot datasets and training MCAPs exported from V1 projects are **relative to the headset at frame 0 of each episode**:

| Axis | Direction |
|---|---|
| Origin | The headset position at frame 0 of the episode (worn around the neck, that is the headset at the chest) |
| X axis | The headset's horizontal heading at frame 0 |
| Y axis | Left, orthogonal to X |
| Z axis | Vertically up |

- **Why**: after a world-frame reset the horizontal position can be off by a few centimetres to tens of centimetres; anchoring on the starting headset gives every episode the same starting point.
- **The transform**: only translation and yaw are removed; pitch and roll are kept. It is rigid, so the hands' relative pose is unchanged.
- **Face straight towards the work area when you start**: the headset's heading at that moment is the X axis; the [starting-pose check](../backpack/monitor-record.md#initial-pose) uses the same frame.
- **Not applied**: XHE files, raw recordings, playback and the live view keep the world frame, and `meta/xumi_collection_devices.json` stores each episode's anchor (position, yaw and time in the recording frame) for converting back; "Dual gripper" mode records no headset pose and skips the transform; the Developer Kit is unaffected.

## The pose view during collection {#world-view}

=== "Backpack Kit"

    The console's "Live monitor" page shows gripper and headset poses live, with the opening angles below (rad / deg / percentage open); a closed gripper reads about 0.02rad. Before recording, shake each gripper in turn and confirm each pose follows; if one does not move or jumps, check the [tracker binding](pico4.md#pico-tracker-bind) and occlusion.

=== "Developer Kit"

    `--display_data=true` opens a `/world` 3D view in Rerun, drawing each gripper as a labeled ellipsoid with a triad at its live `tcp.*`.

    - The scene is declared `FLU`, with world axes labeled `+X forward / +Y left / +Z up`.
    - The trajectory keeps the latest 90 samples (about 3 seconds at 30fps); `--show_trajectory` is on by default, set `false` to turn it off, and it is skipped when `--robot.enable_tracker=false`.
    - With the headset camera on, the headset appears as an amber `HEAD` marker.
    - With the gripper lying flat, the EE marker should sit midway between the fingers with the triad reading X forward / Y left / Z up; otherwise the tracker is mounted incorrectly.
    - `tracker pose` in the scalar panel is the raw tracker pose, for inspection only; `tcp.*` is what gets written.

## Local frames {#local}

The headset body frame (`head` in XHE) uses the world frame's axis convention. Its origin is the PICO SDK Head point, about 6.9cm straight behind the midpoint between the two front RGB cameras. Measured on a Pico4 Ultra Enterprise, the front cameras sit at about (6.9, 3.2, −0.2)cm (left) and (6.9, −3.2, −0.2)cm (right); units differ slightly, so use the actual `head` → `head_{left,right}_optical` values in the XHE recording.

The gripper's local frames, end effector (EEF), tracker mounting position and follower flange are defined in [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description); see [Gripper models](#gripper-model). The Developer Kit's `tcp.*` is the gripper tip under that definition; to customize it, see [RobotConfig options](../pc/recording.md#robotconfig).

## Gripper models {#gripper-model}

[XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) **v0.4.2** provides URDF, Xacro, MJCF and USD models of the leader gripper (left / right) and the RS00 follower gripper. The RS00 follower:

- Finger motor: RobStride RS00, 3.6N·m continuous stall torque.
- Separate left and right models; every entry point takes `side`.
- ROS 2 package `taccap_slave_rs00_description`, Python module `taccap_description.slave_rs00`.
- Not aligned with the leader; teleoperation must compensate, see the document below.

Other points:

- The leader's `<side>_follower_link` coincides with the follower's `taccap_base_link`; models with the adapter are rooted at `taccap_mount_link`.
- **Wrist camera**: `*_camera_link` is the camera mount datum, on the dome-window axis 22.7mm behind the window ring; `*_camera_optical_link` is the outer apex of the lens window, the camera's viewpoint. Use `*_camera_optical_link` for camera extrinsics and simulated cameras; the wrist-camera extrinsics in Backpack Kit XHE recordings match it (recordings before 0.6.0-rc.6 hold the earlier values; see [XHE data format](../backpack/xhe-format.md#tf)). If a renderer adds its own viewpoint offset in front of it, set that offset to 0.
- **IMU**: masters provide `<side>_imu_link` and the RS00 follower provides `taccap_imu_link`, fixed to their bases with the same axes as the EEF; the adapter leaves the base-relative pose unchanged.
- Mass, end effector (EEF), hinge positions and other parameters are in [Frames, flanges and naming](https://github.com/XenseRobotics-AI/xtac-umi-description/blob/v0.4.2/docs/TACCAP_FLANGE_FRAMES.md).

!!! warning "The RS00 follower is not aligned with the leader"
    Teleoperation that retargets leader poses to an RS00 follower must compensate for the position offsets of the end effector and the wrist camera between the two; the values are in the document above.

**Installation**. Python only, no ROS needed:

```bash
pip install git+https://github.com/XenseRobotics-AI/xtac-umi-description.git@v0.4.2
```

```python
from taccap_description import master, slave_rs00

slave_rs00.get_urdf_path(side="left", with_mount=True)   # RS00, side is required
master.get_urdf_path(side="right")
```

`slave_rs00` also offers `get_xacro_path()`, `get_mjcf_path(side=...)`, `get_usd_path(side=...)` and `get_config_path(side=...)`.

ROS 2 (Humble / Jazzy):

```bash
cd ~/ws/src && git clone --branch v0.4.2 https://github.com/XenseRobotics-AI/xtac-umi-description.git
cd ~/ws && rosdep install --from-paths src --ignore-src -y
colcon build && source install/setup.bash
ros2 launch taccap_slave_rs00_description display.launch.py side:=left with_mount:=true
```

To attach an RS00 follower to an arm:

```xml
<xacro:include filename="$(find taccap_slave_rs00_description)/urdf/taccap_g1_slave_rs00_macro.xacro"/>
<xacro:taccap_g1_slave_rs00 side="left" prefix="left_" with_mount="false"/>
```

**RViz colours**: RViz2 colours all of a link's visuals with its first material. From v0.4.0, each package's `display.launch.py` moves extra visuals onto fixed child links `<link>__visual<N>`, so colours follow the materials. When embedding these macros in your own robot model, reuse `one_visual_per_link()` from the launch files.
