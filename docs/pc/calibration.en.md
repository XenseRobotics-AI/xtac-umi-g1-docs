# Calibration and self-check

One-time setup: calibrate the leader gripper's zero and travel, and confirm the tracker link works.

## Gripper calibration (zero + travel) {#41}

`gripper.pos` is the normalized opening: `0.0` is fully closed (the zero latched in step 1), `1.0` is fully open (the travel maximum written in step 2). Both values are stored in MCU flash; no recalibration is needed after power cycles or host changes.

- **Leader only**: since V1.9 the follower auto-calibrates at power-on (closing and opening to stall), and its `gripper.pos` is normalized by `gripper_open_rad`.
- **Firmware**: command set ≥ V2.1 (leader ≥ 1.2.0 / follower ≥ 1.1.0, [the difference](versions.md#v21)).

### When to calibrate

| Situation | How it shows | Who catches it |
|---|---|---|
| Never calibrated | The collection program **refuses to connect** to the leader gripper, with the calibration command in the error | The program |
| Out of calibration (encoder refitted, mechanical limit changed, firmware erased) | Connects, but `gripper.pos` does not reach `1.0` when fully open | You, in the preview; see [Confirm it took effect](#413) |

Error when uncalibrated:

```text
This leader gripper has no encoder-max calibration, so its jaw travel is unknown
and gripper.pos cannot be computed (...).

Calibrate it once, then re-run:

    python third_party/taccap-gripper/python/examples/calibrate.py <left|right>
```

!!! danger "Calibrate both sides of a bimanual setup"
    Calibrating only one side puts `left_gripper.pos` and `right_gripper.pos` on different scales, and the data gives no sign of it.

### Calibration steps

Run once per unit (path relative to the xense-taccap-lerobot workspace; in the SDK repository: `python/examples/calibrate.py`):

```bash
python third_party/taccap-gripper/python/examples/calibrate.py left
python third_party/taccap-gripper/python/examples/calibrate.py right
```

- **Side**: determined by the firmware SN (not the CH343 chip serial), as in collection. Two units on the same side raise an error listing both SNs.
- **Pin a unit**: pass its firmware SN, e.g. `calibrate.py TCGU01A28Z0024m`.

If the firmware is too old, the script exits without changes; upgrade per [Firmware OTA upgrade](versions.md#ota):

```text
✗ encoder-max calibration needs command set >= V2.1 (leader >= 1.2.0); this gripper reports 1.1.0.
  Nothing was changed. Flash it first: ...
```

Once the version check passes, follow the two prompts:

1. Fully closed → Enter. The script sends `SetEncoderZero` to latch the zero and verifies the residual (tolerance ±0.01rad).
2. Fully open to the mechanical limit → Enter. The angle goes straight into `EncoderMaxCal` in MCU flash, with no second confirmation; a 10Hz live readout follows.

!!! warning "Position first, then press Enter"
    The firmware latches the reading the instant it receives the command; moving afterwards has no effect.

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

- **Closed is always 0**: there is no `gripper_closed_rad` config; negative drift is clamped to 0 (raw value in `raw_position_rad`), with a rate-limited warning beyond -0.1rad.
- **Fields**: `position_rad` stays in raw radians; the normalized value is in the new `position` field.

### Confirm it took effect {#413}

1. The startup log prints this as each side connects:

    ```text
    [left]  Jaw normalised by the firmware's encoder-max calibration
    ```

2. In the [preview](recording.md#preview), add `--display_data=true` and check in the Rerun scalar panel that `gripper.pos` is **1.0** fully open and **0.0** fully closed.

!!! warning "Recalibrate if fully open is well below 1.0"
    A reading around `0.8` means the travel maximum is out of calibration; the program reports no error. Recalibrate with the same command.

## Pico4U tracker self-check

Trackers need no calibration; the side is matched by SN. Binding: [Binding the tracker to the headset](../common/pico4.md#pico-tracker-bind). The commands below are read-only and confirm the link and mounting.

```bash
python -m lerobot.robots.taccap_gripper.check_tracker
# Pin a specific tracker SN (like PC2310MLL3200496G):
python -m lerobot.robots.taccap_gripper.check_tracker <tracker SN>
# Convert to that side's gripper tip:
python -m lerobot.robots.taccap_gripper.check_tracker --side right
```

Prints `raw` (tracker pose) and `ee` (gripper tip pose) at 10Hz. When you wave the gripper, `raw xyz` should change smoothly and the SN should match ([Reading a tracker SN](../common/pico4.md#pico-tracker-sn)).

- **Mount transform**: built in for each side, nothing to set; `--side` selects the side, and without it `ee` equals `raw`.
- **Pivot check**: rest the finger midpoint on a fixed point and turn the handle; `ee xyz` should barely move while `raw xyz` changes widely.
