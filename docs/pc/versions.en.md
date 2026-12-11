# Versions and upgrades

Serial and version numbers on this page are examples. Full change history: [CHANGELOG](https://github.com/XenseRobotics-AI/xense-taccap-lerobot/blob/main/CHANGELOG.md).

## You must upgrade to the latest versions {#required}

!!! warning "Upgrade to the versions below before collecting"
    `gripper.pos` normalization depends on [command set V2.1](#v21) firmware, the SDK 0.5.1 images (which fix [known defects](#ota-when)) and travel calibration. An uncalibrated leader or one on old firmware is refused; other mismatches still record, but the data is wrong.

| Component | Minimum | How to check |
|---|---|---|
| `xense-taccap-lerobot` | `0.5.1+xtac.0.1.6` | `pip show lerobot` or `pyproject.toml` |
| `xense.taccap` SDK | **0.5.1** | `python -c "import xense.taccap as t; print(t.__version__)"` |
| Gripper firmware | Leader and follower **≥ 1.3.1** (bundled with SDK 0.5.1) | [`calibrate.py`](calibration.md#41) or [read directly](#check-versions) |
| Encoder calibration on every leader | Zero + travel limit written to flash | [Gripper calibration (zero + travel)](calibration.md#41) |
| Pico OS (headset system) | **≥ 5.15.8** | Headset Settings → General → About; see [Pico4 headset and tracker setup](../common/pico4.md) |
| XTac UMI XR (headset app) | **≥ 0.4.6** | Headset app library; see [Installing XTac UMI XR](../common/pico4.md#pico-app) |
| XenseVR PC Service | ≥ v0.2.0; install v0.2.1 on a new machine | `Version` from `dpkg -s xensevr-pc-service` |

Upgrade in this order, calibrating last; see [Repo and submodule update](#repo-update), [Firmware OTA upgrade](#ota) and [Gripper calibration](calibration.md#41):

```mermaid
flowchart LR
    A[Pull repo + submodules] --> B[Rebuild xense.taccap] --> C[Flash firmware OTA] --> D[Calibrate each leader]
```

- Existing data need not be re-recorded; before mixing it with new data, confirm both batches use the same `gripper.pos` scale.
- After upgrading, redo environment verification and the device self-check, and record a short validation episode.

## Compatibility baseline

For collection PC hardware, see [Collection PC requirements](install.md#host-spec).

| Component | Supported range / constraint | Verified baseline |
|---|---|---|
| OS / architecture | Ubuntu 22.04 / 24.04, amd64 | 22.04.5 / 24.04.4, x86_64 |
| Linux kernel | Not a constraint | 6.8 / 6.14 / 7.0 |
| NVIDIA driver | ≥ 570.144 | 570.144 / 580.126.09 / 595.71.05 |
| Python | ≥ 3.12 (`conda_environment.yaml` pins `python=3.12`) | 3.12.13 |
| PyTorch | `torch>=2.2.1,<2.11.0`; `torchvision>=0.21.0,<0.26.0` | 2.10.0 / 0.25.0 |
| `torchcodec` | `>=0.2.1,<0.11.0`, `setup_env.sh` aligns it to the current torch | 0.10.0 |
| PyAV | `av>=15.0.0,<16.0.0`, the install script pins 15.1.0 | 15.1.0 |
| `rerun-sdk` | `>=0.24.0,<0.27.0` | 0.26.2 |
| `opencv-python` | `==4.12.0.88` | 4.12.0.88 |
| NumPy | `>=1.26.4` | 2.2.6 |
| `xense-taccap-lerobot` | Based on lerobot 0.5.1, version `0.5.1+xtac.0.1.6` | `v0.1.6` |
| `xense.taccap` SDK | Matched to the main repo's submodule `third_party/taccap-gripper` | 0.5.1 (tag `v0.5.1`) |
| Gripper firmware | Leader and follower ≥ 1.3.1 | Leader and follower 1.3.1, command set V2.11, bundled with SDK 0.5.1, with `firmware/manifest.json` as the authority |
| `xensesdk` | Provided by the install script | 2.1.2 |
| XenseVR PC Service (`.deb`) | ≥ v0.2.0 (v0.2.0 onward relays [head camera](recording.md#56) frames) | v0.2.1 |
| `xensevr_pc_service_sdk` | In the main repo; links the `.deb`'s C SDK | 0.2.1, the version comes from the `.deb` |

The `.deb` (`/opt/apps/roboticsservice/SDK`) is the only source of the Pico4 C SDK, and `--install` does not update it; staying on v0.2.0 builds the bindings against the old SDK.

## Three numbering schemes: V2.1 is a command set, not a firmware version {#v21}

| Number | Current value | What it is |
|---|---|---|
| Wire framing | `V1.8` | Byte layout of frames; rarely changes |
| **Command set** | **`V2.11`** in firmware 1.3.1. Travel calibration requires `V2.1` or later | The commands the firmware implements. `EncoderMaxCal`, used by travel calibration, came with V2.1 (V2.0 fisheye calibration, V1.9 the LED and the private motor parameters) |
| Firmware build | leader ≥ 1.2.0 / follower ≥ 1.1.0 | Minimum threshold; higher builds (such as leader 1.2.2) also support V2.1 |

Firmware above the threshold may still have defects; see [Do I need to flash](#ota-when).

## How to check versions {#check-versions}

Read the firmware version with `GetVersion` (it is not in the SN); the script also prints the SDK version:

```bash
python - <<'EOF'
import xense.taccap as t
from xense.taccap import scan_grippers, LeaderGripper, Cmd
print("xense.taccap", t.__version__, "(needs >= 0.5.1)")
for ep in scan_grippers():
    g = LeaderGripper(mcu_device=ep.mcu_device)   # read-only version query, works for both roles
    ack = g.transport.send_cmd(Cmd.GetVersion, b"", 500)
    print(f"  {ep.firmware_sn}  {ep.side.name:5}  fw={ack.data[0]}.{ack.data[1]}.{ack.data[2]}")
EOF
```

Example output before flashing (two leaders; after flashing it should read 1.3.1):

```text
xense.taccap 0.5.1 (needs >= 0.5.1)
  TCGU01A28Z0023m  Left   fw=1.2.5
  TCGU01A28Z0024m  Right  fw=1.2.5
```

- Open both roles with `LeaderGripper`; `FollowerGripper` refuses a follower with firmware older than 1.2.5.
- Pass only `mcu_device` (`normalize_position` defaults to `False`) so uncalibrated grippers can be read.
- The ACK's fourth byte `build` is always 0; compare by `MAJOR.MINOR.PATCH`.

The other components:

```bash
python - <<'EOF'
import importlib.metadata as M
for p in ("lerobot", "taccap-gripper", "xensesdk", "torch", "torchvision",
          "torchcodec", "av", "rerun-sdk", "opencv-python", "numpy"):
    try:
        print(f"{p:16} {M.version(p)}")
    except M.PackageNotFoundError:
        print(f"{p:16} not installed")
EOF
nvidia-smi --query-gpu=driver_version,name --format=csv,noheader      # must be >= 570.144
dpkg -s xensevr-pc-service 2>/dev/null | grep -E '^(Package|Version|Architecture):'
python -c "import xensevr_pc_service_sdk as xrt; print('pico camera API:', hasattr(xrt, 'has_pico_camera_frame'))"
```

`pip show xensevr-pc-service-sdk` shows the `.deb` version at build time; for gripper SNs and roles see the [self-check](quickstart.md#self-check).

## What's new {#whats-new}

After every version update you **must re-run `./setup_env.sh --install`**, see [Repo and submodule update](#repo-update).

### 0.1.6 {#whats-new-016}

Released 2026-11-25 alongside `lerobot-xense` 0.5.1; both collection repositories use SDK submodule 0.5.1.

- The gripper SDK moves to **0.5.1**, bundling leader / follower firmware **1.3.1**; [flash it](#ota). 1.3.1 stores separate fisheye intrinsics for 640×480 and 1920×1080 wrist cameras; the SDK adapts automatically and still runs on 1.2.7 / 1.2.17. SDK changes are in [SDK · Migrating from older versions](../sdk/index.md#migrate).
- **Visuotactile image orientation fixed**: the driver used a transpose to make the portrait image landscape, so Developer Kit visuotactile images were mirrored relative to the Backpack Kit; it now rotates 90° clockwise, matching the Backpack Kit. Do not mix old and new recordings in one dataset; flipping old visuotactile frames left-right once makes them match.
- Follower grippers (`--robot.role=follower`) can be recorded: the opening is read from motor status and converted with the device's own travel calibration, matching the SDK's `g.position()`; read-only, the motor is not enabled.
- 1920×1080 wrist cameras supported: `--robot.wrist_camera_width=1920 --robot.wrist_camera_height=1080` no longer fails with `failed to set fps=30`.
- New visuotactile modules (serials with a role suffix, such as `GSPS01A29Z0023m`) and wrist cameras whose serial ends in an upper-case `S` are recognized.
- Follower firmware 1.2.17 resends an uplink frame when transmissions overlap, and the old SDK stepped the controller one extra time; 0.4.6 drops the duplicate, so status frames in push mode are back to 100Hz.

### 0.1.5 {#whats-new-015}

- Merging datasets (`lerobot-edit-dataset` merge / `aggregate_datasets`) no longer turns the fixed-length columns (`action`, `observation.state`) of video-only datasets into variable-length ones. Earlier merge results disagree with their `info.json`; re-merge to fix them. Recording is unaffected.

### 0.1.4 {#whats-new-014}

- The gripper SDK moves to 0.4.5 and the bundled firmware to leader **1.2.7** / follower **1.2.17**; [flash it](#ota).
- The new firmware uses a 1MHz timebase for IMU / encoder device timestamps, which older host software does not support. Upgrade to collection 0.1.4 (SDK 0.4.5) before flashing; recording uses host time only, so the data format is unchanged.

### 0.1.3 {#whats-new-013}

!!! warning "Headset dataset fields are renamed and incompatible with older data"
    The headset camera keys `left_head` / `right_head` become `head_left` / `head_right` (directories under `videos/` are renamed too), and head pose dimensions `head_camera.*` become `head.*`, matching the Backpack Kit export; values are unchanged. Update downstream code to the new names. The `--robot.head_camera_*` options keep their names.

- The gripper SDK moves to 0.4.4; the bundled firmware is unchanged (leader 1.2.6 / follower 1.2.16). New visuotactile and full-chain check examples, see [SDK examples](../sdk/index.md#tactile).
- The Docker image includes third-party license notices (since 0.1.2).

### 0.1.1 {#whats-new-011}

- The gripper SDK moves to 0.4.3, bundling firmware leader 1.2.6 (unchanged) / follower 1.2.16.
- Follower force-position control (`ForcePositionController`) follows a streamed target more smoothly, at the cost of about 10–15ms more tracking lag; when blocked while the target is still moving, it enters `HOLDING_FORCE` about 150ms later. Collection with leader grippers only is unaffected.

### 0.1.0 {#whats-new-010}

- **`--robot.type` decides whether the headset is recorded**: new `xtac_umi_g1` (headset stereo and head pose), `bi_taccap_gripper` does not record the headset; `--robot.enable_head_camera` contradicting the type is an error, see [Recording](recording.md#52).
- The gripper SDK moves to 0.4.1, bundling firmware leader 1.2.6 / follower 1.2.14.
- `meta/runtimes/` is no longer written; `meta/info.json` gains `collection_stack` (recording software), see [Dataset](dataset.md#61).
- `lerobot-check-dataset` checks video frame counts strictly: missing frames are an error, extra frames a warning; editing a dataset reuses the collection encoder.
- The Docker image can speak voice prompts from inside the container.
- The repo, submodule and image paths moved to the `XenseRobotics-AI` organization.

## Repo and submodule update {#repo-update}

`xense-taccap-lerobot` 0.1.6 and `lerobot-xense` 0.5.1 both use SDK submodule 0.5.1. After updating either repository, update the submodule and reinstall the SDK. Upgrade commands for `xense-taccap-lerobot`:

```bash
git fetch --tags --force
git checkout v0.1.6
git submodule update --init --recursive --progress
./setup_env.sh --install     # realign the dependencies and rebuild xense.taccap
git submodule status         # the submodule should match v0.5.1
```

!!! warning "`xense.taccap` must be rebuilt after pulling the submodule"
    `git submodule update` does not rebuild, so `import xense.taccap` then fails with an error like `AttributeError: module 'xense.taccap._taccap_native' has no attribute 'GripperAutoCalConfig'`. An unchanged version number (such as 0.4.1) can still include C++ changes, so re-run `./setup_env.sh --install` every time, or rebuild just the SDK (no sudo needed):

    ```bash
    cd ~/xense-taccap-lerobot
    LIBRARY_PATH="${CONDA_PREFIX}/lib" \
      uv pip install -e third_party/taccap-gripper --no-deps --no-build-isolation
    python -c "import xense.taccap as t; print(t.__version__)"
    ```

<span id="submodule-ssh"></span>

!!! warning "The submodule URL is SSH"
    Without a GitHub SSH key, [switch to HTTPS](install.md#22) first. **Do not run `git submodule sync`**; it switches back to SSH. The [Docker path](install.md#docker) is unaffected.

## Firmware OTA upgrade {#ota}

### Do I need to flash {#ota-when}

Flash if any of these applies:

- [`calibrate.py`](calibration.md#41) reports `needs command set >= V2.1` and exits;
- the leader will not connect and the error says to do an OTA first;
- the firmware is below 1.3.1 (see the [follower firmware version table](../follower/firmware.md#check-version)); older firmware has known defects.

Once is enough unless the board is replaced or the firmware erased.

### How to flash

!!! warning "Upgrade the SDK first, then flash the firmware"
    - Images ship with the SDK: bring the submodule to SDK 0.5.1, then flash 1.3.1 with it; do not flash with an SDK older than 0.1.7.
    - From leader firmware 1.2.7, IMU and encoder device timestamps use a 1MHz timebase and wrap after about 71 minutes; the field format is unchanged but the semantics differ, so update any program that parses them.
    - The image version is the `version` in `firmware/manifest.json`; do not infer it from the SDK version.

Images are in `third_party/taccap-gripper/firmware/` (current release only); versions are in `manifest.json` there:

```bash
python -c "import json;m=json.load(open('third_party/taccap-gripper/firmware/manifest.json'));[print(i['file'],i['version']) for i in m['images'].values()]"
```

| Image | Role |
|---|---|
| `tc-gu-01-master-1.3.1.bin` | Leader gripper (SN ending in `m`) |
| `tc-gu-01-slave-1.3.1.bin` | Follower gripper (SN ending in `s`) |

Choose the image by role, not by side; for example, `TCGU01A28Z0023m` takes the leader image. Both grippers in a set are usually leaders.

```bash
# 1. Confirm each gripper's role
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.firmware_sn, '->', 'master' if g.firmware_sn.endswith('m') else 'slave')"

# 2. Flash: every plugged-in gripper gets the image for its role
python third_party/taccap-gripper/python/examples/ota_update.py --all

# 3. After unplug and replug, read back the flashed version with the script in "How to check versions"
```

In step 3, use the script in [How to check versions](#check-versions) to confirm firmware 1.3.1. The upgrade keeps motor parameters, motor model and gripper settings; existing devices keep their 640×480 calibration, and 1920×1080 needs its own fisheye calibration before use. Finally, [check the opening calibration](calibration.md#41) and complete it if missing.

- The image name is resolved against the given path, the SDK root and the SDK's `firmware/`, in that order; the script runs from any directory.
- `--target-version` is normally unnecessary: the script looks up the version in `manifest.json` by CRC32; only unlisted images need it.
- Writing takes about 1 second and the reboot about 1–3 seconds; the new firmware goes to the spare partition and replaces the old one only after verification, so a failed transfer cannot brick the gripper.

Other forms:

- With one gripper plugged in, give only the role: `ota_update.py master` / `ota_update.py slave`.
- To flash one of several same-role grippers, add the side: `ota_update.py master left` / `ota_update.py slave right` (SDK 0.5.0 and later); or pass the image file name plus a side or SN: `ota_update.py tc-gu-01-master-1.3.1.bin left`.

!!! danger "Flashing the wrong role leaves the gripper unbootable; it must be returned to the factory"
    `ota_update.py` identifies the image by CRC32 and refuses a role mismatch (`--force` overrides); a hand-built image passes with a notice. Do not cut power or unplug anything during the upgrade.

!!! danger "You must unplug and replug once after flashing"
    The soft reset does not power-cycle the USB serial bridge; without a replug, the gripper may look healthy but drop status frames.

    - Wait until the gripper has finished rebooting.
    - Leader: unplug and replug USB.
    - Follower: unplug the 24V power cable, plug it back in after about 2 seconds, and leave USB connected (controller and motor both run on 24V).
