# Projects, playback and export

Manage recordings on the console's Project page: XHE projects support [playback](#playback) after finalization and export or upload of original XHE MCAP files by task; V1 projects export LeRobot datasets and Training MCAP.

## The Project page {#projects}

The hierarchy is **project → task → recording**. Each recording shows frames, data size and [quality](#quality).

![The Project page](../assets/backpack/project-list-live-en.webp)

| Where | Actions |
|---|---|
| Page header | New project, search by project / task name (case-insensitive), filter by status |
| Project row | Capture configuration, New task, Edit (rename / upload backend / delete permanently) |
| Task row | Set as target (new recordings go into this task), Export, Edit (edit task / delete task permanently) |
| Recording | Playback, Delete |

The fields for new projects and tasks are in [Picking a project and task](monitor-record.md#project-task).

## Playback {#playback}

Open the console's Project page on a tablet or computer and click Playback at the end of a recording's row. Playback reads the source file on the device; no download or export is needed.

- For XHE projects, wait until the recording passes the [finalization checks](monitor-record.md#record-stop).
- Archived recordings cannot be played back; use a copy you saved elsewhere.
- The phone layout has no playback entry.

1. Click "Stream playback". Camera views, poses and gripper opening play in sync; drag the progress bar to seek.
2. Click "Recording information" to view duration, frame count, data size and channel details.
3. Click "Back to projects" to return to the Project page.

![Earlier console playback screen with the progress bar and recording information control at the bottom](../assets/backpack/playback-live-en.webp)

!!! warning "Playback cannot run alongside preview or export"
    All three share the backpack's hardware codec. Playback is refused, naming the current user, while live preview or an export is running (a camera counts as busy for up to 15 seconds after it disconnects); starting an export during playback is refused too. Click "Stop streaming" on the Live monitoring page or wait for the export to finish, then retry.

### Quality flags {#quality}

XHE projects check each camera for skipped frames when recording stops, see [finalization checks after recording](monitor-record.md#record-stop). The Quality column sums up each recording:

| Shows | Meaning |
|---|---|
| No issues detected | Data is clean |
| Collecting statistics | Still recording |
| Incomplete statistics / No statistics | Failed or older recording without complete statistics |
| Recording failed / Recording error / Pico recording incident | The recording failed partway, or the headset had a fault during recording |
| Lagged N / Disconnected N / Bad N | Dropped frames, device dropouts or bad frames |
| Low frame rate … | Cameras running at a low frame rate |
| Missing camera channels: N / Camera channels without frames: N / Missing sensor channels: N | Expected streams are missing or have no frames |
| Tracking lost: N events / Tracking unavailable: N ms | Number of tracker losses and their total duration |

Replay flagged recordings first and delete the unusable ones. Recordings with missing streams or zero frames cannot be exported.

## Export {#export}

Click Export on a task row to open "Export task data":

<div class="tc-pair" markdown>

![The export dialog: precheck and picking recordings](../assets/backpack/export-precheck-live-en.webp)

![The export dialog: destination, format and upload settings](../assets/backpack/export-options-en.webp)

</div>

1. **Precheck**: on success it says the export can go ahead; otherwise it lists the blockers. Fix them and click "Export again".
2. **Pick recordings**: tick the recordings to process (the header checkbox selects all). With nothing ticked, download, upload, archive and delete are unavailable.
3. **Pick the destination**: "Download to device" or "Upload to remote".
4. **Pick the format**: XHE projects can use original XHE. If downstream needs LeRobot or Training MCAP, select V1 when creating the project. MCAP upload file names follow the format.
5. **Start**: click "Download …" or "Upload …". Progress runs precheck → transcode → build → pack / upload → done and continues in the background if you close the dialog.
6. **Export notice**: if some episodes started with a hand outside the [starting range](monitor-record.md#initial-pose), the result says "N recordings start with a hand outside the configured range" and lists them; the export still completes.

### Download to device {#download}

The browser downloads the archive when it is ready. For XHE projects, select recordings by task or from earlier projects to download a ZIP of the original `.xhe.mcap` files.

On the device the file is named `<episode ID>.g1.xhe.mcap`; downloads and uploads use `<episode ID>.xhe.mcap`, with identical content.

Tick "Delete data from the backpack after the download completes" to free space, and pick one "What to delete" option:

- **Recordings and export package** (default): delete the original files and this package.
- **Recordings only**: keep the package for later downloads.

Files are deleted only after the package has fully reached your computer; an interrupted download deletes nothing. Deletion works like [archiving](#archive): the records stay, but the recordings can no longer be played back or exported.

### Upload to remote {#upload}

Pick an [upload backend](system.md#upload) (or choose "+ New upload backend…" in the list), and optionally tick "Automatically archive after upload (delete local source files; keep metadata only)". With no backend configured, the upload uses the global credentials saved on the device.

- **What is uploaded**: XHE projects upload one `<episode ID>.xhe.mcap` per recording; V1 projects upload a LeRobot dataset or one `.train.mcap` per recording, depending on the format.
- **Remote folders**: `project name / prefix-task name-date /`; recordings from the same day are appended to the same folder. Tencent Cloud COS can add a path inside the bucket in front; with "Separate directory per device" on, a factory SN level follows the project name. Tasks with earlier upload records keep their original folder.
- **Confirm the file list**: after packing, "Confirm files to upload" lists the file count, total size and files; transfer starts when you click "Confirm upload". Reopening a closed dialog still lets you confirm.
- **Progress**: shows the current group and file number, bytes sent, speed, the current group's time remaining and retry attempts. Recordings are exported and uploaded concurrently, failures retry automatically, and S3 transfers resume. LeRobot metadata is committed last, so a failed upload leaves the remote at the previous complete batch.
- **Appending to the same dataset**: the video codec must match the remote data.

| Backend | Formats |
|---|---|
| ModelScope | LeRobot dataset, MCAP; creates the repo `account/project name` automatically, private (recommended) or public |
| S3 object storage | LeRobot dataset, MCAP |
| Tencent Cloud COS | LeRobot dataset, MCAP |
| FTP / FTPS, NFS network storage | LeRobot dataset, MCAP |
| STS | MCAP only |

"MCAP" means the raw `.xhe.mcap` for XHE projects (their only upload format) and `.train.mcap` for V1 projects.

**Publishing to ModelScope** means uploading with the ModelScope backend; there is no separate Publish button. Private or public applies only when the repo is first created. A public release cannot be withdrawn from the device; use the ModelScope web console.

## Export formats {#formats}

V1 projects export LeRobot or Training MCAP. XHE projects write `.xhe.mcap` (XHE 0.3) directly and do not generate `.train.mcap` by default.

- XHE keeps native camera and sensor rates and all readings (tactile 60fps; gripper IMU 200Hz with leader firmware 1.3.0 or later).
- Gripper, headset pose and camera data are recorded by actual arrival time, along with camera imaging settings (such as exposure and white balance), device-to-host clock mappings, device and version information, and camera intrinsics for undistortion.
- Files open directly in Foxglove. Readers must support 0.3; older recordings can still be played back and exported.

### LeRobot dataset {#lerobot}

A standard LeRobotDataset v3.0 at 30fps, with `meta/`, `data/` and `videos/`; see the [LeRobotDataset v3.0 documentation](https://huggingface.co/docs/lerobot/lerobot-dataset-v3).

| Capture mode | `robot_type` | Video streams | State / action dims |
|---|---|---|---|
| Dual gripper | `bi_taccap_gripper` | 6 | 20 |
| Dual gripper + stereo headset | `xtac_umi_g1` | 8 | 29 |
| Dual gripper + headset right eye | `xtac_umi_g1` | 7 | 29 |

Also included: `meta/taccap_extrinsics.json` (tracker extrinsics) and `meta/xumi_collection_devices.json` (capture devices and exporting version).

- **Pose origin**: headset and left / right TCP poses in state and action are relative to the headset at the start of each episode (the recording-time world frame in Dual gripper mode), see [Coordinate frames · Origin of exported data](../common/coordinates.md#episode-origin).
- **6-D rotation `r1..r6`**: as on the PC Edition, the first two columns of the rotation matrix R (world ← body): `r1..r3` is the body X axis, `r4..r6` the body Y axis, and the third column is their cross product, see [What each frame records](../pc/recording.md#53).
- **Dataset-level declarations**: `meta/info.json` states `tcp_frame_convention` (currently `mirrored-v1`: the left-hand TCP is the right-hand convention rotated 180° about its own X axis, so compared with the same-axes convention `r4..r6` flip sign and `r1..r3` stay the same) and `headset_mount` (`head` / `neck`). A dataset can have only one mount; exporting a mix is an error.
- **Tracker confidence `observation.tracker_confidence`**: 2 values per frame (`left_tracker.confidence`, `right_tracker.confidence`) from the tracker sample used for that frame's pose; not part of state or action. The export does not rewrite or drop trajectories; masking unreliable frames is up to training.

    | Value | Meaning |
    |---|---|
    | 0 | In the headset's view and still; position reliable |
    | 1 | Tracking normally |
    | 2 | Out of the headset's view: orientation only, no position; the TCP pose for this frame is unreliable |
    | 3, 4 | The device reports a tracking fault |
    | `-1` | Unknown: the headset app did not report confidence during recording |

- **Do not mix with exports from 0.4.3 or earlier**: the pose origin and left-hand TCP convention changed; use the two fields above to tell old and new data apart before merging.

### MCAP {#mcap}

For V1 projects, choose "V1 training MCAP" in the export dialog (or set it as the default export format when creating the project). Each recording is exported on the training timeline, referenced to the left wrist camera, as one `<episode ID>.train.mcap`. It carries the same data as the [LeRobot dataset](#lerobot) and opens directly in Foxglove. For XHE projects, see [XHE data format](xhe-format.md).

#### Timeline {#mcap-timeline}

- **Training grid**: the real time of every left wrist fisheye frame (nominally 30fps, not strictly evenly spaced), limited to the span all streams cover, with the first frame dropped.
- **Training rows and images**: one per grid point; `log_time` and `publish_time` both equal the grid time.
- **Sensors**: gripper encoders, IMU, headset and tracker poses and so on are copied at native rates with original timestamps, without resampling.
- **Grid → source frames**: the source frame each grid point picked from each stream (including the original frame number) is recorded in the `episode` metadata under `training_alignment_v1` and `training_alignment_selection_v1`.

#### Topics {#mcap-topics}

| Topic | Message type | Encoding | Description |
|---|---|---|---|
| `/train/state` | `taccap.train.State` | JSON | Observed state per grid point, element for element the same as LeRobot's `observation.state` |
| `/train/action` | `taccap.train.Action` | JSON | Action, the same as LeRobot's `action` (`action[i]` = `state[i+1]`) |
| `/train/tracker_confidence` | `taccap.train.TrackerConfidence` | JSON | Left and right tracker confidence, same values as [LeRobot's `observation.tracker_confidence`](#lerobot) |
| `/camera/{left,right}/{fisheye,tactile_1,tactile_2}/<codec>` | `foxglove.CompressedVideo` (H.264 / H.265) or `foxglove.CompressedImage` (MJPEG) | protobuf | Wrist fisheye and left-finger / right-finger visuotactile, one frame per grid point |
| `/camera/head/{left,right}/<codec>` | Same as above | protobuf | Headset video: both eyes in Dual gripper + stereo headset, `right` only in Dual gripper + headset right eye |
| `/mcu/{left,right}/encoder` | `taccap.mcu.Encoder` | JSON | Gripper opening: `position_rad` (rad), `velocity_rad_s` (rad/s), `opening` (normalized 0–1), `timestamp_us` (device clock, µs) |
| `/mcu/{left,right}/imu` | `taccap.mcu.Imu` | JSON | Gripper IMU: `accel_mg` (mg), `gyro_cdps` (0.01°/s), `mag_cut` (0.01µT), `temp_cc` (0.01°C) |
| `/pico/pose` | `taccap.pico.Pose` | JSON | Raw headset and tracker poses |
| `/pico/head/pose`, `/pico/{left,right}/ee/pose` | `foxglove.PoseInFrame` | JSON | Headset and left / right end-effector poses for display in Foxglove |
| `/tf` | `foxglove.FrameTransforms` | JSON | Frame transforms for display in Foxglove |
| `/events/device_status`, `/events/device_connection` | — | JSON | Device status and connection events |
| `/events/operator_tag`, `/events/subtask_state` | — | JSON | Button tags and subtask events |

- `<codec>` is `h264`, `h265` or `mjpeg`, set by the project's export video codec; video reuses the transcoded stream without re-encoding.
- Camera counts match LeRobot: 6 in Dual gripper, 8 in Dual gripper + stereo headset, 7 in Dual gripper + headset right eye.
- Each state and action message carries both a per-part nested form (`left_tcp{x,y,z,r1..r6}`, `left_gripper.pos`, `right_tcp`, `right_gripper.pos`, plus `head{…}` in headset modes) and the flat array `values[]` (same order as LeRobot). Pose conventions follow the [LeRobot dataset](#lerobot).
- The file is uncompressed, with no `/tf_static` and no attachments.

#### Metadata records {#mcap-metadata}

| Name | Main content |
|---|---|
| `xense_train_mcap` | `format_version` (`1`), `nominal_encoder_fps` (`30`), `timing` (`reference_camera_timestamps`), `rows`, `state_dim`, `robot_type`, `tcp_frame_convention`, `headset_mount`, `dimension_names` (comma-separated dimension names), `state_action_mapping` |
| `episode` | `episode_id`, `project_id`, `task_id`, `task_name`, `prompt` (language instruction), `capture_mode`, `started_at_ms`, left / right gripper travel calibration, camera calibration, capture devices and versions, grid alignment tables and more |
| `xumi_lerobot_episode` | `xumi_collection_devices` (capture devices) and `taccap_extrinsics` (tracker extrinsics), the same as LeRobot's `meta/` side files |
| `xense_lerobot_video_stats` | Per-stream video frame counts (when present) |

#### Compared with the raw recording {#mcap-vs-raw}

| | Raw recording | Exported `.train.mcap` |
|---|---|---|
| Location | Backpack data drive; [download individual recordings](#raw-mcap) in engineering mode | Downloaded or uploaded to a remote backend |
| Rate | Native device rates: visuotactile 120fps, wrist fisheye 30fps, gripper opening 100Hz, IMU 100Hz (200Hz with leader firmware 1.3.0 or later) | Images and state / action aligned to left wrist fisheye frame times (nominally 30fps); sensors keep native rates |
| Images | Raw frames, not rectified | Rectified per the project settings |

#### ZIP layout {#mcap-zip}

The downloaded ZIP is stored without compression, with paths `<project name>/<prefix>-<task name>-<YYMMDD>/<episode ID>.train.mcap`. The prefix is `taccap-g1` for Dual gripper and `xtac-umi-g1` for both headset modes. The date is the recording start date in Beijing time; a task spanning several days is split into several folders.

## Downloading raw recordings {#raw-mcap}

XHE projects download or upload original `.xhe.mcap` files through [task export](#export); see [XHE data format](xhe-format.md) for their content. The engineering-mode steps below download individual legacy V1 source recordings for technical support or data analysis.

1. Enable engineering mode with guidance from technical support (the entry is hidden in normal mode).
2. On the Project page, find the recording and click "Export raw MCAP"; the browser downloads its `.mcap` file directly (desktop or mobile).

- Only recordings that are ready, or uploaded with the local source file retained, can be downloaded. Archived ones cannot; download before [archiving](#archive).
- The download is the original file on the device, with no transcoding, rectification or 30Hz resampling.

## Archive {#archive}

Archiving **deletes the raw files on the device and keeps only the record**, to free space. Archived recordings can no longer be played back, re-exported or downloaded as raw MCAP.

Tick recordings in the export dialog and click Archive, or tick "Automatically archive after upload (delete local source files; keep metadata only)" when uploading. The confirmation groups recordings by whether they were uploaded or downloaded; recordings never uploaded or downloaded need an extra confirmation.

## Delete {#delete}

- **One recording**: click Delete on its row; the files are deleted and cannot be recovered.
- **Several**: tick them in the export dialog and click "Delete permanently". Unlike archiving, the record is deleted too; remote copies are unaffected.
- **A whole project or task**: "Delete permanently" in its Edit menu; type the name to confirm.
