# Versions and upgrades

Go by the versions read on the device: the collection unit and gripper firmware on the console's System → [Device information](system.md#device-info), the headset in Pico settings, the tablet in its system settings.

## Version baseline {#baseline}

Baseline for XTac UMI Collector 0.5.4. Check it after upgrading any component.

| Component | Version and compatibility | Where to check or update |
|---|---|---|
| Tablet OS (REDMI Pad 2 SE) | 3.0.303 or later recommended | Tablet Settings → My device |
| Backpack system firmware | RK3588 V1.2.3 | Factory-installed. See [System image](#system-image) |
| XTac UMI Collector (collection unit) | 0.5.4 | Console System → [Device information](system.md#device-info). See [Importing an upgrade bundle](#bundle) |
| Pico OS | **5.15.8** or later (required) | Headset Settings → General → About. See [Pico4 headset and tracker setup](../common/pico4.md#pico-system) |
| XTac UMI XR (headset app) | **0.4.6** or later (needed for the headset features from Collector 0.5.0); **0.4.9** or later for H.264 directly from the headset in XHE projects | Headset app library. See [Installing or upgrading XTac UMI XR](../common/pico4.md#pico-app) |
| Leader gripper firmware | **1.3.3** or later | Console System → [Device information](system.md#device-info). See [Gripper firmware](#gripper-firmware) |
| Follower gripper firmware | **1.3.3** or later | See [Follower firmware](../follower/firmware.md#check-version) |

- Gripper firmware below 1.3.3: upgrade first as in [Gripper firmware](#gripper-firmware).
- 1920×1080 wrist capture needs fisheye calibration at that resolution.
- Collector and backpack system versions are managed separately. For the Developer Kit, see [its own requirements](../pc/versions.md#required).

## Upgrades {#upgrade}

The three file types are not interchangeable:

| Component | File | Where to update |
|---|---|---|
| Collector application (collection software and console) | `.tar.zst` upgrade bundle | System → System update; see [Importing an upgrade bundle](#bundle) |
| Backpack system | `.img` system image | Contact technical support for guided flashing; see [System image](#system-image) |
| Gripper firmware | `.bin` firmware | System → Gripper configuration; see [Gripper firmware](#gripper-firmware) |

![System update page](../assets/backpack/update-en.webp)

### Upgrade order {#order}

1. Stop recording, then upload or export all recordings and verify the copies as described in [Importing an upgrade bundle](#bundle).
2. Check gripper firmware against the [version baseline](#baseline); if below the requirement, [upgrade it](#gripper-firmware), power-cycle and check again. Verify 1920×1080 calibration before using 1080p wrist capture.
3. [Import the Collector 0.5.4 OTA bundle](#bundle). Managed mode needs a coordinated Core upgrade; confirm the matching Core version with technical support first. Downstream systems that call the device API directly should review the [API changes](#api-compatibility) before upgrading.

The legacy `v2` format name from older clients maps to XHE.

### Importing an upgrade bundle {#bundle}

!!! danger "Upload or export all recordings before upgrading"
    Store the data off the device and verify the copies are readable and cover every recording. After upgrading to 0.5.4, downgrading is unsupported, and older versions cannot read data or caches from the new version. When upgrading from 0.4.7 or earlier, the export cache is rebuilt on the first export.

<!-- TODO: 0.5.4 OTA 包文件名、大小、SHA256 与发布日期 -->
Obtain the aarch64 OTA bundle from [technical support](../common/reference.md#support).

This OTA updates only the Collector application; the RK3588 system stays on V1.2.3 and needs no image flash. Existing projects keep their settings; new projects default to XHE, so choose V1 when [creating the project](monitor-record.md#project-task) if you need Training MCAP or LeRobot.

1. Stop recording and complete the backup.
2. In the console, open System → System update, click "Upload firmware package", choose the `.tar.zst` file and click "Upload and verify".
3. After verification, confirm the "Version pending application" card shows 0.5.4.
4. Click "Apply update and restart" and confirm. When the service restarts, "Update applied" indicates completion; if it times out, refresh the page.
5. Confirm the version and build time in [Device information](system.md#device-info), and verify recording, playback and the required export workflow with a short sample.

If verification fails, the device rejects the bundle, gives the reason under "Last error" and keeps running the current version. Check file integrity, the version and the upgrade path.

### Rollback {#rollback}

- If the Collector OTA installation fails, the application rolls back automatically to the version running before. Automatic rollback applies only to application OTA. If the console stays unavailable, see [Upgrade troubleshooting](troubleshooting.md#update).
- After a successful upgrade to 0.5.4, manual downgrade is unsupported: manual rollback was removed in 0.4.7, and bundles older than the running version are rejected. In 0.4.6 and earlier the old entry could return one version only, and never-updated factory units had no earlier version.

### Backpack system image {#system-image}

The backpack system stays on **V1.2.3**. The V1.2.3 image distributed with Collector 0.4.7 is for full-device flashing of the XENSE-3588Q (boot and system partitions). To upgrade to Collector 0.5.4, use the [application OTA](#bundle).

- The image is an `.img` file; get it from technical support and flash it under their guidance. The console's "Upload firmware package" accepts only `.tar.zst`; **do not upload an `.img` there**.
- Before flashing, move the recordings and exports you need off the device and verify them, and confirm configuration backup and recovery with technical support; the data retention and automatic fallback of application upgrades do not apply to image flashing.

### Gripper firmware {#gripper-firmware}

Flash it from "Gripper firmware update" at the bottom of System → [Gripper configuration](system.md#gripper); no computer needed. Firmware files and whether an upgrade is needed are covered in the Developer Kit's [firmware OTA upgrade](../pc/versions.md#ota).

1. Stop recording and make sure no gripper opening calibration is in progress.
2. Select the target gripper (left / right) and the `.bin` file, click "Upload and flash" and confirm.
3. When the page shows "Firmware flashed, the device is restarting", wait for the gripper to restart, then **unplug and reconnect the leader gripper's USB cable**; otherwise it may lose data.
4. Check the firmware version in [Device information](system.md#device-info); if the calibration card shows "Not calibrated", recalibrate in [Gripper configuration](system.md#gripper).

For follower grippers, follow the [separate upgrade procedure](../follower/firmware.md#mcu-ota); after flashing, reconnect the 24V power cable, leaving USB connected.

With leader firmware 1.3.0 or later, the backpack records the gripper IMU at 200Hz (100Hz on earlier firmware); from 1.3.2 the IMU also reports the chip's raw counts, removing false angular-rate jumps during fast rotation. See [Technical specifications](../product/specs.md#specs).

You can click "Abort" while flashing; if flashing fails, flash again. The gripper will not be damaged.

!!! danger "Select firmware by role, and do not cut power while flashing"
    The leader gripper (SN ending in `m`) uses `tc-gu-01-master-<version>.bin` (such as `tc-gu-01-master-1.3.3.bin`) and the follower (SN ending in `s`) uses `tc-gu-01-slave-<version>.bin`, regardless of left or right. Wrong firmware leaves the gripper unable to start and requires factory repair; cutting power or unplugging during writing also corrupts the firmware.

## Version highlights {#history}

Only recent versions are listed; changes in earlier versions are shown on the device the first time you open the console after upgrading.

### 0.5.4 (2026-12-10) {#v054}

**Firmware requirements**: leader and follower grippers require firmware **1.3.3 or later**; flash it before upgrading Collector. See the [version baseline](#baseline).

Changes since 0.5.3:

1. **XHE 0.3 and file names**: recordings use XHE 0.3. On the device the file name is `<episode ID>.g1.xhe.mcap` (with the product label); downloads and uploads still use `<episode ID>.xhe.mcap`. Older recordings can still be played back and exported. Downstream tools need to support 0.3; see [XHE data format](xhe-format.md).
2. **More accurate timestamps**: gripper, headset pose and camera data are timestamped on actual arrival, and each device clock's mapping to the host clock is recorded; USB camera frame-interval jitter is essentially gone. Wrist and visuotactile camera timestamps are now the exposure midpoint, as for the headset cameras.
3. **Recorded content**: each camera's imaging settings, such as exposure and white balance, are recorded.
4. **Video directly from the headset**: in XHE projects the headset can encode its own video as H.264, recorded as received. Needs XTac UMI XR 0.4.9 or later, upgraded after the backpack; 0.5.4 offers H.264 only, not H.265 from the headset; older headset apps and V1 projects are still encoded by the backpack.
5. **Preview and dropped frames**: fixes camera previews stalling together during recording and upload; the same stalls previously dropped recorded frames without warning at stop.
6. **3D views**: without WebGL, 3D views show a notice and everything else works; previously the whole page went blank.
7. **Per-device COS directories**: Tencent Cloud COS uploads can be split by device, under `bucket / path (optional) / project / factory SN / mode-task-date /`. On by default for new COS configurations; configurations saved before the upgrade keep their directories. A device whose factory SN cannot be read refuses to upload. See [Upload configuration](system.md#upload).

### 0.5.3 (2026-12-02) {#v053}

Changes since 0.5.2:

1. **XHE 0.2**: `.xhe.mcap` uses XHE 0.2, matching the data platform's new specification. Older recordings can still be played back and exported; downstream tools need to support 0.2. See [XHE data format](xhe-format.md).
2. **Undistorted headset intrinsics**: with undistorted headset images, the recorded camera intrinsics are now in the correct order; previously such recordings showed square and offset in Foxglove / Rerun.
3. **Streaming encoding locks the export codec**: with "Streaming encode" on, the export video codec is fixed to the project default and other codecs are greyed out with the reason; the export format is unaffected.
4. **Manual DEB installation**: a manual DEB upgrade always replaces the program; previously it might not take effect during the trial run right after a system slot switch.

### 0.5.2 (2026-12-01) {#v052}

Changes since 0.5.1:

1. **Gripper IMU timing**: two-way time sync on the gripper MCU cuts the IMU offset against the headset trackers from about 16–28ms to about 3ms; with leader firmware 1.3.0 or later the sample rate rises to 200Hz. From leader firmware 1.3.2, IMU V3 provides the chip's raw counts, removing false angular-rate jumps during fast rotation. Older firmware still works.
2. **Diagnostics package**: adds system and collection-service logs from the two previous boots, to trace unexpected restarts. See [Device information](system.md#device-info).
3. **Single-recording upload API**: new `POST /api/episodes/{id}/upload` with body `{"upload_backend_id": "..."}` uploads one recording's original `.xhe.mcap` to the given upload configuration. Success only means the file was uploaded or already exists remotely; the task's upload progress, archive state and local original are untouched, so a recording can be uploaded again or to another backend. Standalone mode only.

### 0.5.1 (2026-11-27) {#v051}

Changes since 0.5.0:

1. **S3 addressing style**: System → Upload configuration → S3 object storage offers Path-style or Virtual-hosted-style; choose Virtual-hosted-style if the service requires the bucket name in the host name. Connection checks, uploads and resumes use the same style; configurations saved before the upgrade keep Path-style. See [Upload configuration](system.md#upload).

### 0.5.0 (2026-11-25) {#v050}

<span id="api-compatibility"></span>

!!! danger "Review before upgrading"
    1. **Breaking update**: after upgrading, **you cannot roll back to 0.4.7**, and earlier versions cannot read data or caches generated by the new version. The previous export cache is rebuilt on the first export.
    2. **API and managed-mode integrations**: breaking changes to the device HTTP API: `GET /api/episodes/{id}/export/training-mcap` is removed, `/api/auto-upload` is added, and project configuration gains recording format, streaming encoding, wrist camera specification and default video codec fields. Update scripts and tools that call the device API directly; in managed mode, upgrade Core on the management side at the same time.

    Before upgrading, upload or export all recordings off the device and verify the copies are readable. See [Importing an upgrade bundle](#bundle).

**Firmware requirements**: leader and follower grippers require firmware **1.3.1 or later**; flash it before upgrading Collector. See the [version baseline](#baseline).

- **Recording and playback**: new projects default to XHE, dual grippers with stereo headset fisheye, and High export quality. XHE writes H.264 video into `.xhe.mcap` while recording. Finalized recordings can be played on the Project page, and original XHE files downloaded or uploaded in batches by task. Existing projects keep their settings. See [playback and export](projects-export.md#playback).
- **Training data delivery**: create a V1 project for LeRobot or Training MCAP. V1 exports offer H.265 and MJPEG; streaming encoding is off by default and enabled in advanced settings. LeRobot batch exports are more efficient and lighter, with better NFSv4.1 compatibility. Training MCAP records the original frame number for each frame, with improved data organization and storage. See [export formats](projects-export.md#formats).
- **Automatic upload and networking**: with automatic upload configured and Ethernet connected, the device uploads while idle and retries failures. S3 uploads resume after interruption, and recordings can be exported and uploaded concurrently. Wi-Fi reconnects automatically; the hotspot is on by default during initial setup, with improved channel management. See [upload configuration](system.md#upload).
- **Camera options**: new projects can use 640×480 or 1920×1080 wrist video; 1080p requires matching fisheye calibration. Camera settings are checked and presets restored when a wrist camera connects. The capture mode sets the headset resolution for new projects, which requires a compatible newer app. See [project capture settings](monitor-record.md#project-task).
- **Capture checks**: Live monitoring distinguishes left and right grippers. Projects that record headset video block recording when the headset capture rate is below **28fps**. After an XHE recording stops, each camera must have skipped **2% or less** of its captured frames to pass the finalization check; otherwise the device reports the camera and its frame counts. New recordings are blocked at 70% recording-disk usage to reserve export space. See [recording prerequisites](monitor-record.md#record-gates) and [finalization checks](monitor-record.md#record-stop).
- **Recorded data**: a compatible newer headset app enables recording the headset PUI version. Improved left end-effector pose conversion and tactile image color correction.

### 0.4.7 (2026-11-05) {#v047}

Changes since 0.4.6:

1. **Upgrade the gripper firmware to 1.2.7 first**: recording is refused with leader gripper firmware below 1.2.7. The bundle contains no gripper firmware, so **flash the firmware on 0.4.6, then import the 0.4.7 bundle**; see [Upgrade order](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/update/#order).
2. **A USB device dropping out stops the recording**: if a gripper, or a wrist fisheye or tactile camera used by the episode, disconnects, recording stops and is marked failed; start a new one once the device is back. See [USB device disconnects while recording](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/monitor-record/#usb-disconnect).
3. **Low camera frame rate warning**: the recording card shows "Low FPS" live; an episode where any camera ran low for more than 5% of its duration is marked "data suspect" on stop. See [After stopping](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/monitor-record/#record-stop).
4. **Voice prompts**: choose where they play (Pico / backpack); four new prompts: "Grippers swapped left and right", "Left gripper disconnected", "Right gripper disconnected" and "Gripper start position outside the valid range". See [Voice prompts](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/gripper/#voice-cues).
5. **Starting position**: the pose view can show the start box; out-of-range messages say which hand is off, in which direction and by how many centimetres. See [Starting pose check](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/monitor-record/#initial-pose).
6. **Tracker battery**: the pose view shows left and right tracker battery levels.
7. **Leftover data cleanup**: System → Device information can scan for and clean up leftover files; see [Device information](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/system/#device-info).
8. **Projects and tasks**: search by project or task name with highlighting; duplicate project names, or duplicate task names within a project, are blocked. With live preview off, camera cards show the frame rate as a large number.
9. **Export time alignment**: training data exports pick each camera's nearest frame independently and interpolate pose and gripper opening at the frame time. **After upgrading, existing exports show as needing re-export**; the raw recording format is unchanged.
10. **Manual rollback removed**: the bundle no longer offers "Roll back to previous version"; automatic fallback when an upgrade fails is kept. See [Rollback](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/update/#rollback).
11. **Matching headset app**: XTac UMI XR 0.3.9 (tracker battery is reported by the headset app).
12. **Raw MCAP download**: engineering mode offers per-recording download of the raw MCAP kept on the device, for technical support and data analysis, on desktop and mobile. See [Downloading raw recordings](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/projects-export/#raw-mcap).

### 0.4.6 (2026-10-27) {#v046}

Changes since 0.4.3:

1. **Starting-pose check**: in headset modes, recording is refused unless both hands are in the starting range in front of and below the body; the range follows the project's headset mount, see [Starting-pose check](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/monitor-record/#initial-pose).
2. **Coordinate reset before every recording**: the headset resets its world frame, and the device checks the left and right trackers are not swapped.
3. **Two new project settings**: "Headset mount" (On head / Around neck, headset modes only) and "Export quality" (High quality / Standard / Compact), both fixed after creation, see [Picking a project and task](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/monitor-record/#project-task).
4. **Exported poses are relative to the headset at each episode start**: the headset position at frame 0 is the origin and its heading the X axis, with Z still up, see [Coordinate frames · Origin of exported data](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/common/coordinates/#episode-origin). Poses are interpolated to frame times and camera frame times are more accurate; the left-hand TCP uses the mirrored convention (`tcp_frame_convention = mirrored-v1`).
5. **Re-export after upgrading**: pose values change throughout, so datasets exported or uploaded before the upgrade show as needing re-export; do not mix old and new exports in one dataset. Raw recordings are unaffected.
6. **Export and upload**: download, upload, archive and delete require ticking recordings first; uploads list the files and wait for confirmation, then show speed and estimated time left for the current group; Tencent Cloud COS is a new backend. Deleting a recording also removes its exports.
7. **Diagnostics package**: System → Device info downloads an encrypted diagnostics package (application logs, kernel log and version information) in one click, for fault reports.
8. **Other**: the interface language selector moved to the System sidebar; the pose view shows a trail of about 1.5 seconds behind each end effector.
9. **Matching headset app**: XTac UMI XR 0.3.6, required for the coordinate reset before recording; steadier headset video streaming.

### 0.4.3 (2026-09-29) {#v043}

1. The console supports Chinese and English, following the browser language by default and switchable on the System page; voice prompts follow the console language or can be set separately.
2. Stopping a recording flushes its data to disk; failures from power loss or restart state the cause.
3. Failure reasons are shown on desktop and phone.
4. Quality statistics distinguish "No issues detected", "Collecting statistics", "Incomplete statistics" and "No statistics"; missing values no longer count as zero.
5. Project and task storage totals exclude archived recordings, whose size is shown separately.
6. The top bar shows measured disk usage as a percentage; hover for used, total and available space.

### 0.4.2 (2026-09-28) {#v042}

1. Recording stops and is marked failed if the headset disconnects or its pose or images stop updating for about 3 seconds; partial data is kept for troubleshooting, does not count as successful and is excluded from export and upload. Start a new recording after the headset recovers.
2. Voice prompts in Chinese or English, distinguishing a tracker dropout from a headset dropout.
3. Live monitoring shows "Pico not ready" and "Tracker not ready" separately, with the reason.
4. Playback removes the difference overlay from tactile images; existing recordings and exports are unaffected.
5. Pages respond faster when a task has many recordings.
6. MCAP and LeRobot data formats are unchanged.

### 0.4.1 (2026-09-22) {#v041}

1. Selecting a project or reconnecting the headset syncs its mono / stereo mode, resolution and image source; the console checks again before recording and does not start without confirmation.
2. New projects can use raw fisheye or undistorted headset images.

See [Upgrades and OTA](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/backpack/update/) for upgrade and rollback instructions. If an upgrade fails, contact [support](https://xenserobotics-ai.github.io/xtac-umi-g1-docs/v0.4.7/en/common/reference/#support).
