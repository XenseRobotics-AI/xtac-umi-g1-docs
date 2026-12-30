---
description: Before recording, confirm the views, poses, gripper opening and disk space in the console, pick a project and task, then record, stop and delete the previous episode with the gripper buttons
---

# Live monitoring and recording

Button gestures, LED patterns and voice prompts are in [Gripper buttons, LEDs and voice](gripper.md).

![Earlier Live monitoring screen. From Collector 0.5.0, the left and right grippers are shown separately](../assets/backpack/monitor-live-en.webp)

- **Top bar**: device status (bandwidth, CPU, memory, disk, cameras, live time, recording time, system).
- **Middle**: the side columns show each gripper's fisheye and visuotactile feeds; the center column shows the headset images, the "Arm / headset pose" 3D view (left gripper teal, right magenta) and the opening cards.
- **Bottom**: the "Current task episodes" card, project / task selectors with the record button, and the connection card ("Stop streaming", "Refresh devices").

## Confirm in the console before recording {#checks}

Do not start recording if any item is wrong:

| What to look at | Expected | If wrong |
|---|---|---|
| Every view | "Cameras" matches the capture mode (6 / 6 for "Dual gripper", 8 / 8 for "Dual gripper + stereo headset", 7 / 7 for "Dual gripper + headset right eye"); fisheye sharp; visuotactile contact area changes when pressed | Blurred fisheye: turn the focus ring. Wrong count: check [System → Capture settings](system.md#capture-mode). A feed black for long: click "Refresh devices" |
| Headset pose and tracker state | The 3D model follows; the pose card is green; trackers have enough battery | Model still: hold the tracker's power button to reactivate it and restart the app on the Pico. Yellow: “Tracker out of view”, bring it back; “Tracker not connected”, check the tracker is on and paired. Check left / right, odd left and even right, see [Reading a tracker SN](../common/pico4.md#pico-tracker-sn) |
| Both grippers' opening | About 100% fully open, about 0% closed (about 0.02rad) | Recalibrate at [System → Gripper configuration](system.md#gripper) |
| Free disk space | "Disk" below 70% | At 70% recording is refused; [export and archive](projects-export.md#archive) or delete recordings |
| Recording state | "Standby"; "Start recording" clickable | If gray, the reason is shown below the status line ("Pico not ready", "Tracker not ready" or no project / task); fix it first |

On a weak tablet network, the dropped feed shows "Network unstable; waiting to recover" and reconnects automatically; no need to refresh.

## Picking a project and task {#project-task}

Recordings are organized as "project → task". Pick them in the drop-downs at the bottom of the page, or create one with "New project…" / "New task…"; you can also create them on the [Project page](projects-export.md) and set a task as the current target.

A project's **capture config is frozen at creation**; for different settings, create a new project. The System page shows it [read-only](system.md#capture-mode). Project names, and task names within a project, must be unique.

- **Recording format**: Default XHE, writing video to `.xhe.mcap` and exporting only the original MCAP; choose V1 for LeRobot or Training MCAP. Streaming encoding applies only to V1 and is off by default. Devices with [recording encryption](system.md#encryption) on can only use XHE.
- **Headset video codec** (XHE, advanced option): H.264 or H.265, encoded by the headset and stored as is; H.265 gives better quality at the same size. If the headset does not support the selected codec, the backpack encodes instead; see [Headset app](../common/pico4.md#pico-app).
- **Headset microphone**: XHE recordings capture the headset microphone automatically, with no setting; requires the 5.1 [headset app](../common/pico4.md#pico-app). The new headset app records each of the four microphones as raw PCM (48kHz, 16 bit, no noise suppression), about 23 MB more per minute, and voices are quieter than mono; the older headset app records mono. V1 does not record audio.
- **Capture mode**: Dual gripper, Dual gripper + stereo headset, or Dual gripper + headset right eye; default dual grippers with stereo headset fisheye.
- **PICO resolution**: set by capture mode, 1280×960 per eye for stereo, 1920×1440 for right eye only, both at 30fps. XHE projects may choose a higher size (needs the 5.1 [headset app](../common/pico4.md#pico-app)): 1920×1440, 2560×1920 or 3248×2464 per eye in stereo, 2560×1920 or 3248×2464 for the right eye only.
- **PICO capture rate** (XHE): 30fps (default) or 60fps (2560×1920 and above, and 60fps, are encoded by the headset as H.264 / H.265 and need the 5.1 headset app); 3248×2464 only supports 30fps, V1 only supports 30fps. The console preview always shows 30fps; recordings keep the full rate.
- **PICO image source**: fisheye or undistorted images.
- **Headset mount**: On head (default) or Around neck; sets the range for the [starting-pose check](#initial-pose). One mount per dataset.
- **Export quality and video encoding**: Default High; Standard and Compact available. V1 offers H.264 (default), H.265 or MJPEG; XHE does not transcode.
- **Tactile rectified image export orientation**: 700 × 400 by default, or 400 × 700.
- **Wrist images**: 640×480 or 1920×1080; 1080p needs matching fisheye calibration. V1 can [rectify distortion](system.md#undistort) on export.
- **Upload backend**: bind one from [System → Upload configurations](system.md#upload), or pick at upload time.
- **Copy to TF card after recording** (XHE, advanced option; for existing projects turn it on in "Edit → Upload backend"): after recording stops, the recording is copied to the TF card and verified; see [TF card](system.md#tf-card).

![Creating a project](../assets/backpack/new-project-en.webp){ width="360" }

The fields for a new task:

| Field | What to enter |
|---|---|
| Task name | Lowercase letters, digits and hyphens only, for example `pick-chips` |
| Task instruction / prompt (required) | A complete natural-language instruction, for example *open the lid of the container on the table, take out the chips, place them into the box, and close the lid* |
| Target episode count | Optional |
| Target duration (minutes) | Optional |

![Creating a task](../assets/backpack/new-task-live-en.webp)

- **The target count is a hard gate**: once met, buttons and console both refuse to record.
- **Counted cumulatively**: uploaded episodes count too, and **neither uploading nor archiving frees up room**; deleted episodes do not count.
- **To keep collecting once met**: raise the target, or delete recordings that should not count.
- The "Current task episodes" card at the bottom left shows count, duration and progress.

XHE records the tactile image rectified on the device, 700×400 at 60Hz, see [XHE data format](xhe-format.md#topics). V1 LeRobot export is fixed at 30fps.

## Recording {#record}

- **Gripper buttons (day to day)**: long-press right to start, left to stop, no browser needed, see [Buttons](gripper.md#buttons).
- **Console buttons**: "Start recording / Stop recording"; you can also bind a [recording shortcut](system.md#keybinding).
- **On-site feedback**: watch the [LEDs](gripper.md#leds) and listen for the [voice prompts](gripper.md#voice-cues).

### Recording gates {#record-gates}

Checked in order at record start; the first failure refuses recording, with an "Unable to start recording" dialog stating the reason:

1. Disk usage below 70%.
2. A [project and task](#project-task) are selected and the target is not met.
3. Gripper MCU online, with leader and follower firmware 1.3.3 or later (see the [version baseline](versions.md#baseline)); 1080p wrist projects need matching fisheye calibration.
4. Headset connected with pose and clock sync working; in headset modes, the selected eye's video works at about 90% of the project's frame rate or more (**28fps** for 30fps projects, 56 frames for 60fps projects).
5. Trackers tracking normally in view and not still for more than 5 seconds.
6. Headset video parameters (mono / stereo, resolution, image source) match the project.
7. Headset video time not more than 1 second ahead of receive time; otherwise "headset … eye video time sync abnormal" (a headset app issue).
8. The headset resets its world frame; otherwise "Failed to reset Pico coordinates before recording".
9. Trackers not swapped.
10. Hands in the starting range (headset modes), see below.

Devices with [recording encryption](system.md#encryption) on also require encryption to be available and the project to be XHE; otherwise you see "Recording encryption is unavailable, so recording is blocked" or "Recording encryption is on: only projects that record in the XHE format can record".

When the target is met: "Task '…' has reached its cumulative collection target (N/M); recording refused. To keep collecting, raise the task's target count or delete recordings that should not count towards the target."

### Starting-pose check {#initial-pose}

In headset modes, both hands must be **in the starting range in front of and below the body** at record start, so episodes start from the same posture. "Delete last and re-record" is checked too.

The range is relative to the headset at record start, X forward, Y left, Z up, in metres (as the [origin of exported data](../common/coordinates.md#episode-origin)); each gripper's TCP is checked, the right hand mirroring the left. The device waits up to 1.5 seconds. Reference ranges (go by the device's messages):

| Mount | Forward (X) | Left hand leftward (Y), negated for the right hand | Up (Z) |
|---|---|---|---|
| On head | 0.10 to 0.50 | 0.05 to 0.40 | −0.70 to −0.30 |
| Around neck | 0.10 to 0.50 | 0.05 to 0.50 | −0.70 to −0.10 |

That is: arms hanging naturally, forearms forward, hands apart. The pose view's "Start box" toggle shows the range: green inside, orange out, gray no pose.

The two refusal messages:

- **Out of range**: "Your hands are outside the starting pose range, so recording was blocked: left hand 5 cm too high, right hand 2 cm too far left. Adjust as indicated, hold still, and retry." The device also announces "Gripper start position outside the valid range".
- **No pose**: "Could not get valid headset and tracker poses at the same time, so the starting hand pose cannot be confirmed. Recording was blocked." Check headset and tracker tracking.

Movement after record start is not limited.

### While recording {#record-live}

- The status line shows "Recording" with a timer.
- The recording card counts "Bad frames N", "Disconnects N" and "Tracker out of view X s" in red. With every camera green, out-of-view is the only clue; consider re-recording.
- "Low FPS" appears when a camera stays below 90% of nominal for 3 seconds; if it persists, stop, check the cable and re-record.
- When gripper IMU or encoder samples are lost, after recording stops the [Quality](projects-export.md#quality) column shows "Gripper IMU lost N samples" / "Gripper encoder lost N samples" (native IMU, gripper firmware 1.3.4; the recording is kept, not marked failed).
- You cannot delete episodes or change the task while recording.

### USB device disconnects while recording {#usb-disconnect}

When a gripper, or a wrist or tactile camera used by the episode, drops off USB:

- Recording stops and is marked failed: "… disconnected, recording terminated".
- A gripper plays "Left gripper disconnected" or "Right gripper disconnected", a camera "Recording failed."; the gripper LED turns yellow.
- The failed recording is not counted, exported or uploaded.
- No resume: start a new recording after the device reconnects.

### Headset disconnects while recording {#pico-disconnect}

When the PICO-port cable is loose, the headset disconnects, or pose / headset video stops updating for about 3 seconds:

- Recording stops and is marked failed, with "Pico issue: recording interrupted" and the kind (for example "Pico disconnected", "Pico tracker disconnected", "Pico pose data has not updated for 3 seconds").
- "Pico connection failed." or "Tracker connection failed." plays, and the gripper LED turns yellow.
- The failed recording is kept for diagnosis, not counted, exported or uploaded.
- No resume: after recovery you see "Pico has recovered. You can start a new recording when the device is ready."; start a new recording.

### After stopping {#record-stop}

Long-press left or click "Stop recording": the episode is saved to the current task and the LED flashes white once. Numbering: [Project page](projects-export.md#projects).

**XHE finalization check**: passes if each camera skipped no more than **2%** of captured frames; otherwise the camera's frame counts are shown. Finalized recordings can be [played back](projects-export.md#playback) from the Project page.

[Delete](#record-delete) a questionable episode on the spot and re-record.

### Episode states {#episode-state}

| State | Meaning | Available actions |
|---|---|---|
| Ready | Raw file on the device, not uploaded | Play back, export, upload, archive, delete |
| Uploaded | Uploaded; raw file still on the device | The same |
| Archived | Raw file deleted; only the record remains | Delete only |
| Discarded | Failed part-way (for example a [headset disconnect](#pico-disconnect), gripper dropout or power loss); kept for diagnosis | Delete |

Uploads **keep local files by default**; to delete, tick auto-archive before uploading, or [archive](projects-export.md#archive) later.

### Deleting the previous episode {#record-delete}

- **Buttons**: double-click the left gripper to enter delete confirmation, then double-click again to delete, see [Buttons](gripper.md#buttons).
- **Console**: "Delete last episode and record again" deletes the latest episode and starts recording at once, with no confirmation.
- **Earlier episodes**: click "Delete" on the row in the [Project page](projects-export.md); MCAP and H264 export files go too. This cannot be undone.

![Selecting an episode to delete on the Project page](../assets/backpack/delete-select-en.webp)

![The delete confirmation](../assets/backpack/delete-confirm-en.webp)
