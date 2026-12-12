# Quickstart

From power-on to your first exported dataset. Before you start, confirm:

- The headset system is updated, XTac UMI XR is installed and both trackers are paired; see [Pico4 headset and tracker setup](../common/pico4.md).
- The leader grippers are calibrated; see System → [Gripper](system.md#gripper).

## Wiring and power {#power-on}

1. Plug the two leader grippers into the backpack's `UMI-L` and `UMI-R` ports.
2. Connect the headset to the backpack's `PICO` port with the Pico → Pack cable.
3. Power the backpack: the power adapter at a fixed station, the power bank for mobile collection.

![Power-bank wiring: both leader grippers and the headset to the backpack, the power bank to the backpack's DC port](../assets/product/backpack-wiring-powerbank-diagram-en.webp)

## Open the console {#console}

1. Connect the tablet to the backpack's hotspot (5GHz only); the name and password are on the body label.
2. Browse to `http://192.168.44.1`.

If it does not connect, see [Troubleshooting](troubleshooting.md#connect).

## Connect the headset {#headset}

1. Put on the headset, facing the work area.
2. Open XTac UMI XR; it connects to the backpack automatically and Status shows "Connected".

![XTac UMI XR console: XTac selected, Connected](../assets/pico4/xr-console-xtac-en.webp){ width="560" }

The headset resets the world frame at every recording start, so face the work area when you start; restarting XR during collection does not affect the data.

## Pick a project and task {#project}

1. At the bottom of the Live monitoring page, pick a project and task, or choose "New project…" / "New task…".
2. New projects default to dual grippers, stereo headset fisheye and XHE; choose V1 if you need Training MCAP or LeRobot; see [project and task settings](monitor-record.md#project-task).
3. Give a new task a clear natural-language instruction.

## Check before recording {#checks}

- **Camera views**: every camera shows an image; fisheye views are sharp.
- **Pose view**: follows your hands; left and right not swapped.
- **Gripper opening**: follows the actual opening.

![The Live monitoring page](../assets/backpack/monitor-live-en.webp)

If the record button is unavailable, the page states why; see [Recording gates](monitor-record.md#record-gates).

## Record with the gripper buttons {#record}

| Action | Button | Feedback |
|---|---|---|
| Start recording | Long-press right | LED breathes green |
| Stop recording | Long-press left | One white flash: saved; three yellow pulses if the data is suspect |
| Delete the last episode | Double-click left, then double-click again to confirm | Purple blinks after the first double-click while waiting for confirmation; solid purple for 3 seconds after deleting |

All gestures, LED patterns and voice prompts are in [Gripper buttons, LEDs and voice](gripper.md).

## Export and upload {#export}

On the console's Project page, select a task and click Export:

1. **Precheck**: integrity is checked automatically; fix anything it reports.
2. **Destination**: download an archive, or upload to a configured backend (ModelScope, S3, FTP, NFS).
3. **Format**: XHE projects export the original `.xhe.mcap`; V1 projects choose LeRobotDataset v3 or Training MCAP.

Details are in [Projects, export and upload](projects-export.md).
