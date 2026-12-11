# SDK & development

`xense.taccap` (repository [TacCap-Gripper](https://github.com/XenseRobotics-AI/taccap-gripper)) is the SDK for the XTac UMI G1 grippers. It provides Python and C++ interfaces for reading the leader gripper and controlling the follower gripper. This page is written for SDK 0.5.1.

## What it can do {#scope}

| | Leader gripper | Follower gripper |
|---|---|---|
| Opening | Encoder, 0..1 opening | Motor position, 0..1 opening |
| Other data | IMU, buttons | Motor velocity, torque, temperature |
| Control | — | Impedance control (default), force-position control |
| Shared | LED, wrist camera, fisheye intrinsics, firmware upgrade | Same as the leader gripper, plus motor firmware upgrade and version query |

- Visuotactile images are captured by `xensesdk`, not this SDK; from SDK 0.4.4 the SDK includes visuotactile viewer [examples](#tactile).
- Teleoperation, grasping policies and data recording belong to higher-level applications.
- Follower controllers, state reading and example scripts are in [Follower gripper → API and examples](../follower/api.md).

## Before you start {#notes}

- Every motor command is relayed by the gripper's main board, whose motion safety envelope no program can bypass.
- A gripper can be used by only one program and one controller at a time.
- Logs go to `~/.taccaplogs/` (override with the environment variable `TACCAP_LOG_DIR`), one file per run. Attach the matching log when reporting a problem.

!!! danger "Scanning interrupts other programs"
    `scan_grippers()` and every example script stop other programs' gripper data streams at startup, and a follower gripper holding an object releases its torque. Do not scan or run example scripts during collection or control; in your own program, scan only once at startup.

## Install {#python}

**Recommended: use the collection environment.** The data-collection repository `xense-taccap-lerobot` v0.1.6, set up per [Installation](../pc/install.md), includes SDK 0.5.1 (submodule `third_party/taccap-gripper`, with source and example scripts). To verify:

```bash
cd third_party/taccap-gripper
python -c "import xense.taccap as t; print(t.hello())"
```

It should print `taccap-gripper OK; version 0.5.1`. If the version is wrong, update the submodules and rerun `./setup_env.sh --install`; see [Repo and submodule update](../pc/versions.md#repo-update).

### Standalone install (Backpack Kit, or without the data-collection repository) {#standalone}

Follow [Follower gripper · Install the SDK and set up the host](../follower/setup.md#install): Miniforge → `v4l-utils` → download the SDK → create the mamba environment → build and install → host setup. The steps are the same for leader and follower grippers.

### Hardware self-check {#self-check}

```bash
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.side, g.role, g.firmware_sn)"
```

One line per gripper: leader `Role.Leader` (serial ending in `m`), follower `Role.Follower` (ending in `s`). For the follower, continue with its [self-check](../follower/setup.md#self-check); for serial permissions and similar issues see [Host setup](../pc/host-setup.md#first-use).

### Integrating into C++ / ROS 2 projects {#cpp}

Add the SDK source as a CMake subdirectory and link `taccap_core`:

```cmake
set(TACCAP_BUILD_PYTHON   OFF CACHE BOOL "" FORCE)
set(TACCAP_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
add_subdirectory(path/to/TacCap-Gripper taccap-gripper-build)
target_link_libraries(my_target PRIVATE taccap_core)
```

Build in the `taccap` environment from the standalone install; it has every build dependency. The C++ interface uses the Python names in the `xense::taccap` namespace. ROS 2 gripper models (URDF / Xacro) are in [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description); usage is in [Gripper models](../common/coordinates.md#gripper-model).

## API essentials {#api}

Examples are in Python; for full documentation use `help()`, e.g. `help(t.FollowerGripper)`.

```python
import xense.taccap as t
```

### Device discovery {#discovery}

```python
for e in t.scan_grippers():
    print(e.side, e.role, e.firmware_sn, e.mcu_device)
```

With several grippers attached, select by side and role, then open with its `mcu_device`:

```python
ep = next(e for e in t.scan_grippers()
          if e.side == t.Side.Left and e.role == t.Role.Follower)
g = t.FollowerGripper(ep.mcu_device)
```

With only one attached, `t.find_follower()` / `t.find_leader()` also work.

### Leader gripper: reading {#leader}

```python
g = t.LeaderGripper(ep.mcu_device, normalize_position=True)   # ep: pick the leader gripper as shown above
g.encoder.on_data(lambda s: print(s.position))   # 0 = closed, 1 = open
g.imu.on_data(lambda s: print(s))
g.start_streaming(imu_hz=100, encoder_hz=100)
# ...
g.stop_streaming()
```

`normalize_position=True` requires the leader gripper's travel calibration to be done; see [Gripper calibration](../pc/calibration.md#41).

### Follower gripper: control {#follower}

See [Follower gripper → API and examples](../follower/api.md).

<span id="motor-primitives"></span>
Low-level motor interfaces bypass the controller's protection; do not call them directly. See [Low-level motor interfaces](../follower/api.md#motor-primitives).

### Wrist camera and fisheye undistortion {#camera}

The wrist camera is off by default. To open it:

```python
g = t.FollowerGripper(ep.mcu_device, wrist_video="/dev/v4l/by-id/<camera>-video-index0",
                      open_cameras=True, undistort_wrist=True,
                      wrist_width=1920, wrist_height=1080)   # default 640×480 at 30fps
g.wrist_camera.start(lambda f: print(f.frame_index))
```

Frames are RGB by default. To just view the image, use the example `wrist_camera.py`. `close()` releases the camera so it can be reopened immediately at another resolution (0.5.0 and later).

<span id="fisheye-fallback"></span>
Fisheye intrinsics are stored in each gripper. If the current resolution is not calibrated, the SDK either raises an error or explicitly warns that reference values are in use, depending on the calibration state. To read the intrinsics:

```python
cal, is_reference, reason = g.calibration.resolve_fisheye_for(1920, 1080)   # by camera resolution
```

- **Stored per resolution**: firmware 1.3.1 keeps independent calibrations for 640×480 and 1920×1080; `undistort_wrist=True` uses the one for the active resolution. Upgraded units keep their 640×480 calibration with an empty 1920×1080 slot; calibrate that resolution before using 1080p.
- **Calibrated only at the other resolution**: opening raises an error asking you to calibrate this resolution or use the calibrated one; it never silently falls back to reference intrinsics.
- **Reference intrinsics**: `is_reference` True means that resolution is uncalibrated and reference intrinsics are in use; they are for viewing only and do not replace device calibration. For pixel measurements on the undistorted image, write the gripper's own calibration: `python python/examples/fisheye_cal.py set-fisheye right --from-npz cam.npz --width 1920 --height 1080` (add `--follower` for a follower gripper; `--width` / `--height` are required). `fisheye_cal.py show` lists both resolutions' intrinsics. An off-center undistorted image is normal; do not change `cx`. Details: [What happens when the fisheye calibration cannot be read](../pc/recording.md#fisheye-fallback).

## Example scripts {#scripts}

Scripts are in `python/examples/`; run them from the SDK source directory (`third_party/taccap-gripper` in the collection environment, `TacCap-Gripper` for a standalone install).

Select a gripper with `left`, `right` or the full serial number (optional with only one attached); with a leader and a follower on the same side, use the full serial number. Options via `--help`.

| Script | Purpose | Effect |
|---|---|---|
| `calibrate.py` | Leader gripper travel calibration; procedure in [Gripper calibration](../pc/calibration.md#41) | Rewrites the gripper |
| `leader_normalized_position.py` | Read the leader gripper's opening | Read-only |
| `fisheye_cal.py` | View / write fisheye intrinsics | `show` is read-only, the rest rewrite the gripper |
| `read_intrinsics.py` | Export the wrist camera intrinsics | Read-only |
| `wrist_camera.py` | Wrist camera viewer | Read-only |
| `tactile_sensor.py` | Visuotactile sensor viewer (SDK 0.4.4 and later) | Read-only |
| `rerun_viewer.py` | Gripper state, wrist camera and visuotactile in one view (SDK 0.4.4 and later) | Read-only |
| `ota_update.py` | Gripper firmware upgrade | **Flashes firmware** |
| `motor_ota_update.py` | Motor firmware upgrade | **Flashes firmware** |

```bash
python python/examples/calibrate.py right
python python/examples/leader_normalized_position.py right
python python/examples/wrist_camera.py --list                  # list cameras and their serial numbers
python python/examples/wrist_camera.py <camera serial> --undistort   # undistorted image
```

Follower scripts (self-check, keyboard control, impedance and force-position control and so on) are in [Follower gripper → Example scripts](../follower/api.md#examples).

<span id="firmware"></span>
Firmware upgrades: for a leader gripper see [Firmware OTA upgrade](../pc/versions.md#ota); for a follower gripper see [Firmware and motor upgrades](../follower/firmware.md).

### Visuotactile sensors {#tactile}

Included from SDK 0.4.4. Images are read by `xensesdk`, already in the standalone `taccap` environment.

```bash
python python/examples/tactile_sensor.py --list     # which gripper and which finger each sensor is on
python python/examples/tactile_sensor.py left       # both sensors of the left gripper
python python/examples/tactile_sensor.py left --finger right --outputs rectify,difference
```

- `left` / `right` refers to the **gripper** on the same USB hub, so the gripper must be plugged in. The finger is given by the last digit of the sensor serial number: odd = left, even = right.
- One column per sensor: rectified image, marker flow, difference image and depth, with the same orientation and colours as recorded data.
- **Do not touch the gel at startup**: the difference image and force use startup as the no-contact reference. Press `c` to re-take it (again with nothing touching).

### Full-chain check {#full-chain}

Included from SDK 0.4.4. Uses [Rerun](https://rerun.io) to show all of one gripper's data on one timeline: gripper state (opening, velocity, torque, temperature, status bits), the wrist camera, and both visuotactile sensors (image, marker-flow arrows, resultant-force plot).

```bash
python python/examples/rerun_viewer.py left                  # view only, the motor does not move
python python/examples/rerun_viewer.py left --save rig.rrd --duration 20   # save to a file
```

- Green arrows are marker flow, from each marker's rest position to its current one, drawn like `xensesdk`'s `drawMarkerMove`, **at 1:1 with no gain**: arrow length is the displacement in pixels. With no contact only green dots show.
- To watch while opening and closing a follower, use the keyboard console's `--rerun`; see [Follower gripper → Full-chain check](../follower/control.md#full-chain).
- With cameras and visuotactile sensors running together, all cameras must use MJPEG; see [USB bandwidth budget](../pc/host-setup.md#usb-budget). If another program holds the wrist camera, add `--no-wrist`.

!!! warning "The Developer Kit collection environment shows images only"
    The collection environment has no visuotactile inference engine, so marker flow, resultant force and depth fail with `No module named 'onnxruntime'`. There, add `--no-force` to `rerun_viewer.py` and `gripper_console.py --rerun`, and `--outputs rectify,difference` to `tactile_sensor.py`. The standalone `taccap` environment has no such limit.

## Migrating from older versions {#migrate}

Full changes are in the SDK [CHANGELOG](https://github.com/XenseRobotics-AI/taccap-gripper/blob/v0.5.1/CHANGELOG.md). These notes start from SDK 0.4.3.

**0.4.3 → 0.4.4** (no API changes)

- New [visuotactile](#tactile) and [full-chain check](#full-chain) examples.
- `environment.yml` adds `xensesdk` and `rerun-sdk` and pins NumPy to 2.2.4 (required by `xensesdk`). For an existing `taccap` environment, run `mamba env update -f environment.yml --prune`, then rerun `uv pip install -e . --no-build-isolation`.
- Log and error messages are now in English; update scripts that match Chinese message text (e.g. the firmware-below-1.2.11 warning now reads `is below 1.2.11`).
- EL05 motor firmware ships with the SDK; without an image argument, `motor_ota_update.py` picks one from the motor model recorded on the gripper.

**0.4.4 → 0.4.5** (existing APIs unchanged)

- Bundled firmware moves to leader 1.2.7 / follower 1.2.17; [upgrade the firmware](../follower/firmware.md#mcu-ota). IMU / encoder device timestamps move to a 1MHz timebase, handled by SDK 0.4.5; programs that parse device timestamps themselves must be updated.
- New time-shared exchange `start_exchange()`: host and gripper take turns on the link, avoiding frame drops from overlap. Needs firmware 1.2.7 / 1.2.17; on older leader firmware it falls back to ordinary streaming.
- The follower gripper can stream IMU.
- Device scanning releases the GIL and no longer stalls other threads in the same process.

**0.4.5 → 0.4.6** (no API changes)

- Duplicate data frames that follower firmware 1.2.17 resends on overlap are dropped, so the controller no longer steps twice and key presses are not reported twice. Count: `g.transport.stats.duplicate_data_dropped`; exchange mode is unaffected.

**0.4.6 → 0.5.0** (2026-11-23, existing APIs unchanged)

- Bundled firmware moves to leader / follower **1.3.1**; [upgrade the firmware](../follower/firmware.md#mcu-ota). The SDK adapts to firmware capabilities and still runs on 1.2.7 / 1.2.17.
- Wrist cameras support 1920×1080: `LeaderGripper` / `FollowerGripper` take `wrist_width`, `wrist_height` and `wrist_fps`; the default stays 640×480 at 30fps.
- Fisheye intrinsics are stored and selected per resolution, see [Wrist camera and fisheye undistortion](#camera). A gripper calibrated only at the other resolution raises on open; `fisheye_cal.py set-fisheye` requires `--width` / `--height`.
- `ForcePositionController.set_target(opening, grip=True)` marks the target as the expected contact point; a jaw stopped near it presses with the grasp force, useful for thin objects. Without it, behavior is unchanged.
- Start and braking acceleration are configurable for smoother motion at the endpoints.
- From leader firmware 1.2.7, IMU and encoder device timestamps use a 1MHz timebase and wrap after about 71 minutes; the field format is unchanged but the semantics differ, so use the matching SDK and software.
- From firmware 1.3.1, the IMU accelerometer and gyroscope (6 axes) report at up to 1125Hz and the magnetometer at up to 100Hz; high-rate IMU needs the timed exchange `start_exchange()`. 1125Hz is the firmware reporting limit; recorded and delivered rates depend on the collection workflow. Follower motor status refreshes at the requested rate, and timed exchange returns motor status and IMU while sending targets. Followers add accelerometer and gyroscope calibration and magnetometer capture, with improved initialization and homing.
- `close()` releases the wrist camera so it can be reopened immediately.
- Flash a specific gripper by role plus side: `ota_update.py slave left`.

**0.5.0 → 0.5.1** (2026-11-25, backward compatible, bundled firmware unchanged)

- `find_left()` / `find_right()` take an optional role: `find_left(role=t.Role.Follower)` (C++ `find_left(Role::Follower)`). Without it they still return the first unit found on that side, whatever its role; with a leader and a follower on the same side this may be the wrong one, and a warning is logged. Pass `role` to open a specific role.
- Example visuotactile viewers (`tactile_sensor.py` and others) no longer mirror the image; they rotate 90° clockwise like the Backpack Kit and the collection driver. Examples only; SDK output is unchanged.
