# Quickstart

From power-on to your first exported dataset; follow the steps in order.

Before you start:

- **Headset and trackers**: the Pico system is updated, XTac UMI XR is installed and both trackers are paired; see [Pico4 headset and tracker setup](../common/pico4.md).
- **Gripper calibration**: the leader grippers are calibrated; see console → System → [Gripper](system.md#gripper).

## Wiring and power {#power-on}

1. Plug the two leader grippers into the backpack's `UMI-L` and `UMI-R` ports.
2. Connect the headset to the backpack's `PICO` port with the Pico → Pack cable.
3. Power the backpack: the power adapter at a fixed station, the power bank for mobile collection.

![Power-bank wiring: both leader grippers and the headset to the backpack, the power bank to the backpack's DC port](../assets/product/backpack-wiring-powerbank-diagram-en.webp)

## Open the console {#console}

1. Connect the tablet to the backpack's hotspot (5GHz only); the name and password are on the body label.
2. Browse to `http://192.168.44.1` on the tablet.

If the hotspot does not show up or the console does not open, see [Troubleshooting](troubleshooting.md#connect).

## Connect the headset {#headset}

1. Put on the headset, facing the work area.
2. Open XTac UMI XR; it connects to the backpack automatically. Done when Status shows "Connected".

![XTac UMI XR console: XTac selected, Connected](../assets/pico4/xr-console-xtac-en.webp){ width="560" }

Face the work area when you start recording: each start resets the world frame from the current frame's gravity direction, so every recording has its own world frame. Restarting the XR app during collection does not affect the data.

## Pick a project and task {#project}

1. At the bottom of the console's Live monitoring page, pick a project and a task; if there are none, choose "New project…" or "New task…".
2. Fill in the settings:
    - **Capture mode**: new projects default to dual grippers with stereo headset fisheye and XHE recording. Choose V1 for projects that need Training MCAP or LeRobot; see [project and task settings](monitor-record.md#project-task).
    - **Task instruction**: give the new task a clear natural-language instruction.

## Check before recording {#checks}

- **Camera views**: every camera shows an image and the fisheye views are sharp.
- **Pose view**: follows your hands in real time, left and right not swapped.
- **Gripper opening**: follows the grippers as they open and close.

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

1. **Precheck**: data integrity is checked automatically; fix anything it reports.
2. **Destination**: download an archive, or upload to a configured backend (ModelScope, S3, FTP, NFS).
3. **Format**: XHE projects export the original `.xhe.mcap` files by task; V1 projects choose LeRobotDataset v3 or Training MCAP.

Details are in [Projects, export and upload](projects-export.md).
