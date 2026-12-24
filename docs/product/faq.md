# 常见问题

每条给结论与出处；[背包版](../backpack/index.md)与 [PC 版](../pc/index.md)不同之处分开写。

## 坐标系 {#frames}

??? question "世界坐标系如何定义？"
    右手系、重力对齐，由头显建立：

    | 轴 | 方向 |
    |---|---|
    | 原点 | 建立（或重置）时头显所在位置 |
    | X | 前，沿头显前部相机安装面法线 |
    | Y | 左 |
    | Z | 上 |

    - **背包版**：每次开录重新建立，重启 XR 不影响数据。
    - **PC 版**：XR 启动时建立，**重启 XR 会重新建系**，采集同一数据集期间不要重启。

    见[世界坐标系](../common/coordinates.md#world)。

??? question "两条录制的位姿数值为何对不上？"
    - **背包版**：导出时逐条归零，以第 0 帧头显位置为原点、水平朝向为 X 轴（保留俯仰、侧倾）。「双爪」模式不做此变换。见[导出数据的原点](../common/coordinates.md#episode-origin)。
    - **PC 版**：**不**逐集归零；中途重启过 XR 的前后两集会整体错开，只能作为新数据集。

??? question "位姿的 6D 旋转 `r1..r6` 是什么？"
    旋转矩阵 R（世界 ← 本体）的**前两列**：`r1..r3` 为本体 X 轴、`r4..r6` 为本体 Y 轴，第三列为两者叉积。`tcp.*` 与 `head.*` 相同。

    背包版左手 TCP 在 `mirrored-v1` 下绕自身 X 轴转 180°，即 **`r4..r6` 反号、`r1..r3` 不变**。见[每帧记录内容](../pc/recording.md#53)与[导出格式](../backpack/projects-export.md#lerobot)。

??? question "`tcp.*` 和 `head.*` 是什么？是否在同一世界系？"
    - **`tcp.*`**：夹爪末端（两指中点）位姿，由追踪器位姿经内置变换得到；数据集不含追踪器原始位姿。末端与追踪器安装位置以 [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) 的 URDF / MJCF 为准；修改换算见 [RobotConfig](../pc/recording.md#robotconfig)。
    - **`head.*`**：头显位姿，与 `tcp.*` 在同一世界系、布局相同，既是观测也是动作。

## 内外参 {#calibration}

??? question "腕部鱼眼内参在哪？未标定能用吗？"
    存在**每只夹爪的 flash** 中。未标定时 SDK 回退到参考内参并告警，只适合看画面；需要像素级测量须先写入本台标定。

    - 读：`g.calibration.resolve_fisheye()` 返回 `(cal, is_reference, reason)`；`read_intrinsics.py` 只读导出。
    - 写：`fisheye_cal.py set-fisheye right --from-npz cam.npz`（从夹爪加 `--follower`）。
    - PC 版录制加 `--robot.wrist_undistort=true` 在写入前矫正；回退参考内参会记入 `meta/hardware.json`。见[鱼眼矫正](../pc/recording.md#57)。

??? question "去畸变参数在 `.xhe.mcap` 中如何存储？"
    XHE 0.2 起（Collector 0.5.3 起；0.5.4 写 0.3）分两处：

    - **内参**：每侧一条 `/camera/{left|right}/wrist/calibration`（`foxglove.CameraCalibration`），`distortion_model` 为 `fisheye62`，`D` = k1、k2、k3、k4、p1、p2（p1 = p2 = 0）。`source` 为 `per_unit`（本台标定）或 `model_default`（参考内参）。缺该分辨率标定的一侧无此通道，原因见 `xhe.devices` 的 `unavailable`。见 [XHE 数据格式 → 相机内参](../backpack/xhe-format.md#calibration)。
    - **去畸变配方**：文件级 metadata `xhe.capture` → 键 `settings` → `fisheye_rectify`，例如 `{"enabled": false, "balance": 0.0, "edge_compression": 0.0}`。

    | 字段 | 含义 |
    |---|---|
    | `width` / `height` | 腕部原始画面宽高，即内参基准分辨率 |
    | `K` | 3×3 相机矩阵：焦距 `fx` / `fy` 与主点 `cx` / `cy`（像素） |
    | `D` 前 4 项 | Kannala-Brandt 径向畸变系数 k1–k4，**与分辨率无关**，不参与缩放 |
    | `enabled` | 去畸变开关；XHE 腕部画面始终为原始鱼眼图 |
    | `balance` | 取景 0–1：0 = 自然焦距 + 裁到无黑边；1 = 0.70 宽视野 + 保留全幅黑边 |
    | `edge_compression` | 边缘压缩 0–1：0 = 标准直线投影；1 = 边缘渐进压缩 |

    XHE 0.1（Collector 0.5.0–0.5.2）将以上内容放在 `xhe.capture` → `taccap.recording` → `xumi.camera_calibration.v1`，按 topic `/camera/{left|right}/fisheye/h264` 分相机（字段 `source_size`、`rectify_config`、`projection`）。

    设备使用 OpenCV 鱼眼（Kannala-Brandt）模型：

    ```text
    f' = f × (1 − 0.30 · balance)          # balance 0 → 自然焦距；1 → 0.70 宽视野
    α  = 1 − 0.50 · edge_compression       # 0 → 标准直线投影；1 → atan 的边缘压缩
    r  = |((u − cx)/f'x, (v − cy)/f'y)|    # 去畸变图上的像素 (u, v)
    θ  = atan(α · r) / α
    θd = θ · (1 + k1θ² + k2θ⁴ + k3θ⁶ + k4θ⁸)
    x  = cx + fx · (u − cx)/f'x · θd/r     # y 同理
    ```

    - **有效像素**：源坐标在画幅内，且在以光心为圆心、半径 `0.99 × min(cx, W−1−cx, cy, H−1−cy)` 的圆内。
    - **裁边**：`balance = 0` 取最大居中全有效矩形，`balance = 1` 用整幅（留黑边），中间线性插值；裁完缩回 `source_size`。
    - **两档内参不能互换**：640×480 与 1920×1080 取景不同。4:3 采集可缩放复用 640×480 内参，16:9 必须用 1080p 槽，否则开矫正时拒绝开录。
    - **Foxglove / Rerun**：可直接用 calibration 通道显示去畸变画面。

??? question "如何用 OpenCV 矫正腕部鱼眼并裁边保存？"
    按设备配方去畸变、裁边后保存，兼容 Collector 0.5.0 起写的明文 `.xhe.mcap`（XHE 0.1–0.3）；加密录制须先解密。

    ```bash
    pip install numpy opencv-python-headless mcap
    python xhe_fisheye.py EP-xxxx.xhe.mcap --side left --frame 300 -o left.png            # 单帧
    python xhe_fisheye.py EP-xxxx.xhe.mcap --side left --frame 0 --count 90 -o left.mp4  # 连续 90 帧存 mp4
    python xhe_fisheye.py EP-xxxx.xhe.mcap --side left --frame 300 --no-resize -o crop.png  # 只裁边、不缩回原尺寸
    python xhe_fisheye.py EP-xxxx.xhe.mcap --side left --verify                           # 与 cv2.fisheye 对拍
    ```

    ```python
    #!/usr/bin/env python3
    # 从 .xhe.mcap 取腕部鱼眼标定与视频，按设备同一几何去畸变、裁边，保存单帧 / 多帧 / mp4。支持 XHE 0.1–0.3。
    # 依赖：pip install numpy opencv-python-headless mcap
    # 用法：
    #   python xhe_fisheye.py EP.xhe.mcap --side left --frame 300 -o left.png
    #   python xhe_fisheye.py EP.xhe.mcap --side left --frame 0 --count 90 -o left.mp4
    #   python xhe_fisheye.py EP.xhe.mcap --side left --frame 300 --no-resize -o crop.png
    #   python xhe_fisheye.py EP.xhe.mcap --side left --verify
    import argparse, json, os, tempfile
    import numpy as np
    import cv2
    from mcap.reader import make_reader


    def read_calibration(path, side):
        # XHE 0.2 / 0.3（Collector 0.5.3 起）：内参在 /camera/<side>/wrist/calibration，
        # 去畸变配方在 xhe.capture → settings → fisheye_rectify。
        # XHE 0.1（Collector 0.5.0–0.5.2）：都在 xhe.capture → taccap.recording 里。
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
                raise SystemExit('rectified=true：像素已矫正，不要再去畸变')
            return legacy

        topic = f'/camera/{side}/wrist/calibration'
        with open(path, 'rb') as f:
            msg = next((m.data for _, _, m in make_reader(f).iter_messages(topics=[topic])), None)
        if msg is None:
            raise SystemExit(f'{path} 里没有 {topic}：这一侧没有采集分辨率的标定，原因见 xhe.devices 的 unavailable')
        # foxglove.CameraCalibration：2 width、3 height、4 distortion_model、5 D、6 K
        fs = fields(msg)
        model = fs[4].decode()
        D = list(np.frombuffer(fs[5], '<f8'))
        K = np.frombuffer(fs[6], '<f8').reshape(3, 3)
        if model != 'fisheye62' or any(D[4:]):
            raise SystemExit(f'腕部内参不是 4 参数鱼眼（{model}，D={D}），本脚本不适用')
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
        # 只解析顶层字段：{字段号: 值}，长度型给 bytes，fixed32 给整数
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
        # foxglove.CompressedVideo：field 3 是码流
        return fields(buf).get(3)


    def iter_frames(path, side, start, count):
        # 码流写临时文件后用 OpenCV 解码，只解到 start+count 帧就停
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
                    raise SystemExit(f'解码在第 {index} 帧失败（录制不足 {start + count} 帧？）')
                if index >= start:
                    yield index, frame
            cap.release()
        finally:
            os.unlink(stream)


    def crop_roi(valid, balance):
        # 最大居中全有效矩形（二分 24 次），再按 balance 向全幅插值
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
        # 与设备 build_fisheye_undistort_map 同一几何；返回重映射表、有效掩码、裁剪窗口等
        w, h = cal['source_size']
        recipe = cal['rectify_config']
        K = np.array(cal['projection']['camera_matrix'], np.float64)
        D = np.array(cal['projection']['distortion_coefficients'], np.float64)
        balance = float(np.clip(recipe.get('balance', 0.0), 0.0, 1.0))
        alpha = 1.0 - 0.5 * float(np.clip(recipe.get('edge_compression', 0.0), 0.0, 1.0))

        Kn = K.copy()
        Kn[0, 0] *= 1.0 - 0.30 * balance   # balance 0 自然焦距，1 为 0.70 宽视野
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
        map_x = np.where(valid, sx, -2.0).astype(np.float32)   # -2：无有效源，remap 出黑
        map_y = np.where(valid, sy, -2.0).astype(np.float32)
        return dict(map_x=map_x, map_y=map_y, valid=valid, K=K, Kn=Kn, D=D, alpha=alpha,
                    balance=balance, size=(w, h), roi=crop_roi(valid, balance))


    def verify(m):
        # 与 OpenCV 自带实现对拍（仅标准直线投影 edge_compression=0 时可比）
        if abs(m['alpha'] - 1.0) > 1e-9:
            print('edge_compression != 0：OpenCV 无对应实现，跳过对拍'); return
        rx, ry = cv2.fisheye.initUndistortRectifyMap(m['K'], m['D'], np.eye(3), m['Kn'], m['size'], cv2.CV_32FC1)
        err = np.hypot(m['map_x'] - rx, m['map_y'] - ry)[m['valid']]
        print(f'对拍 cv2.fisheye：有效像素 {err.size}，最大误差 {err.max():.4f} px，平均 {err.mean():.5f} px')


    def process(frame, m, resize):
        full = cv2.remap(frame, m['map_x'], m['map_y'], cv2.INTER_LINEAR, borderMode=cv2.BORDER_CONSTANT)
        l, t, cw, ch = m['roi']
        crop = full[t:t + ch, l:l + cw]
        return cv2.resize(crop, m['size'], interpolation=cv2.INTER_LINEAR) if resize else crop


    def main():
        ap = argparse.ArgumentParser()
        ap.add_argument('mcap')
        ap.add_argument('--side', default='left', choices=['left', 'right'])
        ap.add_argument('--frame', type=int, default=0, help='起始帧序号')
        ap.add_argument('--count', type=int, default=1, help='连续处理的帧数')
        ap.add_argument('--no-resize', action='store_true', help='保存裁剪后的原始尺寸，不缩回采集尺寸')
        ap.add_argument('--verify', action='store_true', help='与 cv2.fisheye 对拍后退出')
        ap.add_argument('-o', '--out', default='rectified.png', help='.png / .mp4 / 目录')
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

    输出：

    ```text
    source_size: (1920, 1080) balance: 0.0 alpha: 1.0 crop roi: (104, 58, 1711, 963)
    saved: left.png output shape: (1080, 1920, 3)
    ```

    - 输出与原始帧同尺寸（裁完缩回）；只看裁边效果加 `--no-resize`。
    - 已有单帧图片时，用 `cv2.imread` 读入后直接调用 `process(frame, m, True)`，不经 `iter_frames`。
    - `rectified: true` 的文件不要再处理；不要为居中画面而改 `cx`。
    - 脚本会把整条码流写入临时文件（大小与录制相当）。

??? question "触觉矫正参数从哪来？"
    由传感器型号决定，无需标定。录制保存原始画面，导出时按项目所选方向矫正（默认 700×400，可选 400×700）。见[选项目与任务](../backpack/monitor-record.md#project-task)与[导出格式](../backpack/projects-export.md#lerobot)。

??? question "追踪器到夹爪末端的外参需要自己标定吗？"
    不需要，已内置。自检：

    ```bash
    python -m lerobot.robots.taccap_gripper.check_tracker --side right
    ```

    转动握柄时两指中点抵住固定点，`ee xyz` 应基本不动、`raw xyz` 大幅变化，否则追踪器装错。见[追踪器自检](../pc/calibration.md)。

??? question "导出数据包含哪些外参？"
    背包版 LeRobot 数据集的 `meta/taccap_extrinsics.json` **逐集**记录：

    - `tracker_bindings`：追踪器与左右侧的绑定
    - `tracker_to_ee`：追踪器→末端变换（含版本号）
    - `gripper_open_rad`：满开行程，用于归一化编码器读数

    `meta/xumi_collection_devices.json` 记录导出设备与版本。见[导出格式](../backpack/projects-export.md#lerobot)。

??? question "如何获取头显双目相机的内外参？"
    由 XTac UMI XR 随画面下发，参考系为**头显本体（head pose）**：

    - 外参：`cameraExtrinsics` 已是 head pose 外参，**接收端不要再乘 `T_H_I`**；SDK 原值在 `cameraExtrinsicsSdk`。
    - 内参：按单眼宽高与 FOV 计算。
    - 分辨率仅 `640x480`（默认）、`1024x768`、`1280x960`；其他值报错。

    PC 版参数见[可选：头显相机](../pc/recording.md#56)。

## 精度与验证 {#accuracy}

??? question "标称精度多少？如何验证位姿链路？"
    | 指标 | 标称 |
    |---|---|
    | 空间定位 | < 3mm |
    | 多设备时间同步 | 5ms |
    | 视触觉合力精度 / 变形场精度 | 0.2N / 0.1mm |
    | 头显位姿上报 | [XTac UMI XR](../common/pico4.md#pico-app) |
    | 触觉与夹爪 IMU | 触觉 60fps；IMU 200Hz（夹爪固件 1.3.3），夹爪固件 1.3.4 起原生 IMU 默认 1125Hz 逐条记录；经 SDK 最高 1125Hz |

    以上为系统规格，实际精度受追踪器视野、安装与光照影响。验证：

    1. **静止漂移**：夹爪静置，位姿应只有毫米级波动。
    2. **支点检查**：两指中点抵住固定点转动，`ee xyz` 应基本不动。
    3. **轨迹复核**：`--display_data=true` 下平放夹爪，三轴应为 X 前 / Y 左 / Z 上。见[采集时的位姿视图](../common/coordinates.md#world-view)。

    出处：[技术参数](specs.md#tracking)。

??? question "如何验证数据集完整性？"
    - **PC 版**：上传前运行 `lerobot-check-dataset --repo-id <org>/<name>`，见[数据校验](../pc/dataset.md#62)；可视化检查用 [`xense-lerobot-viewer`](https://github.com/XenseRobotics-AI/xense-lerobot-viewer) 的 Doctor 面板。
    - **背包版**：停录后自动质检，异常标「数据可疑」；导出前另有[预检](../backpack/projects-export.md#export)。见[停止后](../backpack/monitor-record.md#record-stop)。

??? question "如何检查夹爪开度读数？"
    闭合约 0，全开 1.0。全开明显达不到 1.0 须重新标定；PC 版未标定的夹爪拒绝连接。见[确认标定生效](../pc/calibration.md#413)。

??? question "触觉数据对训练有多大价值？空抓有影响吗？"
    触觉是核心模态；空抓无接触形变，几乎无信息。采集时通过预览确认真实接触，见[采集规范](../pc/recording.md#practice)。

## 导出与上传 {#export}

??? question "背包版能导出哪些格式、上传到哪里？"
    - **格式**：XHE 项目下载 ZIP 或上传原始 `.xhe.mcap`；V1 项目导出 **LeRobotDataset v3.0**（30fps）或 **Training MCAP**（`.train.mcap`，30Hz）。需要 LeRobot 时建项目选 V1。见[导出格式](../backpack/projects-export.md#formats)。
    - **去向**：下载，或上传到 ModelScope、S3、腾讯云 COS、FTP / FTPS、NFS（STS 仅 MCAP），见[上传到远端](../backpack/projects-export.md#upload)。

??? question "上传后磁盘为何没有释放？"
    本地文件默认保留，需**归档**才释放（可勾选「上传完成后自动归档」）。归档后不能回放、重新导出或下载原始 MCAP。见[归档](../backpack/projects-export.md#archive)。

??? question "升级后为何提示重新导出？"
    升级到 0.5.0 后首次导出会重建旧缓存。保留原始文件的录制可按[导出版本说明](../backpack/troubleshooting.md#export)重新导出。

??? question "背包版和 PC 版的数据能合并训练吗？"
    能。合并前对照各自的 `meta/info.json`；背包版用 `tcp_frame_convention`（当前 `mirrored-v1`）区分左右手约定。见[两种配置的差别](editions.md)。

??? question "一份数据集有多大？"
    背包版约 **0.5GB / 小时**，取决于建项目时选定的「导出质量」，见[LeRobot 数据集体积](../backpack/troubleshooting.md#export)。PC 版见[存储规划](../pc/dataset.md#storage-planning)。

??? question "PC 版如何交付数据？"
    上传到 Hugging Face Hub：

    ```bash
    lerobot-push-dataset-to-hub \
        --repo-id <your_org>/<your_dataset> \
        --dataset-path ~/.cache/huggingface/lerobot/<your_org>/<your_dataset>
    ```

    可选 `--private`、`--upload-large-folder`、`--no-videos`；先 `hf auth login` 并运行 `lerobot-check-dataset`。见[上传与备份](../pc/dataset.md#64)。

??? question "原始录制和导出的 MCAP 有何区别？"
    `.xhe.mcap` 保留原生频率与传感器读数，可用 Foxglove 打开；V1 导出的 `.train.mcap` 按 30Hz 对齐、图像已矫正。见[MCAP](../backpack/projects-export.md#mcap)。

## 回放 {#replay}

??? question "录完如何查看？"
    - **背包版**：控制台「项目」页点条目「回放」；已归档的不能回放，回放时不能预览或导出。见[回放](../backpack/projects-export.md#playback)。
    - **PC 版录制中**：`--display_data=true` 打开 Rerun。
    - **PC 版录制后**：`xense-lerobot-viewer` 本地回放，或上传后用 LeRobot Dataset Visualizer 在线查看。见[回放与可视化](../pc/dataset.md#replay)。

??? question "能用 `lerobot-replay` 在真机上回放录制的动作吗？"
    **XTac UMI 夹爪不行**：`taccap_gripper` / `bi_taccap_gripper` / `xtac_umi_g1` 的 `send_action()` 是空实现，回放既不驱动夹爪也不报错。

    要在真机上执行，须在**你自己的机器人**上实现 `send_action()`。

??? question "回放的 3D 轨迹和视频对不上？"
    确认是同一集，且数据集未经 `lerobot-edit-dataset` 编辑（会重新编码视频）。位姿跳变通常是追踪器丢失或 PC 版中途重启过 XR，见[监控页位姿异常](../backpack/troubleshooting.md#tracker)。
