# SDK & development

`xense.taccap` (repository [TacCap-Gripper](https://github.com/XenseRobotics-AI/taccap-gripper)) is the SDK for the XTac UMI G1 grippers. It provides Python and C++ interfaces for reading the leader gripper and controlling the follower gripper. This page is written for SDK 0.5.2.

## What it can do {#scope}

| | Leader gripper | Follower gripper |
|---|---|---|
| Opening | Encoder, 0..1 opening | Motor position, 0..1 opening |
| Other data | IMU, buttons | Motor velocity, torque, temperature |
| Control | — | Impedance control (default), force-position control |
| Shared | LED, wrist camera, fisheye intrinsics, firmware upgrade | Same as the leader gripper, plus motor firmware upgrade and version query |

Visuotactile images are captured by `xensesdk`; the SDK includes viewer [examples](#tactile). Follower interfaces are in [Follower gripper → API and examples](../follower/api.md).

## Before you start {#notes}

- The motion safety envelope runs on the gripper's main board; no program can bypass it.
- A gripper can be used by only one program and one controller at a time.
- Logs go to `~/.taccaplogs/` (override with the environment variable `TACCAP_LOG_DIR`). Attach the matching log when reporting a problem.

!!! danger "Scanning interrupts other programs"
    `scan_grippers()` and every example script stop other programs' gripper data streams at startup, and a follower gripper holding an object releases its torque. Do not scan or run example scripts during collection or control; in your own program, scan only once at startup.

## Install {#python}

**Recommended: use the collection environment.** The data-collection repository `xense-taccap-lerobot` v0.1.6, set up per [Installation](../pc/install.md), has the SDK submodule `third_party/taccap-gripper` at v0.5.1. Update it to v0.5.2 and rerun `./setup_env.sh --install` per [Repo and submodule update](../pc/versions.md#repo-update). To verify:

```bash
cd third_party/taccap-gripper
python -c "import xense.taccap as t; print(t.hello())"
```

It should print `taccap-gripper OK; version 0.5.2`.

### Standalone install (Backpack Kit, or without the data-collection repository) {#standalone}

See [Follower gripper · Install the SDK and set up the host](../follower/setup.md#install); the steps are the same for leader and follower grippers.

### Hardware self-check {#self-check}

```bash
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.side, g.role, g.firmware_sn)"
```

Leader grippers show `Role.Leader` (serial ending in `m`), followers `Role.Follower` (ending in `s`). For the follower, continue with its [self-check](../follower/setup.md#self-check); for serial permissions see [Host setup](../pc/host-setup.md#first-use).

### Integrating into C++ / ROS 2 projects {#cpp}

Add the SDK source as a CMake subdirectory and link `taccap_core`:

```cmake
set(TACCAP_BUILD_PYTHON   OFF CACHE BOOL "" FORCE)
set(TACCAP_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
add_subdirectory(path/to/TacCap-Gripper taccap-gripper-build)
target_link_libraries(my_target PRIVATE taccap_core)
```

Build in the `taccap` environment. The C++ interface uses the Python names in the `xense::taccap` namespace. ROS 2 gripper models: [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) and [Gripper models](../common/coordinates.md#gripper-model).

## API essentials {#api}

For full documentation use `help()`, e.g. `help(t.FollowerGripper)`.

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

`normalize_position=True` requires [travel calibration](../pc/calibration.md#41).

### Follower gripper: control {#follower}

See [Follower gripper → API and examples](../follower/api.md).

<span id="motor-primitives"></span>
Do not call the low-level motor interfaces directly; see [Low-level motor interfaces](../follower/api.md#motor-primitives).

### Wrist camera and fisheye undistortion {#camera}

The wrist camera is off by default. To open it:

```python
g = t.FollowerGripper(ep.mcu_device, wrist_video="/dev/v4l/by-id/<camera>-video-index0",
                      open_cameras=True, undistort_wrist=True,
                      wrist_width=1920, wrist_height=1080)   # default 640×480 at 30fps
g.wrist_camera.start(lambda f: print(f.frame_index))
```

Frames are RGB; to just view the image, use `wrist_camera.py`. After `close()` the camera can be reopened immediately at another resolution.

<span id="fisheye-fallback"></span>
Fisheye intrinsics are stored in the gripper per resolution (640×480, 1920×1080); `undistort_wrist=True` uses the one for the active resolution. To read them:

```python
cal, is_reference, reason = g.calibration.resolve_fisheye_for(1920, 1080)   # by camera resolution
```

- **Calibrated only at the other resolution**: opening raises an error; calibrate this resolution or use the calibrated one. Units with an empty 1920×1080 slot must be calibrated before first using 1080p.
- **Reference intrinsics**: `is_reference` True means that resolution is uncalibrated; use it for viewing only. For pixel measurements, write the gripper's own calibration: `python python/examples/fisheye_cal.py set-fisheye right --from-npz cam.npz --width 1920 --height 1080` (add `--follower` for a follower). `fisheye_cal.py show` lists the intrinsics. An off-center undistorted image is normal; do not change `cx`. Details: [What happens when the fisheye calibration cannot be read](../pc/recording.md#fisheye-fallback).

## Example scripts {#scripts}

Scripts are in `python/examples/` in the SDK source directory (`third_party/taccap-gripper` in the collection environment). Select a gripper with `left`, `right` or the full serial number; with a leader and a follower on the same side, use the full serial number. Options via `--help`.

| Script | Purpose | Effect |
|---|---|---|
| `calibrate.py` | Leader gripper travel calibration; procedure in [Gripper calibration](../pc/calibration.md#41) | Rewrites the gripper |
| `leader_normalized_position.py` | Read the leader gripper's opening | Read-only |
| `fisheye_cal.py` | View / write fisheye intrinsics | `show` is read-only, the rest rewrite the gripper |
| `read_intrinsics.py` | Export the wrist camera intrinsics | Read-only |
| `wrist_camera.py` | Wrist camera viewer | Read-only |
| `tactile_sensor.py` | Visuotactile sensor viewer | Read-only |
| `rerun_viewer.py` | Gripper state, wrist camera and visuotactile in one view | Read-only |
| `ota_update.py` | Gripper firmware upgrade | **Flashes firmware** |
| `motor_ota_update.py` | Motor firmware upgrade | **Flashes firmware** |

```bash
python python/examples/calibrate.py right
python python/examples/leader_normalized_position.py right
python python/examples/wrist_camera.py --list                  # list cameras and their serial numbers
python python/examples/wrist_camera.py <camera serial> --undistort   # undistorted image
```

Follower scripts are in [Follower gripper → Example scripts](../follower/api.md#examples).

<span id="firmware"></span>
Firmware upgrades: leader gripper, see [Firmware OTA upgrade](../pc/versions.md#ota); follower gripper, see [Firmware and motor upgrades](../follower/firmware.md).

### Visuotactile sensors {#tactile}

```bash
python python/examples/tactile_sensor.py --list     # which gripper and which finger each sensor is on
python python/examples/tactile_sensor.py left       # both sensors of the left gripper
python python/examples/tactile_sensor.py left --finger right --outputs rectify,difference
```

- `left` / `right` refers to the **gripper** on the same USB hub, so it must be plugged in. A sensor serial ending in an odd digit is the left finger, even the right.
- One column per sensor: rectified image, marker flow, difference image, depth.
- **Do not touch the gel at startup**: startup is the no-contact reference. Press `c` with nothing touching to re-take it.

### Full-chain check {#full-chain}

Uses [Rerun](https://rerun.io) to show one gripper's state, wrist camera and both visuotactile sensors on one timeline:

```bash
python python/examples/rerun_viewer.py left                  # view only, the motor does not move
python python/examples/rerun_viewer.py left --save rig.rrd --duration 20   # save to a file
```

- Green arrows are marker flow **at 1:1 with no gain**: arrow length is the displacement in pixels.
- To watch while opening and closing a follower, use the keyboard console's `--rerun`; see [Follower gripper → Full-chain check](../follower/control.md#full-chain).
- With cameras and visuotactile sensors running together, all cameras must use MJPEG; see [USB bandwidth budget](../pc/host-setup.md#usb-budget). If another program holds the wrist camera, add `--no-wrist`.

!!! warning "The Developer Kit collection environment shows images only"
    The collection environment has no visuotactile inference engine and fails with `No module named 'onnxruntime'`. There, add `--no-force` to `rerun_viewer.py` and `gripper_console.py --rerun`, and `--outputs rectify,difference` to `tactile_sensor.py`.

## Migrating from older versions {#migrate}

Full changes are in the SDK [CHANGELOG](https://github.com/XenseRobotics-AI/taccap-gripper/blob/v0.5.2/CHANGELOG.md).

**0.5.1 → 0.5.2** (2026-12-04, no API changes; bundled firmware moves to leader / follower **1.3.3**, command set V2.12)

- Fixes 1125Hz IMU sample loss: callback dispatch queue `dispatch_queue_frames` defaults to 4096; same-seq retries hold the link; follower exchange reply timeout is max(15 ms, 4T).
- Firmware 1.3.3 removes IMU gaps at stream start and on motor enable / status commands, and fixes the motor being re-enabled after a disable.
- Power-cycle after flashing: follower 24V off for about 2 seconds, leader replug USB.

**0.5.0 → 0.5.1** (2026-11-25, backward compatible)

- `find_left()` / `find_right()` take an optional role: `find_left(role=t.Role.Follower)` (C++ `find_left(Role::Follower)`). Without it they return the first unit found on that side, which may be the wrong role when leader and follower share a side; a warning is logged.
- Example visuotactile viewers (`tactile_sensor.py` and others) no longer mirror the image; they rotate 90° clockwise like the Backpack Kit and the collection driver.

**0.4.6 → 0.5.0** (2026-11-23, existing APIs unchanged)

- Bundled firmware moves to leader / follower **1.3.1**; [upgrade the firmware](../follower/firmware.md#mcu-ota).
- Wrist cameras support 1920×1080: `LeaderGripper` / `FollowerGripper` take `wrist_width`, `wrist_height` and `wrist_fps`; default 640×480 at 30fps.
- Fisheye intrinsics are stored per resolution, see [Wrist camera and fisheye undistortion](#camera); `fisheye_cal.py set-fisheye` requires `--width` / `--height`.
- `ForcePositionController.set_target(opening, grip=True)` marks the target as the expected contact point, for thin objects.
- Start and braking acceleration are configurable.
- IMU and encoder device timestamps use a 1MHz timebase and wrap after about 71 minutes.
- IMU 6-axis data up to 1125Hz and magnetometer up to 100Hz; high-rate IMU needs `start_exchange()`. Followers add IMU calibration and magnetometer capture.
- `close()` releases the wrist camera so it can be reopened immediately.
- Flash a specific gripper by role plus side: `ota_update.py slave left`.

**0.4.5 → 0.4.6** (no API changes)

- Duplicate data frames are dropped; count in `g.transport.stats.duplicate_data_dropped`.

**0.4.4 → 0.4.5** (existing APIs unchanged)

- Bundled firmware moves to leader 1.2.7 / follower 1.2.17; device timestamps move to a 1MHz timebase, so programs that parse them must be updated.
- New time-shared exchange `start_exchange()` avoids frame drops from overlapping transmissions.
- The follower gripper can stream IMU.
- Device scanning releases the GIL.

**0.4.3 → 0.4.4** (no API changes)

- New [visuotactile](#tactile) and [full-chain check](#full-chain) examples.
- `environment.yml` adds `xensesdk` and `rerun-sdk` and pins NumPy to 2.2.4. For an existing environment, run `mamba env update -f environment.yml --prune`, then rerun `uv pip install -e . --no-build-isolation`.
- Log and error messages are now in English, e.g. the firmware-below-1.2.11 warning reads `is below 1.2.11`.
- Without an image argument, `motor_ota_update.py` picks a bundled image for the recorded motor model if one ships; RS00 images come from technical support.
