# Host setup

Three one-time host settings, the left/right assignment rules, and starting the XenseVR PC Service.

## Required on first use {#first-use}

!!! danger "All three settings are required, or the gripper may fail to connect"
    Before a new host first connects a gripper (leader, follower or SDK only), run:

    ```bash
    sudo apt purge -y brltty                     # 1. remove brltty
    sudo usermod -aG dialout,video "$USER"       # 2. join the dialout / video groups
    sudo tee /etc/udev/rules.d/99-taccap-ignore-modemmanager.rules >/dev/null <<'EOF'
    # XTac UMI G1 MCUs are CH343 USB-serial (1a86:55d2); keep ModemManager off them
    ACTION=="add|change", SUBSYSTEMS=="usb", ATTRS{idVendor}=="1a86", ENV{ID_MM_DEVICE_IGNORE}="1"
    EOF
    sudo udevadm control --reload-rules && sudo udevadm trigger   # 3. keep ModemManager off
    ```

    Then **log out and back in** (dialout membership applies to new sessions only), re-plug the gripper and verify each item below.

## Remove brltty {#brltty}

`brltty` (Ubuntu's default braille display driver) claims `1a86` USB serial devices, so the gripper port cannot be opened. The udev rule does not stop it; remove it.

Verify: `dpkg -l brltty | grep ^ii` prints nothing. Re-plug the gripper afterwards.

## Serial permissions (dialout) {#31}

The gripper MCU enumerates as `/dev/ttyACM*`, owned by group `dialout`. Outside that group the SDK lists the gripper but cannot open the port; `scan_grippers()` reports `role=Unknown` with an empty `firmware_sn`:

```text
RuntimeError: No leader gripper discovered for the left side.
# underneath: IoError: SerialBus: open(/dev/serial/by-id/...): Permission denied
```

!!! warning "Log in again after changing groups"
    The current terminal keeps the old permissions. Log out and back in (or run `newgrp dialout`) and re-plug the gripper before verifying.

Verify: run the [self-check command](quickstart.md#self-check); `role` is `Leader`/`Follower` and `firmware_sn` is non-empty. If `firmware_sn` stays empty after fixing permissions, do not infer the firmware version from it; see [Troubleshooting](troubleshooting.md).

## Stop ModemManager grabbing the port (udev) {#32}

The gripper MCU is a CH343 USB-serial device (`1a86:55d2`, CDC-ACM). On every hot-plug, ModemManager (the default cellular-modem service on Ubuntu/GNOME) probes the new port and holds it for a few seconds, so connecting fails:

```text
IoError: SerialBus: open(/dev/serial/by-id/usb-1a86_USB_Dual_Serial_..-if02): Device or resource busy
```

- **Symptom**: the first launch works; relaunching right after changing ports reports busy. Unrelated to tactile, camera or bandwidth.
- **Stopgap**: wait about 3s after plugging in before launching.
- **Permanent fix**: the udev rule [above](#first-use); real modems are unaffected. The [Docker image](install.md#docker)'s `install_customer.sh` already installs it.
- **Revert**: delete the rule file and reload. A dedicated host without a cellular module can also run `sudo systemctl disable --now ModemManager`.

Verify:

```bash
udevadm info -q property -n /dev/ttyACM0 | grep ID_MM_DEVICE_IGNORE   # -> ID_MM_DEVICE_IGNORE=1
mmcli -L                                                               # gripper no longer listed
```

## Device auto-discovery and the odd-left/even-right rule {#33}

All devices are assigned to `left`/`right` automatically by serial number and USB topology; no serials need to be entered.

| Device | Grammar | Example |
|---|---|---|
| Gripper | `TCGU01<batch><line><seq><m\|s>` | `TCGU01A24Z0002m` |
| Tactile | `GSPS01<batch><line><seq>` | `GSPS01A25Z0011` |
| Camera | `XC<batch><line><seq><m\|s>` | `XCA24Z0007m` |

`<seq>` is 4 digits; last digit odd → left, even → right. This applies to grippers, wrist cameras and the two fingertip tactile sensors on one gripper. `m` → leader gripper, `s` → follower gripper.

- **Tactile**: maps to `{side}_tactile_{left,right}`. The two GSPS sensors on a gripper's USB hub belong to that gripper, whose side comes from its firmware SN (the side in `scan_grippers()` output), not the CH343 `mcu_serial`.
- **Tracker**: the SN looks like `PC2310MLL3200496G`; the digit before the trailing `G` is odd-left / even-right, so this `6` is right. The headset does not show the SN; see [Reading a tracker SN](../common/pico4.md#pico-tracker-sn).
- **Errors**: a non-conforming serial, the wrong count on a side, two fingertip sensors on one side, two grippers claiming one tactile side, or a tactile hub with no gripper all fail immediately, naming the hub/serial. Duplicates are reported before gaps; if a side is empty, check the other side for an extra device first.

### USB bandwidth budget {#usb-budget}

If a camera will not open, check bandwidth first. Each UVC camera reserves a share of isochronous bandwidth: a USB 2.0 bus has 480 Mbit/s, about 384 Mbit/s of it for isochronous transfers. A bimanual setup has six cameras (four tactile + two wrist cameras), plus the laptop's built-in webcam.

```bash
lsusb -t
```

- **Count cameras**: each `480M` `root_hub` is one budget. Three per bus on two buses is comfortable; six on one bus must be tested.
- **USB 3 ports**: tactile sensors and wrist cameras are USB 2.0 devices, so a blue USB 3 port still uses that controller's USB 2.0 bus. Splitting requires another host controller (Thunderbolt / USB4 docks have one; plain hubs do not).
- **Error**: `Not enough bandwidth for altsetting N` in the kernel log; diagnosis in [Troubleshooting · Not enough USB bandwidth](troubleshooting.md#usb-bandwidth).

## Start the XenseVR PC Service {#35}

Collection reads tracker poses from the XenseVR PC Service (RoboticsService) daemon. Headset and tracker setup: [Pico4 headset and tracker setup](../common/pico4.md).

```bash
/opt/apps/roboticsservice/runService.sh
```

- **Docker**: the [Docker image](install.md#docker) starts the service automatically; set `START_XENSEVR_SERVICE=0` if you do not use trackers.
- **Naming**: the headset app is **XTac UMI XR**; the host service is **XenseVR PC Service**. The package `XenseVR-PC-Service_<version>_amd64.deb` installs into `/opt/apps/roboticsservice/`, and the Python package is `xensevr_pc_service_sdk`.
- **Single instance**: starting a second one fails or conflicts.
- **Data**: collection uses the service's tracker poses (identified by `sn`) and head pose (paired with the [headset's stereo frames](recording.md#56)).
- **Headset frames**: they share one connection with the trackers; if the service is down, neither works. Headset frames need service v0.2.0 or later (see [You must upgrade to the latest versions](versions.md#required)); tracker-only use works with any version.
- **Demos**: `ConsoleDemo` / `RobotDemoQt` in the service directory confirm the headset is discovered and tracking data is valid (same runtime environment as the service required).

## Power-on sequence {#36}

Follow [Quickstart · Power on and connect](quickstart.md#power-on). For a bimanual setup, check the [USB bandwidth budget](#usb-budget) before plugging in.
