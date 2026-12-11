# Firmware and motor upgrades

The follower gripper has two firmware images: **gripper firmware** (bundled with the SDK) and **motor firmware** (from technical support; upgrade only when they ask). If both need upgrading, flash the gripper firmware first.

## Check the version {#check-version}

The gripper firmware version is the `[fw]` line of the [self-check](setup.md#self-check) output; for motor firmware see [Motor firmware version](#motor-version).

| Gripper firmware version | Notes |
|---|---|
| 1.3.3 | Bundled with SDK 0.5.2, for the **RS00 follower**; command set V2.12. Fixes lost IMU samples at 1125Hz and occasional motor re-enable after disabling. |
| 1.3.1 | Bundled with SDK 0.5.0 / 0.5.1, for the **EL05 follower**; command set V2.11. Separate fisheye calibration for 640×480 and 1920×1080; adds IMU calibration and magnetometer capture; improves initialization and homing. |
| 1.2.17 | Bundled with SDK 0.4.5 / 0.4.6; upgrade to 1.3.1. Device timestamps use a 1MHz timebase; host needs SDK 0.4.5 or newer |
| 1.2.16 | Bundled with SDK 0.4.3 / 0.4.4, fine to use |
| 1.2.11 – 1.2.15 | Usable, upgrade recommended |
| 1.2.5 – 1.2.10 | Opens, but the SDK prompts an upgrade; an occasional control-port overflow stops command reception and drops the grip force. **Upgrade required** |
| Below 1.2.5 | The SDK refuses to open it; upgrade first |

## Upgrade the gripper firmware {#mcu-ota}

!!! danger "Flashing the wrong firmware leaves a gripper that will not start"
    Follower grippers take only `slave` firmware and leader grippers only `master` firmware; a wrong flash requires factory repair. **Before flashing, confirm the serial number ends in `s`.**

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

- With several followers connected, add the side after the role to flash just one: `python python/examples/ota_update.py slave left` (SDK 0.5.0 and later).
- Use the SDK for your model: SDK 0.5.2 for the RS00 (flashes 1.3.3), SDK 0.5.1 for the EL05 (flashes 1.3.1).
- Flashing takes about one second, then the gripper restarts automatically.
- Upgrading to 1.3.1 or later keeps motor parameters, motor model, gripper settings and the existing 640×480 calibration; older units have an empty 1920×1080 slot, so calibrate that resolution before use.
- The script refuses to flash firmware that does not match the gripper's role. **Do not force it with `--force`.**
- An interrupted flash does no damage; the original firmware keeps running, so flash again.

### You must power-cycle after flashing {#power-cycle}

**Unplug the 24V power cable, wait about 2 seconds and plug it back in; leave USB connected.** The main board and motor both run on 24V, so unplugging USB alone does not restart them. Without a power-cycle the gripper looks normal but silently loses data.

## Upgrade the motor firmware {#motor-ota}

Requires gripper firmware 1.2.8 or later; the motor stays mounted.

1. Switch the motor into upgrade mode:

    ```bash
    python -c "import xense.taccap as t
    g = t.FollowerGripper(t.find_follower().mcu_device)
    g.motor.switch_protocol(t.MotorProtocol.Private)"
    ```

2. Power-cycle (unplug and replug the 24V).
3. Flash the firmware file provided by technical support:

    ```bash
    python python/examples/motor_ota_update.py el05-1.0.5.0.4.bin left --model EL05
    ```

    This is the EL05 example; for an RS00 motor, use the RS00 firmware file from technical support. Type `yes` to start; at `confirm the nameplate`, check that the motor nameplate matches the model.

4. Power-cycle. If the gripper opens and closes once by itself, the upgrade succeeded. With gripper firmware 1.2.14 or later, the script records the new motor firmware version in the gripper so you can [check it](#motor-version) later.

- If the script says the motor is still in upgrade mode, or the gripper does not open and close by itself after a power-cycle, switch back with the command below and power-cycle; otherwise the follower gripper cannot be controlled:

    ```bash
    python -c "import xense.taccap as t
    g = t.FollowerGripper(t.find_follower().mcu_device)
    g.motor.switch_protocol(t.MotorProtocol.Mit)"
    ```

- If the script reports `no reply`, power-cycle and flash again.

## Motor firmware version {#motor-version}

| Motor | Minimum motor firmware | Symptom on older versions |
|---|---|---|
| RS00 | 0.0.3.32 | Motion jitter |
| EL05 | 1.0.5.0.4 (bundled with the SDK) | Irregular speed feedback |

The SDK ships EL05 motor firmware **1.0.5.0.4** but not RS00 motor firmware. When needed, get the file from [technical support](../common/reference.md#support).

Check the version (requires gripper firmware 1.2.14 or later; do not run during control, as the read may stop the motor):

```bash
python -c "import xense.taccap as t
g = t.FollowerGripper(t.find_follower().mcu_device)
print(g.motor.motor_version())"
```

The output looks like `MotorVersion(1.0.5.0.4, flash: ...)`; `flash` means the value is the record stored in the gripper. `invalid` means the gripper has no record yet; contact technical support.
