# Coordinate frames

Both kits take their poses from the same Pico4U headset and trackers, so the frame definition is identical; only the pose view is split into tabs.

## The world frame {#world}

The world frame is established by the headset and is a gravity-aligned, right-handed frame:

| Axis | Direction |
|---|---|
| Origin | The headset's position when the frame was established (or reset) |
| X axis (red) | The device's forward direction, along the normal of the headset's front camera mounting face |
| Y axis (green) | The device's left |
| Z axis (blue) | The device's up |

![The world frame](../assets/pico4/world-frame-origin.webp){ width="420" }

For when it is established, see [Startup and frame alignment](pico4.md#pico-frame):

- **Backpack Kit**: each time recording starts, the headset resets the world frame from gravity. Every recording is independent, so restarting XTac UMI XR during collection does not affect the data. Face straight ahead at the work area when you start recording.
- **Developer Kit**: established and fixed the moment XTac UMI XR starts; a restart changes both the origin and the orientation. Face the robot's front at launch and do not restart within one dataset.
- **Poses in the data**:
    - The Developer Kit writes the end-effector TCP pose `tcp.x/y/z` and the 6-D rotation `r1..r6` (the first two columns of the rotation matrix; see [What each frame records](../pc/recording.md#53)).
    - Backpack Kit XHE files record the headset and tracker body poses in the world frame (`world`), with the tracker-to-TCP extrinsics in `/tf_static`; see [XHE data format · Frames](../backpack/xhe-format.md#frames).
    - For the origin of V1 exported data, see the next section.

## Origin of exported data (Backpack Kit) {#episode-origin}

From XTac UMI Collector 0.4.6, the state and action poses in exported LeRobot datasets and training MCAPs are **relative to the headset at the start of each episode**:

| Axis | Direction |
|---|---|
| Origin | The headset position at frame 0 of the episode (worn around the neck, that is the headset at the chest) |
| X axis | The headset's horizontal heading at frame 0 |
| Y axis | Left, orthogonal to X |
| Z axis | Vertically up |

- **Why**: a world-frame reset only zeroes heading and height; the horizontal position can be off by a few centimetres to tens of centimetres. Anchoring on the starting headset gives every episode in a dataset the same starting point, independent of that residual and of XR restarts.
- **The transform**: translate to the frame-0 headset position, then rotate about the vertical axis to its horizontal heading. Only translation and yaw are removed; pitch and roll are kept. It is a rigid transform, so the distance and relative orientation between the hands are unchanged.
- **Starting heading**: the headset's horizontal heading at the start is the episode's X axis; the [starting-pose check](../backpack/monitor-record.md#initial-pose) uses the same frame.
- **Scope**: only state and action exported from V1 projects. XHE files, raw recordings, playback and the live view still use the recording-time world frame; `meta/xumi_collection_devices.json` stores each episode's anchor (position, yaw and time in the recording frame) for converting back.
- **Not applied**: "Dual gripper" mode records no headset pose and skips the transform; the Developer Kit still uses the world frame.

## The pose view during collection {#world-view}

=== "Backpack Kit"

    The pose view on the console's "Live monitor" page shows the gripper and headset poses live, with the gripper opening angles below (rad / deg / percentage open). A closed gripper reads about 0.02rad; a little more force brings it to zero. Before recording, shake each gripper in turn and confirm each pose follows; if one does not move or jumps, check the [tracker binding](pico4.md#pico-tracker-bind) and occlusion.

=== "Developer Kit"

    `--display_data=true` opens a `/world` 3D view in Rerun: each gripper is drawn as a labeled ellipsoid with a triad at its live `tcp.*`, with a trajectory.

    - The scene is declared `FLU`, the initial viewpoint faces +X, and the world axes are labeled `+X forward / +Y left / +Z up`.
    - The trajectory keeps the latest 90 samples (about 3 seconds at 30fps), fading with age.
    - With the headset camera on, the headset appears in the same `/world` as a smaller amber `HEAD` marker, without a trajectory.
    - `--show_trajectory` is on by default; set `false` to turn it off. It is skipped automatically when `--robot.enable_tracker=false`.
    - With the gripper lying flat, the EE marker should sit midway between the fingers with the triad reading X forward / Y left / Z up; otherwise the tracker is mounted incorrectly.
    - `tracker pose` in the scalar panel is the raw tracker pose, for inspection only; `tcp.*` is what gets written.

## Local frames {#local}

The headset body frame (`head` in XHE) uses the same axis convention as the world frame: X forward (along the normal of the front camera mounting face), Y left, Z up, right-handed. Its origin is the headset Head point defined by the PICO SDK, about 6.9cm straight behind the midpoint between the two front RGB cameras, at roughly the same height. Measured on a Pico4 Ultra Enterprise, the front cameras sit at about (6.9, 3.2, −0.2)cm (left) and (6.9, −3.2, −0.2)cm (right) in this frame; units differ slightly, so use the actual `head` → `head_{left,right}_optical` values in the XHE recording.

The gripper's local frames, end-effector (EEF) definition, tracker mounting position and follower flange interface are defined in [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) (URDF / MJCF / USD and a frame specification); see [Gripper models](#gripper-model) below. The Developer Kit's `tcp.*` is the gripper tip under that definition; to customize it, see [RobotConfig options](../pc/recording.md#robotconfig).

## Gripper models {#gripper-model}

[XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) **v0.4.0** provides URDF, Xacro, MJCF and USD models of the leader gripper (left / right) and the follower gripper. There are two follower models, with the same link and joint names:

| | RS00 follower (current) | EL05 follower (earlier, still supported for existing units) |
|---|---|---|
| Finger motor | RobStride RS00, 3.6N·m continuous stall torque | RobStride EL05, 1.1N·m maximum output torque |
| Left / right | Separate left and right models; every entry point takes `side` | One model for both sides |
| ROS 2 package | `taccap_slave_rs00_description` | `taccap_slave_description` |
| Python module | `taccap_description.slave_rs00` | `taccap_description.slave` |
| Aligned with the leader | No; teleoperation must compensate | Yes |

- The leader's `<side>_follower_link` coincides with the follower's `taccap_base_link`; models with the adapter are rooted at `taccap_mount_link`.
- **Wrist camera origin**: on every model, the lens optical centre, on the dome-window axis 22.7mm behind the window ring.
- Mass, end effector (EEF), hinge positions and other parameters are in [Frames, flanges and naming](https://github.com/XenseRobotics-AI/xtac-umi-description/blob/v0.4.0/docs/TACCAP_FLANGE_FRAMES.md).

!!! warning "The RS00 follower is not aligned with the leader"
    Teleoperation that retargets leader poses to an RS00 follower must compensate for the position offsets of the end effector and the wrist camera between the two; the values are in the document above. The EL05 follower is aligned with the leader and needs no compensation.

**Installation**. Python only, no ROS needed:

```bash
pip install git+https://github.com/XenseRobotics-AI/xtac-umi-description.git@v0.4.0
```

```python
from taccap_description import master, slave, slave_rs00

slave_rs00.get_urdf_path(side="left", with_mount=True)   # RS00, side is required
slave.get_urdf_path(with_mount=True)                     # EL05
master.get_urdf_path(side="right")
```

`slave_rs00` also offers `get_xacro_path()`, `get_mjcf_path(side=...)`, `get_usd_path(side=...)` and `get_config_path(side=...)`.

ROS 2 (Humble / Jazzy):

```bash
cd ~/ws/src && git clone --branch v0.4.0 https://github.com/XenseRobotics-AI/xtac-umi-description.git
cd ~/ws && rosdep install --from-paths src --ignore-src -y
colcon build && source install/setup.bash
ros2 launch taccap_slave_rs00_description display.launch.py side:=left with_mount:=true
```

To attach an RS00 follower to an arm:

```xml
<xacro:include filename="$(find taccap_slave_rs00_description)/urdf/taccap_g1_slave_rs00_macro.xacro"/>
<xacro:taccap_g1_slave_rs00 side="left" prefix="left_" with_mount="false"/>
```

For the EL05 follower, use `<xacro:taccap_g1_slave prefix="right_" with_mount="false"/>` from `$(find taccap_slave_description)/urdf/taccap_g1_slave_macro.xacro`.

**RViz colours**: RViz2 colours all of a link's visuals with that link's first material. From v0.4.0, `display.launch.py` in each package moves every extra visual onto a fixed child link `<link>__visual<N>`, so the colours follow the materials. To get the same result when you embed these macros in your own robot model, reuse `one_visual_per_link()` from the launch files.
