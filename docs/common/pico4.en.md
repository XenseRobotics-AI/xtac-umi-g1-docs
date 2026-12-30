# Pico4 headset and tracker setup {#34}

The tracker on top of the gripper provides the 6-DoF pose; XTac UMI XR on the headset sends it to the collection unit.

- **Factory-configured**: developer mode, power policy, XR, tracker binding and tracking mode. Redo them only after a factory reset or a headset swap; day to day, start at [Network connection](#pico-network).
- **Every session**: plug in → short-press the tracker's power button until the blue light comes on → [connect](#pico-toolkit-ui) in XR → [align the frame](#pico-frame).

## Unboxing and the system update {#pico-unbox}

1. Peel off the front-panel sticker, the controller tape and the lens stickers, then hold the power button to switch on.

    ![Protective sticker on the front sensor bar](../assets/pico4/unbox-film.webp){ width="560" }

2. Join Wi-Fi and update to Pico OS **5.15.8 or later** in Settings → "System Update" (about 1.9GB). Bind trackers and install XR only after the update.

    ![System update screen (the screenshot shows the earlier 5.15.5.U)](../assets/pico4/system-update-en.webp){ width="560" }

## Developer mode and power policy {#pico-system}

1. **Developer mode**: Settings → About, tap "Software Version" repeatedly, then turn on "USB Debug" under the "Developer" entry that appears.

    <div class="tc-pair" markdown>

    ![Tap the software version repeatedly](../assets/pico4/devmode-tap-version-en.webp)

    ![Developer → turn on USB Debug](../assets/pico4/devmode-usb-debug-en.webp)

    </div>

2. **Power policy** (Enterprise edition only): Developer → "Business Settings" → "System" → "Power Management", set in order:
    1. "System Goes to Sleep After": "Never"
    2. "Turn Off Screen After": "Never"
    3. "Battery and Charging Status Icons": "Always show"

    ![Final power policy settings](../assets/pico4/power-step4-final-en.webp){ width="480" }

!!! warning "Set sleep first, then screen-off"
    While sleep is at its default, screen-off's "Never" does not take effect. Re-enter Settings to confirm both read "Never". Otherwise sleep suspends XR: the Backpack Kit interrupts the current recording, and the Developer Kit resets its world frame.

## Installing XTac UMI XR {#pico-app}

| Item | Version |
|---|---|
| Current (native headset app) | **5.1** |
| Large resolutions (1920×1440 per eye in stereo, 2560×1920 / 3248×2464 per eye), 60fps, headset 200Hz IMU, headset microphone, headset H.265 (from Collector 0.6.0) | **5.1** |
| Legacy UE app (0.4.9 is the standard version) | Still works on older collectors; none of the above |

- Get the APK from [technical support](reference.md#support). On the Backpack Kit, upgrade the backpack first, then XR: native 5.1 needs Collector 0.6.0-rc.3 or later, and older collectors reject the camera settings it reports.
- Native 5.1 installs as `com.xense.xtacumi`; it can coexist with the legacy UE app. Use the native app.
- Headset video (from Collector 0.5.0): stereo at **1280×960** per eye or right eye only at **1920×1440**, at 30fps; XHE projects may choose 1920×1440 per eye in stereo, 2560×1920 or 3248×2464 per eye, and 60fps (except 3248×2464), see [project settings](../backpack/monitor-record.md#project-task).
- Headset encoding: the headset encodes the video itself and it is recorded as received; the codec follows the project's "Headset video codec" (H.264 / H.265), and the backpack encodes when the headset does not support the selected codec.
- Headset microphone: XHE recordings capture audio automatically; XR must be allowed to use the microphone. Native 5.1 records each of the four microphones as raw PCM (48kHz, 16 bit).

To install or upgrade:

1. Connect the headset to the computer over USB and copy the APK into the headset's `Download/` directory.

    ![Copy the apk into the Pico's Download folder](../assets/pico4/install-step1-copy.webp){ width="480" }

2. On the headset, open the file manager → "Download".

    ![File Manager → Download](../assets/pico4/install-step2-filemanager-en.webp){ width="480" }

3. Tap the APK → "Install"; it then appears in the "Library".

    ![Confirming the install](../assets/pico4/install-step3-confirm-en.webp){ width="480" }

Native 5.1 can also be updated over the air with "Check for updates" in its panel, see [Native headset app](#pico-native).

**Release history**

- **5.1 (Dec 2026, native headset app)**: replaces the UE app. Four microphones, headset 200Hz IMU, 1920×1440 per eye in stereo, 2560×1920 / 3248×2464 per eye and 60fps, encoder bitrate cap 60 Mbps per eye, starting-pose guide, in-panel OTA updates. See [Native headset app](#pico-native).
- **0.4.9 (2026-12-10, UE app)**: headset-encoded H.264; pose data takes priority when bandwidth is short; no floor boundary confirmation at startup; refresh rate fixed at 90Hz (72Hz at low battery).
- **0.4.6**: steadier pose reporting.
- **0.4.4 (2026-11-26)**: improved pose and IMU capture and tracker time sync; report rate about 60Hz.

## Network connection {#pico-network}

The Backpack Kit is wired only; the Developer Kit is wired by default, with wireless for debugging only.

!!! warning "Do not use wireless for real collection"
    Wi-Fi latency causes pose stutter, jitter and dropped frames that cannot be diagnosed afterwards.

Headset settings (same on both kits):

- **Network settings**: Developer → "Business Settings" → "Basic Settings" → "Network Settings", set as the Host device.
- **USB connection**: Developer → set "USB Connection" to "File Transfer". Reselect it after re-plugging the cable; if it cannot be selected, reboot the headset.

<div class="tc-pair" markdown>

![Business Settings → Basic Settings → Network Settings: the headset set as the Host device](../assets/pico4/network-host.webp)

![USB Connection set to File Transfer](../assets/pico4/usb-shared-network-en.webp)

</div>

=== "Backpack Kit"

    1. Connect the headset's side Type-C port to the backpack's `PICO` port with the headset cable (Type-C to Type-C); see [Unboxing, cabling and power](../backpack/unbox-connect.md#order).
    2. Power on the backpack; the pose service starts with Collector.
    3. Open XTac UMI XR; it connects to the backpack automatically (connection "XTac", `192.168.100.1`).

=== "Developer Kit"

    1. Before every session, start `runService.sh` on the PC; see [Start the XenseVR PC Service](../pc/host-setup.md#35).
    2. Connect the headset directly to the collection PC with a Type-C cable.
    3. Open XTac UMI XR, choose "USB Network" → "Connect"; Status shows "Connected" (host `192.168.58.1`; see [The app's screen](#pico-toolkit-ui)).

    Wireless debugging: put the headset and the PC on the same network, choose "WiFi Network", enter the PC's IP in "PC IP" and connect.

    !!! warning "Turn off the PC's Wi-Fi on the wired link"
        The PC's Wi-Fi contends with the headset's shared network for routing, leaving the tracker unreachable or its pose unstable.

## Binding the tracker to the headset {#pico-tracker-bind}

On first use or after swapping a tracker, bind the PICO Motion Tracker to the headset.

Before pairing, scan the QR code on the back of the tracker for its full SN and mount it odd-left / even-right (see [Serial numbers and side identification](gripper.md#sn)).

| Scan this | You get this |
|---|---|
| ![The QR code on the back of the tracker](../assets/pico4/tracker-sn-qr.webp){ width="300" } | ![Scan result, left tracker](../assets/pico4/tracker-sn-left.webp){ width="320" }<br>`1` before the `G`, odd → left gripper |

1. Open the "PICO Motion Tracker" app and tap the top-right icon to enter pairing.

    ![The top-right icon opens the pairing screen](../assets/pico4/tracker-pair-entry-en.webp){ width="440" }

2. Hold the tracker's power button for about 6 seconds, until the indicator alternates blue and red.
3. Tap "Start Pairing". On success the tracker appears in "My Motion Trackers", marked "Connected".
4. With both paired, the list reads "2 Motion Trackers paired".

    ![PICO Motion Tracker app: 2 Motion Trackers paired](../assets/pico4/tracker-bind-en.webp){ width="440" }

- **Short press to power on, hold to pair**: after an everyday short press, the app cannot find the tracker.
- **Re-binding**: needed only after swapping a tracker or headset, a factory reset or a wrong pairing; unpair first from the ⓘ on the list entry.

!!! warning "Keep the trackers in the headset's view"
    Long occlusion by your body, the desk edge or the other hand loses tracking; the pose jumps or freezes.

### Reading a tracker SN {#pico-tracker-sn}

The full SN (e.g. `PC2310MLL3200496G`) sets the side and identifies the tracker, and can only be read from the QR code on the back. The short number in the "PICO Motion Tracker" app (e.g. `Tracker 150399`) and the SN on the XR Network panel (the headset's own) are not it.

=== "Backpack Kit"

    Once connected, shake one gripper at a time on the console's "Live monitor" page to confirm the sides are not swapped.

=== "Developer Kit"

    ```python
    import xensevr_pc_service_sdk as xrt

    xrt.init()
    print(xrt.get_motion_tracker_serial_numbers())   # e.g. ['PC2310MLL3200496G', ...]
    ```

    - Requires the tracker on, XR showing ["Connected"](#pico-toolkit-ui) and the [PC Service](../pc/host-setup.md#35) running; otherwise the list is empty.
    - `--robot.tracker_serial=<SN>` pins the SN and skips [auto-matching](../pc/host-setup.md#33).

## Tracking mode {#pico-tracker}

On the headset, open "PICO Motion Tracker" → Settings → "Tracking Mode", select "Object Tracking" and confirm.

The factory default "Full-Body Tracking" outputs a full-body pose; "Object Tracking" outputs each tracker's (that is, each gripper's) 6-DoF pose and is required by this system.

<div class="tc-pair" markdown>

![Motion tracking settings: Tracking mode](../assets/pico4/tracker-mode1-setting-en.webp)

![Select Object Tracking and confirm](../assets/pico4/tracker-mode2-pick-en.webp)

</div>

## The app's screen {#pico-toolkit-ui}

Open XTac UMI XR from the Library to reach the "XENSE XR Console"; the connection settings are on the left:

| Item | What it means |
|---|---|
| Tracker Mode | Should read "object tracking"; see [Tracking mode](#pico-tracker) |
| Pico Hardware | Should read "Enterprise" |
| Status | The collection unit receives poses only once it reads "Connected" |
| Connection | "XTac": Backpack Kit (`192.168.100.1`, default); "USB Network": Developer Kit wired (`192.168.58.1`); "WiFi Network": Developer Kit wireless. Cannot be changed while connected |
| PC IP | Enter the PC's IP; "WiFi Network" only |
| Connect / Disconnect | Turns into "Disconnect" once connected |

XR reconnects with the last connection at the next launch; after a manual disconnect, tap "Connect" again.

![XTac UMI XR console: XTac selected, Connected](../assets/pico4/xr-console-xtac-en.webp){ width="560" }

## Native headset app (5.1) {#pico-native}

From 5.1, XTac UMI XR is a native PICO app. It opens straight into a full-screen passthrough view with no 2D settings page. A permanent status bar and an operation panel are overlaid; point with the right controller ray and trigger. The legacy UE 0.4.9 "XENSE XR console" is no longer needed.

- **Status bar**: stays at the top of the view and shows render, camera, streaming, tracker count and battery, and headset battery; tap it to collapse / expand the panel below.
- **Panel**: leave the connection mode at "XTac 背包" (backpack, default, `192.168.100.1`) and tap "连接"; it turns into "断开" once connected. "USB 网络" and "指定 IP" are for the Developer Kit or debugging. After connecting, check "已连接", the camera count and that trackers read "独立追踪".
- **Starting-pose guide**: each hand shows a 6D range box and a gripper ghost. When both hands are inside the box with the gripper oriented like the ghost, box and ghost turn green; out of range is amber, no pose is grey. The "头显" card in the panel turns "起始位姿" on or off; during a recording (XHE projects) the guide hides automatically and shows "起始位姿·录制中". The box uses the same position range as the backpack's [starting-pose check](../backpack/monitor-record.md#initial-pose); orientation is guided on the headset only.
- **System settings**: the app sets and keeps: never sleep, never screen-off; tracker mode "independent"; tracking frequency 60Hz; head 6DoF on; safety boundary off by default (the "安全边界" switch on the panel's "头显" card). These are system-level settings and persist after the app exits.
- **In-panel updates**: bottom-right "检查更新" → download, verify → "安装 vX"; the app reopens after installing. While connected to the backpack, tap twice to confirm; updating is blocked during a recording.
- **Compatibility**: needs Collector 0.6.0-rc.3 or later; upgrade the backpack before installing or updating the headset app.

=== "Backpack Kit"

    - **Check the poses**: the console's "Live monitor" page should show the headset and both grippers.
    - **Record button not ready**:
        - "Pico not ready": headset not connected, or pose or clock-sync data missing or timed out;
        - "Tracker not ready": tracker out of view or stationary for over 5 seconds.
    - **Disconnect while recording**: recording stops at once; see [Headset disconnects while recording](../backpack/monitor-record.md#pico-disconnect).

=== "Developer Kit"

    - **Cannot connect**: check the [network](#pico-network) cabling and turn off the PC's Wi-Fi.
    - **Confirm the PC receives data**: `ConsoleDemo` in `/opt/apps/roboticsservice/` or `python -m lerobot.robots.taccap_gripper.check_tracker` should read poses with an `sn`.

## Startup and frame alignment {#pico-frame}

Poses are referenced to the world frame; see [Coordinate frames](coordinates.md).

=== "Backpack Kit"

    Each time recording starts, the headset resets the world frame from gravity, so every recording is independent; if the reset fails, recording is refused. Restarting XR during collection does not affect the data.

    - **Face straight ahead at the work area when you start recording**: the headset's heading at that moment is the recording's forward direction.
    - For the origin of exported data, see [Coordinate frames · Origin of exported data](coordinates.md#episode-origin).

=== "Developer Kit"

    Face the robot's front, launch XTac UMI XR, then [connect](#pico-toolkit-ui). The world frame is fixed at launch.

    !!! danger "Face the robot's front at launch; do not restart XR within a dataset"
        World X is set by your heading at launch. A restart changes the origin and orientation, leaving one dataset in inconsistent frames with nothing in the data to show it.
