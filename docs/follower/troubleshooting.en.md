# Follower gripper troubleshooting

Run the [self-check](setup.md#self-check) first; its output identifies most problems. Here, **power-cycle** means unplugging the 24V cable for about 2 seconds; leave USB connected.

## Device cannot be found or opened {#connect}

??? failure "A scan does not find the follower gripper"
    - Connect USB and 24V; `lsusb` should list `1a86:55d2`. If not, try another cable or USB port.
    - Complete [host setup](setup.md#host) (remove `brltty`, join the `dialout` group and log in again, install the ModemManager udev rule).
    - Close collection and other programs using the gripper, then scan again.
    - If it still shows `Role.Unknown` or an empty serial number, contact [technical support](../common/reference.md#support).

??? failure "The script reports `2 plugged-in grippers report side=Left`"
    **Cause**: a leader and a follower are connected on the same side.

    **Fix**: use the follower's full serial number, e.g. `follower_status.py TCGU01A24A0001s`.

??? failure "Error `从爪固件版本过低,必须升级后才能使用本 SDK` (follower firmware too old, must be upgraded to use this SDK)"
    **Cause**: firmware below the minimum 1.2.5; the SDK refuses to open it.

    **Fix**: [upgrade the gripper firmware](firmware.md#mcu-ota), then power-cycle.

??? failure "Warning `从爪固件 ... 低于 1.2.11` or `follower firmware ... is below 1.2.11`, or the gripper stops responding and grip force drops during control"
    **Cause**: before 1.2.11, an occasional control-port overflow stops command reception for good (data is still reported); grip force drops and the fingers loosen.

    **Fix**: [upgrade the gripper firmware](firmware.md#mcu-ota) to the version bundled with the SDK, then power-cycle.

??? failure "`hello()` shows a version that does not match the follower model (0.5.2 for RS00, 0.5.1 for EL05), or `import` fails"
    **Cause**: wrong environment active, SDK not rebuilt, or (Developer Kit collection environment) submodule not updated.

    **Fix**:

    - Standalone SDK: in a new terminal run `mamba activate taccap`, then redo the [build and install](setup.md#build) in `TacCap-Gripper`.
    - Developer Kit collection environment: from the data-collection repository root, update the submodules and rerun the install script; see [Clone the repo and its submodules](../pc/install.md#22):

    ```bash
    git submodule update --init --recursive
    ./setup_env.sh --install
    ```

## Self-check anomalies {#self-check}

??? failure "Error `gripper config is not calibrated`"
    **Cause**: power-on calibration did not finish, usually because the fingers were blocked or 24V was not connected.

    **Fix**: clear the fingers, connect 24V and power-cycle; retry after they open and close once.

??? failure "The data frame rate is well below 100Hz, or `OK` is not shown"
    **Fix**: close other programs using the gripper, try another cable or USB port, power-cycle, and run the self-check again.

??? failure "`get_spec()` shows a motor model that does not match the nameplate"
    `get_spec()` should match the nameplate: RS00 (current) or EL05 (earlier).

    **Fix**: if not, stop using the gripper and contact [technical support](../common/reference.md#support).

??? failure "An RS00 follower warns about the motor CAN ID on open, or force-position control does not close fully"
    **Cause**: the RS00 follower's motor CAN ID must be 17 (left) / 18 (right), not the factory default 127. The EL05 is unaffected.

    **Fix**: contact [technical support](../common/reference.md#support) to set it.

## Errors when starting control {#start-errors}

??? failure "Error `ValueError: ... exceeds ...` or `RuntimeError: ... stored motor startup torque limit ...`"
    **Cause**: a configured torque exceeds the motor's rating.

    **Fix**: generate the config with `for_spec(g.motor.get_spec())` and keep the grip force within the continuous stall rating (RS00 3.6N·m, EL05 1.1N·m). If the error persists, contact [technical support](../common/reference.md#support).

??? failure "Error `SysBusy` immediately after power-on, or the motor does not respond"
    **Cause**: the gripper calibrates itself for about 10 seconds after power-on.

    **Fix**: start control after it opens, closes once and stops.

## Problems during motion {#fault}

??? failure "The controller enters `FAULT`"
    Check `c.snapshot().fault_reason`:

    - `motor status stream stale`: data stream lost, usually from a USB disconnect or 24V drop. Check wiring, then power-cycle.
    - `motor status reports a fault`: motor fault; run `print(g.motor.fault_report())` for details.
    - Other: record the exact message.

    Once resolved, call `g.motor.clear_fault()` and `c.reset()` to continue. If it recurs, contact [technical support](../common/reference.md#support) and include the output of `fault_report()`.

??? failure "While gripping a hard object, the gripper suddenly releases and USB disconnects"
    **Cause**: outdated firmware, so the motion safety envelope is not in effect; excessive torque pulled down the 24V.

    **Fix**: power-cycle, [upgrade the firmware](firmware.md#mcu-ota), then confirm `ENFORCED` in the [motion check](setup.md#motion-check). Confirm the 24V adapter meets the specification.

??? failure "The grip force drops after gripping for a long time"
    **Cause**: the firmware reduces output as the motor heats up; this is protection, not a fault.

    **Fix**: reduce the grip force or shorten the gripping time; figures are in [Motion control](control.md#force-position).

??? failure "Starting another script causes the gripper under control to release"
    **Cause**: the script scans at startup, interrupting the running control program.

    **Fix**: do not start other gripper programs or example scripts during control.
