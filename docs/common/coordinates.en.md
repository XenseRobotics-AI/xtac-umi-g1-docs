# Coordinate frames

Both configurations take their poses from the same Pico4U headset and trackers, so the frame definition is identical; only the interface for looking at poses is split into "Backpack Kit" / "Developer Kit" tabs.

## The world frame {#world}

The world frame is established by the headset. It is right-handed and gravity-aligned:

| Axis | Direction |
|---|---|
| Origin | Where the headset was when the frame was established (or reset) |
| X axis (red) | The device's forward direction, along the normal of the headset's front camera mounting face |
| Y axis (green) | The device's left |
| Z axis (blue) | The device's up |

![The world frame](../assets/pico4/world-frame-origin.webp){ width="420" }

When it is established differs by kit; see [Startup and frame alignment](pico4.md#pico-frame):

- **Backpack Kit**: each time you press start recording, the backpack has the headset reset the world frame from that frame's gravity direction. Every recording has its own world frame, so restarting XTac UMI XR during collection does not affect the data; face straight ahead at the work area when you start recording.
- **Developer Kit**: established and frozen the moment XTac UMI XR starts; turning your head or walking around does not carry it along. A restart establishes a new frame, changing both the origin and the orientation, so face the robot's front when you start it and do not restart it while collecting one dataset.
- Every pose in a dataset is referenced to it: the Developer Kit writes the end-effector TCP pose `tcp.x/y/z` plus the 6-D rotation `r1..r6` (the first two columns of the rotation matrix, with the convention in [What each frame records](../pc/recording.md#53)); Backpack Kit XHE files record the headset and tracker body poses in this world frame (`world`), with the tracker-to-TCP extrinsics in `/tf_static`, see [XHE data format · Frames](../backpack/xhe-format.md#frames); the origin of V1 exported data is described in the next section.

## Origin of exported data (Backpack Kit) {#episode-origin}

From XTac UMI Collector 0.4.6, the poses in state and action in the Backpack Kit's exported LeRobot datasets and training MCAPs no longer use the world frame above directly; instead **each episode is relative to the headset at the moment it started recording**:

| Axis | Direction |
|---|---|
| Origin | The headset position at frame 0 of the episode (worn around the neck, that is the headset at the chest) |
| X axis | The headset's horizontal heading at frame 0 |
| Y axis | Left, orthogonal to X |
| Z axis | Vertically up |

- **Why**: when the headset resets its world frame before every recording, Pico only zeroes the heading and height; the horizontal position can still be off by a few centimetres to tens of centimetres. This gives every episode in a dataset the same starting point, independent of that residual and of restarts of XTac UMI XR.
- **The transform**: translate to the frame-0 headset position, then rotate about the vertical axis to the headset's horizontal heading at that moment. Only translation and yaw are removed; the headset's pitch and roll are kept. It is a rigid transform, so the distance and relative orientation between the hands are unchanged.
- **Face straight towards the work area when you start**: the headset's horizontal heading at that moment is the episode's X axis. The [starting-pose check](../backpack/monitor-record.md#initial-pose) uses the same frame.
- **Scope**: only state and action exported from V1 projects. XHE files, raw recordings on the backpack, playback and the live view still use the world frame from recording time; `meta/xumi_collection_devices.json` stores each episode's anchor (its position, yaw and time in the recording frame), so you can convert back.
- **Not applied**: "Dual gripper" mode records no headset pose, so exports skip this transform; the Developer Kit is unaffected and still uses the world frame above.

## The pose view during collection {#world-view}

=== "Backpack Kit"

    The pose view on the console's "Live monitor" page shows the left and right grippers' and the headset's poses live, with the left and right gripper opening angles below it (rad / deg / percentage open). A closed gripper reads about 0.02rad, and a little more force brings it to zero. Before recording, shake each gripper in turn and confirm that the left and right poses each follow it; if one does not move or jumps around, check the [tracker binding](pico4.md#pico-tracker-bind) and whether the view is obstructed.

=== "Developer Kit"

    `--display_data=true` opens a `/world` 3D view in Rerun: each gripper is drawn as a labeled ellipsoid with a triad at its live `tcp.*`, trailing a breadcrumb trajectory.

    - The scene is declared `FLU`, the initial viewpoint faces +X, and the world axes are labeled `+X forward / +Y left / +Z up`.
    - The breadcrumb keeps the most recent 90 samples (about 3 seconds at 30fps), fading with age.
    - With the headset camera on, the headset is drawn into the same `/world` as a smaller amber `HEAD` marker, without a trajectory.
    - `--show_trajectory` is on by default and `false` turns it off; it is skipped automatically when `--robot.enable_tracker=false`.
    - With the gripper lying flat, the EE marker should sit at the midpoint between the fingers with the triad reading X forward / Y left / Z up; if not, the tracker is mounted incorrectly.
    - The `tracker pose` in the scalar panel is the tracker's raw pose, for inspection only; what is written to disk is `tcp.*`.

## Local frames {#local}

The three axes of the headset's own body frame (`head` in XHE) follow the same convention as the world frame: X forward (along the normal of the front camera mounting face), Y left, Z up, right-handed. Its origin is the headset Head point defined by the PICO SDK, about 6.9cm straight behind the midpoint between the two front RGB cameras and at roughly the same height. Measured on a Pico4 Ultra Enterprise, the two front cameras sit at about (6.9, 3.2, −0.2)cm (left) and (6.9, −3.2, −0.2)cm (right) in this frame; each headset differs slightly, so use the actual `head` → `head_{left,right}_optical` values in the XHE recording.

The gripper's local frames, end-effector (EEF) definition, tracker mounting position and follower flange interface are defined in [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) (URDF / MJCF / USD and a frame specification); the models and key values are summarized in [Gripper models](#gripper-model) below. The `tcp.*` the Developer Kit writes is the gripper tip under that definition; to customize it, see [RobotConfig options](../pc/recording.md#robotconfig).

## Gripper models {#gripper-model}

[XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) **v0.4.0** provides URDF, Xacro, MJCF and USD models of the leader gripper (left / right) and the follower gripper. There are two follower models, with the same link and joint names:

| | RS00 follower (current) | EL05 follower (earlier, still supported for existing units) |
|---|---|---|
| Finger motor | RobStride RS00, 3.6N·m continuous stall torque | RobStride EL05, 1.1N·m maximum output torque |
| Left / right | Separate left and right models; every entry point takes `side` | One model for both sides |
| ROS 2 package | `taccap_slave_rs00_description` | `taccap_slave_description` |
| Python module | `taccap_description.slave_rs00` | `taccap_description.slave` |
| Mass (bare / with adapter) | 0.930 / 0.965kg | 0.750 / 0.785kg |
| EEF (from `taccap_base_link`, m) | `[0.03485, 0, 0.2092578]` | `[0.036575, 0, 0.2009217]` |
| Offset from the leader | See below; teleoperation must compensate | Within 0.1mm |

- RS00 follower mass breakdown: body 199g, motor 397g, each finger 158g, camera 18g, adapter 35g. The adapter uses the material `taccap_al6061_t6_anodized`.
- RS00 finger hinges, from `taccap_base_link`: left finger (12.85, +19.925, 56.85) mm, right finger (7.85, −19.925, 56.85) mm.
- With the adapter, the model's root is `taccap_mount_link`, 12mm below `taccap_base_link`.
- The leader's `<side>_follower_link` coincides with the follower's `taccap_base_link`.

!!! warning "The RS00 follower is not aligned with the leader"
    In `<side>_follower_link` (follower minus leader), the RS00 follower's EEF is offset by (−1.725, 0, +8.336) mm and its wrist camera by (−1.80, 0, +8.35) mm. Teleoperation that retargets leader poses to an RS00 follower must compensate for these offsets. The EL05 follower is aligned with the leader and needs no compensation.

**Wrist camera origin**: from v0.4.0, every model puts it at the lens optical centre, on the dome-window axis, 22.7mm behind the window ring (25.7mm behind the lens outer surface).

| Model | Parent | From v0.4.0 (m) | Before v0.4.0 (m) |
|---|---|---|---|
| RS00 follower `taccap_camera_link` | `taccap_base_link` | `[-0.02465, 0, 0.06685]` | — (new in v0.4.0) |
| EL05 follower `taccap_camera_link` | `taccap_base_link` | `[-0.02275, 0, 0.0585]` | `[-0.02275, 0, 0.06125]` |
| Leader `<side>_camera_link` | `<side>_base_link` | `[-0.02285, 0, 0.047]` | `[-0.02285, 0, 0.04975]` |

On the EL05 follower and the leader, the camera origin moves 2.75mm along −Z; the optical frames move with it and the axes are unchanged. The old point was a placeholder on the camera PCB. Only the frames in URDF / MJCF / USD moved: the wrist-camera extrinsics in Backpack Kit XHE recordings (`{left,right}_tcp` → `{left,right}_wrist_optical`) have always used the lens optical centre, so recorded data needs no correction, and extrinsics calibrated on the real camera are unaffected.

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
