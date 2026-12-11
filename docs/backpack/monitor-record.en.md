---
description: Before recording, confirm the views, poses, gripper opening and disk space in the console, pick a project and task, then record, stop and delete the previous episode with the gripper buttons
---

# Live monitoring and recording

This page covers the console's "Live monitoring" page. Button gestures, LED patterns and voice prompts are in [Gripper buttons, LEDs and voice](gripper.md).

![Earlier Live monitoring screen. From Collector 0.5.0, the left and right grippers are shown separately](../assets/backpack/monitor-live-en.webp)

- **Top bar**: device status (bandwidth, CPU, memory, disk, cameras, live time, recording time, system).
- **Middle**: the side columns hold each gripper's fisheye view and left-finger / right-finger visuotactile feeds; the center column holds the headset stereo pair, the "Arm / headset pose" 3D view (about 1.5 seconds of end-effector trail, left gripper teal, right magenta; "Reset view" turns to the wearer's current heading) and the left and right opening-angle cards.
- **Bottom**: from the left, the "Current task episodes" card, the project / task selectors with the record button, and the "Live monitoring" connection card ("Stop streaming", "Refresh devices").

## Confirm in the console before recording {#checks}

Check each item; do not start recording if any is wrong:

| What to look at | Expected | If wrong |
|---|---|---|
| Every view | "Cameras" matches the capture mode (6 / 6 for "Dual gripper", 8 / 8 for "Dual gripper + stereo headset", 7 / 7 for "Dual gripper + headset right eye"); fisheye views sharp; visuotactile feed rectified with no difference overlay, contact area changes when pressed | Blurred fisheye: turn the focus ring until sharp. Wrong count: check [System → Capture settings](system.md#capture-mode). Click "Refresh devices" only if a feed stays black for long |
| Headset pose and tracker state | The 3D model follows the grippers and headset; the pose card's indicator is green; both trackers have enough battery | Model still but "Pose online": hold the tracker's power button to reactivate it and restart the app on the Pico. Yellow: a tracker is out of view (orientation only, no position); bring it back. Check left / right, odd left and even right, see [Reading a tracker SN](../common/pico4.md#pico-tracker-sn) |
| Both grippers' opening | About 100% fully open, about 0% closed (about 0.02rad; a little force reaches 0) | Recalibrate at [System → Gripper configuration](system.md#gripper) |
| Free disk space | "Disk" usage below 70% (recording disk, measured); hover for details | At 70% recording is refused; [export and archive](projects-export.md#archive) or delete recordings |
| Recording state | The status line reads "Standby" with the capture-mode badge; "Start recording" is clickable | When the button is gray, the reason is shown below the status line: "Pico not ready", "Tracker not ready" (both can appear) and the cause, such as a connection timeout, pose / left-eye / right-eye video / clock sync missing or timed out, the tracker out of view or still for over 5 seconds, or no project / task selected |

- Preview and recording use separate paths; for encoding see [Picking a project and task](#project-task).
- On a weak tablet network, only the dropped feed shows "Network unstable; waiting to recover" and reconnects automatically; no need to refresh.

## Picking a project and task {#project-task}

Recordings are organized as "project → task". Pick them in the drop-downs at the bottom of the page, or create one on the spot with "New project…" / "New task…"; you can also create them on the [Project page](projects-export.md) and set a task as the current target.

A project's **capture config** is set at creation and **frozen**; for different settings, create a new project (an empty project can be deleted and recreated). The System page shows it [read-only](system.md#capture-mode). Project names must not duplicate an unarchived project, and task names must be unique within a project.

- **Recording format and streaming encoding**: Default XHE, writing video to `.xhe.mcap`; the backpack encodes wrist and visuotactile video as H.264, and the headset encodes its own H.264 with a [compatible newer headset app](../common/pico4.md#pico-app) (otherwise the backpack does). XHE exports only the original MCAP; LeRobot or Training MCAP needs a V1 project. Streaming encoding applies only to V1, is off by default and is enabled in advanced settings. Existing projects keep their settings.
- **Capture mode**: Dual gripper, Dual gripper + stereo headset, or Dual gripper + headset right eye. Default: dual grippers with stereo headset fisheye.
- **PICO resolution**: Set by capture mode, 1280×960 per eye for stereo, 1920×1440 for right eye only, both at 30fps; existing projects unchanged. Requires a [compatible newer headset app](../common/pico4.md#pico-app).
- **PICO image source**: fisheye or undistorted images.
- **Headset mount**: In headset modes, On head (default) or Around neck. Around neck records the chest-level pose, and the [starting-pose check](#initial-pose) uses the neck range. One mount per dataset.
- **Export quality and video encoding**: Default High; Standard and Compact are also available. V1 projects choose the codec under advanced options (H.264, H.265 or MJPEG; default H.264). XHE does not transcode.
- **Tactile rectified image export orientation**: 700 × 400 landscape by default, or a further 90° counterclockwise for 400 × 700.
- **Wrist fisheye**: V1 projects can choose whether to rectify distortion on export. See [Wrist fisheye rectification](system.md#undistort).
- **Upload backend and default export format**: bind one from [System → Upload configurations](system.md#upload), or pick at upload time.

![Creating a project](../assets/backpack/new-project-en.webp){ width="360" }

The fields for a new task:

| Field | What to enter |
|---|---|
| Task name | A short label using lowercase letters, digits and hyphens only, for example `pick-chips` |
| Task instruction / prompt (required) | The LeRobot language instruction, written as complete natural language, for example *open the lid of the container on the table, take out the chips, place them into the box, and close the lid* |
| Target episode count | Optional |
| Target duration (minutes) | Optional |

![Creating a task](../assets/backpack/new-task-live-en.webp)

- With no target, only the count collected so far is shown, without progress.
- **The target count is a hard gate**: once met, both the console button and the gripper buttons refuse to record.
- **Counted cumulatively**: "Ready" and "Uploaded" both count, and **neither uploading nor archiving frees up room** (archiving does not change the state). Deleted episodes do not count; "Delete last episode and record again" leaves the net count unchanged.
- **To keep collecting once met**: raise the target count, or delete recordings that should not count.
- **The "Current task episodes" card**: bottom left, showing count, duration and progress on the same basis, in sync with the Project page.

Camera parameters and rectification:

- **Wrist cameras and tactile sensors**: Choose 640×480 or 1920×1080 wrist capture when creating a project; 1080p requires matching fisheye calibration. XHE records the tactile image rectified and color-corrected on the device, 700×400 at 60fps, see [XHE data format](xhe-format.md#topics).
- **V1 export rectification**: Tactile images are geometrically rectified in the chosen orientation; with wrist fisheye rectification on, export uses the calibration saved at record start.
- **V1 LeRobot export**: Fixed at 30fps. With streaming encoding on, video is encoded at native frame rate during recording, at High quality; export reuses it, the export codec is fixed to the project default, and other codecs are greyed out with the reason.

## Recording {#record}

- **Gripper buttons (day to day)**: long-press the right gripper to start and the left to stop, no browser needed, see [Buttons](gripper.md#buttons).
- **Console buttons**: "Start recording / Stop recording", for someone not holding a gripper; you can also bind a [recording shortcut](system.md#keybinding).
- **On-site feedback**: away from the tablet, watch the [LEDs](gripper.md#leds) and listen for the [voice prompts](gripper.md#voice-cues).

### Recording gates {#record-gates}

From a gripper button or the console, the device checks these in order and stops at the first failure:

1. Disk usage below 70%.
2. A project and task are selected, and the task's cumulative count is below its target.
3. Gripper MCU online, with leader and follower firmware 1.3.1 or later (see the [version baseline](versions.md#baseline)); a 1080p wrist project also needs matching fisheye calibration.
4. Pico ready: headset connected, pose and clock sync working; in headset modes the selected eye's video works and the capture rate is at least **28fps**.
5. Tracker ready: connected, "tracking normally within the field of view", and not still for more than 5 seconds. Brief stillness during recording does not interrupt it or count against quality.
6. Headset video parameters match the project: re-read (mono / stereo, resolution, image source) when a project is selected or the headset reconnects, and checked again before recording. **No confirmation, a timeout, a disconnect or a parameter change refuses recording**, and the message says which.
7. Headset video clock is sane: an eye's video time more than 1 second ahead of its receive time gives "headset … eye video time sync abnormal". The fault is in the headset app's clocks, not the backpack.
8. The headset resets its world frame; on failure: "Failed to reset Pico coordinates before recording".
9. Trackers not swapped, and left and right can be told apart.
10. Hands in the starting range (headset modes), see [Starting-pose check](#initial-pose).

- **When refused**: an "Unable to start recording" dialog states the reason (also for button starts), with voice and LED feedback.
- **Message when the target is met**: "Task '…' has reached its cumulative collection target (N/M); recording refused. To keep collecting, raise the task's target count or delete recordings that should not count towards the target."

### Starting-pose check {#initial-pose}

In headset modes, the device checks before recording that both hands are **in the starting range in front of and below the body**, so every episode in a dataset starts from the same posture. The console button, gripper buttons and "Delete last and re-record" all go through this check.

- **Reference frame**: origin at the headset when recording starts; X forward (the headset's heading, horizontal only), Y left, Z up, in metres; the same as the [origin of exported data](../common/coordinates.md#episode-origin).
- **What is checked**: each gripper's TCP position against its own box; the right hand's box mirrors the left's.
- **How it decides**: waits up to 1.5 seconds for several consecutive samples inside the box (about 3 frames, 100ms).
- **Around neck**: the origin is at the chest and the hands sit about 5–20cm higher, so the vertical range is wider.

Current reference ranges (metres); later versions may fine-tune them, so go by the device's messages:

| Mount | Forward (X) | Left hand leftward (Y), negated for the right hand | Up (Z) |
|---|---|---|---|
| On head | 0.10 to 0.50 | 0.05 to 0.40 | −0.70 to −0.30 |
| Around neck | 0.10 to 0.50 | 0.05 to 0.50 | −0.70 to −0.10 |

The head range corresponds to arms hanging naturally, forearms forward, hands apart.

The pose view's "Start box" toggle shows this range: green inside, orange out of range, gray when that hand has no pose. The box and toggle are hidden while recording.

The two refusal messages:

- **Out of range**: "Your hands are outside the starting pose range, so recording was blocked: left hand 5 cm too high, right hand 2 cm too far left. Adjust as indicated, hold still, and retry." The device also announces "Gripper start position outside the valid range". Move the opposite way.
- **No pose**: "Could not get valid headset and tracker poses at the same time, so the starting hand pose cannot be confirmed. Recording was blocked." Check headset and tracker tracking first.

Only the moment of record start is checked; movement afterwards is not limited. Export re-checks each episode's first 3 frames and lists out-of-range episodes by number; the export still completes.

### While recording {#record-live}

- **Status line**: shows "Recording" with a timer, and the capture-mode badge stays; the top bar's "Rec. time" runs in step.
- **Red counters**: "Bad frames N" (delivered but incomplete), "Disconnects N" (device disconnected, frames never arrived) and "Tracker out of view X s" (×N when repeated). With every camera green, out-of-view is the only clue; consider re-recording.
- **Low FPS**: shown with the camera's name when its good-frame rate stays below 90% of nominal for 3 seconds; if it persists, stop, check the cable and re-record.
- With live preview off, each camera card shows its frame rate as a large number.
- You cannot delete episodes or change the task while recording; the capture mode can never be switched.

### USB device disconnects while recording {#usb-disconnect}

- **Trigger**: a gripper, or a wrist fisheye or tactile camera used by this episode, drops off USB while recording.
- **What the device does**: stops at once, finalizes and marks it failed, showing "… disconnected, recording terminated".
- **Voice and LED**: a gripper dropout plays "Left gripper disconnected" or "Right gripper disconnected"; a camera dropout plays "Recording failed."; the gripper LED turns yellow as for a failed recording.
- **The failed recording**: not counted, not exported or uploaded.
- **No resume**: the device reconnects in the background; start a new recording after recovery.

### Headset disconnects while recording {#pico-disconnect}

- **Trigger**: the cable in the PICO port is pulled or loose, the headset disconnects, or the pose or required headset video has not updated for about 3 seconds.
- **What the device does**: stops at once, finalizes and marks it failed.
- **Console notice**: "Pico issue: recording interrupted" with the kind of disconnect (for example "Pico disconnected", "Pico tracker disconnected", "Pico pose data has not updated for 3 seconds"), shown once per incident; also on mobile.
- **Voice and LED**: "Pico connection failed." or "Tracker connection failed.", and the gripper LED turns yellow as for a failed recording.
- **The failed recording**: kept for diagnosis, not counted, not exported or uploaded.
- **No resume**: after recovery the yellow LED clears with "Pico has recovered. You can start a new recording when the device is ready."; start a new recording.

### After stopping {#record-stop}

Long-press the left gripper or click "Stop recording": the episode is saved to the current task, and the LED flashes white once and returns to standby. Numbering is in the [Project page](projects-export.md#projects).

**XHE finalization check (from Collector 0.5.0)**: passes if no camera skipped more than **2%** of the frames it captured; otherwise the system reports that camera's captured, written and skipped counts. Finalized recordings can be [played back](projects-export.md#playback) from the Project page.

Earlier versions marked an episode "data suspect" when:

- The recording is shorter than 1s (almost always a misfire);
- Any camera channel recorded no frames, or the whole episode received no video frames;
- Tracking was lost for more than 20% of the episode (suspected out of view);
- A missing tactile rectification recipe prevents LeRobot export (V1 projects only);
- Any camera ran at low FPS for more than 5% of the episode in total.

[Delete](#record-delete) a questionable episode on the spot and record it again.

### Episode states {#episode-state}

Project page rows and mobile cards show four states:

| State | Meaning | Available actions |
|---|---|---|
| Ready | Just recorded; the raw file is on the device and has not been uploaded | Play back, export or upload in a format the project supports, archive, delete |
| Uploaded | Uploaded in at least one format; the raw file is still on the device | The same. V1 projects can also export the other format |
| Archived | The raw file was cleared at archive time; only the catalog record remains | Delete only; replay is grayed out and nothing can be exported |
| Discarded | Failed part-way (for example a [headset disconnect](#pico-disconnect), a gripper dropout, power loss / system restart); the reason is shown, kept for diagnosis | Delete |

- "Uploaded" (remote copy exists) and "archived" (local file gone) are separate columns.
- Uploads **keep local files by default**; to delete, tick auto-archive before uploading, or [archive](projects-export.md#archive) later.

### Deleting the previous episode {#record-delete}

- **Buttons**: double-click the left gripper to enter delete confirmation, then double-click again to delete, see [Buttons](gripper.md#buttons).
- **Console**: "Delete last episode and record again" deletes the current task's latest episode and starts recording immediately, with no second confirmation; unavailable while recording.
- **Earlier episodes**: click "Delete" on the row in the [Project page](projects-export.md). The confirmation lists the number, duration and size; the MCAP and H264 export files are deleted with it. This cannot be undone.

![Selecting an episode to delete on the Project page](../assets/backpack/delete-select-en.webp)

![The delete confirmation](../assets/backpack/delete-confirm-en.webp)
