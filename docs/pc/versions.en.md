# Versions and upgrades

Full change history: [CHANGELOG](https://github.com/XenseRobotics-AI/xense-taccap-lerobot/blob/main/CHANGELOG.md).

## You must upgrade to the latest versions {#required}

!!! warning "Upgrade to the versions below before collecting"
    `gripper.pos` normalization depends on firmware with [command set V2.1](#v21) or later, the SDK 0.5.2 images (which fix [known defects](#ota-when)) and travel calibration. An uncalibrated leader or one on old firmware is refused; other mismatches still record, but the data is wrong.

| Component | Minimum | How to check |
|---|---|---|
| `xense-taccap-lerobot` | `0.5.1+xtac.0.1.6` | `pip show lerobot` |
| `xense.taccap` SDK | **0.5.2** | `python -c "import xense.taccap as t; print(t.__version__)"` |
| Gripper firmware | Leader and follower **≥ 1.3.3** (bundled with SDK 0.5.2) | [`calibrate.py`](calibration.md#41) or [read directly](#check-versions) |
| Encoder calibration on every leader | Zero + travel limit written to flash | [Gripper calibration (zero + travel)](calibration.md#41) |
| Pico OS (headset system) | **≥ 5.15.8** | Headset Settings → General → About; see [Pico4 headset and tracker setup](../common/pico4.md) |
| XTac UMI XR (headset app) | **≥ 0.4.6** | Headset app library; see [Installing XTac UMI XR](../common/pico4.md#pico-app) |
| XenseVR PC Service | ≥ v0.2.0; install v0.2.1 | `Version` from `dpkg -s xensevr-pc-service` |

Upgrade in this order; see [Repo and submodule update](#repo-update), [Firmware OTA upgrade](#ota) and [Gripper calibration](calibration.md#41):

```mermaid
flowchart LR
    A[Pull repo + submodules] --> B[Rebuild xense.taccap] --> C[Flash firmware OTA] --> D[Calibrate each leader]
```

- Existing data need not be re-recorded; before mixing it with new data, confirm both batches use the same `gripper.pos` scale.
- After upgrading, redo environment verification and the device self-check, and record a short validation episode.

## Compatibility baseline

For PC hardware, see [Collection PC requirements](install.md#host-spec).

| Component | Supported range / constraint | Verified baseline |
|---|---|---|
| OS / architecture | Ubuntu 22.04 / 24.04, amd64 | 22.04.5 / 24.04.4, x86_64 |
| Linux kernel | Not a constraint | 6.8 / 6.14 / 7.0 |
| NVIDIA driver | ≥ 570.144 | 570.144 / 580.126.09 / 595.71.05 |
| Python | ≥ 3.12 | 3.12.13 |
| PyTorch | `torch>=2.2.1,<2.11.0`; `torchvision>=0.21.0,<0.26.0` | 2.10.0 / 0.25.0 |
| `torchcodec` | `>=0.2.1,<0.11.0`, aligned to torch automatically | 0.10.0 |
| PyAV | `av>=15.0.0,<16.0.0` | 15.1.0 |
| `rerun-sdk` | `>=0.24.0,<0.27.0` | 0.26.2 |
| `opencv-python` | `==4.12.0.88` | 4.12.0.88 |
| NumPy | `>=1.26.4` | 2.2.6 |
| `xense-taccap-lerobot` | Based on lerobot 0.5.1, version `0.5.1+xtac.0.1.6` | `v0.1.6` |
| `xense.taccap` SDK | Submodule `third_party/taccap-gripper` | 0.5.2 (tag `v0.5.2`) |
| Gripper firmware | Leader and follower ≥ 1.3.3 | 1.3.3, command set V2.12, bundled with SDK 0.5.2; `firmware/manifest.json` is authoritative |
| `xensesdk` | Provided by the install script | 2.1.2 |
| XenseVR PC Service (`.deb`) | ≥ v0.2.0 (relays [head camera](recording.md#56) frames) | v0.2.1 |
| `xensevr_pc_service_sdk` | In the main repo; links the `.deb`'s C SDK | 0.2.1 |

The `.deb` (`/opt/apps/roboticsservice/SDK`) is the only source of the Pico4 C SDK; `--install` does not update it.

## Three numbering schemes: V2.1 is a command set, not a firmware version {#v21}

| Number | Current value | What it is |
|---|---|---|
| Wire framing | `V1.8` | Byte layout of frames |
| **Command set** | **`V2.12`** in firmware 1.3.3; travel calibration requires `V2.1` or later | The commands the firmware implements; `EncoderMaxCal` for travel calibration came with V2.1 |
| Firmware build | leader ≥ 1.2.0 / follower ≥ 1.1.0 | Lowest build supporting V2.1 |

## How to check versions {#check-versions}

Read the firmware version with `GetVersion`:

```bash
python - <<'EOF'
import xense.taccap as t
from xense.taccap import scan_grippers, LeaderGripper, Cmd
print("xense.taccap", t.__version__, "(needs >= 0.5.2)")
for ep in scan_grippers():
    g = LeaderGripper(mcu_device=ep.mcu_device)   # read-only version query, works for both roles
    ack = g.transport.send_cmd(Cmd.GetVersion, b"", 500)
    print(f"  {ep.firmware_sn}  {ep.side.name:5}  fw={ack.data[0]}.{ack.data[1]}.{ack.data[2]}")
EOF
```

Example output before flashing (it should read 1.3.3 afterwards):

```text
xense.taccap 0.5.2 (needs >= 0.5.2)
  TCGU01A28Z0023m  Left   fw=1.2.5
  TCGU01A28Z0024m  Right  fw=1.2.5
```

Open both roles with `LeaderGripper` (`FollowerGripper` refuses a follower with firmware older than 1.2.5); uncalibrated grippers can be read.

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

For gripper SNs and roles, see the [self-check](quickstart.md#self-check).

## What's new {#whats-new}

After every version update you **must re-run `./setup_env.sh --install`**, see [Repo and submodule update](#repo-update).

### SDK 0.5.2 / firmware 1.3.3 (2026-12-04) {#whats-new-sdk052}

The collection repo is still 0.1.6: move the SDK submodule to v0.5.2 manually and flash the firmware, see [Repo and submodule update](#repo-update). Fixes IMU sample loss at 1125Hz.

### 0.1.6 {#whats-new-016}

Released 2026-11-25 alongside `lerobot-xense` 0.5.1.

- The gripper SDK moves to **0.5.1**, bundling firmware **1.3.1**; [flash it](#ota). Wrist cameras store separate fisheye intrinsics for 640×480 and 1920×1080. SDK changes are in [SDK · Migrating from older versions](../sdk/index.md#migrate).
- **Visuotactile image orientation fixed**: Developer Kit visuotactile images used to be mirrored relative to the Backpack Kit; they now match. Do not mix old and new recordings in one dataset; flipping old frames left-right once makes them match.
- Follower grippers (`--robot.role=follower`) can be recorded, read-only; the motor is not enabled.
- 1920×1080 wrist cameras supported: `--robot.wrist_camera_width=1920 --robot.wrist_camera_height=1080`.
- New visuotactile modules (such as `GSPS01A29Z0023m`) and wrist cameras whose serial ends in an upper-case `S` are recognized.
- From SDK 0.4.6, duplicate frames resent by follower firmware 1.2.17 are dropped, so status frames in push mode are back to 100Hz.

### 0.1.5 {#whats-new-015}

- Merging datasets (`lerobot-edit-dataset` merge / `aggregate_datasets`) no longer turns fixed-length columns (`action`, `observation.state`) into variable-length ones; re-merge earlier merged datasets to fix them.

### 0.1.4 {#whats-new-014}

- The gripper SDK moves to 0.4.5, bundling leader **1.2.7** / follower **1.2.17** firmware; [flash it](#ota).
- Device timestamps use a 1MHz timebase: upgrade to collection 0.1.4 before flashing; the data format is unchanged.

### 0.1.3 {#whats-new-013}

!!! warning "Headset dataset fields are renamed and incompatible with older data"
    `left_head` / `right_head` become `head_left` / `head_right` (directories under `videos/` too), and `head_camera.*` becomes `head.*`, matching the Backpack Kit export. Update downstream code to the new names.

- The gripper SDK moves to 0.4.4, with new visuotactile and full-chain check examples, see [SDK examples](../sdk/index.md#tactile).
- The Docker image includes third-party license notices (since 0.1.2).

### 0.1.1 {#whats-new-011}

- The gripper SDK moves to 0.4.3.
- Follower force-position control (`ForcePositionController`) follows a streamed target more smoothly, with about 10–15ms more tracking lag.

### 0.1.0 {#whats-new-010}

- **`--robot.type` decides whether the headset is recorded**: `xtac_umi_g1` includes headset stereo and head pose, `bi_taccap_gripper` does not, see [Recording](recording.md#52).
- The gripper SDK moves to 0.4.1.
- `meta/info.json` gains `collection_stack`, see [Dataset](dataset.md#61).
- `lerobot-check-dataset` checks video frame counts strictly: missing frames are an error, extra frames a warning.
- The Docker image supports voice prompts.
- The repo, submodule and image paths moved to the `XenseRobotics-AI` organization.

## Repo and submodule update {#repo-update}

Collection repo v0.1.6 pins the SDK submodule at v0.5.1; move it to v0.5.2 manually:

```bash
# 1. Update the collection repo
git fetch --tags --force
git checkout v0.1.6
git submodule update --init --recursive --progress
./setup_env.sh --install     # realign the dependencies and rebuild xense.taccap

# 2. Move the SDK submodule to v0.5.2
git -C third_party/taccap-gripper fetch --tags
git -C third_party/taccap-gripper checkout v0.5.2
./setup_env.sh --install     # rebuild xense.taccap
python -c "import xense.taccap as t; print(t.__version__)"   # should be 0.5.2
```

Any later `git submodule update` resets the submodule to v0.5.1; redo step 2 afterwards.

!!! warning "`xense.taccap` must be rebuilt after pulling the submodule"
    Otherwise `import xense.taccap` fails with an error like `AttributeError: module 'xense.taccap._taccap_native' has no attribute 'GripperAutoCalConfig'`. Re-run `./setup_env.sh --install`, or rebuild just the SDK (no sudo needed):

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
- the firmware is below 1.3.3 (see the [follower firmware version table](../follower/firmware.md#check-version)).

### How to flash

!!! warning "Upgrade the SDK first, then flash the firmware"
    - Move the submodule to SDK 0.5.2, then flash 1.3.3 with it.
    - The image version is the `version` in `firmware/manifest.json`; do not infer it from the SDK version.

Images are in `third_party/taccap-gripper/firmware/`:

```bash
python -c "import json;m=json.load(open('third_party/taccap-gripper/firmware/manifest.json'));[print(i['file'],i['version']) for i in m['images'].values()]"
```

| Image | Role |
|---|---|
| `tc-gu-01-master-1.3.3.bin` | Leader gripper (SN ending in `m`) |
| `tc-gu-01-slave-1.3.3.bin` | Follower gripper (SN ending in `s`) |

Choose the image by role, not by side; both grippers in a set are usually leaders.

```bash
# 1. Confirm each gripper's role
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.firmware_sn, '->', 'master' if g.firmware_sn.endswith('m') else 'slave')"

# 2. Flash: every plugged-in gripper gets the image for its role
python third_party/taccap-gripper/python/examples/ota_update.py --all

# 3. After unplug and replug, read back the flashed version with the script in "How to check versions"
```

- In step 3, use the script in [How to check versions](#check-versions) to confirm firmware 1.3.3.
- The upgrade keeps motor parameters and gripper settings; 1920×1080 needs its own fisheye calibration before use.
- Finally, [check the opening calibration](calibration.md#41) and complete it if missing.
- Writing takes about 1 second and the reboot about 1–3 seconds; a failed transfer cannot brick the gripper.

Other forms:

- With one gripper plugged in, give only the role: `ota_update.py master` / `ota_update.py slave`.
- To flash one of several same-role grippers, add the side: `ota_update.py master left` / `ota_update.py slave right`; or pass the image file name plus a side or SN: `ota_update.py tc-gu-01-master-1.3.3.bin left`.

!!! danger "Flashing the wrong role leaves the gripper unbootable; it must be returned to the factory"
    `ota_update.py` refuses a role mismatch; do not override it with `--force`. Do not cut power or unplug anything during the upgrade.

!!! danger "You must unplug and replug once after flashing"
    Otherwise status frames may be dropped. After the gripper has finished rebooting:

    - Leader: unplug and replug USB.
    - Follower: unplug the 24V power cable, plug it back in after about 2 seconds, and leave USB connected.
