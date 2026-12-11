# Data collection

First confirm the devices with `lerobot-teleoperate`, then record a `LeRobotDataset` with `lerobot-record`. Storage, checking and upload are in [Dataset](dataset.md).

## How collection works {#51}

- `taccap_gripper` recording is self-driven; there are no `--teleop.*` arguments.
- Shifted-frame pairing: the observation at step *t-1* is paired with the pose at step *t* as its action (EEF TCP pose + normalized `gripper.pos`, plus the headset pose with the [head camera](#56) on), so each episode is one frame shorter.
- `tcp.*` is the gripper tip pose, derived from the tracker pose through a built-in mount transform (one per side); definitions are in [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description).
- The world frame is gravity-aligned, X forward / Y left / Z up, and frozen when XTac UMI XR starts; see [frame alignment](../common/pico4.md#pico-frame).
- `--display_data=true` opens Rerun's `/world` 3D view (`--show_trajectory=false` hides the trail); see [Coordinate frames · The pose view during collection](../common/coordinates.md#world-view).

## Preview before recording {#preview}

`lerobot-teleoperate` previews without writing data and takes the same switches as recording:

| Tier | Switches | Needs | Records |
|---|---|---|---|
| ① Grippers only | `--robot.type=bi_taccap_gripper --robot.enable_tracker=false` | No PC Service needed | Tactile, wrist cameras, `gripper.pos`; no `tcp.*` |
| ② With wrist pose (most common, this page's default) | `--robot.type=bi_taccap_gripper` | Tracker powered on and [bound](../common/pico4.md#pico-tracker-bind), Pico4 connected, [PC Service running](host-setup.md#35) | Adds `tcp.*` and the [`/world` view](../common/coordinates.md#world-view) |
| ③ Full setup | `--robot.type=xtac_umi_g1` | As for ②, plus PC Service ≥ v0.2.0 | Adds headset stereo frames and pose, see [head camera](#56) |

```bash
lerobot-teleoperate \
    --robot.type=bi_taccap_gripper \
    --robot.id=0 \
    --fps=30 \
    --display_data=true
```

- On a bimanual setup, `--robot.type` decides whether the headset is included; a contradicting `--robot.enable_head_camera` fails and names the correct type.
- For a single gripper use `--robot.type=taccap_gripper`. With one connected it is selected automatically; with both connected add `--robot.side=left|right`.
- `--teleop_time_s=10` exits after 10 seconds; `--debug_timing=true` prints sampling times and the camera count.

Check each item, then press `Ctrl+C` (pose rows only for ② and ③):

| Check | Expected |
|---|---|
| Both tactile streams | Image present; texture changes clearly when pressed |
| Wrist camera | Image present, unobstructed |
| `gripper.pos` | 1.0 fully open, 0.0 closed; if it falls short of 1.0, see [calibration](calibration.md#413) |
| The EE marker and trail in `/world` | Smooth, no jumps or freezes; tracking is lost when the tracker leaves the headset's view or is blocked |
| Bimanual: the two trails | Independent and correctly matched |

## Recording {#52}

Devices are discovered by serial number and matched to left/right automatically; tiers and the single-gripper form work as in the preview.

```bash
lerobot-record \
    --robot.type=bi_taccap_gripper \
    --robot.id=0 \
    --display_data=false \
    --dataset.repo_id=<your_org>/<your_dataset> \
    --dataset.num_episodes=1 \
    --dataset.fps=30 \
    --dataset.push_to_hub=false \
    --dataset.episode_time_s=120 \
    --dataset.reset_time_s=60 \
    --dataset.single_task='Pick up the object'
```

- Rerun runs on its own thread and does not consume the collection frame budget; a lagging viewer only drops on-screen frames and prints `Rerun display: N/M frames dropped …` at the end.
- If a camera or the gripper encoder drops out mid-recording, collection stops, saves what it has and prints `Device lost mid-recording`. Until the device is declared lost, its last value is repeated (about 2s for a camera, 1s for the encoder), so discard the last second or two of that episode. Check the cabling, then `--resume`.

### Episodes and resets {#55}

`--dataset.num_episodes=N` records several episodes per run; reposition the scene within `--dataset.reset_time_s` between episodes. Keyboard controls:

| Key | Effect |
|---|---|
| → | End the current episode early; during the reset phase, end the reset early |
| ← | Discard and re-record this episode (during recording or the following reset); the reset time is still given |
| Esc | Save the current episode, then stop recording |

The keyboard listener is global: arrow keys work in **any window**, including Rerun, which uses left/right to step frames.

## Parameters {#params}

For complete definitions see lerobot's official [recording guide](https://huggingface.co/docs/lerobot/v0.5.1/en/il_robots#record-a-dataset) (lerobot baseline 0.5.1).

### Dataset parameters `--dataset.*`

| Parameter | Default | Meaning |
|---|---|---|
| `repo_id` | required | `<org>/<name>`; naming convention in [Dataset](dataset.md#naming) |
| `single_task` | required | Task description, written to `meta/tasks`, e.g. `'Pick up the object'` |
| `root` | `$HF_LEROBOT_HOME/repo_id` | Local storage directory |
| `fps` | `30` | Sample-rate cap; the sensors run at 120Hz ([specs](../product/specs.md#specs)) |
| `episode_time_s` | `120` | Length per episode (seconds) |
| `reset_time_s` | `60` | Reset time between episodes (seconds) |
| `num_episodes` | `50` | Number of episodes |
| `video` | `true` | Encode as mp4 video |
| `push_to_hub` | `false` | Upload to the Hub, see [Pushing to the Hugging Face Hub and backup](dataset.md#64) |
| `private` | `false` | Private Hub repo |
| `tags` | none | Hub tags |
| `streaming_encoding` | `true` | Live streaming encoding, see [streaming encoding](#54) |
| `vcodec` | `auto` | `h264`/`hevc`/`libsvtav1`/`auto`/a hardware encoder |
| `encoder_threads` | auto | Threads per encoder instance |
| `encoder_queue_maxsize` | `30` | Buffered frames per camera (~1s@30fps) |
| `video_encoding_batch_size` | `1` | Episodes accumulated before batch encoding (1=immediately) |

### Recording control (top-level parameters)

| Parameter | Default | Meaning |
|---|---|---|
| `robot.type` | required | `taccap_gripper` (single) / `bi_taccap_gripper` (bimanual) / `xtac_umi_g1` (bimanual + headset) |
| `robot.id` | required | Station number, see [`--robot.id`](#robot-id) |
| `fps` | `30` | Main-loop rate, separate from `--dataset.fps` (recording sample rate), usually the same |
| `display_data` | `false` | Show camera streams and the 3D view in Rerun |
| `show_trajectory` | `true` | Overlay the 3D pose and trajectory in Rerun (needs `display_data` and `tcp.*`) |
| `display_compressed_images` | `false` | JPEG-compress on the display thread; only useful when the viewer is on another machine (`--display_ip`) |
| `display_image_every_n` | `1` | Refresh camera tiles every N frames (scalars at full rate) |
| `play_sounds` | `true` | Spoken announcements; the container has no speech synthesizer, so sound only on the host |
| `resume` | `false` | Continue an existing local dataset; errors if not found, never downloads from the Hub; `--robot.id` must match the dataset |

### Device parameters `--robot.*` (RobotConfig) {#robotconfig}

| Option | Default | What it does |
|---|---|---|
| `robot.side` | auto | `left`/`right`; required in **single-gripper mode** when both are connected |
| `robot.role` | `leader` | `follower` binds the follower gripper; firmware below 1.2.5 is refused, below 1.2.11 warns to upgrade, see [Firmware OTA upgrade](versions.md#ota) |
| `robot.enable_tracker` | `true` | Off means no pose: tactile + gripper only |
| `robot.tracker_serial` | unset | Pin a tracker by SN, bypassing the side rule, unvalidated (a typo reports not found at connect); for non-conforming serials or flaky enumeration |
| `robot.enable_wrist_camera` | `true` | Turns the wrist camera off |
| `robot.wrist_camera_width/_height/_fps` | — | Wrist camera resolution / frame rate |
| `robot.wrist_camera_fourcc` | `MJPG` | MJPG saves USB bandwidth for the tactile sensors; `YUYV` is uncompressed, only with spare bandwidth |
| `robot.wrist_undistort` | `false` | Undistort the fisheye before recording, see [fisheye undistortion](#57) |
| `robot.wrist_undistort_balance` | `0.0` | `0` keeps the calibrated focal length, `1` is widest with the most black border |
| `robot.enable_head_camera` | `false` | **Single gripper only**: records the headset first-person view + pose; bimanual uses `--robot.type=xtac_umi_g1`, see [head camera](#56) |
| `robot.head_camera_eyes` | `both` | `both` one key per eye; `left` / `right` records only that eye |
| `robot.head_camera_width/_height` | `640` / `480` | Size **per eye**; only `640x480` / `1024x768` / `1280x960`, must match the headset output |
| `robot.head_camera_fps` | `30` | Headset frame rate |
| `robot.head_camera_pair_max_skew_ms` | `20.0` | Largest gap between the eyes still treated as one exposure |
| `robot.head_camera_startup_timeout_s` | `5.0` | Seconds connect waits for the first frame |
| `robot.head_camera_stale_after_s` | `0.2` | Warn when a cached frame is older than this |
| `robot.enable_tactile` | `true` | Off means no tactile discovery and nothing written. **Diagnostic only**, see [the warning below](#53) |
| `robot.tactile_fps` | `30` | Tactile frame rate |
| `robot.tactile_output_types` | `["rectify"]` | The tactile stream **written to disk**; **exactly one**, more is an error |
| `robot.tactile_display_output_types` | `["rectify"]` | Rerun display stream, **same as recorded by default** (empty list likewise); `["difference"]` adds a display-only stream |
| `robot.tactile_diff_gain` | `1.0` | Linear gain on the `difference` image, **inert by default**; `None` uses the factory value |
| `robot.expected_tactiles_per_side` | `2` | Tactile sensors per side; a mismatch is an error |
| `robot.enable_gripper` / `robot.enable_imu` | `true` / `false` | The gripper's own readings / the IMU channel |
| `robot.gripper_stream_hz` | `100` | Rate at which the leader firmware pushes encoder (and IMU) readings; `0` polls every frame; falls back to polling with a warning if streaming fails |
| `robot.gripper_open_rad` | `1.7` | **Follower only**; a leader uses the measured travel limit in its firmware and is refused if uncalibrated, see [Gripper calibration (zero + travel)](calibration.md#41) |
| `robot.tracker_to_ee_pos` | `None` | Override the tracker-to-gripper-tip translation; `None` = built-in value (matches [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description)) |
| `robot.tracker_to_ee_quat` | `None` | Override the tracker-to-gripper-tip rotation |
| `robot.tracker_wait_timeout` | `10.0` | Seconds to wait for tracker data |

!!! warning "On a bimanual setup, per-unit options need a `left_` / `right_` prefix"
    The table above is for a single gripper. Under `bi_taccap_gripper` these options exist once per side; without the prefix the field does not exist:

    | Single | Bimanual |
    |---|---|
    | `--robot.enable_wrist_camera` | `--robot.left_enable_wrist_camera` / `--robot.right_enable_wrist_camera` |
    | `--robot.tracker_serial` | `--robot.left_tracker_serial` / `--robot.right_tracker_serial` |
    | `--robot.enable_gripper` / `--robot.enable_imu` | same, with the `left_` / `right_` prefix |
    | `--robot.gripper_open_rad`, `--robot.tracker_to_ee_pos/_quat` | same |

    Shared by both sides: `--robot.enable_tactile`, `--robot.enable_tracker`, `--robot.tactile_*`, `--robot.wrist_camera_width/_height/_fps/_fourcc`, `--robot.head_camera_*`, `--robot.gripper_stream_hz`.

### `--robot.id` and the hardware manifest {#robot-id}

`--robot.id` is the station number: one per setup (a bimanual setup counts as one), unchanged when a gripper is swapped. It is used in the log prefix, the calibration filename and the hardware manifest, not as a dataset column. Pass a number; the prefix is added from `--robot.type`:

| You type | `--robot.type` | Stored as |
|---|---|---|
| `--robot.id=0` | `taccap_gripper` (single) | `taccap_0` |
| `--robot.id=0` | `bi_taccap_gripper` (bimanual) | `bi_taccap_0` |
| `--robot.id=0` | `xtac_umi_g1` (bimanual + headset) | `xtac_umi_g1_0` |

Do not type the prefix: non-numeric values are kept verbatim, so `--robot.id=taccap_0` still works but disagrees with the device type on a bimanual setup. A missing or blank id exits immediately:

```text
ValueError: --robot.id is required: the station label for this rig, e.g. --robot.id=0 …
```

After `connect()`, `lerobot-record` writes the hardware manifest `meta/hardware.json` with each gripper's firmware SN and the SNs of its two tactile sensors (each with its observation key).

```json
{
  "robot_type": "bi_taccap_gripper",
  "robot_id": "bi_taccap_0",
  "epochs": [
    {
      "from_episode": 0,
      "to_episode": null,
      "recorded_at": "2026-08-22T16:03:09+08:00",
      "robot_id": "bi_taccap_0",
      "role": "leader",
      "units": [
        {
          "side": "left",
          "gripper_sn": "TCGU01A24Z0001m",
          "tactile_sensors": [
            { "finger": "left",  "observation_key": "left_tactile_left",  "serial": "GSPS01A25Z0011" },
            { "finger": "right", "observation_key": "left_tactile_right", "serial": "GSPS01A25Z0012" }
          ],
          "wrist_undistort": { "applied": false }
        }
      ]
    }
  ]
}
```

- `side` is which gripper and `finger` is which tactile sensor on it, both by [odd-left / even-right](host-setup.md#33); `observation_key` maps a dataset column to a physical sensor.
- `gripper_sn` is the firmware SN, not the CH343 `mcu_serial` (which changes with the adapter).
- A single gripper has one entry in `units`; a disabled side records `"gripper_sn": null`; with `--robot.enable_tactile=false`, `tactile_sensors` is an empty list.
- It is a separate file, not part of `meta/info.json`; trackers and wrist cameras are accessories and are not listed.
- `wrist_undistort` records whether frames were undistorted and with which intrinsics; see [fisheye undistortion](#57).

`epochs` lets one dataset span several setups:

- Each epoch records `from_episode` / `to_episode` (half-open, matching `dataset_from_index` / `dataset_to_index`) and `recorded_at`; the open epoch has `to_episode` `null`.
- On `--resume` with the same setup no new epoch is added; after a gripper or sensor swap, the old epoch closes at the current episode count and a new one starts.
- A `--robot.type` mismatch counts as a different dataset: the original file is kept and a warning is logged. `bi_taccap_gripper` ↔ `xtac_umi_g1` (adding or removing the headset) is also a different dataset, and data recorded by earlier versions with the headset under `bi_taccap_gripper` cannot be resumed either. All of these need a new `--dataset.repo_id`.
- Older datasets (flat `units`) read as one open epoch, which only means "no evidence the hardware changed".

**One dataset belongs to one station**: on `--resume`, a `--robot.id` that differs from the recorded one is refused before any device connects (the error contains `refusing to resume it`). Resume on the original station or use a new `--dataset.repo_id`; older datasets with no recorded station are exempt.

Derived tactile channels (depth / force / difference) can be rebuilt from the dataset alone: the reference image is each episode's first `rectify` frame, and all other parameters are fixed by the sensor model. A `meta/runtimes/` directory and per-sensor `runtime` key in older datasets are ignored.

## What each frame records {#53}

| Key | Source | Enabled by | Shape / type |
|---|---|---|---|
| `tcp.x`, `tcp.y`, `tcp.z` | Tracker → EEF TCP position | `--robot.enable_tracker` (default `true`) | float (m) |
| `tcp.r1`..`tcp.r6` | Same, orientation as a 6-D rotation | as above | float |
| `gripper.pos` | Gripper encoder | `--robot.enable_gripper` (default `true`) | float ∈ [0, 1] |
| `tactile_left` / `tactile_right` | Left and right visuotactile sensors | recorded by default; `--robot.enable_tactile=false` is diagnostic only | uint8, about `(400, 700, 3)`; size is derived automatically, do not hard-code it. The portrait image is rotated 90° clockwise to landscape, the same orientation as the Backpack Kit (from 0.1.6; earlier recordings are mirrored, see [the release notes](versions.md#whats-new-016)) |
| `wrist_cam` | Wrist camera | `--robot.enable_wrist_camera` (default `true`) | uint8 `(H, W, 3)` |
| `head_left` / `head_right` | Headset stereo, one key per eye | `--robot.type=xtac_umi_g1` (single gripper: `--robot.enable_head_camera=true`) | uint8, `(480, 640, 3)` by default |
| `head.x/y/z` | Headset position (same world frame as `tcp.*`), also an action | as above | float (m) |
| `head.r1..r6` | Headset orientation as a 6-D rotation, also an action | as above | float |
| `imu.accel.{x,y,z}` | Gripper IMU acceleration | `--robot.enable_imu` (default `false`, reserved, not recorded) | float (m/s²) |
| `imu.gyro.{x,y,z}` | Gripper IMU angular rate | as above | float (rad/s) |
| `imu.mag.{x,y,z}` | Gripper IMU magnetometer | as above | float (µT) |

The 6-D rotation stores the first two columns of the rotation matrix R (world ← body), taken by column; the same applies to `tcp.*` and `head.*`:

```text
R = ⎡ r1  r4  · ⎤     column 1 (r1,r2,r3) = direction of the body X axis in the world frame
    ⎢ r2  r5  · ⎥     column 2 (r4,r5,r6) = direction of the body Y axis in the world frame
    ⎣ r3  r6  · ⎦     column 3 = cross product of the first two; recompute it yourself
```

`observation.state` dimensions: 10 for a single gripper, 20 for bimanual; the headset adds 9 to each (19 / 29); `--robot.enable_imu=true` (applies to both sides of a bimanual setup, keys prefixed `left_` / `right_`) adds 9 for a single gripper and 18 for bimanual (19 / 38 without the headset).

!!! warning "Do not record with `--robot.enable_tactile=false`"
    The switch exists only to bisect USB bandwidth problems, see [a camera that will not open](troubleshooting.md#usb-bandwidth); with it off there are no tactile keys. To record one stream fewer, use `--robot.enable_wrist_camera=false` or `--robot.enable_tracker=false`.

**Tactile display vs. recording**:

- On disk (`--robot.tactile_output_types`) and on screen (`--robot.tactile_display_output_types`) both default to `rectify` (the raw image, no baseline subtraction), read once per frame, so Rerun shows exactly what is recorded.
- Setting display to another type adds a display-only stream, keyed like `tactile_left_difference` and not in `observation_features`.
- `difference` is an enhanced difference image against the baseline captured at init; enable it with `--robot.tactile_display_output_types='["difference"]'`:
    - Force on the gel at connect time is subtracted for the whole session, so keep all four fingertips unloaded at connect.
    - Do not set `--robot.tactile_output_types` to `difference`.
    - `--robot.tactile_diff_gain` only applies when `difference` is requested; the factory value of 1.5 is noisy on this gel and clips.

## Streaming encoding {#54}

Video is encoded live during collection (`--dataset.streaming_encoding=true`, the default), so there is almost no wait at episode end.

- One encoder thread per camera, fed through a bounded queue (`--dataset.encoder_queue_maxsize`, about one second of frames); when full it waits up to 0.1s, then drops the current frame and warns `Encoder queue full … dropped N frame(s)` without blocking collection.
- Saving is transactional: a failed save or Ctrl+C rolls back to the last episode, and `--resume` works directly.
- `--dataset.vcodec=auto` prefers NVIDIA GPU H.264 hardware encoding; cap threads per encoder with `--dataset.encoder_threads=2` if needed.
- Encoders warm up automatically before each episode and do not consume the first frame's time budget.

### Recording on a collection PC with no NVIDIA GPU {#no-gpu}

!!! warning "Temporary workaround only"
    A CPU-only server, a VM or a laptop with no NVIDIA card is below the [collection PC minimum](install.md#host-spec). It can record as below, but saves are slow and frames drop more easily; use a compliant collection PC for real collection. Upgrade to v0.1.0 first.

Turn streaming encoding off:

```bash
lerobot-record \
    ... \
    --dataset.streaming_encoding=false
```

- `--dataset.vcodec=auto` probes by actually encoding and falls back to `libsvtav1` (AV1 on the CPU) with no NVIDIA driver; offline re-encoding chooses the same way (`h264_nvenc` with NVIDIA). You can also pass `--dataset.vcodec=libsvtav1` explicitly.
- `libsvtav1` competes with capture for the CPU within a 33.3ms budget at 30fps, causing `[slow_frame] ... overrun=`. With streaming off, frames are batch-encoded at `save_episode()`: a slow save only means waiting, whereas dropped frames cannot be recovered. Ignore the suggestion to turn streaming encoding back on.

To keep streaming encoding on a many-core server, tune these:

| Parameter | Default | When to change it |
|---|---|---|
| `--dataset.encoder_threads` | auto | `libsvtav1` takes cores that capture needs; `2` per encoder is a safe cap |
| `--dataset.encoder_queue_maxsize` | `30` | About 1s of buffer at 30fps; throttles here when encoding falls behind, so memory stops growing |

## Collection standards {#practice}

Record 5–10 episodes first, verify with [`lerobot-check-dataset`](dataset.md#62) and replay a few, then scale up. One complete demonstration per episode, at a consistent pace for the same task.

| Dimension | Good | Bad-sample symptom | How to avoid it |
|---|---|---|---|
| Completeness | Approach → grasp → manipulate → finish | Interrupted | Finish naturally |
| Steadiness | Smooth, even motion | Abrupt stops and turns, noisy IMU/pose | Move evenly |
| Tactile signal | Real contact and deformation | Empty grasp, no signal in the tactile image (little value) | Confirm contact in the Rerun tactile view |
| Camera visibility | Target within the wrist camera's view, stable lighting | Hand or cable blocking it, or overexposure/flicker | Clear obstructions, adjust the grip angle |
| Coordinate consistency | Same origin as other episodes | XTac UMI XR restarted mid-collection, pose jumps between episodes | Never restart XTac UMI XR during collection; data after a restart is a new dataset ([why](../common/pico4.md#pico-frame)) |
| Gripper reading | `gripper.pos` ≈ 0 closed, sensible when open | Not calibrated, `gripper.pos` ≠ 0 when closed | Calibrate both sides of a bimanual setup, see [gripper calibration](calibration.md#41) |
| Dropped frames | No warnings | Dropped-frame warnings in the log | Raise `encoder_threads`, use `vcodec=auto`, see [streaming encoding](#54) |
| First frame | The motion starts normally | The key action lands in the dropped first frame | Hold still 0.5–1s after start |

- **Consistency and diversity**: keep the task definition (`--dataset.single_task`), motion intent and coordinate origin consistent; vary the object's initial pose and position, the grasp point and the lighting moderately. One task/variant per dataset, see [Naming](dataset.md#naming).
- **Episode length**: make `--dataset.episode_time_s` long enough but no longer, or idle frames pile up at the end.
- **Record**: add one [collection record](dataset.md#ledger) row per dataset.

Before each recording run:

- [ ] [Preview](#preview) done: `scan_grippers` output is normal; the tracker is charged, has a pose and a normal trajectory
- [ ] `gripper.pos` ≈ 0 when closed
- [ ] On a wired link, the collection PC's Wi-Fi is off (see [network](../common/pico4.md#pico-network))
- [ ] Tactile images show signal when grasping; wrist camera view unobstructed
- [ ] `single_task` matches this dataset
- [ ] Enough free disk space (see [storage planning](dataset.md#storage-planning))
- [ ] XTac UMI XR not restarted during collection; no dropped-frame warnings

## Optional: head camera {#56}

Records the headset's stereo frames and pose (the operator's first-person view) as `head_left` / `head_right` and `head.*` (see [what each frame records](#53)); `head.*` also goes into the action. Bimanual uses `--robot.type=xtac_umi_g1`; a single gripper adds `--robot.enable_head_camera=true`. The parameters below apply to both.

```bash
lerobot-record \
    --robot.type=xtac_umi_g1 \
    --robot.id=0 \
    --display_data=false \
    --dataset.repo_id=<your_org>/<your_dataset> \
    --dataset.single_task='Pick up the object' \
    --dataset.fps=30 \
    --dataset.push_to_hub=false
```

- Prerequisites: XenseVR PC Service ≥ v0.2.0 (older versions do not forward frames); the headset app is streaming and connected to the [PC Service](host-setup.md#35). Camera and tracker share one SDK connection; turning one off does not affect the other.
- `left_` / `right_` are the headset's eyes, not the hands (only `{side}_wrist` and `{side}_tcp.*` are per hand); two single-gripper processes with the head camera on get the same stream.
- `--robot.head_camera_eyes=left` (or `right`) records one eye and halves the decode/encode load.
- Changing the resolution or eye selection produces a different dataset; episodes before and after cannot be mixed.
- Each frame compares both eyes' newest frames: matching sequence numbers mean the same exposure; otherwise timestamps must agree within `--robot.head_camera_pair_max_skew_ms` (default 20ms, vs. about 33ms per frame at 30fps). Exceeding it only logs a rate-limited warning with the measured skew; recording continues.
- `head.*` is mapped into the `tcp.*` world frame with the tracker's Pico→world transform.

!!! warning "The headset resolution must match `--robot.head_camera_width/_height`"
    Only `640x480` (default), `1024x768` and `1280x960` are accepted. XTac UMI XR outputs 640x480 per eye by default, matching the collection side, so no flags are needed.

    - Any other value, or a first frame that does not match (checked at connect), is an error; nothing is resampled automatically.
    - All three are 4:3, like the sensor (the PICO camera API's per-frame cap of 2328x1748 is also 4:3); 16:9 would only crop or stretch.
    - For a higher resolution, contact [technical support](../common/reference.md#support) to change it on the headset, and update both flags.

If it will not connect, see [Troubleshooting · Head camera](troubleshooting.md#head-camera).

## Optional: wrist camera fisheye undistortion {#57}

The wrist camera is a 190° fisheye and records raw frames by default. `--robot.wrist_undistort=true` rectifies frames with the gripper's intrinsics before writing; `--robot.wrist_undistort_balance` adjusts the field of view. Earlier versions support 640×480 only; SDK 0.5.0 with gripper firmware 1.3.1 supports separate calibration for 640×480 and 1920×1080. Calibrate 1080p before its first use.

!!! warning "Rectified and raw data cannot be told apart; use one setting per dataset"
    Both produce `wrist_cam` with the same shape and dtype, so recording writes the setting into every unit of [`meta/hardware.json`](#robot-id) (`{"applied": false}` if not undistorted):

    ```json
    "wrist_undistort": { "applied": true, "calibration": "unit", "balance": 0.0 }
    ```

    `calibration` is `"unit"` (this gripper's calibration) or `"reference"` (SDK reference values); changing the setting mid-recording opens a new epoch.

### What happens when the fisheye calibration cannot be read {#fisheye-fallback}

In these cases undistortion falls back to the SDK's built-in reference intrinsics, warns `Wrist undistortion is using the SDK's REFERENCE intrinsics ... Rectification will be approximate` and records `"calibration": "reference"` in the manifest:

- Never calibrated (`read_fisheye()` returns `None`).
- The firmware returns an all-zero record (1.1.1 and 1.2.2 both do): test with `is_usable_fisheye_cal()`, not `is None`, or the remap from `fx = fy = 0` outputs a pure black image without an error.
- The firmware predates command set V2.0.

In code, prefer `Calibration::resolve_fisheye_for(width, height)` (returns `(calibration, is_reference, reason)`) over `read_fisheye()`. From SDK 0.5.0 with firmware 1.3.1, intrinsics for 640×480 and 1920×1080 are stored separately and chosen by resolution; a gripper calibrated only at the other resolution raises an error instead of falling back, see [SDK · Wrist camera and fisheye undistortion](../sdk/index.md#camera).

- **Reference values are for preview only**: for measurement or visual calibration on rectified images, write and verify the calibration for the current resolution per the [SDK fisheye calibration instructions](../sdk/index.md#camera).
- **An off-center or slightly tilted rectified image does not mean bad calibration**: undistortion centers on the principal point, not the image center (one unit: `cx = 359.1`, fingertip midpoint x = 360.1, about 1px apart). Do not change `cx`; forcing 320 makes it worse and adds tilt.
- How these parameters are stored in the exported file, and how to rebuild undistortion and cropping with OpenCV: [FAQ · How undistortion parameters are stored in an xhe file](../product/faq.md#calibration).
