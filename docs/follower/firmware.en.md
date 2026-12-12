# Firmware and motor upgrades

The follower gripper has two firmware images: **gripper firmware** (bundled with the SDK) and **motor firmware** (from technical support; upgrade only when they ask). If both need upgrading, flash the gripper firmware first.

## Check the version {#check-version}

The gripper firmware version is the `[fw]` line of the [self-check](setup.md#self-check) output; for motor firmware see [Motor firmware version](#motor-version).

| Gripper firmware version | Notes |
|---|---|
| 1.3.3 | Current; bundled with SDK 0.5.2, command set V2.12 |
| 1.3.1 | Bundled with SDK 0.5.0 / 0.5.1 |
| 1.2.17 | Bundled with SDK 0.4.5 / 0.4.6; upgrade to 1.3.3 |
| 1.2.16 | Bundled with SDK 0.4.3 / 0.4.4, fine to use |
| 1.2.11 – 1.2.15 | Usable, upgrade recommended |
| 1.2.5 – 1.2.10 | The SDK prompts an upgrade; the gripper may miss commands and lose grip force. **Upgrade required** |
| Below 1.2.5 | The SDK refuses to open it; upgrade first |

## Upgrade the gripper firmware {#mcu-ota}

!!! danger "Flashing the wrong firmware leaves a gripper that will not start"
    Follower grippers take only `slave` firmware and leader grippers only `master` firmware; a wrong flash requires factory repair. **Before flashing, confirm the serial number ends in `s`.**

Flash with SDK 0.5.2 (installs 1.3.3):

```bash
# 1. Confirm the serial number ends in s
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.side, g.role, g.firmware_sn)"

# 2. Flash and confirm when prompted (with only one follower gripper connected)
python python/examples/ota_update.py slave

# 3. Power-cycle (see below)

# 4. Run the self-check to confirm the version
python python/examples/follower_status.py left
```

- With several followers connected, add the side after the role to flash just one: `python python/examples/ota_update.py slave left`.
- Flashing takes about one second, then the gripper restarts automatically. Motor parameters, gripper settings and the 640×480 calibration are kept; on units with an empty 1920×1080 slot, calibrate that resolution before using it.
- If the script refuses to flash, **do not force it with `--force`.**
- An interrupted flash does no damage; just flash again.

### You must power-cycle after flashing {#power-cycle}

**Unplug the 24V power cable, wait about 2 seconds and plug it back in; leave USB connected.** Unplugging USB alone does not restart the gripper; without a power-cycle it looks normal but loses data.

## Upgrade the motor firmware {#motor-ota}

Requires gripper firmware 1.2.8 or later; the motor stays mounted. RS00 motor firmware is not bundled with the SDK; get it from [technical support](../common/reference.md#support).

One upgrade **runs the same command twice**, with a power-cycle after each run:

```bash
python python/examples/motor_ota_update.py rs00-0.0.3.32.bin left
```

1. First run: the script switches the motor to its private protocol and exits. Type `yes` to confirm, then power-cycle and wait about 10 seconds.
2. Second run: the script flashes, verifies and records the new version in the gripper; the RS00 returns to the MIT protocol by itself. Type `yes` to confirm, then power-cycle.
3. If the gripper opens and closes once after power-on, the upgrade succeeded.

Keep the image's original file name; the script checks the motor model and version against it. If a run stops with the motor still on the private protocol, the follower cannot be controlled; switch back to MIT with the command below and power-cycle:

```bash
python python/examples/motor_ota_update.py --to-mit left
```

## Motor firmware version {#motor-version}

| Motor | Minimum motor firmware | Symptom on older versions |
|---|---|---|
| RS00 | 0.0.3.32 | Motion jitter |

Check the version (requires gripper firmware 1.2.14 or later; do not run during control, as the read may stop the motor):

```bash
python -c "import xense.taccap as t
g = t.FollowerGripper(t.find_follower().mcu_device)
print(g.motor.motor_version())"
```

The output looks like `MotorVersion(0.0.3.32, flash: ...)`; `flash` means the value is the record stored in the gripper. `invalid` means there is no record yet; contact technical support.
