# Follower gripper troubleshooting

Run the [self-check](setup.md#self-check) first. Here, **power-cycle** means unplugging the 24V cable for about 2 seconds; leave USB connected.

## Device cannot be found or opened {#connect}

??? failure "A scan does not find the follower gripper"
    - Connect USB and 24V; `lsusb` should list `1a86:55d2`. If not, try another cable or USB port.
    - Complete [host setup](setup.md#host).
    - Close collection and other programs using the gripper, then scan again.
    - If it still shows `Role.Unknown` or an empty serial number, contact [technical support](../common/reference.md#support).

??? failure "Error `2 plugged-in grippers report side=Left`"
    A leader and a follower are connected on the same side. Use the follower's full serial number, e.g. `follower_status.py TCGU01A24A0001s`.

??? failure "Error `从爪固件版本过低,必须升级后才能使用本 SDK` (follower firmware too old)"
    Firmware is below 1.2.5. [Upgrade the gripper firmware](firmware.md#mcu-ota), then power-cycle.

??? failure "Warning `从爪固件 ... 低于 1.2.11` or `follower firmware ... is below 1.2.11`, or the gripper stops responding and grip force drops during control"
    Old firmware stops receiving commands after a control-port overflow. [Upgrade the gripper firmware](firmware.md#mcu-ota) to 1.3.3, then power-cycle.

??? failure "`hello()` does not show 0.5.2, or `import` fails"
    Wrong environment active, SDK not rebuilt, or submodule not updated.

    - Standalone SDK: in a new terminal run `mamba activate taccap`, then redo the [build and install](setup.md#build) in `TacCap-Gripper`.
    - Developer Kit collection environment: move the SDK submodule to v0.5.2 and rerun the install script as in [Repository and submodule updates](../pc/versions.md#repo-update). `git submodule update` alone returns it to v0.5.1, the version pinned by v0.1.6. For cloning see [Clone the repo and its submodules](../pc/install.md#22).

## Self-check anomalies {#self-check}

??? failure "Error `gripper config is not calibrated`"
    Power-on calibration did not finish (fingers blocked or 24V not connected). Clear the fingers, connect 24V and power-cycle; retry after they open and close once.

??? failure "The data frame rate is well below 100Hz, or `OK` is not shown"
    Close other programs using the gripper, try another cable or USB port, power-cycle, and run the self-check again.

??? failure "`get_spec()` shows a motor model other than RS00"
    Stop using the gripper and contact [technical support](../common/reference.md#support).

??? failure "Motor CAN ID warning on open, or force-position control does not close fully"
    The motor CAN ID must be 17 (left) / 18 (right), not the factory default 127. Contact [technical support](../common/reference.md#support) to set it.

## Errors when starting control {#start-errors}

??? failure "Error `ValueError: ... exceeds ...` or `RuntimeError: ... stored motor startup torque limit ...`"
    A configured torque exceeds the motor's rating. Generate the config with `for_spec(g.motor.get_spec())` and keep the grip force at or below 3.6N·m. If the error persists, contact [technical support](../common/reference.md#support).

??? failure "Error `SysBusy` immediately after power-on, or the motor does not respond"
    The gripper calibrates itself for about 10 seconds after power-on. Start control after it opens, closes once and stops.

## Problems during motion {#fault}

??? failure "The controller enters `FAULT`"
    Check `c.snapshot().fault_reason`:

    - `motor status stream stale`: data stream lost, usually from a USB disconnect or 24V drop. Check wiring, then power-cycle.
    - `motor status reports a fault`: run `print(g.motor.fault_report())` for details.
    - Other: record the exact message.

    Once resolved, call `g.motor.clear_fault()` and `c.reset()` to continue. If it recurs, contact [technical support](../common/reference.md#support) and include the output of `fault_report()`.

??? failure "While gripping a hard object, the gripper suddenly releases and USB disconnects"
    Outdated firmware: the motion safety envelope is not in effect. Power-cycle, [upgrade the firmware](firmware.md#mcu-ota), confirm `ENFORCED` in the [motion check](setup.md#motion-check), and check that the 24V adapter meets the specification.

??? failure "The grip force drops after gripping for a long time"
    The firmware reduces output as the motor heats up; this is protection, not a fault. Lower the grip force or shorten the hold; see [Motion control](control.md#force-position).

??? failure "Starting another script causes the gripper under control to release"
    Scripts scan for devices at startup, which interrupts the control program. Do not start other gripper programs or example scripts during control.
