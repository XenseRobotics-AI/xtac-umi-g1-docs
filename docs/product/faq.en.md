# Frequently asked questions

Each entry gives the answer and its source; where the [Backpack Kit](../backpack/index.md) and [Developer Kit](../pc/index.md) differ, they are covered separately.

## Coordinate frames {#frames}

??? question "How is the world frame defined?"
    Right-handed and gravity-aligned, established by the headset:

    | Axis | Direction |
    |---|---|
    | Origin | Headset position when the frame was established (or reset) |
    | X | Forward, along the normal of the headset's front camera mounting face |
    | Y | Left |
    | Z | Up |

    - **Backpack Kit**: rebuilt at every recording start; restarting XR does not affect the data.
    - **Developer Kit**: set when XR starts; **restarting XR creates a new frame**, so do not restart it while collecting a dataset.

    See [The world frame](../common/coordinates.md#world).

??? question "Why do pose values differ between two recordings?"
    - **Backpack Kit**: export zeroes each recording, using the frame-0 headset position as origin and its horizontal heading as X (pitch and roll kept). "Dual gripper" mode skips this. See [Origin of exported data](../common/coordinates.md#episode-origin).
    - **Developer Kit**: **no** per-episode zeroing; episodes before and after an XR restart are offset as a whole and must be treated as a new dataset.

??? question "What is the 6-D rotation `r1..r6` in a pose?"
    The **first two columns** of the rotation matrix R (world ← body): `r1..r3` is the body X axis, `r4..r6` the body Y axis; the third column is their cross product. Same for `tcp.*` and `head.*`.

    The Backpack Kit's left-hand TCP is rotated 180° about its own X axis under `mirrored-v1`, so **`r4..r6` flip sign and `r1..r3` are unchanged**. See [What each frame records](../pc/recording.md#53) and [Export formats](../backpack/projects-export.md#lerobot).

??? question "What are `tcp.*` and `head.*`? Are they in the same world frame?"
    - **`tcp.*`**: the gripper tip pose (midpoint of the two fingers), derived from the tracker pose through a built-in transform; datasets do not contain the raw tracker pose. Tip and tracker mounting follow the URDF / MJCF in [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description); to change the transform, see [RobotConfig](../pc/recording.md#robotconfig).
    - **`head.*`**: the headset pose, in the same world frame and layout as `tcp.*`; it is both an observation and an action.

## Intrinsics and extrinsics {#calibration}

??? question "Where are the wrist fisheye intrinsics? Can an uncalibrated gripper be used?"
    They are stored in **each gripper's flash**. If uncalibrated, the SDK falls back to reference intrinsics with a warning, suitable for viewing only; for pixel measurement, write this unit's calibration first.

    - Read: `g.calibration.resolve_fisheye()` returns `(cal, is_reference, reason)`; `read_intrinsics.py` exports them read-only.
    - Write: `fisheye_cal.py set-fisheye right --from-npz cam.npz` (add `--follower` for a follower gripper).
    - On the Developer Kit, `--robot.wrist_undistort=true` rectifies before writing; a fallback to reference intrinsics is recorded in `meta/hardware.json`. See [Wrist camera fisheye undistortion](../pc/recording.md#57).

??? question "How are undistortion parameters stored in an `.xhe.mcap`?"
    From XHE 0.2 (Collector 0.5.3 and later; 0.5.4 writes 0.3), in two places:

    - **Intrinsics**: one `/camera/{left|right}/wrist/calibration` channel per side (`foxglove.CameraCalibration`); `distortion_model` is `fisheye62`, `D` = k1, k2, k3, k4, p1, p2 (p1 = p2 = 0). `source` is `per_unit` (this unit's calibration) or `model_default` (reference intrinsics). A side without calibration for the capture resolution has no such channel; see `unavailable` in `xhe.devices`. See [XHE data format → Camera intrinsics](../backpack/xhe-format.md#calibration).
    - **Undistortion recipe**: file-level metadata `xhe.capture` → key `settings` → `fisheye_rectify`, for example `{"enabled": false, "balance": 0.0, "edge_compression": 0.0}`.

    | Field | Meaning |
    |---|---|
    | `width` / `height` | Raw wrist frame size, i.e. the resolution the intrinsics refer to |
    | `K` | 3×3 camera matrix: focal length `fx` / `fy` and principal point `cx` / `cy`, in pixels |
    | First 4 entries of `D` | Kannala-Brandt radial distortion coefficients k1–k4; **resolution-independent**, never scaled |
    | `enabled` | Undistortion switch; XHE wrist frames are always the raw fisheye image |
    | `balance` | Framing 0–1: 0 = natural focal length cropped to no black border; 1 = 0.70 wide view keeping the full-frame border |
    | `edge_compression` | Edge compression 0–1: 0 = standard pinhole projection; 1 = progressive edge compression |

    XHE 0.1 (Collector 0.5.0–0.5.2) keeps this under `xhe.capture` → `taccap.recording` → `xumi.camera_calibration.v1`, keyed by camera topic `/camera/{left|right}/fisheye/h264` (fields `source_size`, `rectify_config`, `projection`).

    The device uses the OpenCV fisheye (Kannala-Brandt) model:

    ```text
    f' = f × (1 − 0.30 · balance)          # balance 0 → natural focal; 1 → 0.70 wide
    α  = 1 − 0.50 · edge_compression       # 0 → standard pinhole; 1 → atan edge compression
    r  = |((u − cx)/f'x, (v − cy)/f'y)|    # pixel (u, v) in the undistorted image
    θ  = atan(α · r) / α
    θd = θ · (1 + k1θ² + k2θ⁴ + k3θ⁶ + k4θ⁸)
    x  = cx + fx · (u − cx)/f'x · θd/r     # same for y
    ```

    - **Valid pixels**: the source coordinate lies inside the frame and inside a circle centred on the principal point with radius `0.99 × min(cx, W−1−cx, cy, H−1−cy)`.
    - **Crop**: `balance = 0` takes the largest centred all-valid rectangle, `balance = 1` uses the full frame (black border kept), with linear interpolation in between; the crop is scaled back to `source_size`.
    - **The two intrinsics slots are not interchangeable**: 640×480 and 1920×1080 are different crops. A 4:3 capture can reuse the 640×480 intrinsics by scaling; a 16:9 capture must use the 1080p slot, or recording is refused while correction is on.
    - **Foxglove / Rerun**: the calibration channel renders the undistorted view directly.

??? question "How do I rectify and crop the wrist fisheye with OpenCV?"
    Undistorts, crops and saves with the device's recipe; works on unencrypted `.xhe.mcap` files from Collector 0.5.0 onwards (XHE 0.1–0.3); encrypted recordings must be decrypted first.

    ```bash
    pip install numpy opencv-python-headless mcap
    python xhe_fisheye.py EP-xxxx.xhe.mcap --side left --frame 300 -o left.png            # single frame
    python xhe_fisheye.py EP-xxxx.xhe.mcap --side left --frame 0 --count 90 -o left.mp4  # 90 consecutive frames to mp4
    python xhe_fisheye.py EP-xxxx.xhe.mcap --side left --frame 300 --no-resize -o crop.png  # crop only, keep the cropped size
    python xhe_fisheye.py EP-xxxx.xhe.mcap --side left --verify                           # cross-check against cv2.fisheye
    ```

    ```python
    #!/usr/bin/env python3
    # Read the wrist fisheye calibration and video from an .xhe.mcap, undistort and crop with the
    # same geometry the device uses, then save a single frame, several frames or an mp4.
    # Supports XHE 0.1–0.3.
    # Requires: pip install numpy opencv-python-headless mcap
    # Usage:
    #   python xhe_fisheye.py EP.xhe.mcap --side left --frame 300 -o left.png
    #   python xhe_fisheye.py EP.xhe.mcap --side left --frame 0 --count 90 -o left.mp4
    #   python xhe_fisheye.py EP.xhe.mcap --side left --frame 300 --no-resize -o crop.png
    #   python xhe_fisheye.py EP.xhe.mcap --side left --verify
    import argparse, json, os, tempfile
    import numpy as np
    import cv2
    from mcap.reader import make_reader


    def read_calibration(path, side):
        # XHE 0.2 / 0.3 (Collector 0.5.3 and later): intrinsics in /camera/<side>/wrist/calibration,
        # undistortion recipe in xhe.capture → settings → fisheye_rectify.
        # XHE 0.1 (Collector 0.5.0–0.5.2): both under xhe.capture → taccap.recording.
        recipe, legacy = {}, None
        with open(path, 'rb') as f:
            for md in make_reader(f).iter_metadata():
                if md.name != 'xhe.capture':
                    continue
                if 'settings' in md.metadata:
                    recipe = json.loads(md.metadata['settings']).get('fisheye_rectify', {})
                if 'taccap.recording' in md.metadata:
                    episode = json.loads(md.metadata['taccap.recording'])
                    cameras = json.loads(episode['xumi.camera_calibration.v1'])['cameras']
                    legacy = cameras.get(f'/camera/{side}/fisheye/h264')
        if legacy is not None:
            if legacy.get('rectified'):
                raise SystemExit('rectified=true: the pixels are already rectified, do not undistort again')
            return legacy

        topic = f'/camera/{side}/wrist/calibration'
        with open(path, 'rb') as f:
            msg = next((m.data for _, _, m in make_reader(f).iter_messages(topics=[topic])), None)
        if msg is None:
            raise SystemExit(f'{path} has no {topic}: this side has no calibration for the capture resolution; see unavailable in xhe.devices')
        # foxglove.CameraCalibration: 2 width, 3 height, 4 distortion_model, 5 D, 6 K
        fs = fields(msg)
        model = fs[4].decode()
        D = list(np.frombuffer(fs[5], '<f8'))
        K = np.frombuffer(fs[6], '<f8').reshape(3, 3)
        if model != 'fisheye62' or any(D[4:]):
            raise SystemExit(f'The wrist intrinsics are not a 4-parameter fisheye ({model}, D={D}); this script does not apply')
        return {'source_size': [fs[2], fs[3]], 'rectify_config': recipe,
                'projection': {'camera_matrix': K.tolist(), 'distortion_coefficients': D[:4]}}


    def varint(buf, i):
        value = shift = 0
        while True:
            byte = buf[i]; i += 1
            value |= (byte & 0x7F) << shift
            if not byte & 0x80:
                return value, i
            shift += 7


    def fields(buf):
        # Top-level fields only: {field number: value}; length-delimited as bytes, fixed32 as int
        out, i = {}, 0
        while i < len(buf):
            key, i = varint(buf, i)
            field, wire = key >> 3, key & 7
            if wire == 2:
                n, i = varint(buf, i)
                out[field], i = buf[i:i + n], i + n
            elif wire == 0:
                out[field], i = varint(buf, i)
            elif wire == 5:
                out[field], i = int.from_bytes(buf[i:i + 4], 'little'), i + 4
            elif wire == 1:
                out[field], i = buf[i:i + 8], i + 8
            else:
                raise ValueError(f'unsupported wire type {wire}')
        return out


    def video_payload(buf):
        # foxglove.CompressedVideo: field 3 is the bitstream
        return fields(buf).get(3)


    def iter_frames(path, side, start, count):
        # Write the stream to a temp file, decode it with OpenCV, stop after start+count frames
        with tempfile.NamedTemporaryFile(suffix='.h264', delete=False) as tmp:
            stream = tmp.name
        try:
            with open(path, 'rb') as f, open(stream, 'wb') as out:
                for _, _, msg in make_reader(f).iter_messages(topics=[f'/camera/{side}/wrist/video']):
                    data = video_payload(msg.data)
                    if data:
                        out.write(data)
            cap = cv2.VideoCapture(stream)
            for index in range(start + count):
                ok, frame = cap.read()
                if not ok:
                    raise SystemExit(f'decoding failed at frame {index} (fewer than {start + count} frames?)')
                if index >= start:
                    yield index, frame
            cap.release()
        finally:
            os.unlink(stream)


    def crop_roi(valid, balance):
        # Largest centered all-valid rectangle (24 bisection steps), then interpolate to full frame by balance
        h, w = valid.shape
        integral = np.zeros((h + 1, w + 1), np.int64)
        integral[1:, 1:] = np.cumsum(np.cumsum(~valid, axis=0), axis=1)

        def centered(scale):
            cw = min(max(int(np.floor(w * scale + 0.5)), 1), w)
            ch = min(max(int(np.floor(h * scale + 0.5)), 1), h)
            left, top = (w - cw) // 2, (h - ch) // 2
            return left, top, left + cw, top + ch

        low, high = 0.05, 1.0
        for _ in range(24):
            mid = (low + high) / 2
            l, t, r, b = centered(mid)
            if integral[b, r] - integral[t, r] - integral[b, l] + integral[t, l] == 0:
                low = mid
            else:
                high = mid
        l, t, r, b = centered(low)
        k = max(0.0, min(balance, 1.0))
        l = int(np.floor(l * (1 - k) + 0.5)); t = int(np.floor(t * (1 - k) + 0.5))
        r = int(np.floor(r + (w - r) * k + 0.5)); b = int(np.floor(b + (h - b) * k + 0.5))
        l, t = max(0, l), max(0, t)
        return l, t, min(r, w) - l, min(b, h) - t


    def build_maps(cal):
        # Same geometry as the device's build_fisheye_undistort_map; returns remap tables, valid mask, crop window
        w, h = cal['source_size']
        recipe = cal['rectify_config']
        K = np.array(cal['projection']['camera_matrix'], np.float64)
        D = np.array(cal['projection']['distortion_coefficients'], np.float64)
        balance = float(np.clip(recipe.get('balance', 0.0), 0.0, 1.0))
        alpha = 1.0 - 0.5 * float(np.clip(recipe.get('edge_compression', 0.0), 0.0, 1.0))

        Kn = K.copy()
        Kn[0, 0] *= 1.0 - 0.30 * balance   # balance 0: natural focal length, 1: the 0.70 wide view
        Kn[1, 1] *= 1.0 - 0.30 * balance

        xs, ys = np.meshgrid(np.arange(w, dtype=np.float64), np.arange(h, dtype=np.float64))
        nx = (xs - Kn[0, 2]) / Kn[0, 0]
        ny = (ys - Kn[1, 2]) / Kn[1, 1]
        r = np.hypot(nx, ny)
        theta = np.arctan(alpha * r) / alpha
        t2 = theta * theta
        theta_d = theta * (1 + D[0] * t2 + D[1] * t2 ** 2 + D[2] * t2 ** 3 + D[3] * t2 ** 4)
        ratio = np.where(r > 1e-12, theta_d / np.maximum(r, 1e-12), 1.0)
        sx = K[0, 2] + K[0, 0] * nx * ratio
        sy = K[1, 2] + K[1, 1] * ny * ratio

        valid = (sx >= 0) & (sy >= 0) & (sx <= w - 1) & (sy <= h - 1)
        radius = 0.99 * min(K[0, 2], w - 1 - K[0, 2], K[1, 2], h - 1 - K[1, 2])
        if radius > 0:
            valid &= (sx - K[0, 2]) ** 2 + (sy - K[1, 2]) ** 2 <= radius * radius
        map_x = np.where(valid, sx, -2.0).astype(np.float32)   # -2: no valid source, remap outputs black
        map_y = np.where(valid, sy, -2.0).astype(np.float32)
        return dict(map_x=map_x, map_y=map_y, valid=valid, K=K, Kn=Kn, D=D, alpha=alpha,
                    balance=balance, size=(w, h), roi=crop_roi(valid, balance))


    def verify(m):
        # Cross-check against OpenCV's own implementation (comparable only when edge_compression=0)
        if abs(m['alpha'] - 1.0) > 1e-9:
            print('edge_compression != 0: OpenCV has no equivalent, skipping the cross-check'); return
        rx, ry = cv2.fisheye.initUndistortRectifyMap(m['K'], m['D'], np.eye(3), m['Kn'], m['size'], cv2.CV_32FC1)
        err = np.hypot(m['map_x'] - rx, m['map_y'] - ry)[m['valid']]
        print(f'cv2.fisheye cross-check: {err.size} valid pixels, max error {err.max():.4f} px, mean {err.mean():.5f} px')


    def process(frame, m, resize):
        full = cv2.remap(frame, m['map_x'], m['map_y'], cv2.INTER_LINEAR, borderMode=cv2.BORDER_CONSTANT)
        l, t, cw, ch = m['roi']
        crop = full[t:t + ch, l:l + cw]
        return cv2.resize(crop, m['size'], interpolation=cv2.INTER_LINEAR) if resize else crop


    def main():
        ap = argparse.ArgumentParser()
        ap.add_argument('mcap')
        ap.add_argument('--side', default='left', choices=['left', 'right'])
        ap.add_argument('--frame', type=int, default=0, help='first frame index')
        ap.add_argument('--count', type=int, default=1, help='number of consecutive frames')
        ap.add_argument('--no-resize', action='store_true', help='save the cropped size, do not resize back to the capture size')
        ap.add_argument('--verify', action='store_true', help='cross-check against cv2.fisheye and exit')
        ap.add_argument('-o', '--out', default='rectified.png', help='.png / .mp4 / directory')
        args = ap.parse_args()

        cal = read_calibration(args.mcap, args.side)
        m = build_maps(cal)
        print('source_size:', m['size'], 'balance:', m['balance'], 'alpha:', m['alpha'], 'crop roi:', m['roi'])
        if args.verify:
            verify(m); return

        writer = None
        if args.out.endswith('.png') is False and args.out.endswith('.mp4') is False:
            os.makedirs(args.out, exist_ok=True)
        for index, frame in iter_frames(args.mcap, args.side, args.frame, args.count):
            out = process(frame, m, not args.no_resize)
            if args.out.endswith('.mp4'):
                if writer is None:
                    writer = cv2.VideoWriter(args.out, cv2.VideoWriter_fourcc(*'mp4v'), 30.0, (out.shape[1], out.shape[0]))
                writer.write(out)
            else:
                path = args.out if args.out.endswith('.png') else os.path.join(args.out, f'{index:06d}.png')
                cv2.imwrite(path, out)
        if writer is not None:
            writer.release()
        print('saved:', args.out, 'output shape:', out.shape)


    if __name__ == '__main__':
        main()
    ```

    Output:

    ```text
    source_size: (1920, 1080) balance: 0.0 alpha: 1.0 crop roi: (104, 58, 1711, 963)
    saved: left.png output shape: (1080, 1920, 3)
    ```

    - Output matches the raw frame size (the crop is scaled back); add `--no-resize` to see the bare crop.
    - If you already have a single frame as an image, read it with `cv2.imread` and call `process(frame, m, True)` directly instead of going through `iter_frames`.
    - Do not process files with `rectified: true`; do not change `cx` to centre the image.
    - The script writes the whole stream to a temporary file (as large as the recording).

??? question "Where do the tactile rectification parameters come from?"
    Fixed by the sensor model; no calibration needed. Recording keeps the raw image; export rectifies in the project's chosen orientation (700×400 by default, or 400×700). See [Choosing a project and task](../backpack/monitor-record.md#project-task) and [Export formats](../backpack/projects-export.md#lerobot).

??? question "Do I need to calibrate the tracker-to-gripper-tip extrinsics myself?"
    No, it is built in. Self-check:

    ```bash
    python -m lerobot.robots.taccap_gripper.check_tracker --side right
    ```

    Rest the finger midpoint on a fixed point and turn the handle: `ee xyz` should barely move while `raw xyz` changes widely, otherwise the tracker is mounted wrong. See [Pico4 Ultra tracker self-check](../pc/calibration.md).

??? question "Which extrinsics are included in exported data?"
    In Backpack Kit LeRobot datasets, `meta/taccap_extrinsics.json` records **per episode**:

    - `tracker_bindings`: which tracker is bound to which side
    - `tracker_to_ee`: the tracker-to-tip transform (with version number)
    - `gripper_open_rad`: full opening travel, used to normalise encoder readings

    `meta/xumi_collection_devices.json` records the exporting device and version. See [Export formats](../backpack/projects-export.md#lerobot).

??? question "How do I get the headset stereo camera intrinsics and extrinsics?"
    XTac UMI XR sends them with the video, referenced to **the headset body (head pose)**:

    - Extrinsics: `cameraExtrinsics` is already head pose extrinsics; **do not multiply by `T_H_I` again**. SDK original values are in `cameraExtrinsicsSdk`.
    - Intrinsics: computed from the per-eye width, height and FOV.
    - Only `640x480` (default), `1024x768` and `1280x960`; other values are an error.

    Developer Kit parameters are in [Optional: head camera](../pc/recording.md#56).

## Accuracy and verification {#accuracy}

??? question "What is the nominal accuracy, and how do I verify the pose chain?"
    | Metric | Nominal |
    |---|---|
    | Positioning | < 3mm |
    | Multi-device time sync | 5ms |
    | Visuotactile force accuracy / deformation accuracy | 0.2N / 0.1mm |
    | Headset pose streaming | [XTac UMI XR](../common/pico4.md#pico-app) |
    | Tactile video and gripper IMU | Tactile 60fps; IMU 200Hz (gripper firmware 1.3.3); from gripper firmware 1.3.4 the native IMU records every sample at 1125Hz by default; up to 1125Hz via the SDK |

    These are system specifications; real accuracy depends on tracker field of view, mounting and lighting. To verify:

    1. **Static drift**: with the gripper still, the pose should fluctuate only at the millimetre level.
    2. **Pivot check**: rest the finger midpoint on a fixed point and turn; `ee xyz` should barely move.
    3. **Trajectory review**: with `--display_data=true`, a gripper lying flat should show X forward / Y left / Z up. See [The pose view during collection](../common/coordinates.md#world-view).

    Source: [Technical specifications](specs.md#tracking).

??? question "How do I verify dataset integrity?"
    - **Developer Kit**: run `lerobot-check-dataset --repo-id <org>/<name>` before uploading, see [Checking the data](../pc/dataset.md#62); for visual checks use the Doctor panel in [`xense-lerobot-viewer`](https://github.com/XenseRobotics-AI/xense-lerobot-viewer).
    - **Backpack Kit**: an automatic check on stop marks problems as "data suspect"; export also runs a [precheck](../backpack/projects-export.md#export). See [After stopping](../backpack/monitor-record.md#record-stop).

??? question "How do I check the gripper opening reading?"
    About 0 closed, 1.0 fully open. If full open clearly falls short of 1.0, recalibrate; the Developer Kit refuses uncalibrated grippers. See [Confirm it took effect](../pc/calibration.md#413).

??? question "How valuable is tactile data for training? Do empty grasps matter?"
    Tactile is the core modality; an empty grasp shows no contact deformation and carries almost no information. Watch the preview to confirm real contact, see [Collection standards](../pc/recording.md#practice).

## Export and upload {#export}

??? question "What can the Backpack Kit export, and where can it upload?"
    - **Formats**: XHE projects download a ZIP or upload the original `.xhe.mcap`; V1 projects export **LeRobotDataset v3.0** (30fps) or **Training MCAP** (`.train.mcap`, 30Hz). Choose V1 at project creation if you need LeRobot. See [Export formats](../backpack/projects-export.md#formats).
    - **Destination**: download, or upload to ModelScope, S3, Tencent Cloud COS, FTP / FTPS or NFS (STS supports MCAP only); see [Upload to remote](../backpack/projects-export.md#upload).

??? question "Why is disk space not freed after uploading?"
    Local files are kept until **archived** (or tick "Automatically archive after upload"). Archived recordings cannot be replayed, re-exported or downloaded as raw MCAP. See [Archive](../backpack/projects-export.md#archive).

??? question "Why does it ask for a re-export after an upgrade?"
    The first export after upgrading to 0.5.0 rebuilds the old cache. Recordings with raw files can be re-exported per the [export version notes](../backpack/troubleshooting.md#export).

??? question "Can Backpack Kit and Developer Kit data be merged for training?"
    Yes. Compare each `meta/info.json` before merging; for Backpack Kit data, use `tcp_frame_convention` (currently `mirrored-v1`) to tell the left- and right-hand conventions apart. See [How the two differ](editions.md).

??? question "How large is one dataset?"
    Backpack Kit: about **0.5GB per hour**, depending on the "Export quality" chosen at project creation; see [LeRobot dataset size](../backpack/troubleshooting.md#export). Developer Kit: see [storage planning](../pc/dataset.md#storage-planning).

??? question "How is data delivered on the Developer Kit?"
    Upload to the Hugging Face Hub:

    ```bash
    lerobot-push-dataset-to-hub \
        --repo-id <your_org>/<your_dataset> \
        --dataset-path ~/.cache/huggingface/lerobot/<your_org>/<your_dataset>
    ```

    Optional: `--private`, `--upload-large-folder`, `--no-videos`. Run `hf auth login` and `lerobot-check-dataset` first. See [Pushing to the Hugging Face Hub and backup](../pc/dataset.md#64).

??? question "How does a raw recording differ from an exported MCAP?"
    `.xhe.mcap` keeps native rates and sensor readings and opens in Foxglove; a V1 `.train.mcap` is aligned to 30Hz with rectified images. See [MCAP](../backpack/projects-export.md#mcap).

## Replay {#replay}

??? question "How do I view a recording?"
    - **Backpack Kit**: click "Playback" on the row on the console's Project page; archived recordings cannot be replayed, and preview and export are unavailable during playback. See [Playback](../backpack/projects-export.md#playback).
    - **Developer Kit while recording**: `--display_data=true` opens Rerun.
    - **Developer Kit after recording**: replay locally in `xense-lerobot-viewer`, or upload and use the LeRobot Dataset Visualizer. See [Replay and visualization](../pc/dataset.md#replay).

??? question "Can `lerobot-replay` play recorded actions back on real hardware?"
    **Not with XTac UMI grippers**: `send_action()` on `taccap_gripper` / `bi_taccap_gripper` / `xtac_umi_g1` is a no-op; replay neither drives the gripper nor raises an error.

    To execute on real hardware, implement `send_action()` for **your own robot**.

??? question "The 3D trajectory does not match the video on replay?"
    Confirm it is the same episode and that the dataset was not edited with `lerobot-edit-dataset` (it re-encodes video). Pose jumps usually mean a lost tracker or, on the Developer Kit, an XR restart; see [Pose anomalies on the monitor page](../backpack/troubleshooting.md#tracker).
