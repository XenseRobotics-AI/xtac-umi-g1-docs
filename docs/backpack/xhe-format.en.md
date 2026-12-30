# XHE data format {#xhe}

XHE (Xense Human-Experience) is the default recording format from Collector 0.5.0: each recording is one `.xhe.mcap` file holding only the raw layer (raw device data, no alignment, nothing derived). This page defines the raw layer for XTac UMI G1 (the UMI grippers) per XHE spec 0.3, as written by Collector 0.6.0. For how it differs from V1 export formats, see [Projects, playback and export](projects-export.md).

- **Getting the files**: download a ZIP or upload to a remote backend from [task export](projects-export.md#export).
- **Scope**: TCP pose, gripper opening, 30Hz alignment and other derived values are not in the file; compute them as in [Common conversions](#derive).

## File conventions {#file}

| Item | Convention |
|---|---|
| One file per episode | one recording (start to stop) is one MCAP; export and upload deliver the original file |
| File name | `<episode ID>.g1.xhe.mcap` on the device, in downloads and in uploads (uploads before 0.6.0 used `<episode ID>.xhe.mcap`). For encrypted recordings see [below](#encrypted) |
| Raw data only | recorded as the device reports it. The only transform is remapping the headset SDK axes to `world`; no TCP pose, no opening, no alignment |
| Native rates | cameras 30fps (60fps optional in XHE), visuotactile 60fps, gripper encoder 100Hz, gripper IMU 200Hz (gripper firmware 1.3.3; from gripper firmware 1.3.4 the chip FIFO is recorded natively, default 1125Hz, see [Gripper IMU](#imu-gripper)), headset and tracker velocity/acceleration 200Hz (native headset app 5.1 writes every reading as its own message; older headset apps write one per pose frame), poses at the headset's report rate (100Hz with the native headset app); one message per sample, nothing dropped, filled in or resampled; video channel metadata `time_mapping: native` |
| Message encoding | protobuf throughout, one type per topic. [Foxglove standard types](https://docs.foxglove.dev/docs/visualization/message-schemas/introduction) where available, `xhe.*` otherwise (see [Message definitions](#messages)); message definitions are stored in the MCAP schema records |
| Video | H.264 or H.265, bitstream as produced, one frame per message, no B-frames; each stream starts with a keyframe (IDR) with parameter sets, then one every fixed number of frames, at most 2 seconds apart. The collector encodes wrist and visuotactile streams to H.264 with keyframes 2 seconds apart (every 60 frames at 30fps, every 120 frames for 60fps visuotactile). Headset cameras may be encoded by the headset itself (H.264 or H.265, per the project's "Headset video codec"; written as produced); such a stream carries `encoded_by` in `xhe.capture.streams`, and its channel metadata `codec` is the actual codec. Headset image sizes follow the project: stereo 1280×960 per eye (XHE also 1920×1440, 2560×1920, 3248×2464), right eye only 1920×1440 (XHE also 2560×1920, 3248×2464), at 30 or 60fps (XHE; 3248×2464 only at 30fps) |
| Compression | the file is not compressed |
| Layer | every channel's metadata carries `layer`; all are `raw` in an XHE recording |
| Missing values | fields the device did not report are left unset (proto3 `optional`; check presence when reading); a missing sample has no message. No 0, -1 or NaN placeholders |

### Encrypted recordings {#encrypted}

On devices with [recording encryption](system.md#encryption) on, the XHE file is encrypted in chunks (AES-256-GCM) before it is written to disk; no plaintext is kept on the device:

| File | Content |
|---|---|
| `<episode ID>.g1.xhe.mcap.encrypt` | Encrypted file; decrypts to the XHE file defined on this page (recordings made by 0.6.0-rc.3 and earlier are `<episode ID>.xhe.encrypt.mcap`, still supported) |
| `<episode ID>.manifest.json` | Device-signed manifest, used by the platform to verify origin and integrity |

Both files must go to the platform together; decrypt with the offline decryptor, see [Decrypting encrypted recordings](projects-export.md#decrypt).

<!-- TODO: the keyframe interval of headset-encoded streams is set by the headset's encoder and has not been measured; confirm it on a headset H.264/H.265 recording and add it to the "Video" row. -->

## Profiles {#profile}

The `profile` in the `xhe.schema` metadata record names the devices used and determines the required topics; the same record has `version` `0.3` and `product` `xtac-umi-g1`. XTac UMI G1 is always soft-synchronized (`soft`).

| Console capture mode | `profile` | Contents |
|---|---|---|
| Dual gripper | `umi` | 2 grippers, each with 1 wrist fisheye + 2 visuotactile sensors + encoder + IMU; trackers located by the headset, no headset cameras recorded, headset pose optional |
| Dual gripper + stereo headset | `umi.pico-stereo` | `umi` + headset stereo cameras (1280×960 per eye, XHE also 1920×1440, 2560×1920 or 3248×2464) + headset pose |
| Dual gripper + headset right eye | `umi.pico-mono` | `umi` + headset right camera (1920×1440, XHE also 2560×1920 or 3248×2464) + headset pose |

## Topics {#topics}

Topics are named `/<modality>/<position>/<part>/<stream>`. `{left,right}` means one topic per side; "—" means the profile does not carry the topic. Required topics total 29 (`umi`), 38 (`umi.pico-stereo`) and 35 (`umi.pico-mono`), counting each stream's `…/calibration`, `…/frame_info` and `<topic>/sample_info`.

**Cameras and visuotactile sensors**

| Topic | Message type | `umi` | `pico-stereo` | `pico-mono` | Rate | Description |
|---|---|---|---|---|---|---|
| `/camera/{left,right}/wrist/video` | `foxglove.CompressedVideo` | Required | Required | Required | 30fps | wrist fisheye, unrectified; 640×480 or 1920×1080 as set in the project |
| `/camera/head/{left,right}/video` | `foxglove.CompressedVideo` | — | Required | — | 30 or 60fps | headset stereo fisheye, 1280×960 per eye (XHE also 1920×1440, 2560×1920, 3248×2464) |
| `/camera/head/video` | `foxglove.CompressedVideo` | — | — | Required | 30 or 60fps | headset right fisheye, 1920×1440 (XHE also 2560×1920, 3248×2464) |
| `…/calibration` for every camera | `foxglove.CameraCalibration` | Required | Required | Required | 1 per episode | intrinsics, see [Camera intrinsics](#calibration) |
| `…/frame_info` for every camera | `xhe.FrameInfo` | Required | Required | Required | one per video frame | per-frame info, see [Per-frame info](#timing) |
| `/tactile/{left,right}/{finger_left,finger_right}/video` | `foxglove.CompressedVideo` | Required | Required | Required | 60fps | visuotactile image, rectified and color-corrected by the collector, 700×400 by default; no intrinsics |
| `…/frame_info` for every visuotactile stream | `xhe.FrameInfo` | Required | Required | Required | 60fps | per-frame info, one per image |

**Poses and motion**

| Topic | Message type | `umi` | `pico-stereo` | `pico-mono` | Rate | Description |
|---|---|---|---|---|---|---|
| `/pose/{left,right}/tracker` | `foxglove.PoseInFrame` | Required | Required | Required | native | pose of the tracker body on the gripper, parent `world`, child `{left,right}_tracker`; not the TCP |
| `/pose/{left,right}/tracker/tracking` | `xhe.TrackingState` | Required | Required | Required | as the pose | tracking state of each pose sample; tracker confidence 0–4 is in `device_confidence` |
| `/pose/head` | `foxglove.PoseInFrame` | Optional | Required | Required | native | headset pose, parent `world`, child `head`; written under `umi` too when the headset reports it |
| `/pose/head/tracking` | `xhe.TrackingState` | Optional | Required | Required | as the pose | tracking state of the headset pose |
| `/velocity/{left,right}/tracker` | `xhe.Twist` | Optional | Optional | Optional | native | tracker linear and angular velocity, the headset SDK values remapped to `world` |
| `/velocity/head` | `xhe.Twist` | Optional | Optional | Optional | native | headset velocity |
| `/acceleration/{left,right}/tracker` | `xhe.Accel` | Optional | Optional | Optional | native | tracker linear and angular acceleration, the headset SDK values remapped to `world` |
| `/acceleration/head` | `xhe.Accel` | Optional | Optional | Optional | native | headset acceleration |
| `/tf_static` | `foxglove.FrameTransforms` | Required | Required | Required | 1 per episode | all fixed extrinsics, see [Static transforms](#tf) |

Velocities and accelerations are written as the headset SDK reports them: unreported components are left unset (an all-zero vector counts as unreported, never zero-filled); a sample with neither component has no message, and the device's `unavailable` lists the quantity (`velocity.linear`, `velocity.angular`, `acceleration.linear`, `acceleration.angular`). A headset app without SDK motion data produces none of these topics.

**Grippers**

| Topic | Message type | `umi` | `pico-stereo` | `pico-mono` | Rate | Description |
|---|---|---|---|---|---|---|
| `/gripper/{left,right}/state` | `foxglove.JointStates` | Required | Required | Required | 100Hz | encoder reading: one joint `{left,right}_gripper`, `position` (rad) and `velocity` (rad/s) as measured |
| `/imu/{left,right}/gripper` | `xhe.Imu` | Required | Required | Required | 200Hz or native 1125Hz | gripper IMU, `frame_id = {left,right}_gripper_imu`; nominal rate in channel metadata `rate_hz`, see [Gripper IMU](#imu-gripper) |

### Gripper IMU {#imu-gripper}

The gripper IMU runs in one of two modes depending on gripper firmware capability; both write `/imu/{left,right}/gripper` (`xhe.Imu`, `frame_id = {left,right}_gripper_imu`):

| | Fixed rate (gripper firmware 1.3.3) | Native (gripper firmware 1.3.4 onwards) |
|---|---|---|
| Samples | firmware picks 200Hz worth from the 1125Hz chip FIFO | every FIFO record is reported once |
| Rate | 200Hz | 1125Hz / divider (1–11, default 1, i.e. 1125Hz); channel metadata `rate_hz` is nominal, each sample's time is authoritative |
| Low-pass | about 197 / 246Hz (gyro / accel) | same at divider 1; narrower at larger dividers |
| Lost samples | not counted | counted in `quality.imu_lost_samples` / `quality.encoder_lost_samples`, see below |

- **When enabled**: decided by the firmware's capability reply, not the version number; older firmware stays at 200Hz. The collector reopens the stream on errors and falls back to 200Hz if that stays unstable.
- **Sample count**: in native mode each gripper IMU yields about 1125 samples per second (about 5.6 times as many); `quality.imu_lost_samples` is the estimated number lost from gaps in capture time, shown on the History page as "Gripper IMU lost N samples". It is a warning, not a failed recording.
- **Axes**: from gripper firmware **1.3.4.6 the IMU axes changed**; the collector writes readings as reported, without conversion. Convert an old-firmware reading `(x, y, z)` to the new axes as `(−z, −x, y)`; tell old and new recordings apart by the gripper firmware version in the device information. Flash both grippers with the same firmware.
- **Mount**: only with gripper firmware 1.3.4.6 or later and an IMU stream on that side does `/tf_static` include `{side}_tcp → {side}_gripper → {side}_gripper_imu` (URDF design values, not per-unit calibration); earlier firmware reports the chip's own axes, for which the transform would be wrong, so it is omitted. See [Static transforms](#tf).
- **Calibration metadata**: when the gripper firmware supports it, the channel metadata key `calibration` records the gripper IMU calibration at recording start (read once when the gripper connects, before streaming begins, and frozen when recording starts). Gripper firmware 1.3.3 and earlier do not support it, so the key is not written and recording is unchanged; a failed read only warns and does not affect connecting or recording. The JSON structure is below.

The `calibration` JSON:

| Key | Description |
|---|---|
| `revision` | revision number of the stored calibration; **0 does not mean uncalibrated** — check `offset.valid` for a user calibration |
| `offset` | `{gyro, accel, valid}`: `gyro` and `accel` are the zero offsets (chip axes); `valid` means a stored user offset calibration is active, otherwise only the chip's factory calibration applies |
| `mag` | `{hard_iron, soft_iron}`: hard-iron and soft-iron compensation (device axes); written only when a magnetometer calibration is valid |
| `model` | `{flags, bias, slope, temperature, matrix}`: residual compensation model (device axes, SI); `flags` lists the modelled terms (`accel`, `gyro`, `temperature`), and a `temperature` term adds `slope` and the temperature range `temperature: [low, high]`; omitted when there is no residual term |

- **What is already applied**: offset and magnetometer compensation are already applied to the samples, so do not apply them again; the residual compensation (`model`) is **not** applied to the samples.
- **Recalibration**: after recalibrating, reconnect the gripper to read the new values.

**Sample companion topics**: every raw sensor topic has a `<topic>/sample_info` (`xhe.SampleInfo`), one message per original message with the same timestamp, carrying the clock, counter and status bits the device reported for that sample.

| Topic | Message type | `umi` | `pico-stereo` | `pico-mono` |
|---|---|---|---|---|
| `/gripper/{left,right}/state/sample_info`, `/imu/{left,right}/gripper/sample_info` | `xhe.SampleInfo` | Required | Required | Required |
| `/pose/{left,right}/tracker/sample_info` | `xhe.SampleInfo` | Required | Required | Required |
| `/velocity/{left,right}/tracker/sample_info`, `/acceleration/{left,right}/tracker/sample_info` | `xhe.SampleInfo` | Optional | Optional | Optional |
| `/pose/head/sample_info` | `xhe.SampleInfo` | Optional | Required | Required |
| `/velocity/head/sample_info`, `/acceleration/head/sample_info` | `xhe.SampleInfo` | Optional | Optional | Optional |

**Headset microphone**

| Topic | Message type | `umi` | `pico-stereo` | `pico-mono` | Rate | Description |
|---|---|---|---|---|---|---|
| `/audio/head` | `foxglove.RawAudio` (four microphones) or `foxglove.CompressedAudio` (older headset apps) | Optional | Optional | Optional | 1 per block (20ms) | headset microphone, written as received, not decoded; timestamp is the time of the block's first sample. The two types never appear in one recording |
| `/audio/head/sample_info` | `xhe.SampleInfo` | Optional | Optional | Optional | same | headset clock time, first sample index, receive time and time source |

- **When present**: written for XHE recordings when the headset app supports audio; absent with older headset apps or when audio start is refused (for example, no microphone permission), with the reason in `audio` of `xhe.capture`.
- **Four microphones** (native headset app 5.1): the headset records each of the four microphones (`UNPROCESSED`) as raw sound, 48kHz, 16 bit, 4-channel interleaved PCM per 20ms block (`format = pcm-s16`), in `foxglove.RawAudio` with `number_of_channels = 4`. Which channel maps to which microphone on the headset is undefined; there is no automatic gain, so voices are quieter than mono; about 23 MB more per minute. Handle the two message types separately when reading.
- **Mono Opus** (older headset apps, or when the four channels cannot be opened): Opus packets are written as received in `foxglove.CompressedAudio` (`format = opus`), 48kHz mono, 960 samples per packet (20ms), 32kbps.
- A recording never mixes the two message types.
- **Stream parameters**: in channel metadata: `sample_rate`, `channels`, `frame_samples`, `bitrate` (Opus only), `input`; for the four-channel PCM, `channels = 4`, `frame_samples = 960`.
- **Timing**: the headset monotonic clock is mapped to the host time axis by the same two-way conversion as the headset cameras (`time_source = device_two_way`); when the mapping is unavailable, the receive time is used (`receive`).

**Other optional topics**

| Topic | Message type | Rate | Description |
|---|---|---|---|
| `/devices/status` | `xhe.DeviceStatus` | on change | connection and battery of each device |
| `/events/operator` | `xhe.Event` | sparse | operator marks: a single click on the right gripper's button while recording writes two events at the same time, `kind` `operator_tag` and `subtask_start` |
| `/time/mapping/<domain>` | `xhe.ClockMapping` | sparse | the device-clock to host-time mapping the collector applied, one at record start and one whenever it changes; `<domain>` is `mcu_left`, `mcu_right` (gripper MCUs) and `pico` (the headset; `pico_wall` with older headset apps) |

### Camera intrinsics {#calibration}

- **Wrist**: `fisheye62` (Foxglove's fisheye model, `D` = k1, k2, k3, k4, p1, p2). The gripper firmware's OpenCV fisheye calibration k1–k4 is written unchanged with p1 = p2 = 0; the lens model is the same. The image stays unrectified.
    - The calibration stored in the gripper for the capture resolution is used (640×480 and 1920×1080 are stored separately and never converted). Without one for that resolution, that side has no `…/calibration`, and `xhe.devices` records `unavailable: calibration.<capture size>`.
    - The channel metadata `source` says whether the intrinsics are a per-unit calibration (`per_unit`) or the model default (`model_default`).
    - A calibration that is not a 4-term fisheye, or an already rectified image, also gets no intrinsics, with the reason in `unavailable`.
- **Headset**: `kannala_brandt` (OpenCV fisheye: fx, fy, cx, cy, k1–k4).
    - The headset reports PICO's equiDis62 model; the collector least-squares refits k1–k4 to its radial curve over the image's field of view and drops the two tangential terms. The reported model, coefficients and fit error are kept in the channel metadata `reported_distortion_model`, `reported_distortion_coefficients` and `kannala_brandt_refit`; the vendor parameters are attached.
    - A reported model other than equiDis62 is written as reported.
    - The read order of the four pinhole values (`fx_fy_cx_cy` for fisheye images, `cx_cy_fx_fy` for undistorted images) is in `reported_intrinsics_order`.
- **Visuotactile**: the images are already rectified and have no `…/calibration`.

### Per-frame info {#timing}

`…/frame_info` matches the video frame for frame, one message per frame:

- **Wrist cameras and visuotactile sensors**: `frame_index` (source frame index, from 0), `capture_time` (UVC timestamp fitted onto the host time axis, equal to the image timestamp; unset when the fit fails), `receive_time` (host dequeue time), `device_time` (raw UVC timestamp), `time_source` (`device_pts` when fitted, `receive` when it falls back to the buffer time). With a fixed manual exposure at record start (V4L2 `exposure_auto` = manual), every frame also carries that setting as `exposure_us`; otherwise UVC cameras report no per-frame exposure, so it is not written and the device's `unavailable` lists `exposure`.
- **Headset cameras**: `frame_index`, `receive_time`, `device_time` (the capture time the headset reported), `time_source` (`device_two_way` or `receive`). When the capture time is mapped to the host through the two-way clock sync, `capture_time` is also written (equal to the image timestamp); if the sync failed at record start and the episode falls back to receive time, there is no `capture_time`. Headset cameras have no per-frame exposure.

The exposure point the timestamps refer to is in the channel metadata `exposure_reference`; for UMI it is always `midpoint`.

## Frames and static transforms {#frames}

| Frame | Meaning |
|---|---|
| `world` | each recording's own world frame, Z up, right-handed; the headset resets it by gravity at the frame where recording starts (see [Coordinate frames](../common/coordinates.md#world)). Different recordings' `world` frames are not guaranteed to match |
| `head` | child frame of the headset pose; origin and axes in [Local frames](../common/coordinates.md#local) |
| `{left,right}_tracker` | body frame of the tracker on the gripper |
| `{left,right}_tcp` | gripper tool center point (TCP) |
| `{left,right}_gripper_imu` | gripper IMU sensor frame, axes as the sensor reports them |
| `<camera>_optical` | camera optical frame: X right, Y down, Z forward; `<camera>` is the topic's position and part joined by `_`, such as `left_wrist_optical`, `left_finger_left_optical`, `head_left_optical`, `head_optical` |

<span id="tf"></span>
`/tf_static` carries one message at the start of the recording with these transforms (`T_parent_child`, meters, quaternion x, y, z, w):

| Parent → child | `umi` | `pico-stereo` | `pico-mono` | Source |
|---|---|---|---|---|
| `{left,right}_tracker` → `{left,right}_tcp` | Required | Required | Required | each gripper's tracker-to-TCP extrinsic, as at recording start |
| `{left,right}_tcp` → `{left,right}_wrist_optical` | Required | Required | Required | gripper model design values (not per-unit calibration), origin at the outer apex of the lens window (the camera viewpoint), matching `*_camera_optical_link` in [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) v0.4.2 (see [Gripper models](../common/coordinates.md#gripper-model)) |
| `{left,right}_tcp` → `{left,right}_gripper` → `{left,right}_gripper_imu` | Optional | Optional | Optional | gripper URDF design values; written only with gripper firmware 1.3.4.6 or later and an IMU stream on that side, see [Gripper IMU](#imu-gripper) |
| `head` → `head_{left,right}_optical` | — | Required | — | camera extrinsics reported by the headset, converted into `head` |
| `head` → `head_optical` | — | — | Required | as above |

!!! note "Recordings before 0.6.0-rc.6"
    In 0.6.0-rc.6 `{left,right}_tcp → {left,right}_wrist_optical` changed to the v0.4.1 values above: the origin moved from 14.0 cm behind TCP to 11.7 cm, with the orientation and height unchanged. Recordings from 0.6.0-rc.5 or earlier hold the camera position **2.3 cm** further back than new ones, and old recordings are not rewritten. When using them with old recordings, replace the translation `(−0.1396717, 0, 0.059425)` m with `(−0.1167217, 0, 0.059425)` m; for old recordings left as they are, the file's `/tf_static` is authoritative.

## Message definitions {#messages}

**Foxglove standard types**: `CompressedVideo`, `CameraCalibration`, `PoseInFrame`, `FrameTransforms`, `JointStates`; fields in the [Foxglove documentation](https://docs.foxglove.dev/docs/visualization/message-schemas/introduction).

**`xhe.*` custom types** (`optional` fields may be unset; check presence when reading):

`xhe.FrameInfo`: per-frame info of one camera or visuotactile stream, one per image message.

| No. | Field | Type | Description |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | equals the image's timestamp |
| 2 | `frame_index` | optional uint64 | 0-based index of the source frame in this stream's raw recording |
| 3 | `capture_time` | optional Timestamp | source frame capture time (host time axis), equal to `timestamp`; unset when it cannot be mapped |
| 4 | `receive_time` | optional Timestamp | time the host received (dequeued) the source frame |
| 5 | `device_time` | optional uint64 | raw device clock (UVC PTS, or the capture time the headset reported); clock and unit in channel metadata `device_clock` |
| 6 | `repeated` | optional bool | this image repeats the previous image's source frame (re-timed channels only; not written by UMI) |
| 7 | `trigger_index` | optional uint64 | index of the hardware sync pulse that triggered the exposure; UMI has no hardware trigger, not written |
| 8 | `exposure_us` | optional uint32 | exposure time as the device reported it; written only for a fixed manual exposure |
| 9 | `time_source` | optional string | time source: `device_pts`, `device_two_way`, `receive` and so on |

`xhe.SampleInfo`: what the device reported about one sample, for timing provenance, one per message on `<topic>/sample_info`.

| No. | Field | Type | Description |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | equals the paired message's timestamp |
| 2 | `receive_time` | optional Timestamp | when the read returned and the sample was completely in the host process |
| 3 | `device_time` | optional uint64 | raw device clock; clock and unit in channel metadata `device_clock` |
| 4 | `sequence` | optional uint64 | device sample counter (gripper encoder and IMU) |
| 5 | `flags` | optional uint32 | device-reported status bits (encoder status word, IMU valid bits); meaning in channel metadata `flags` |
| 6 | `query_begin_time` | optional uint64 | start of the query window of a query-type device (PICO SDK); clock in channel metadata `query_clock` |
| 7 | `query_end_time` | optional uint64 | end of the query window |
| 8 | `time_source` | optional string | as in `FrameInfo`; for example `device_two_way` for a gripper on the two-way sync, `device_one_way` for the one-way mapping |

`xhe.TrackingState`: tracking state of one tracked body, one per pose message.

| No. | Field | Type | Description |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | equals the pose's timestamp |
| 2 | `child_frame_id` | string | the tracked body |
| 3 | `state` | optional State | `TRACKING` (1, pose valid), `LIMITED` (2, degraded), `LOST` (3), `INITIALIZING` (4); mapped from the tracker's device codes with channel metadata `state_map`; not written for the headset pose |
| 4 | `valid` | optional bool | reserved, not written yet |
| 5 | `quality` | optional double | reserved, not written yet |
| 6 | `device_status` | optional int32 | device-native status code (headset pose) |
| 7 | `device_confidence` | optional int32 | device-native confidence code (PICO tracker 0–4) |

`xhe.Imu`: inertial measurement in the sensor frame `frame_id`; field names follow ROS `sensor_msgs/Imu`.

| No. | Field | Type | Description |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | sample time |
| 2 | `frame_id` | string | sensor frame |
| 3 | `linear_acceleration` | optional Vector3 | m/s² |
| 4 | `angular_velocity` | optional Vector3 | rad/s |
| 5 | `magnetic_field` | optional Vector3 | T |
| 6 | `temperature` | optional double | °C |
| 7 | `linear_acceleration_raw` | optional Vector3i | raw device counts |
| 8 | `angular_velocity_raw` | optional Vector3i | as above |
| 9 | `magnetic_field_raw` | optional Vector3i | as above |
| 10 | `temperature_raw` | optional sint32 | as above |

Count-to-unit factors are in the channel metadata (`accel_scale`, `gyro_scale` and so on): physical value = raw count × factor.

`xhe.Twist` / `xhe.Accel`: velocity / acceleration of the body `child_frame_id`, expressed in `frame_id` (`frame_id = world` gives world-frame values).

| No. | Field | Type | Description |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | sample time |
| 2 | `frame_id` | string | frame the values are expressed in |
| 3 | `child_frame_id` | string | the moving body |
| 4 | `linear` | optional Vector3 | Twist: m/s; Accel: m/s² |
| 5 | `angular` | optional Vector3 | Twist: rad/s; Accel: rad/s² |

`xhe.Event`: a discrete event.

| No. | Field | Type | Description |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | event time (button press) |
| 2 | `kind` | string | `operator_tag`, `subtask_start` |
| 3 | `source` | optional string | source, such as `right_gripper` |
| 4 | `label` | optional string | label: `tag`, or `Subtask N` |
| 5 | `metadata` | repeated KeyValuePair | everything else (`subtask_id`, `sequence`, `side`, `key_id` and so on), all values as strings |

`xhe.DeviceStatus`: slow-changing state of one device, written on change.

| No. | Field | Type | Description |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | time of the change |
| 2 | `device_id` | string | the device in `xhe.devices` |
| 3 | `connected` | optional bool | connected or not |
| 4 | `battery_level` | optional int32 | device-native battery level |

`xhe.ClockMapping`: the device-clock to host-time mapping the collector applied.

| No. | Field | Type | Description |
|---|---|---|---|
| 1 | `timestamp` | Timestamp | host time from which this mapping applies |
| 2 | `method` | string | method: `two_way_min_rtt` (gripper MCU), `two_way_rtt_gated` (PICO) |
| 3 | `offset_ns` | optional int64 | host time minus device time at the anchor |
| 4 | `drift_ppb` | optional int64 | device clock rate error, ppb |
| 5 | `reference_ns` | optional uint64 | device time (ns) that `offset_ns` and `drift_ppb` are anchored at |
| 6 | `rtt_ns` | optional uint64 | round trip of the sample the mapping rests on |
| 7 | `residual_ns` | optional int64 | fit residual or uncertainty; not written by UMI |
| 8 | `trigger_index_offset` | optional int64 | for hardware-trigger methods; not written by UMI |
| 9 | `trigger_reference` | optional string | for hardware-trigger methods; not written by UMI |
| 10 | `latency_compensation_ns` | optional int64 | fixed latency subtracted from a receive-time fit; not written by UMI |

The mapping is `host = reference_ns + offset_ns + (device − reference_ns) × (1 + drift_ppb / 1e9)`; without `drift_ppb`, `host = device + offset_ns`.

`xhe.Vector3i`: `x`, `y`, `z`, all sint32.

## Metadata records {#metadata}

MCAP metadata records hold strings only; structured values are JSON strings (marked "JSON" below). The collector writes five records:

`xhe.schema` (written at capture, never rewritten)

| Key | Required | Description |
|---|---|---|
| `version` | yes | spec version, `0.3` |
| `profile` | yes | `umi`, `umi.pico-stereo` or `umi.pico-mono`, see [Profiles](#profile) |
| `product` | yes | product name `xtac-umi-g1` |

`xhe.episode`

| Key | Required | Description |
|---|---|---|
| `episode_id` | yes | unique ID of this recording |
| `collector_device_id` | yes | the recording collection unit: the `device_id` of the `host` entry in `xhe.devices` (its burned-in product serial number) |
| `project_id`, `task_id` | yes | the project and task it belongs to |
| `started_at_ns`, `duration_ns` | yes | start time (Unix nanoseconds) and duration |
| `task_name`, `prompt` | no | task name and instruction, when set |

UMI does not write the spec's other optional keys (`operator_id`, `scene_id`, `success`, `primary_hand`, `quality_score`, `contact_frac_*` and so on).

`xhe.capture`

| Key | Required | Description |
|---|---|---|
| `capture_mode` | yes | capture mode |
| `sync_mode` | yes | `soft` for UMI: each stream is sampled on its own clock and matched by time; offsets are not corrected in the file |
| `streams` | yes | JSON: per video stream, `source_name` (the source channel at capture), `width`, `height`, `fps`, `codec` (`h264` / `h265`), `container` (`video`); a headset-encoded stream also has `encoded_by` |
| `settings_fingerprint` | yes | fingerprint of the capture settings |
| `host_clock` | yes | JSON: the host time axis of this file — `offset_ns` (wall-clock offset added to the monotonic clock, fixed for the recording), `measured_at_ns` (when it was measured), `wall_source` (where the wall clock came from, `ntp` or `rtc`), `ntp_synced` (whether it was NTP-synced at that moment, may be null); every host time in the file = monotonic clock + `offset_ns` |
| `settings` | no | JSON: the project capture settings the fingerprint is taken over, as applied |
| `skipped_checks` | no | JSON list: record-start checks the operator skipped (`pico_tracking_state`, `pico_initial_pose`); an empty list means all checks ran |
| `camera_controls` | no | JSON: every V4L2 control of the wrist cameras and visuotactile sensors, read back once the stream is running, keyed by video topic, `{api: "v4l2", controls: {<control name>: {value, unit?, label?, auto?, inactive?}}}`; they cannot change during recording, so this is episode-level. Headset cameras cannot be read back and have no entry |
| `audio` | no | JSON keyed by `/audio/head`; the value holds `source` (`pico_microphone`), `packets`, `lost_packets`, `samples`, `end_received`, `complete`, the headset-reported `device_samples`, `device_sent_packets`, `device_dropped_packets`, `device_error`, and `start_error` if audio failed to start; `complete` true means everything was received with no lost packets. The same structure is used for four-channel PCM; `samples` is the number of sample blocks expected |
| `headset_mount`, `export_quality` | no | headset mounting, export quality |

`xhe.devices`

| Key | Required | Description |
|---|---|---|
| `devices` | yes | JSON list, one entry per device taking part in the capture, as the device reported it at the start of the recording |

Fields of each entry: `device_id` (required, serial number; channel metadata `device_id` points here), `kind` (required: `host`, `gripper`, `tracker`, `headset`, `camera`, `tactile_sensor`), `position` (`left`, `right`, `head`, `left_wrist`, `left_finger_left` and so on), `model` (required), `serial_number` (required), `firmware` (required, JSON: name → version), `software` (JSON), `parent`, `vendor`, `identity` (JSON), `bus` (JSON), `unavailable` (required fields the device does not expose).

- **`model` is a model code, never the serial number**: the wrist fisheye is `IMX385` (named after the image sensor when the USB device is a Sunplus bridge with a serial starting `XC`), a visuotactile sensor is the model code its serial starts with (such as `GSPS01`), a gripper `xtac-umi-g1`, the headset `pico4u`, a tracker `left-tracker` / `right-tracker` from its serial number's parity, and the host the board model from the device tree (such as `Xense-3588Q`). Values that cannot be read go into `unavailable`, never as empty strings.
- **Every UMI recording lists**: 1 host, 2 grippers, 2 wrist cameras, 4 visuotactile sensors, 1 headset and 2 trackers.
- **Firmware**: host `system_image`, `bsp`; gripper `gripper` (such as `1.3.3.0`); cameras and visuotactile sensors `usb_release` (the USB descriptor's `bcdDevice`, 4 hex digits without `0x`, such as `0394`); headset `system`, `pui`; trackers have no firmware requirement and an empty `firmware`.
- **Software**: host `collector`, `collector_commit`, `taccap_core`, `os`, `kernel`, `rockchip_mpp`, `rga`; headset `capture_app`.
- **`unavailable`** may list: `model`, `serial_number`, `firmware.<name>`, `software.<name>`, `calibration.<reason>` (no intrinsics for this stream, such as `calibration.1920x1080`), `exposure` (the camera reports no per-frame exposure), `velocity.linear` and so on (motion the SDK does not report).

`xhe.calibration` (frozen at the start of the recording: the values the device used)

| Key | Required | Description |
|---|---|---|
| `grippers` | yes | JSON: one entry per side, `{side, gripper_open_rad, source}`; `gripper_open_rad` is the encoder travel from closed to fully open |
| `tracker_to_tcp` | no | JSON: one entry per side, `{side, tracker, translation, rotation, source, version}` , identical to the matching `/tf_static` transform (`translation` in meters, `rotation` x, y, z, w); `tracker` is that side's tracker `device_id` in `xhe.devices`, `version` the extrinsic format version. Read the value from `/tf_static` |

**Channel metadata** (string keys and values):

| Channels | Keys |
|---|---|
| All channels | `layer` (required) |
| Video (`CompressedVideo`) | `width`, `height`, `codec`, `nominal_fps`, `role`, `source_name`, `time_mapping`; visuotactile streams also `tactile_type` (`image`) |
| Camera and visuotactile `…/frame_info` | `device_id`, `device_clock`, `exposure_reference` (always `midpoint` for UMI), `capture_time_source`; `exposure_source` too for a fixed manual exposure |
| Camera intrinsics | `source`; headset cameras also `reported_intrinsics_order`, `reported_distortion_model`, `reported_distortion_coefficients`, `kannala_brandt_refit` |
| Raw sensor channels and their `…/sample_info` | `device_id` (required, points into `xhe.devices`), `device_clock`, `flags`, `query_clock` |
| IMU | `accel_scale`, `gyro_scale`, `mag_scale`, `temperature_scale`, `rate_hz`; gripper IMU also `calibration` (JSON, see [Gripper IMU](#imu-gripper)) |
| Poses | `source`, `primary`, `world_frame` (always `world`), `child_frame` |
| Velocities and accelerations | `source` |
| Tracking state | `state_map` (JSON: device code → `TrackingState.State`; trackers only) |
| `/devices/status` | `battery_scale` (JSON: tracker → battery full scale, 10) |
| `/tf_static` | `sources` (where each frame pair's extrinsic comes from) |

**Attachments**:

- `tactile/{left,right}/{finger_left,finger_right}/rectify.json`: rectification parameters the collector applied to the visuotactile image.
- `tactile/{left,right}/{finger_left,finger_right}/color_grid.json`: the color-correction grid of the same stream.
- `calibration/headset_camera_parameters.json`: the camera parameters the headset app reported, unchanged (intrinsics, extrinsics, distortion, raw keys), when available; the `…/calibration` topics are their structured copy.

## Time and units {#conventions}

| Item | Convention |
|---|---|
| Timestamps | `log_time` = the message's `timestamp` = event time (host time axis, Unix nanoseconds); `publish_time` = when the message was written into the recording (kept from the native recording when converted from it); device clocks and receive times are in `…/frame_info` and `…/sample_info` |
| Three times | the event time is the sample time or exposure midpoint; `receive_time` is when the content was completely in the host process; the write time is `publish_time`. Normally `log_time` ≤ `receive_time` ≤ `publish_time` |
| Units | m, rad, N, Nm, ns; except fields whose name carries a unit suffix (`_us`, `_mm` and so on) |
| Quaternions | x, y, z, w |
| Transforms | `T_parent_child` = the child frame's pose in the parent frame, p_parent = T · p_child; chained as `T_world_left_tcp = T_world_left_tracker · T_left_tracker_left_tcp` |
| Device IDs | the host's burned-in product serial number (such as `TCGU01A44A0053B`); every other device by its own serial number |

## Collector 0.6.0 versus spec 0.3 {#collector-060}

<span id="collector-054"></span>

- **Headset microphone written ahead of the spec**: `/audio/head` is written as `foxglove.CompressedAudio` (mono Opus) or `foxglove.RawAudio` (four-channel PCM); spec 0.3 includes neither type yet.

- **No mapping record for a one-way gripper clock**: when a gripper falls back to the one-way mapping (firmware without two-way clock sync, or no exchange mode), `/time/mapping/mcu_<side>` is not written and its samples have `time_source` `device_one_way`; recordings on the two-way sync carry the record.
- **Two gripper calibration keys missing**: `xhe.calibration.grippers` carries only `side`, `gripper_open_rad` and `source`; the spec's `gripper_closed_rad` and `calibrated_at` are not written.
- **Three gripper IMU channel keys missing**: `accel_range`, `gyro_range` and `factory_calibration_applied` are not written. `rate_hz` is the requested rate (200, or 1125 / divider in native mode); the data shows the actual rate.
- **Gripper IMU mount is written to `/tf_static` only from firmware 1.3.4.6**: earlier firmware omits it, see [Gripper IMU](#imu-gripper).
- **Gripper IMU calibration metadata `calibration`**: written to the channel metadata of `/imu/{side}/gripper` (JSON, structure in [Gripper IMU](#imu-gripper)); spec 0.3 does not list the key, and it is not written when the gripper firmware does not support it.
- **No per-frame exposure on the wrist fisheye** (device limit): unless the exposure is fixed and manual, `exposure_us` is not written and the camera's `unavailable` lists `exposure`; the exposure mode and value at record start are in `xhe.capture.camera_controls`.

Optional in the spec and not written by 0.6.0: `/time/clock/<domain>` (use the companion topics' `receive_time` and `device_time` and `/time/mapping/<domain>` instead), `/imu/head` and `/imu/{left,right}/tracker` (marked not integrated in the spec), `/pose/head_<source>`, every stream's `…/image`, and the `xhe.episode` keys not listed under [Metadata records](#metadata).

!!! warning "Remove device details and handle faces before sharing"
    `xhe.devices` and the channel metadata carry device serial numbers, and the wrist and headset images are not face-masked. Remove or replace this information and process the images before sharing files with third parties or publishing them.

## Common conversions {#derive}

- **Gripper opening** (0 = closed, 1 = fully open): `opening = position / gripper_open_rad`, with `position` from `/gripper/{side}/state` and `gripper_open_rad` from the same side's entry in `xhe.calibration`.
- **TCP pose**: `T_world_tcp = T_world_tracker · T_tracker_tcp`, with `T_world_tracker` from `/pose/{side}/tracker` and `T_tracker_tcp` from the `{side}_tracker` → `{side}_tcp` entry in `/tf_static`. The TCP linear velocity is `v_tcp = v_tracker + ω × (p_tcp − p_tracker)`; the angular velocity equals the tracker's.
- **Common grid**: for a common grid such as 30Hz, interpolate or take the nearest frame by `log_time`.

## Reading the file {#read}

**Foxglove**: open the `.xhe.mcap` directly; videos, poses and `/tf_static` are recognized. Set the display frame to `world`.

**Python**:

```bash
pip install mcap mcap-protobuf-support numpy scipy
```

```python
import json
import numpy as np
from mcap.reader import make_reader
from mcap_protobuf.decoder import DecoderFactory
from scipy.spatial.transform import Rotation as R

def to_mat(translation, rotation):
    m = np.eye(4)
    m[:3, :3] = R.from_quat([rotation.x, rotation.y, rotation.z, rotation.w]).as_matrix()
    m[:3, 3] = [translation.x, translation.y, translation.z]
    return m

with open("episode.g1.xhe.mcap", "rb") as f:
    reader = make_reader(f, decoder_factories=[DecoderFactory()])

    meta = {m.name: dict(m.metadata) for m in reader.iter_metadata()}
    print(meta["xhe.schema"]["version"], meta["xhe.schema"]["profile"])
    grippers = {g["side"]: g for g in json.loads(meta["xhe.calibration"]["grippers"])}

    # tracker-to-TCP extrinsics
    tf = {}
    for _, _, _, msg in reader.iter_decoded_messages(topics=["/tf_static"]):
        for t in msg.transforms:
            tf[(t.parent_frame_id, t.child_frame_id)] = to_mat(t.translation, t.rotation)
    t_tracker_tcp = tf[("left_tracker", "left_tcp")]

    # left wrist camera per-frame info: capture time and device timestamp
    for _, _, message, info in reader.iter_decoded_messages(topics=["/camera/left/wrist/frame_info"]):
        print(message.log_time, info.frame_index, info.time_source, info.device_time)

    # left gripper opening
    for _, _, message, msg in reader.iter_decoded_messages(topics=["/gripper/left/state"]):
        opening = msg.joints[0].position / grippers["left"]["gripper_open_rad"]
        print(message.log_time, opening)

    # left gripper TCP pose
    for _, _, message, msg in reader.iter_decoded_messages(topics=["/pose/left/tracker"]):
        t_world_tcp = to_mat(msg.pose.position, msg.pose.orientation) @ t_tracker_tcp
        print(message.log_time, t_world_tcp[:3, 3])
```
