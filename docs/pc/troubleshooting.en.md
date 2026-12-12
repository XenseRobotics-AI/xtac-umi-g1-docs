# Troubleshooting

Most connection problems come from `brltty`, serial permissions or ModemManager. First complete [Host setup · Required on first use](host-setup.md#first-use) and run the [self-check](quickstart.md#self-check).

## Attach the full log when reporting a problem {#logs}

The log is at `~/xenselogs/session_<timestamp>.log`, one file per run; attach the entire file. Only the latest 15 are kept; change the directory with `XENSE_LOG_DIR` and the on-screen log level with `XENSE_LOG_LEVEL`.

## Environment and installation

??? failure "`setup_env.sh --install` fails at startup with `needs system packages that are not installed`"
    Install the missing system packages with the command from the output; the list is in [System packages](install.md#apt). A missing `libusb-dev` or `v4l-utils` only warns; install them too.

??? failure "`import xensesdk` / `import xensevr_pc_service_sdk` / `import xense.taccap` fails"
    Run `mamba activate xense-taccap`, then `./setup_env.sh --install` again; per-module checks are in [Verify the install](install.md#25).

??? failure "`torchcodec` fails to load / video encoding errors"
    The `torchcodec`, PyTorch or PyAV (must be `15.1.0`) version is wrong. Run `setup_env.sh --install` again to fix it; a system FFmpeg with `libsvtav1` must be installed separately.

## Hardware faults {#hardware}

Record the serial number, connection method, error message and a photo of the setup. Take anti-static precautions when powering on and off.

!!! danger "Odd smell, smoke, noticeable heat, structural damage or a frayed cable"
    Cut the power immediately and stop using the device.

??? failure "The software does not detect the leader gripper / `lsusb` shows the wrong device count"
    `lsusb` should list 6 UVC devices on a bimanual setup (4 `Xense Robotics ... GSPS01…` tactile sensors + 2 `Sunplus ... XCA…` wrist cameras), 3 on a single gripper; see [Serial numbers and side identification](../common/gripper.md#sn). If the count is wrong, check cable locking and left/right wiring, and try another port or cable. Power the leader gripper only through the supplied Type-C cable (DC 5V/500mA), never a 9V/12V fast charger.

??? failure "Black image / no image"
    Confirm recognition with `lsusb`, restart the software, then power-cycle.

??? failure "Spots on the image / blurry image"
    Clean the sensor surface with a lint-free cloth, see [Maintenance](../common/maintenance.md). A scratched or dented sensor must be replaced.

??? failure "The follower gripper does not power on / communication errors"
    Check the 24V adapter and connectors; connect 24V first, then Type-C, and lock the cable; see [Power and connection requirements](../common/gripper.md#power). Route the cable away from moving parts.

??? failure "Binding the follower fails with `从爪固件版本过低,必须升级后才能使用本 SDK` / `Follower firmware too old`"
    Follower firmware below 1.2.5 is refused; 1.2.5–1.2.10 prompt for an upgrade. Flash the follower image bundled with the SDK, then **unplug the 24V power cable and plug it back in after about 2 seconds**. With a single follower connected:

    ```bash
    python third_party/taccap-gripper/python/examples/ota_update.py slave
    ```

    With several, see [Firmware OTA upgrade](versions.md#ota).

??? failure "Flashing fails with `firmware file not found`"
    The argument was taken as an image file name that does not exist, e.g. the unversioned `tc-gu-01-master.bin` / `tc-gu-01-slave.bin`, or `slave left` / `master left` on SDK 0.4.6 or older (supported from 0.5.0). Correct forms:

    - Flash all: `ota_update.py --all`;
    - Only one gripper of that role connected: `ota_update.py master` / `ota_update.py slave`;
    - One specific gripper: `ota_update.py slave left`, or a file name listed under `shipped images` in the error plus a side, e.g. `ota_update.py tc-gu-01-slave-1.3.3.bin left`.

    See [Firmware OTA upgrade](versions.md#ota).

## Serial permissions and device discovery

??? failure "`connect()` reports `No leader gripper discovered for the <side> side.`"
    Usually the user is not in the `dialout` group (underlying error `IoError: SerialBus: open(...): Permission denied`). Run `sudo usermod -aG dialout "$USER"`, log in again and re-plug the gripper; see [Serial permissions (dialout)](host-setup.md#31).

??? failure "`Device or resource busy` (when starting right after a hot-plug; also `/dev/ttyACM*` busy inside the container)"
    ModemManager, `brltty` or a script that has not exited holds the serial port. Close the program holding it; [remove brltty](host-setup.md#brltty) (on the host for containers); for ModemManager wait about 3s, or see [Stop ModemManager grabbing the port (udev)](host-setup.md#32) for the permanent fix. Then re-plug the gripper.

??? failure "`firmware_sn` is still empty after fixing permissions / `role=Unknown`"
    Save the low-level error and retest with another cable and port; if still empty, contact technical support.

??? failure "The error names a specific hub / serial number"
    The assembly violates the "odd is left, even is right" rule. Check the wiring of the device or hub named in the error; rules in [Device auto-discovery and the odd-left/even-right rule](host-setup.md#33).

??? failure "The wrist camera / visuotactile sensor cannot be opened, `video ... busy`"
    Stop the service holding the camera; run `sudo usermod -aG video "$USER"` and log in again. If a different camera fails each time, see the USB bandwidth section below.

### Not enough USB bandwidth {#usb-bandwidth}

!!! warning "Measure bandwidth on the day a bimanual setup is installed"
    This is the most common bimanual failure and depends on which physical ports the grippers use; see [USB bandwidth budget](host-setup.md#usb-budget).

??? failure "One camera cannot be opened (`Cannot open camera N`), and a different camera fails each time"
    The USB bus budget is about 384 Mbit/s; once exceeded, the last camera to open fails.

    **Confirm:** use `lsusb -t` to count the cameras on each `480M` bus; six on one bus very likely exceed the budget. While starting, watch the kernel log in another terminal; `Not enough bandwidth for altsetting N` confirms it:

    ```bash
    sudo dmesg -w | grep --line-buffered -iE "uvcvideo|bandwidth|disconnect"
    ```

    Or run the two halves separately: if each works alone but both together fail, it is bandwidth:

    ```bash
    # tactile only (wrist cameras off)
    lerobot-teleoperate --robot.type=bi_taccap_gripper --robot.id=0 \
        --robot.left_enable_wrist_camera=false --robot.right_enable_wrist_camera=false \
        --robot.enable_tracker=false --fps=30 --display_data=true

    # wrist cameras only (tactile off)
    lerobot-teleoperate --robot.type=bi_taccap_gripper --robot.id=0 \
        --robot.enable_tactile=false \
        --robot.enable_tracker=false --fps=30 --display_data=true
    ```

    **Fix:**

    - Confirm the wrist cameras use the default `MJPG`, not `YUYV` (`--robot.wrist_camera_fourcc`).
    - Add a USB host controller, not a hub (e.g. a Thunderbolt / USB4 dock); afterwards `lsusb -t` should show one more `480M` root_hub.
    - As a stopgap, record without wrist cameras; do not mix both configurations in one dataset.

??? question "How far over budget is it?"
    Measured on a bimanual collection PC with a single `480M` bus:

    | Cameras enabled | Reserved | Result |
    |---|---|---|
    | Four tactile only (`_enable_wrist_camera=false` on both sides) | 242 Mbit/s | works |
    | Two wrist cameras only (`--robot.enable_tactile=false`) | within budget | works |
    | All six (default) | 6 × 60.4 = 362 Mbit/s | fails |

    The reservation is set by the firmware's UVC descriptors; the collection program cannot change it. To read it yourself:

    ```bash
    # I:* is the active altsetting; the class name is lower-case (video) in this file
    sudo grep -E "^(T:|I:\*.*video|E:.*Isoc)" /sys/kernel/debug/usb/devices
    ```

    The `MxPS=` on each video interface's `E:` line reserves `MxPS × 8000 × 8` bit/s; sum per bus and compare against about 384 Mbit/s.

??? question "Does another USB port, a lower `tactile_fps`, or `uvcvideo quirks=128` help?"
    No: ports on one controller share one USB 2.0 bus; `--robot.tactile_fps` does not change the USB stream; `uvcvideo quirks=128` does not cover the MJPEG wrist cameras.

## Pico4 tracker and pose

??? failure "No pose / the tracker cannot connect / the pose is unstable"
    Most commonly the collection PC's Wi-Fi conflicts with the headset's wired network; turn it off (see [Network connection](../common/pico4.md#pico-network)). Otherwise check each step in [Quickstart · Power on and connect](quickstart.md#power-on), and run `python -m lerobot.robots.taccap_gripper.check_tracker` if needed.

??? failure "The pose reference frame drifts between episodes"
    XTac UMI XR was restarted during collection, resetting the world origin. Treat data after a restart as a new dataset; see [Startup and frame alignment](../common/pico4.md#pico-frame).

??? failure "The pose drops out between episodes / the headset turns off its screen automatically"
    In the power policy, set "System sleep" first, then "Screen off", to "Never"; see [System settings: developer mode and power policy](../common/pico4.md#pico-system).

??? failure "The tracker is not selectable in tracking mode / PC Service does not discover that SN / the pairing screen does not find the tracker"
    The tracker is not bound to this headset. Hold the tracker's power button for about 6 seconds until the light alternates blue and red, then tap "Start pairing" in the "Motion Tracker" app; see [Binding the tracker to the headset](../common/pico4.md#pico-tracker-bind).

??? failure "XTac UMI XR cannot connect (Not connected or Connection failed)"
    For wired, choose "USB Network"; for Wi-Fi, choose "WiFi Network" and fill in "PC IP"; then tap "Connect". Make sure the collection PC's Wi-Fi is off. See [Network connection](../common/pico4.md#pico-network) and [The app's screen](../common/pico4.md#pico-toolkit-ui).

??? failure "The headset shows \"Connected\" but the collection PC receives no pose"
    [Start the XenseVR PC Service](host-setup.md#35), then use `ConsoleDemo` in `/opt/apps/roboticsservice/` or `python -m lerobot.robots.taccap_gripper.check_tracker` to check for a pose with an `sn`. If none, confirm both trackers are on and [bound](../common/pico4.md#pico-tracker-bind).

??? failure "The tracker is matched to the wrong side / PC Service enumeration is unstable"
    Pin it with `--robot.tracker_serial=<SN>`, or check that the serial follows the odd-left, even-right rule; see [Reading a tracker SN](../common/pico4.md#pico-tracker-sn).

## Head camera {#head-camera}

??? failure "Fails with `... always records the headset ...` or `... does not record the headset ...`"
    Remove `--robot.enable_head_camera`. To record the headset use `--robot.type=xtac_umi_g1`; otherwise `--robot.type=bi_taccap_gripper`. See [Optional: head camera](recording.md#56).

??? failure "Recording the headset stops responding while waiting for the first frame"
    PC Service must be ≥ v0.2.0 and the headset app must be streaming. Check in order:

    ```bash
    # 1) the service deb version: needs ≥ 0.2.0
    dpkg -s xensevr-pc-service | grep -E '^(Version|Architecture):'
    # 2) does it expose the camera interface
    python -c "import xensevr_pc_service_sdk as xrt; print(hasattr(xrt, 'has_pico_camera_frame'))"
    ```

??? failure "`AttributeError: module 'xensevr_pc_service_sdk' has no attribute 'has_pico_camera_frame'`"
    An interface older than v0.2.0 is loaded. Check the version with `dpkg -s xensevr-pc-service | grep -E '^(Status|Version):'`, then:

    - Update to the release tag (see [Repo and submodule update](versions.md#repo-update)) and run `./setup_env.sh --install` again.
    - If still `False`, run `python -c "import xensevr_pc_service_sdk as x; print(x.__file__)"` to see which module is loaded.
    - If `Status` is not `install ok installed` (e.g. `deinstall ok config-files` remains), reinstall.

??? failure "Repeated left/right eye skew warnings in the log"
    The eyes' timestamps differ by more than `--robot.head_camera_pair_max_skew_ms`, so those frames may be out of sync. Reduce the load (e.g. `--robot.head_camera_eyes=left` to record one eye), or check the [Network connection](../common/pico4.md#pico-network).

??? failure "`head_camera_width/_height` reports an unsupported size, or connect reports a first-frame size mismatch"
    Only `640x480` (default), `1024x768` and `1280x960` are accepted, and the value must match the headset's actual output. Omit both flags by default; if the headset resolution was changed, contact [technical support](../common/reference.md#support). See [Optional: head camera](recording.md#56).

## Collecting and recording

??? failure "The command exits immediately: `--robot.id is required`"
    Add the station number, e.g. `lerobot-record --robot.type=bi_taccap_gripper --robot.id=0 ...`; see [`--robot.id` and the hardware manifest](recording.md#robot-id).

??? failure "On resume, the hardware does not match the dataset record"
    A gripper or sensor was replaced before `--resume`. This is not an error: the manifest starts a new epoch and logs `... recorded as a new epoch in .../hardware.json`. If the wrong device is plugged in, stop and reconnect the original.

??? failure "Resume fails with `refusing to resume it`"
    `--robot.id` differs from the dataset record. Resume with the original `--robot.id`, or create a new dataset with a different `--dataset.repo_id`.

??? failure "Recording terminates partway through with `ValueError: You must add one or several frames`"
    A **right arrow** pressed while the previous episode was saving was kept, so the next episode had zero frames. Upgrade to `0.0.7` or later. Use the key-press timestamps in the [session log](#logs) to investigate.

??? failure "`[stale_frames]` is printed after each reset phase, or a camera capture stall warning appears"
    A camera stalled, so **repeats of the old image** were recorded (the frame rate is unaffected):

    ```text
    [stale_frames] episode 3 [left_tactile_left] 45/1800 frames served stale (2.5%): 25 gap(s), longest 21 frame(s)
    ```

    - **Single-frame** repeats are normal.
    - Discard episodes with a **long contiguous run**, typically caused by the GPU encoder saturating while many cameras encode.
    - If it persists, work through [Not enough USB bandwidth](#usb-bandwidth) or record fewer cameras.

??? failure "The log shows `[slow_frame] ... overrun=`"
    A frame exceeded the frame budget (33.3ms at 30fps); Rerun is not the cause. `top_obs=` at the end of the line lists the slowest sensors; occasional overruns do not affect the data. If they persistently point to the same camera, work through [Not enough USB bandwidth](#usb-bandwidth); without an NVIDIA GPU, see [Recording on a collection PC with no NVIDIA GPU](recording.md#no-gpu). The full record is in the [session log](#logs).

??? failure "Recording stops partway through with `Device lost mid-recording`"
    A camera or the gripper encoder disconnected; the data so far is saved. The last 1–2 seconds of that episode are stale, so discard the whole episode. Check the screws, cable routing and USB port (if it recurs, see [Not enough USB bandwidth](#usb-bandwidth)), then `--resume`; see [Recording](recording.md#52).

??? failure "On a collection PC without a discrete GPU, recording fails at startup because the encoder cannot be opened"
    `lerobot-record ... --dataset.vcodec=libsvtav1 --dataset.streaming_encoding=false`; see [Recording on a collection PC with no NVIDIA GPU](recording.md#no-gpu).

??? failure "The encoder cannot keep up and dropped-frame warnings appear in the log"
    On `Encoder queue full … dropped N frame(s)`, increase `--dataset.encoder_threads`, use `--dataset.vcodec=auto`, or adjust `--dataset.encoder_queue_maxsize`; see [Streaming encoding](recording.md#54).

??? failure "The gripper opening is incorrect / it does not read 0 when closed"
    Recalibrate with `python third_party/taccap-gripper/python/examples/calibrate.py left` (or `right`); see [Gripper calibration (zero + travel)](calibration.md#41).

??? failure "Calibration reports `encoder-max calibration needs command set >= V2.1`"
    The firmware is too old (leader < 1.2.0). Upgrade the SDK first, flash the firmware per [Firmware OTA upgrade](versions.md#ota), then run `calibrate.py` again.

## Data and disk

??? failure "Collection slows down / the disk fills up"
    A bimanual setup can produce about 280MB/s of raw video. Record a few episodes to measure size and dropped frames, and check `df -h` regularly; see [Planning and estimating disk usage](dataset.md#storage-planning).

## Docker image {#docker}

This section applies only to the [Docker image](install.md#docker). For a busy serial port inside the container, see `Device or resource busy` above.

??? failure "`could not select device driver ... gpu` / no GPU visible inside the container"
    The NVIDIA Container Toolkit is missing or Docker was not restarted. Check with `docker run --rm --gpus all ubuntu:22.04 nvidia-smi`; if no GPU shows, reinstall the Toolkit and run `sudo systemctl restart docker`. The host driver must be ≥ 570.144. `install_customer.sh` installs the Toolkit automatically.

??? failure "`Unknown runtime specified nvidia`, `docker compose` does not start"
    `compose.yaml` uses `runtime: nvidia` (see [Graphics inside the container](install.md#docker-gui)), which must be registered first:

    ```bash
    sudo nvidia-ctk runtime configure --runtime=docker
    sudo systemctl restart docker
    docker info --format '{{json .Runtimes}}'     # nvidia must appear in the output
    ```

??? failure "Rerun does not start in the container: `Failed to create surface for any enabled backend` / Vulkan adapter errors, but `nvidia-smi` works"
    - As the host desktop user, run `xhost +si:localuser:root`; confirm `$DISPLAY` is non-empty.
    - `compose.yaml` must use `runtime: nvidia`, not `gpus: all` (which has no Vulkan; `vulkaninfo` reports `INCOMPATIBLE_DRIVER`); if the runtime is not registered, see the previous entry.
    - Confirm that `vulkaninfo --summary` inside the container recognizes the GPU.

??? failure "`pull access denied ... 'docker login'`, or the old image is still pulled after changing `LEROBOT_IMAGE_TAG`"
    The image is public; no login is needed. In the `docker compose` directory, run `docker compose config --images` to see the image name, check `LEROBOT_IMAGE` in `.env` (default `ghcr.io/xenserobotics-ai/xense-taccap-lerobot`), then `docker compose pull`; see [Pin a version before you record](install.md#docker-pin).

??? failure "Entering the container prints `groups: cannot find name for group ID <n>`"
    Harmless; ignore it.

??? failure "Images `0.0.5` and earlier: `mamba activate` reports `Shell not initialized`; recording exits at startup with `FileNotFoundError: 'spd-say'`; exported `.mp4` files report `Permission denied`"
    Fixed from `0.0.6`; upgrade the image (see [Pin a version before you record](install.md#docker-pin)). If you keep an old image:

    - The environment is already active; before switching manually, run `eval "$(mamba shell hook --shell bash)"`.
    - Add `--play_sounds=false` when recording.
    - Video files are readable only by root; copy them as root and `chown` per [Where the data lives](install.md#docker-data). Do not use `--user`.

??? failure "The host sees the tactile sensors, but the container does not"
    Enter the container with `docker compose run --rm xense-taccap` and check the nodes with `ls /dev/v4l/by-id/*GSPS*`. If empty, re-plug the USB hub on the host and run `sudo udevadm settle --timeout=20`.

??? failure "After a container restart, sensor configuration is re-read and startup slows"
    The `xensesdk-cache` volume was deleted. Keep the volume; see [Where the data lives](install.md#docker-data).

---

If the problem persists, collect the complete error, the self-check output (`scan_grippers` side / role / firmware_sn), versions and the reproducing command, and report via [Support and feedback](../common/reference.md#support).
