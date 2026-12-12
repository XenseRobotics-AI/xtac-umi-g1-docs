# Maintenance

## Maintenance intervals {#schedule}

| Item | Interval | What to do |
|---|---|---|
| Sensor surface inspection | Before every batch; after a collision or contact with a sharp object | Check for scratches, dirt, dents and image anomalies |
| Sensor surface cleaning | When dusty or dirty | Air blower first, then a lint-free soft cloth if needed; without official instructions, no alcohol, solvents or other liquid cleaners |
| Encoder zero check / recalibration | Check before every batch; recalibrate when drift is confirmed | `gripper.pos`≈0 closed, ≈1.0 fully open |
| Wrist camera lens and tactile optical surfaces | Before every batch; when the image is blurry or spotted | Air blower first, then a lens cloth if needed |
| Cable and locking-part inspection | Before every batch; after transport or robot motion | No damage, looseness, excessive bending or motion interference |

Self-check before every batch: Backpack Kit, [views and poses on the "Live monitor" page](../backpack/monitor-record.md#checks); Developer Kit, [Quickstart self-check](../pc/quickstart.md#self-check).

## Visuotactile sensor {#sensor}

The imaging surface is an elastomer / gel and the most fragile part.

- Avoid sharp objects, fingernails, hard impacts, prolonged heavy pressure, oil and solvents.
- Store out of light at room temperature; when not in use, keep the tactile surface free of contact or fit the protective part.

!!! danger "Actions that damage the sensor surface"
    Do not clean the surface with sharp objects, peel at the bonded surface, or wipe it with solvents unless confirmed. A scratch or dent can only be fixed by replacing the sensor.

### Removal and refitting {#sensor-removal}

Take ESD precautions throughout; stop collection before disconnecting the leader gripper's Type-C.

![Sensor removal and refitting steps](../assets/hardware/sensor-removal.webp){ width="480" }

After refitting, check the tactile and camera previews (Backpack Kit: [Confirm in the console before recording](../backpack/monitor-record.md#checks); Developer Kit: [Preview before recording](../pc/recording.md#preview)). If the image is worse, check that the sensor is seated firmly, clean and not fitted backwards.

## Encoder and calibration {#encoder}

- The zero and travel limit are stored in MCU flash and survive power cycles and a change of collection unit.
- After a drop or impact, removing or refitting the encoder or limit stop, or a firmware erase, recalibrate zero and travel: Backpack Kit, console System → [Gripper](../backpack/system.md#gripper); Developer Kit, [Gripper calibration (zero + travel)](../pc/calibration.md#41).

## Cables and the unit {#cables}

- Do not bend cables repeatedly or pull at the strain relief; on a locking Type-C, loosen the screws before unplugging.
- Secure the cables so nothing tugs them loose during collection.
- Avoid drops, liquids and extreme temperature or humidity; for long-term storage, power down and keep dry and out of light.

## After-sales support {#after-sales}

For cleaners, tactile surface replacement or internal repairs, contact after-sales with the device SN and site photos; see [Support and feedback](reference.md#support).
