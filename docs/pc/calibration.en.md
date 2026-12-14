# Calibration and self-check

Calibrate the leader gripper's zero and travel and confirm the tracker link; each is a one-time job.

## Gripper calibration (zero + travel) {#41}

`gripper.pos` is the normalized opening: `0.0` fully closed, `1.0` fully open. Calibration is stored in MCU flash and survives power cycles and host changes.

- **Leader only**: the follower calibrates itself at power-on; its `gripper.pos` is normalized by `gripper_open_rad`.
- **Firmware**: command set ≥ V2.1 (leader ≥ 1.2.0 / follower ≥ 1.1.0, [the difference](versions.md#v21)).

### When to calibrate

| Situation | Symptom |
|---|---|
| Never calibrated | The collection program **refuses to connect** to the leader gripper; the error includes the calibration command |
| Out of calibration (encoder refitted, mechanical limit changed, firmware erased) | Connects, but `gripper.pos` does not reach `1.0` when fully open; [check in the preview](#413) |

Error when uncalibrated:

```text
This leader gripper has no encoder-max calibration, so its jaw travel is unknown
and gripper.pos cannot be computed (...).

Calibrate it once, then re-run:

    python third_party/taccap-gripper/python/examples/calibrate.py <left|right>
```

!!! danger "Calibrate both sides of a bimanual setup"
    Calibrating one side puts the left and right `gripper.pos` on different scales, with no sign of it in the data.

### Calibration steps

Run once per unit (in the SDK repository the path is `python/examples/calibrate.py`):

```bash
python third_party/taccap-gripper/python/examples/calibrate.py left
python third_party/taccap-gripper/python/examples/calibrate.py right
```

- **Side**: determined by the firmware SN; two units on one side raise an error.
- **Pin a unit**: pass its firmware SN, e.g. `calibrate.py TCGU01A28Z0024m`.

If the firmware is too old, the script exits without changes; [upgrade the firmware](versions.md#ota) first:

```text
✗ encoder-max calibration needs command set >= V2.1 (leader >= 1.2.0); this gripper reports 1.1.0.
  Nothing was changed. Flash it first: ...
```

Follow the two prompts:

1. Fully closed → Enter to latch the zero (tolerance ±0.01rad).
2. Fully open to the mechanical limit → Enter; the travel maximum is written to flash with no second confirmation.

!!! warning "Position first, then press Enter"
    The firmware latches the reading the instant it receives the command.

Example output (a previously calibrated unit shows an extra `existing span: … — will be overwritten` line):

```text
================================================================
  TacCap leader-gripper encoder calibration
================================================================
  requested    : left  (resolved by side)
  firmware SN  : TCGU01A28Z0031m
  side         : Left
  mcu serial   : 5C96089694
  mcu device   : /dev/serial/by-id/usb-1a86_USB_Dual_Serial_5C96089694-if02
  visible      : TCGU01A28Z0032m (Right), TCGU01A28Z0031m (Left)

Step 1/2: hold the gripper FULLY CLOSED.
  → press [Enter] when held closed:
  post-latch reading: raw=+0.0058 rad (+0.33°)   cooked=+0.0058
  ✓ zero latched OK (|raw post-zero| ≤ 0.010 rad)

Step 2/2: open the gripper to its MECHANICAL LIMIT.
  → press [Enter] when fully open:
  fully-open reading: +1.1486 rad  (+65.81°)
  ✓ stored: max_rad = 1.1486 rad (65.81°)
```

Negative drift is clamped to 0 (raw value in `raw_position_rad`), with a rate-limited warning beyond -0.1rad; `position_rad` stays in raw radians and the normalized value is in `position`.

### Confirm it took effect {#413}

1. The startup log prints for each side:

    ```text
    [left]  Jaw normalised by the firmware's encoder-max calibration
    ```

2. In the [preview](recording.md#preview), add `--display_data=true` and check in Rerun that `gripper.pos` is **1.0** open and **0.0** closed.

!!! warning "Recalibrate if fully open is well below 1.0"
    A reading around `0.8` means the travel maximum is off; the program reports no error.

## Pico4 Ultra Enterprise tracker self-check

Trackers need no calibration; the side is matched by SN. Binding: [Binding the tracker to the headset](../common/pico4.md#pico-tracker-bind). These commands are read-only:

```bash
python -m lerobot.robots.taccap_gripper.check_tracker
# Pin a specific tracker SN (like PC2310MLL3200496G):
python -m lerobot.robots.taccap_gripper.check_tracker <tracker SN>
# Convert to that side's gripper tip:
python -m lerobot.robots.taccap_gripper.check_tracker --side right
```

Prints `raw` (tracker pose) and `ee` (gripper tip pose; needs `--side`, otherwise equal to `raw`) at 10Hz.

- Wave the gripper: `raw xyz` changes smoothly and the SN matches ([Reading a tracker SN](../common/pico4.md#pico-tracker-sn)).
- Pivot check: rest the finger midpoint on a fixed point and turn the handle; `ee xyz` should barely move.
