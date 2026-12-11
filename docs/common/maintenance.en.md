# Maintenance

## Maintenance intervals {#schedule}

| Item | Interval | What to do |
|---|---|---|
| Sensor surface inspection | Before every batch; after a collision or contact with a sharp object | Check for scratches, dirt, permanent dents and image anomalies |
| Sensor surface cleaning | When dust or dirt is present | Air blower first, then a clean lint-free soft cloth if needed. Without official instructions for your hardware batch, do not use alcohol, solvents or other liquid cleaners |
| Encoder zero check / recalibration | Check before every batch; recalibrate when drift is confirmed | `gripper.pos`≈0 closed, ≈1.0 fully open; do not recalibrate when normal |
| Wrist camera lens and tactile optical surfaces | Before every batch; when the image is blurry or spotted | Air blower first, then a lens cloth if needed |
| Cable and locking-part inspection | Before every batch; especially after transport or robot motion | No damage, looseness, excessive bending or interference with motion |

Self-check before every batch: on the Backpack Kit, the [views and poses on the console's "Live monitor" page](../backpack/monitor-record.md#checks); on the Developer Kit, the [Quickstart self-check](../pc/quickstart.md#self-check).

## Visuotactile sensor {#sensor}

The imaging surface is an elastomer / gel material. It is the most fragile part and directly determines tactile data quality.

- Avoid sharp objects, fingernails, hard impacts, prolonged heavy pressure, oil and solvents. Normal contact during collection is fine.
- Store out of direct light at room temperature. When not in use, keep the tactile surface free of contact or fit the supplied protective part.

!!! danger "Actions that damage the sensor surface"
    Do not clean the surface with sharp objects, peel at the bonded surface, or wipe it with solvents unless confirmed. A scratch or dent can only be fixed by replacing the sensor.

### Removal and refitting {#sensor-removal}

Take ESD precautions throughout; stop collection before disconnecting the leader gripper's Type-C.

![Sensor removal and refitting steps](../assets/hardware/sensor-removal.webp){ width="480" }

After refitting, recheck the tactile and camera previews (Backpack Kit: [Confirm in the console before recording](../backpack/monitor-record.md#checks); Developer Kit: [Preview before recording](../pc/recording.md#preview)). If the image is clearly worse, check whether the sensor is seated firmly, dirty or fitted backwards; encoder calibration cannot fix image problems.

## Encoder and calibration {#encoder}

- Calibrate once: the zero and travel limit are stored in MCU flash, survive power cycles and carry over to another collection unit.
- Recalibrate the zero and travel together after a drop or impact loosens the mechanics, after removing or refitting the encoder or mechanical limit stop, or after a firmware erase. Use the console's System → [Gripper](../backpack/system.md#gripper) page on the Backpack Kit, or see [Gripper calibration (zero + travel)](../pc/calibration.md#41) on the Developer Kit.

## Cables and the unit {#cables}

- Do not bend cables repeatedly or pull at the strain relief. On a locking Type-C, loosen the screws before unplugging.
- Secure the cables so nothing tugs on them during collection and causes poor contact or dropouts.
- Avoid drops, liquids and extreme temperature or humidity. For long-term storage, power down and keep the unit dry and out of direct light.

## After-sales support {#after-sales}

Cleaner models, consumable service life and the repair process vary by hardware batch. When you need a cleaner, a tactile surface replacement or an internal repair, contact the delivery or after-sales staff as described in the shipped documents, with the device SN and photos from the site; see [Support and feedback](reference.md#support).
