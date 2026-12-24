# Projects, playback and export

Use the console's Project page to [play back](#playback), export and delete recordings.

## The Project page {#projects}

The hierarchy is **project → task → recording**. Each recording shows frames, data size and [quality](#quality).

![The Project page](../assets/backpack/project-list-live-en.webp)

| Where | Actions |
|---|---|
| Page header | New project, search by project / task name (case-insensitive), filter by status |
| Project row | Capture configuration, New task, Edit (rename / upload backend / delete permanently) |
| Task row | Set as target (new recordings go into this task), Export, Edit (edit task / delete task permanently) |
| Recording | Playback, Delete; encrypted recordings show "Download encrypted", "Download manifest" and "Upload encrypted"; see [Encrypted recordings](#encrypted) |

The fields for new projects and tasks are in [Picking a project and task](monitor-record.md#project-task).

## Playback {#playback}

On a tablet or computer, click Playback at the end of a recording's row; no download or export is needed. The phone layout has no playback entry.

- XHE recordings must first pass the [finalization checks](monitor-record.md#record-stop).
- Archived recordings cannot be played back.

1. "Stream playback": camera views, poses and gripper opening play in sync; drag the progress bar to seek.
2. "Recording information": duration, frame count, data size and channel details.
3. "Back to projects": return to the Project page.

![Earlier console playback screen with the progress bar and recording information control at the bottom](../assets/backpack/playback-live-en.webp)

!!! warning "Playback cannot run alongside preview or export"
    All three share the hardware codec; a request is refused while another holds it, naming the current user (a camera counts as busy for up to 15 seconds after it disconnects). Click "Stop streaming" on the Live monitoring page or wait for the export to finish, then retry.

### Quality flags {#quality}

The Quality column sums up each recording's checks (for XHE projects, see [finalization checks after recording](monitor-record.md#record-stop)):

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

1. **Precheck**: on success it says the export can go ahead; otherwise fix the listed blockers and click "Export again".
2. **Pick recordings**: tick recordings (the header checkbox selects all) to enable download, upload, archive and delete.
3. **Pick the destination**: "Download to device" or "Upload to remote".
4. **Pick the format**: XHE projects use original XHE; for LeRobot or Training MCAP, select V1 when creating the project. MCAP file names follow the format.
5. **Start**: click "Download …" or "Upload …". Progress runs precheck → transcode → build → pack / upload → done, and continues if you close the dialog.
6. **Encrypted recordings**: not included in exports; the precheck reports how many were excluded; see [Encrypted recordings](#encrypted).
7. **Export notice**: episodes that started with a hand outside the [starting range](monitor-record.md#initial-pose) are listed under "N recordings start with a hand outside the configured range"; the export still completes.

### Download to device {#download}

The browser downloads a ZIP. For XHE projects, select recordings by task or from earlier projects; the ZIP holds the original `.xhe.mcap` files. The name is `<episode ID>.g1.xhe.mcap` on the device, in downloads and in uploads, with identical content.

Tick "Delete data from the backpack after the download completes" to free space, and pick one "What to delete" option:

- **Recordings and export package** (default): delete the original files and this package.
- **Recordings only**: keep the package for later downloads.

Files are deleted only after the package has fully downloaded. Deletion works like [archiving](#archive).

### Upload to remote {#upload}

Pick an [upload backend](system.md#upload) (or "+ New upload backend…"), and optionally tick "Automatically archive after upload (delete local source files; keep metadata only)". With no backend configured, the upload uses the global credentials saved on the device.

- **What is uploaded**: XHE projects upload one `<episode ID>.g1.xhe.mcap` per recording (the same name as on the device; uploads before 0.6.0 used `<episode ID>.xhe.mcap`); V1 projects upload a LeRobot dataset or one `.train.mcap` per recording, depending on the format.
- **Remote folders**: `project name / prefix-task name-date /`; the same day appends to the same folder. Tencent Cloud COS can prefix a path inside the bucket; "Separate directory per device" adds a factory SN level after the project name. Tasks with earlier upload records keep their original folder.
- **Confirm the file list**: after packing, check the file count, total size and list in "Confirm files to upload", then click "Confirm upload".
- **Progress**: shows the current group and file number, bytes sent, speed, the current group's time remaining and retry attempts. Failures retry automatically and S3 transfers resume; a failed upload leaves a remote LeRobot dataset at the previous complete batch. XHE uploads are recorded one by one: each recording is marked once the remote confirms it, and a later upload after a cancel or drop sends only the rest ("k uploaded and recorded; the remaining m continue on the next upload").
- **Appending to the same dataset**: the video codec must match the remote data.

| Backend | Formats |
|---|---|
| ModelScope | LeRobot dataset, MCAP; creates the repo `account/project name` automatically, private (recommended) or public |
| S3 object storage | LeRobot dataset, MCAP |
| Tencent Cloud COS | LeRobot dataset, MCAP |
| FTP / FTPS, NFS network storage | LeRobot dataset, MCAP |
| STS | MCAP only |

"MCAP" means the raw `.xhe.mcap` for XHE projects (their only upload format) and `.train.mcap` for V1 projects.

**Publishing to ModelScope** means uploading with the ModelScope backend. Private or public applies only when the repo is first created; a public repo can only be withdrawn in the ModelScope web console.

## Export formats {#formats}

V1 projects export LeRobot or Training MCAP. XHE projects write `.xhe.mcap` (XHE 0.3) directly and do not generate `.train.mcap` by default.

- Native rates and all readings are kept (tactile 60fps; gripper IMU 200Hz), recorded by actual arrival time.
- Includes camera imaging settings (such as exposure and white balance), device-to-host clock mappings, device and version information, and camera intrinsics.
- Opens directly in Foxglove; readers must support 0.3. Older recordings can still be played back and exported.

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
- **Tracker confidence `observation.tracker_confidence`**: 2 values per frame (`left_tracker.confidence`, `right_tracker.confidence`) from the tracker sample used for that frame's pose; not part of state or action. The export drops no trajectories; masking unreliable frames is up to training.

    | Value | Meaning |
    |---|---|
    | 0 | In the headset's view and still; position reliable |
    | 1 | Tracking normally |
    | 2 | Out of the headset's view: orientation only, no position; the TCP pose for this frame is unreliable |
    | 3, 4 | The device reports a tracking fault |
    | `-1` | Unknown: the headset app did not report confidence during recording |

- **Do not mix with exports from 0.4.3 or earlier**: the pose origin and left-hand TCP convention changed; use the two fields above to tell them apart.

### MCAP {#mcap}

For V1 projects, choose "V1 training MCAP" (or make it the default when creating the project). Each recording becomes one `<episode ID>.train.mcap`, aligned to the training timeline referenced to the left wrist camera. It carries the same data as the [LeRobot dataset](#lerobot) and opens in Foxglove.

#### Timeline {#mcap-timeline}

- **Training grid**: the real time of every left wrist fisheye frame (nominally 30fps, not strictly evenly spaced), limited to the span all streams cover, with the first frame dropped.
- **Training rows and images**: one per grid point; `log_time` and `publish_time` both equal the grid time.
- **Sensors**: gripper encoders, IMU, headset and tracker poses and so on keep native rates and original timestamps.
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

- `<codec>` is `h264`, `h265` or `mjpeg`, set by the project's export video codec; no re-encoding.
- Camera counts match LeRobot (6 / 8 / 7).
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
| Rate | Native device rates: visuotactile 60fps, wrist fisheye 30fps, gripper opening 100Hz, IMU 200Hz | Images and state / action aligned to left wrist fisheye frame times (nominally 30fps); sensors keep native rates |
| Images | Raw frames, not rectified | Rectified per the project settings |

#### ZIP layout {#mcap-zip}

The ZIP is uncompressed, with paths `<project name>/<prefix>-<task name>-<YYMMDD>/<episode ID>.train.mcap`. Prefix: `taccap-g1` for Dual gripper, `xtac-umi-g1` for headset modes. The date is the recording start date in Beijing time; a task spanning several days uses several folders.

## Downloading raw recordings {#raw-mcap}

Original XHE files come from [task export](#export); see [XHE data format](xhe-format.md). The steps below download individual legacy V1 source recordings for technical support or data analysis.

1. Enable engineering mode with guidance from technical support.
2. On the Project page, click "Export raw MCAP" on the recording; the browser downloads its `.mcap` file (desktop or mobile).

- Only recordings that are ready, or uploaded with the local source retained; download before [archiving](#archive).
- The download is the original file on the device, with no transcoding, rectification or 30Hz resampling.

## Encrypted recordings {#encrypted}

On devices with [recording encryption](system.md#encryption) on, each recording is stored as the encrypted file `<episode ID>.g1.xhe.mcap.encrypt` and the device-signed manifest `<episode ID>.manifest.json` (recordings made by earlier versions are `<episode ID>.xhe.encrypt.mcap`; they are handled as they are, without renaming). The device does not decrypt; files can only be taken off as stored:

| Action | Notes |
|---|---|
| Download encrypted | The "Download encrypted" button on the recording row downloads a ZIP (`<episode ID>-encrypted.zip`) with the encrypted file and manifest |
| Packaged download | In task export, tick one or more recordings and choose "Download to device" to download one ZIP (`<task ID>-encrypted.zip`); inside, encrypted files and manifests sit under `<project name>/<task name>/`; downloaded recordings are skipped by default. Recordings count as downloaded when the whole package has been sent; an interrupted download can be retried |
| Upload encrypted | In task export, tick recordings and choose "Upload to remote" with an upload configuration (must support encrypted files; STS does not); click "Prepare upload" to check folder, files, size and archive options, then confirm. Already uploaded ones are skipped |
| Auto-upload when wired | With an upload configuration bound to the project and "Auto-upload when wired" on at both project and device level, connecting Ethernet uploads every pending encrypted file and manifest automatically without confirmation; not started during recording, and aborted if recording starts |
| Copy to TF card | Copied automatically when the project has "Copy to TF card after recording" on; see [TF card](system.md#tf-card) |

- No playback, and no LeRobot or MCAP export; task exports include only unencrypted recordings and the precheck reports how many encrypted recordings were excluded.
- There is no per-row upload button; download one by one or as a package.
- Hand the encrypted file and manifest to the platform together for decryption; without the manifest, a recording's origin cannot be confirmed.
- Archiving and deleting remove the manifest together with the encrypted file.
- The History page marks encrypted projects and tasks with a lock; use an encrypted project for encrypted recordings (fixed at project creation by the device's encryption state, see [Recording encryption](system.md#encryption)).

### Decrypting encrypted recordings {#decrypt}

The platform's offline decryptor (Windows / Linux desktop program, `taccap-decryptor`) decrypts encrypted recordings; get it from [technical support](../common/reference.md#support):

1. Prepare the platform private key (PKCS#8 PEM, no passphrase), an optional device public key folder (the `device-keys/` collected at provisioning) and an output folder.
2. Choose the data: a ZIP exported from the device, a folder of recordings, or a single `.encrypt` file; click "Scan" to see which recordings will be decrypted, skipped or cannot be handled, with the reason.
3. Click "Start decrypting". Results go to `<output>/<original relative folder>/<episode ID>.g1.xhe.mcap`, and a `decrypt-report.csv` is written.

With a device public key folder, each recording is verified: the manifest is signed by a registered device, the signature is valid, the hardware serial number matches the registration, and the encrypted file size and SHA-256 match the manifest; if any check fails the recording is not decrypted. Without the folder only the block-by-block integrity of the encrypted file is checked and results are marked "unverified origin", for data whose origin is already known.

## Archive {#archive}

Archiving **deletes the raw files on the device and keeps only the record**; archived recordings can no longer be played back, re-exported or downloaded as raw MCAP.

Tick recordings in the export dialog and click Archive, or tick "Automatically archive after upload (delete local source files; keep metadata only)" when uploading. Recordings never uploaded or downloaded need an extra confirmation.

## Delete {#delete}

Deletion cannot be undone and removes the record too; remote copies are unaffected.

- **One recording**: click Delete on its row.
- **Several**: tick them in the export dialog and click "Delete permanently".
- **A whole project or task**: "Delete permanently" in its Edit menu; type the name to confirm.
