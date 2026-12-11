# Setup and self-check

Complete the four steps below in order before putting the gripper to work. For wiring see [Follower gripper mounting and connection](../common/gripper.md#follower-install); **connect both USB Type-C and 24V**.

## 1. Install the SDK and set up the host {#install}

Do this once on every computer that runs the SDK, the same way for the Backpack Kit and the Developer Kit. Requires Ubuntu 22.04 or 24.04 (x86_64).

Computers with the Developer Kit collection environment (v0.1.6) already have SDK 0.5.1 (`third_party/taccap-gripper` in the data-collection repository): skip steps 1–5, go to that directory inside the collection environment and start from [step 6](#host).

### Step 1: install Miniforge (mamba) {#miniforge}

Skip if `mamba --version` prints a version. Otherwise:

```bash
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh
```

Press Enter through the prompts and type `yes` for the license and for shell initialization. Then **close the terminal and open a new one**.

### Step 2: install system packages {#apt}

```bash
sudo apt update
sudo apt install -y git curl v4l-utils
```

`v4l-utils` provides `v4l2-ctl`, used to inspect the wrist camera.

### Step 3: download the SDK {#clone}

```bash
cd ~
git clone --branch v0.5.1 https://github.com/XenseRobotics-AI/taccap-gripper.git
cd TacCap-Gripper
```

The example scripts live in this directory; **do not delete it**.

### Step 4: create the mamba environment {#env}

```bash
mamba env create -f environment.yml
mamba activate taccap
```

This creates the `taccap` environment (compiler, CMake, OpenCV, Python 3.12, the visuotactile SDK `xensesdk` and the viewer `rerun-sdk`) in a few minutes. From then on, **run `mamba activate taccap` first in every new terminal**; the prompt starts with `(taccap)` when it is active.

### Step 5: build and install the SDK {#build}

From the `TacCap-Gripper` directory, inside the `taccap` environment (takes a few minutes):

```bash
uv pip install -e . --no-build-isolation
python -c "import xense.taccap as t; print(t.hello())"
```

It should print `taccap-gripper OK; version 0.5.1`.

!!! warning "Build errors or the wrong version"
    - Run `mamba activate taccap` before installing, and keep `--no-build-isolation`.
    - Version is not 0.5.1: the terminal is loading an SDK from elsewhere. Open a new terminal, run only `mamba activate taccap` and try again.

### Step 6: host setup (miss one and the gripper will not connect) {#host}

Run the three items in [Host setup · Required on first use](../pc/host-setup.md#first-use) (Backpack Kit users too): remove `brltty`; add the current user to the `dialout` (serial) and `video` (camera) groups; install the udev rule that keeps ModemManager off the port. Then **log out and back in** (or reboot), connect the gripper and check:

```bash
dpkg -l brltty | grep ^ii                    # no output = brltty removed
groups | grep -o -E "dialout|video"          # should print both dialout and video
udevadm info -q property -n /dev/ttyACM0 | grep ID_MM_DEVICE_IGNORE   # should be ID_MM_DEVICE_IGNORE=1
```

Run all later commands from the `TacCap-Gripper` directory (`third_party/taccap-gripper` in the Developer Kit collection environment), inside the activated environment.

## 2. Find the device {#discover}

After power-on, wait for the gripper to open and close once and stop (about 10 seconds), then run:

```bash
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.side, g.role, g.firmware_sn)"
```

One line per gripper. A follower gripper shows `Role.Follower` and a serial number ending in `s`, for example:

```text
Side.Left Role.Follower TCGU01A24A0001s
```

Example scripts select a gripper by `left`, `right` or the full serial number; with only one connected you can omit it.

!!! warning "When leader and follower grippers are on the same PC, use the full serial number"
    `left` / `right` only distinguish side, not role. With a leader and a follower on the same side the script reports an error; with only a leader connected, the control scripts open it as if it were the follower.

!!! danger "Do not scan while a collection or control program is running"
    Scanning (including at every example script's startup) interrupts other running programs, and a follower gripper that is holding something releases its torque. Stop other programs first.

## 3. Self-check {#self-check}

```bash
python python/examples/follower_status.py left
```

The script is read-only and does not drive the motor. Lines to check in normal output (parts omitted):

```text
[fw] FirmwareVersion(1.3.1.0)
...
[归一化] g.position() = 0.9183
...
[故障] 电机 0x00000000  锁存 0x00000000  固件 0x00000000
...
  299 帧 / 3.01 s = 99.5 Hz
  固件状态时间戳推进 3005 ms,墙钟 3006 ms  OK
```

| Check | Normal | If not normal |
|---|---|---|
| `[fw]` | 1.3.1 | Must be 1.3.1 or later; otherwise [upgrade the firmware](firmware.md#mcu-ota) first. Below 1.2.11 prints an upgrade prompt; below 1.2.5 exits with an error |
| `[归一化]` (normalized) | Between 0 and 1 | Reports `not calibrated`: clear the area around the fingers and power-cycle |
| `[故障]` (fault) | All 0 | See [Troubleshooting](troubleshooting.md#fault) |
| `[开流读]` (stream read) | About 100Hz, shows `OK` | Power-cycle and retry; if still abnormal, see [Troubleshooting](troubleshooting.md#self-check) |

## 4. Motion check {#motion-check}

Use the keyboard console to move the follower gripper once:

```bash
python python/examples/gripper_console.py left
```

!!! danger "This drives the real motor"
    Clear the space around the fingers, keep your hands away, and be ready to pull the 24V.

The console's top line shows the gripper and its motion safety envelope; the line below is live data:

| Check | Normal |
|---|---|
| Top `envelope:` | Ends with `ENFORCED`: firmware torque and overheating protection is active; `未生效` (not in effect) means the firmware is too old, so [upgrade it](firmware.md#mcu-ota) first |
| `Act[0-1]` | Near 1 after `o`, near 0 after `c`; `N/A` means not calibrated, so power-cycle |
| `Torq(+闭合)` | Near 0 when opening and closing empty; with a pen between the fingers press `c`: it settles at 1.1N·m and stops rising |
| `Temp(C)` | Near room temperature; rises slowly while gripping, and above 90°C the firmware lowers the torque automatically |
| `State` | `EN` while moving; for `FAULT` and the like see [Troubleshooting](troubleshooting.md#fault) |

`q` quits; all keys are in [Keyboard control](control.md#first-motion). If every check passes, the gripper is ready; next, see [Motion control](control.md).
