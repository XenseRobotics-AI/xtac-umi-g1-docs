# Versions and upgrades

Go by the versions read on the device: the collection unit and gripper firmware on the console's System → [Device information](system.md#device-info), the headset in Pico settings, the tablet in its system settings.

## Version baseline {#baseline}

Baseline for XTac UMI Collector 0.6.0-rc.1 (release candidate); check it after upgrading any component.

| Component | Version and compatibility | Where to check or update |
|---|---|---|
| Tablet OS (REDMI Pad 2 SE) | 3.0.303 or later recommended | Tablet Settings → My device |
| Backpack system firmware | RK3588 V1.2.3; TF card copy requires **V1.3.1-rc.2** (preinstalled on new devices only) | Factory-installed. See [System image](#system-image) |
| XTac UMI Collector (collection unit) | 0.6.0-rc.1 | Console System → [Device information](system.md#device-info). See [Importing an upgrade bundle](#bundle) |
| Pico OS | **5.15.8** or later (required) | Headset Settings → General → About. See [Pico4 headset and tracker setup](../common/pico4.md#pico-system) |
| XTac UMI XR (headset app) | **0.4.6** or later; **0.4.9** or later for H.264 directly from the headset in XHE projects; headset microphone audio and headset H.265 need the newer XR (to be released) | Headset app library. See [Installing or upgrading XTac UMI XR](../common/pico4.md#pico-app) |
| Leader gripper firmware | **1.3.3** or later | Console System → [Device information](system.md#device-info). See [Gripper firmware](#gripper-firmware) |
| Follower gripper firmware | **1.3.3** or later | See [Follower firmware](../follower/firmware.md#check-version) |

- 1920×1080 wrist capture needs fisheye calibration at that resolution.
- For the Developer Kit, see [its own requirements](../pc/versions.md#required).

## Upgrades {#upgrade}

The three file types are not interchangeable:

| Component | File | Where to update |
|---|---|---|
| Collector application (collection software and console) | `.tar.zst` upgrade bundle | System → System update; see [Importing an upgrade bundle](#bundle) |
| Backpack system | `.img` system image | Contact technical support; see [System image](#system-image) |
| Gripper firmware | `.bin` firmware | System → Gripper configuration; see [Gripper firmware](#gripper-firmware) |

![System update page](../assets/backpack/update-en.webp)

### Upgrade order {#order}

1. Stop recording, upload or export all recordings and verify the copies.
2. Check gripper firmware against the [version baseline](#baseline); if below it, [upgrade it](#gripper-firmware) first.
3. [Import the Collector OTA bundle](#bundle). Managed mode needs a coordinated Core upgrade; confirm the version with technical support first. Downstream systems that call the device API should review the [API changes](#api-compatibility) first.

The legacy `v2` format name from older clients maps to XHE.

### Importing an upgrade bundle {#bundle}

!!! danger "Upload or export all recordings before upgrading"
    Store the data off the device and verify the copies are readable. After upgrading to 0.5.4 you cannot downgrade, and older versions cannot read the new data.

<!-- TODO: 0.5.4 OTA 包文件名、大小、SHA256 与发布日期 -->
Obtain the aarch64 OTA bundle from [technical support](../common/reference.md#support). It updates only the Collector application; the RK3588 system stays on V1.2.3. New projects default to XHE; choose V1 when [creating the project](monitor-record.md#project-task) if you need Training MCAP or LeRobot.

1. Stop recording and complete the backup.
2. System → System update: click "Upload firmware package", choose the `.tar.zst` file, click "Upload and verify".
3. Confirm the "Version pending application" card shows 0.5.4.
4. Click "Apply update and restart" and confirm; "Update applied" means done. If it times out, refresh the page.
5. Confirm the version in [Device information](system.md#device-info) and test recording, playback and export with a short sample.

If verification fails, the device rejects the bundle, shows the reason under "Last error" and keeps running the current version.

### Rollback {#rollback}

- If OTA installation fails, the application rolls back automatically. If the console stays unavailable, see [Upgrade troubleshooting](troubleshooting.md#update).
- There is no manual rollback; bundles older than the running version are rejected.

### Backpack system image {#system-image}

Existing devices stay on backpack system **V1.2.3**; upgrade Collector with the [application OTA](#bundle), no image flash needed. New devices ship with **V1.3.1-rc.2**, which supports [TF card copy](system.md#tf-card); existing devices cannot be upgraded to it yet. The full-device image (`.img`, for the XENSE-3588Q) is obtained from and flashed with technical support.

- The console's "Upload firmware package" accepts only `.tar.zst`; **do not upload an `.img` there**.
- Back up data off the device before flashing; image flashing keeps no data and has no automatic fallback.

### Gripper firmware {#gripper-firmware}

Flash it from "Gripper firmware update" at the bottom of System → [Gripper configuration](system.md#gripper); no computer needed. Firmware files: the Developer Kit's [firmware OTA upgrade](../pc/versions.md#ota).

1. Stop recording and make sure no opening calibration is in progress.
2. Select the target gripper (left / right) and the `.bin` file, click "Upload and flash" and confirm.
3. When "Firmware flashed, the device is restarting" appears, wait for the restart, then **unplug and reconnect the leader gripper's USB cable**; otherwise it may lose data.
4. Check the version in [Device information](system.md#device-info); if it shows "Not calibrated", recalibrate in [Gripper configuration](system.md#gripper).

For follower grippers, follow the [separate upgrade procedure](../follower/firmware.md#mcu-ota); after flashing, reconnect the 24V power cable, leaving USB connected.

With gripper firmware 1.3.3 the IMU runs at 200Hz; see [Technical specifications](../product/specs.md#specs). Flashing can be aborted, and a failed flash can be retried without damage.

!!! danger "Select firmware by role, and do not cut power while flashing"
    The leader gripper (SN ending in `m`) uses `tc-gu-01-master-<version>.bin` (such as `tc-gu-01-master-1.3.3.bin`) and the follower (SN ending in `s`) uses `tc-gu-01-slave-<version>.bin`, regardless of left or right. Wrong firmware leaves the gripper unable to start and requires factory repair; cutting power or unplugging during writing also corrupts the firmware.

## Version highlights {#history}

Only recent versions are listed; earlier changes are shown on the device the first time you open the console after upgrading.

### 0.6.0-rc.1 (2026-12-11, release candidate) {#v060-rc1}

!!! warning "Check before upgrading"
    - **Rollback not verified**: 0.6.0 adds fields to the device database; rolling back to 0.5.4 after upgrading is not guaranteed.
    - **TF card**: TF card copy requires backpack system V1.3.1-rc.2, preinstalled on new devices only. The V1.2.3 system repartitions and formats unrecognized cards as ext4; do not insert cards holding data into these devices.

1. **Recording encryption**: on devices with a preinstalled platform public key, every XHE recording is encrypted as it is written; encrypted files can only be downloaded, uploaded or copied on the device, not replayed or exported, and only XHE projects can be used. Devices without the key work as before. See [Recording encryption](system.md#encryption).
2. **Headset microphone**: XHE recordings capture the headset microphone automatically (Opus, written as received to `/audio/head`); requires the newer XR (to be released). Older XR versions record no audio; everything else works as before. See [XHE data format](xhe-format.md#topics).
3. **Headset H.265**: when creating an XHE project, choose H.264 or H.265 for "Headset video codec" under advanced options.
4. **TF card copy**: XHE projects can turn on "Copy to TF card after recording"; copies are verified by reading back, and "Safely eject" is supported. See [TF card](system.md#tf-card).
5. **Video color**: recorded and exported H.264 / H.265 now carry color description metadata, fixing color shifts in browsers, VLC and other players.

### 0.5.4 (2026-12-10) {#v054}

**Firmware requirements**: leader and follower grippers require firmware **1.3.3 or later**; flash it before upgrading Collector. See the [version baseline](#baseline).

1. **XHE 0.3**: on the device the file is `<episode ID>.g1.xhe.mcap`; downloads and uploads use `<episode ID>.xhe.mcap`. Downstream tools need to support 0.3; see [XHE data format](xhe-format.md).
2. **More accurate timestamps**: recorded on actual arrival, with device-to-host clock mapping; wrist and visuotactile timestamps are the exposure midpoint.
3. **Recorded content**: each camera's exposure, white balance and similar settings.
4. **Video directly from the headset**: in XHE projects the headset can encode H.264, recorded as received; needs XTac UMI XR 0.4.9 or later (upgrade the backpack first). Headset H.265 is not offered.
5. **Preview and dropped frames**: fixes preview stalls during recording and upload, and the frame drops they caused.
6. **3D views**: without WebGL, only the 3D views show a notice.
7. **Per-device COS directories**: path `bucket / path (optional) / project / factory SN / mode-task-date /`, on by default for new configurations; uploads are refused if the factory SN cannot be read. See [Upload configuration](system.md#upload).

### 0.5.3 (2026-12-02) {#v053}

1. **XHE 0.2**: `.xhe.mcap` uses XHE 0.2; downstream tools need to support it. See [XHE data format](xhe-format.md).
2. **Undistorted headset intrinsics**: recorded camera intrinsics are now in the correct order.
3. **Streaming encoding locks the export codec**: with "Streaming encode" on, export uses the project's default codec.
4. **Manual DEB installation**: a manual upgrade always replaces the program.

### 0.5.2 (2026-12-01) {#v052}

1. **Gripper IMU timing**: two-way sync cuts the IMU offset against the trackers from 16–28ms to about 3ms; 200Hz from leader firmware 1.3.0, IMU V3 (raw counts) from 1.3.2.
2. **Diagnostics package**: adds logs from the two previous boots; see [Device information](system.md#device-info).
3. **Single-recording upload API**: `POST /api/episodes/{id}/upload` with body `{"upload_backend_id": "..."}` uploads one original `.xhe.mcap` without changing the task's upload progress or archive state. Standalone mode only.

### 0.5.1 (2026-11-27) {#v051}

1. **S3 addressing style**: Path-style or Virtual-hosted-style; existing configurations keep Path-style. See [Upload configuration](system.md#upload).

### 0.5.0 (2026-11-25) {#v050}

<span id="api-compatibility"></span>

!!! danger "Review before upgrading"
    1. **Breaking update**: after upgrading, **you cannot roll back to 0.4.7**, and earlier versions cannot read the new data or caches.
    2. **API / managed mode**: removes `GET /api/episodes/{id}/export/training-mcap`, adds `/api/auto-upload`, and adds project fields for recording format, streaming encoding, wrist camera specification and default video codec. Update scripts that call the API; in managed mode, upgrade Core at the same time.

    Back up all recordings off the device first; see [Importing an upgrade bundle](#bundle).

**Firmware requirements**: leader and follower grippers require firmware **1.3.1 or later**; flash it before upgrading Collector. See the [version baseline](#baseline).

- **Recording and playback**: new projects default to XHE, dual grippers with stereo headset fisheye, and High quality; finalized recordings play on the Project page and download or upload per task. See [playback and export](projects-export.md#playback).
- **Training data delivery**: LeRobot or Training MCAP needs a V1 project, with H.265 or MJPEG available. See [export formats](projects-export.md#formats).
- **Automatic upload and networking**: on Ethernet, idle-time automatic upload with retries; S3 resume; Wi-Fi auto-reconnect. See [upload configuration](system.md#upload).
- **Camera options**: 640×480 or 1920×1080 wrist video (1080p needs matching calibration); headset resolution set by capture mode. See [project capture settings](monitor-record.md#project-task).
- **Capture checks**: headset capture below **28fps** blocks recording; XHE passes finalization only if each camera skipped **2% or less**; 70% recording-disk usage blocks new recordings. See [recording prerequisites](monitor-record.md#record-gates) and [finalization checks](monitor-record.md#record-stop).
- **Recorded data**: headset PUI version recorded; improved left end-effector pose conversion and tactile color correction.

### 0.4.7 (2026-11-05) {#v047}

1. **Upgrade the gripper firmware to 1.2.7 first**: flash it on 0.4.6, then import 0.4.7; see [Upgrade order](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/update/#order).
2. **A USB device dropping out stops the recording**; see [USB device disconnects while recording](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/monitor-record/#usb-disconnect).
3. **Low FPS warning**; see [After stopping](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/monitor-record/#record-stop).
4. **Voice prompts**: selectable output; four new prompts. See [Voice prompts](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/gripper/#voice-cues).
5. **Start box** and directional out-of-range messages; see [Starting pose check](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/monitor-record/#initial-pose).
6. **Tracker battery** display.
7. **Leftover data cleanup**; see [Device information](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/system/#device-info).
8. **Projects and tasks**: name search; duplicate names blocked.
9. **Export time alignment**: existing exports need re-export after upgrading.
10. **Manual rollback removed**, automatic fallback kept; see [Rollback](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/update/#rollback).
11. **Matching headset app**: XTac UMI XR 0.3.9.
12. **Raw MCAP download** (engineering mode); see [Downloading raw recordings](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/projects-export/#raw-mcap).

### 0.4.6 (2026-10-27) {#v046}

1. **Starting-pose check**; see [Starting-pose check](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/monitor-record/#initial-pose).
2. **Automatic coordinate reset before recording**, with a left / right tracker check.
3. **New project settings** "Headset mount" and "Export quality"; see [Picking a project and task](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/monitor-record/#project-task).
4. **Exported poses relative to the headset at each episode start**; see [Coordinate frames · Origin of exported data](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/common/coordinates/#episode-origin). The left-hand TCP uses the mirrored convention (`tcp_frame_convention = mirrored-v1`).
5. **Re-export after upgrading**; do not mix old and new exports.
6. **Export and upload**: tick recordings before acting; confirm the file list before upload; new Tencent Cloud COS backend.
7. **One-click diagnostics package**.
8. **Other**: language selector moved to the System sidebar; pose view trail.
9. **Matching headset app**: XTac UMI XR 0.3.6.

### 0.4.3 (2026-09-29) {#v043}

1. Chinese and English console.
2. Recordings are flushed to disk on stop; failures state the cause.
3. Failure reasons shown on desktop and phone.
4. Quality statistics distinguish four states.
5. Project and task totals exclude archived recordings.
6. Measured disk usage percentage in the top bar.

### 0.4.2 (2026-09-28) {#v042}

1. Recording stops and is marked failed if the headset disconnects or data stops updating for about 3 seconds.
2. Voice prompts in Chinese or English, distinguishing tracker and headset dropouts.
3. "Pico not ready" and "Tracker not ready" shown separately.
4. Playback removes the tactile difference overlay.
5. Faster pages for tasks with many recordings.
6. Data formats unchanged.

### 0.4.1 (2026-09-22) {#v041}

1. Headset mono / stereo, resolution and image source sync automatically and are checked before recording.
2. New projects can use raw fisheye or undistorted headset images.

Older upgrade instructions: [Upgrades and OTA](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/update/). If an upgrade fails, contact [support](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/common/reference/#support).
