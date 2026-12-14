# Host setup

## Required on first use {#first-use}

!!! danger "All three settings are required, or the gripper may fail to connect"
    Before a new host first connects a gripper, run:

    ```bash
    sudo apt purge -y brltty                     # 1. remove brltty
    sudo usermod -aG dialout,video "$USER"       # 2. join the dialout / video groups
    sudo tee /etc/udev/rules.d/99-taccap-ignore-modemmanager.rules >/dev/null <<'EOF'
    # XTac UMI G1 MCUs are CH343 USB-serial (1a86:55d2); keep ModemManager off them
    ACTION=="add|change", SUBSYSTEMS=="usb", ATTRS{idVendor}=="1a86", ENV{ID_MM_DEVICE_IGNORE}="1"
    EOF
    sudo udevadm control --reload-rules && sudo udevadm trigger   # 3. keep ModemManager off
    ```

    Then **log out and back in**, re-plug the gripper and verify each item below.

## Remove brltty {#brltty}

Ubuntu's default braille driver `brltty` grabs the gripper serial port and must be removed. Verify: `dpkg -l brltty | grep ^ii` prints nothing.

## Serial permissions (dialout) {#31}

The gripper port `/dev/ttyACM*` belongs to group `dialout`. Outside that group, `scan_grippers()` reports `role=Unknown` with an empty `firmware_sn`:

```text
RuntimeError: No leader gripper discovered for the left side.
# underneath: IoError: SerialBus: open(/dev/serial/by-id/...): Permission denied
```

!!! warning "Log in again after changing groups"
    Log out and back in (or run `newgrp dialout`) and re-plug the gripper before verifying.

Verify: run the [self-check command](quickstart.md#self-check); `role` is `Leader`/`Follower` and `firmware_sn` is non-empty. If it stays empty, see [Troubleshooting](troubleshooting.md).

## Stop ModemManager grabbing the port (udev) {#32}

On every hot-plug, ModemManager holds the gripper port for a few seconds, so connecting fails:

```text
IoError: SerialBus: open(/dev/serial/by-id/usb-1a86_USB_Dual_Serial_..-if02): Device or resource busy
```

- **Symptom**: the first launch works; relaunching right after changing ports reports busy.
- **Stopgap**: wait about 3s after plugging in before launching.
- **Permanent fix**: the udev rule [above](#first-use) (already installed by `install_customer.sh` in the [Docker image](install.md#docker)).
- **Revert**: delete the rule file and reload. A host without a cellular module can also run `sudo systemctl disable --now ModemManager`.

Verify:

```bash
udevadm info -q property -n /dev/ttyACM0 | grep ID_MM_DEVICE_IGNORE   # -> ID_MM_DEVICE_IGNORE=1
mmcli -L                                                               # gripper no longer listed
```

## Device auto-discovery and the odd-left/even-right rule {#33}

Devices are assigned to `left`/`right` automatically by serial number and USB topology.

| Device | Grammar | Example |
|---|---|---|
| Gripper | `TCGU01<batch><line><seq><m\|s>` | `TCGU01A24Z0002m` |
| Tactile | `GSPS01<batch><line><seq>` | `GSPS01A25Z0011` |
| Camera | `XC<batch><line><seq><m\|s>` | `XCA24Z0007m` |

`<seq>` last digit odd → left, even → right; `m` → leader gripper, `s` → follower gripper.

- **Tactile**: maps to `{side}_tactile_{left,right}` and belongs to the gripper on the same USB hub, taking its side.
- **Tracker**: odd/even by the digit before the trailing `G`, so `PC2310MLL3200496G` is right. [Reading a tracker SN](../common/pico4.md#pico-tracker-sn).
- **Errors**: a non-conforming serial, the wrong count on a side, or a tactile ownership conflict fails immediately, naming the hub/serial. If a side is empty, check whether the other side has an extra device.

### USB bandwidth budget {#usb-budget}

If a camera will not open, check bandwidth first. A bimanual setup has six USB 2.0 cameras (four tactile + two wrist), and each USB 2.0 bus has about 384 Mbit/s available.

```bash
lsusb -t
```

- **Allocation**: each `480M` `root_hub` is one bus. Three per bus on two buses is comfortable; six on one bus must be tested.
- **USB 3 ports**: add no bandwidth. Splitting requires another host controller (e.g. a Thunderbolt / USB4 dock; a plain hub does not help).
- **Error**: `Not enough bandwidth for altsetting N` in the kernel log; see [Troubleshooting · Not enough USB bandwidth](troubleshooting.md#usb-bandwidth).

## Start the XenseVR PC Service {#35}

Collection reads tracker poses from the XenseVR PC Service; start it before each session. Headset setup: [Pico4 headset and tracker setup](../common/pico4.md).

```bash
/opt/apps/roboticsservice/runService.sh
```

- **Docker**: the [Docker image](install.md#docker) starts the service automatically; set `START_XENSEVR_SERVICE=0` if you do not use trackers.
- **Install**: `XenseVR-PC-Service_<version>_amd64.deb` installs into `/opt/apps/roboticsservice/`.
- **Single instance**: run only one.
- **[Headset frames](recording.md#56)**: share this service with the trackers and need service v0.2.0 or later (see [You must upgrade to the latest versions](versions.md#required)).
- **Diagnostics**: `ConsoleDemo` / `RobotDemoQt` in the service directory confirm the headset and tracking data are working.

## Power-on sequence {#36}

Follow [Quickstart · Power on and connect](quickstart.md#power-on). For a bimanual setup, check the [USB bandwidth budget](#usb-budget) first.
