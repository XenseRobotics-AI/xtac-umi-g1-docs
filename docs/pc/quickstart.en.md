# Quickstart

Before you start, confirm:

- Hardware connected → [Leader gripper connection and use](../common/gripper.md#install)
- Collection environment active (`mamba activate xense-taccap` or the Docker container) → [Installation](install.md)
- First-use host setup done (otherwise the gripper will not connect) → [Host setup · Required on first use](host-setup.md#first-use)
- Every leader gripper calibrated → [Gripper calibration (zero + travel)](calibration.md#41)
- Repo, SDK and gripper firmware up to date → [You must upgrade to the latest versions](versions.md#required)

## 1. Power on and connect {#power-on}

1. Plug in the gripper USB.
2. Connect the headset to the PC by cable and **turn off the PC's Wi-Fi** (see [Network connection](../common/pico4.md#pico-network)).
3. Turn on the headset and short-press the tracker power button until the LED is solid blue.
4. Start the XenseVR PC Service: `/opt/apps/roboticsservice/runService.sh`
5. **Facing the same direction as the robot**, open XTac UMI XR, choose "USB Network" → "Connect"; Status shows "Connected".

<div class="tc-pair" markdown>

<figure class="tc-shot" markdown>
![Gripper connected to the collection PC over USB](../assets/hardware/master-connection.webp)
<figcaption>The gripper connects to the collection PC over USB Type-C</figcaption>
</figure>

<figure class="tc-shot" markdown>
![XTac UMI XR console: USB Network selected, Connected](../assets/pico4/xr-console-usb-en.webp)
<figcaption>XTac UMI XR Status changes to "Connected"</figcaption>
</figure>

</div>

!!! warning "Do not restart XR during collection"
    The world origin resets and poses within one dataset no longer align.

To power off, stop recording and let the current episode save, then shut down in reverse order (unplugging order in [Power and connection requirements](../common/gripper.md#power)).

## 2. Self-check {#self-check}

```bash
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.side.name, g.role.name, repr(g.firmware_sn))"
```

One line per gripper with a non-empty serial. Otherwise see [Troubleshooting](troubleshooting.md).

## 3. Preview check

Keep the trackers in the headset's view before starting.

=== "② With wrist pose"

    ```bash
    lerobot-teleoperate \
        --robot.type=bi_taccap_gripper \
        --robot.id=0 \
        --fps=30 \
        --display_data=true
    ```

    ![Rerun live preview: four visuotactile streams, both wrist cameras, state and action curves](../assets/dataset/rerun-bi-taccap-gripper.webp)

=== "③ Full setup"

    ```bash
    lerobot-teleoperate \
        --robot.type=xtac_umi_g1 \
        --robot.id=0 \
        --fps=30 \
        --display_data=true
    ```

    ![Rerun live preview: four visuotactile streams, headset stereo, both wrist cameras and action curves](../assets/dataset/rerun-xtac-umi-g1.webp)

Open and close the grippers, confirm images, tactile data and poses update, then press Ctrl+C.

- ① Grippers only (no PC Service needed): add `--robot.enable_tracker=false` to the ② command.
- Single gripper: `--robot.type=taccap_gripper`; with both grippers plugged in, add `--robot.side=left` or `right`.
- `--robot.id` is required: the station number (`0`, `1`, …).

Checklist: [Preview before recording](recording.md#preview).

## 4. Full recording

Keep the parameters **the same as in the preview**; for ③ Full setup, change the type to `xtac_umi_g1`.

```bash
lerobot-record \
    --robot.type=bi_taccap_gripper \
    --robot.id=0 \
    --dataset.repo_id=<your_org>/<dataset_name> \
    --dataset.single_task='Pick up the object' \
    --dataset.num_episodes=1 \
    --dataset.fps=30 \
    --dataset.episode_time_s=120 \
    --dataset.reset_time_s=60 \
    --dataset.push_to_hub=false
```

② records 6 image streams, gripper opening and gripper pose; ③ adds the headset stereo pair and head pose:

<figure class="tc-shot tc-shot--narrow" markdown>
![The eight streams and their dataset keys](../assets/dataset/sensor-key-map.webp)
<figcaption>The eight streams and their keys in the dataset</figcaption>
</figure>

All parameters: [Data collection · Parameters](recording.md#params).

## 5. Check and upload

```bash
# Check the dataset
lerobot-check-dataset --repo-id <your_org>/<dataset_name>

# Upload to the Hugging Face Hub when needed
lerobot-push-dataset-to-hub \
    --repo-id <your_org>/<dataset_name> \
    --dataset-path ~/.cache/huggingface/lerobot/<your_org>/<dataset_name> \
    --upload-large-folder
```

Dataset layout and fields: [Dataset](dataset.md).
