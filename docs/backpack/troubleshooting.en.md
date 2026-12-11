# Troubleshooting

Find the cause and fix by symptom. Before troubleshooting, note the voice announcement, the [gripper LEDs](gripper.md#leds) and the Live monitoring page's status dots.

!!! danger "Odor, smoke, obvious overheating, structural damage or damaged cable insulation"
    Cut the power and stop using the device immediately. Note the serial number on the body and contact technical support.

## Power and connectors {#power}

??? failure "The headset loses power during use"
    **Cause:** the headset is underpowered, or the power bank stopped output on the original port when a second device was connected.

    **Fix:** choose and wire the power bank as in [Power-bank power](unbox-connect.md#powerbank); do not connect other devices to it during collection.

??? failure "Poor contact in the DC, PICO or USB port"
    **Cause:** the board has shifted under load (a hardware fault).

    **Fix:** do not force the connector. Note the body SN and contact technical support for repair.

??? failure "A gripper's LED is dark, or the system log repeatedly shows `mcu ... disconnected / reconnected`"
    **Cause:** the gripper cable has poor contact or is not in UMI-L / UMI-R. When one gripper drops out, the other shows solid red (a system problem).

    **Fix:** seat both ends of the Type-C cable and tighten the locking screws. If disconnections continue, report the SN and time period to technical support.

## Headset and trackers {#tracker}

??? failure "The pose card's status dot is yellow, with “Tracker out of view” or “Pose stale”"
    **Cause:**

    - **Yellow dot**: the headset is connected, but the tracker pose is invalid (out of view, tracking fault, or not powered on / not paired); poses during that time are unreliable.
    - **"Pico offline"**: the headset is not connected to the backpack.

    **Fix:**

    - Move the grippers back into the headset's field of view.
    - Confirm both trackers show blue, are [paired to the headset](../common/pico4.md#pico-tracker-bind) and are in independent tracking mode.
    - For "Pico offline", check that XTac UMI XR is connected; see [The app's screen](../common/pico4.md#pico-toolkit-ui).

??? failure "The pose is online, but the 3D model does not move"
    **Cause:** the tracker app in the headset has not fully started (for example, first use of the day without pressing the tracker button).

    **Fix:** hold the tracker's power button to reactivate it and restart the app in the headset; before recording, move a gripper and confirm the model follows.

??? failure "Left and right gripper poses are swapped"
    **Cause:** the trackers were fitted or paired on the wrong sides. The SN rule is odd for left, even for right.

    **Fix:** check against [Reading a tracker SN](../common/pico4.md#pico-tracker-sn) and swap them back; before recording, move one gripper alone to confirm.

## Connecting and reaching the console {#connect}

<span id="tablet-adb"></span>

??? failure "The tablet does not open the console when connected to the backpack"
    **Cause:** the tablet was factory reset, USB debugging was turned off, or debugging authorizations were revoked (the bundled tablet ships authorized).

    **Fix:** confirm the cable is in `HOST1` / `HOST2` and the tablet is unlocked. If the console still does not open, re-enable USB debugging and trust the backpack (bundled REDMI Pad 2 SE shown):

    === "1. Developer mode"

        Settings → My device, tap "OS version" about 7 times until developer mode is enabled.

        ![Tap OS version](../assets/backpack/tablet-adb-1-os-version.webp)

    === "2. Developer options"

        Settings → Additional settings → Developer options.

        ![Developer options under Additional settings](../assets/backpack/tablet-adb-2-developer-entry.webp)

    === "3. USB debugging"

        In the Debugging group, turn on "USB debugging" and confirm.

        ![Turn on USB debugging](../assets/backpack/tablet-adb-3-usb-debugging.webp)

    === "4. Trust the backpack"

        Connect the tablet to the backpack. At "Allow USB debugging?", select "Always allow from this computer" and tap Allow.

    After authorization the backpack disables the tablet's debugging-authorization timeout, and later connections open the console automatically.

??? failure "Connected to the backpack hotspot, but the console does not open"
    **Cause:**

    - **Wrong backpack**: every backpack hotspot name starts with `xense-`.
    - **Missing `http://`**: iOS / Safari treats the device name as a search term, so no request is sent.
    - **`.local` cannot be resolved**: some Android devices do not support it.

    **Fix:**

    - Check the hotspot name matches the Wi-Fi line on the body label (the password is also on the label).
    - Enter the full address `http://192.168.44.1` (the hotspot gateway is fixed), or the `http://xense-xxxxxx.local` address on the label's last line.
    - With a weak signal, move closer; if the backpack is occasionally unresponsive, power-cycle it.
    - Access methods: [The backpack hotspot](network.md#softap).

??? failure "Cannot find the backpack hotspot"
    **Cause:** the hotspot is 5GHz only; 2.4GHz-only devices cannot see it.

    **Fix:** use a 5GHz-capable device, or connect the backpack to the site network and access it over the LAN; see [Joining a site network](network.md#lan).

??? failure "A PC cannot open `xense-xxxxxx.local`, but a phone can"
    **Cause:** mDNS resolution on Windows is unreliable.

    **Fix:** use the IP address, shown in the top-bar [network dropdown](network.md#status) (viewable from the tablet over USB). On the hotspot, use `http://192.168.44.1`.

??? failure "The console disconnects during collection; Wi-Fi switched to another network"
    **Cause:** Windows / the tablet switched automatically to a saved network with a "better signal".

    **Fix:** turn off "auto-connect" for other saved networks, or forget them, keeping only the backpack hotspot.

??? failure "The backpack's network page cannot find the site Wi-Fi"
    **Cause:** the backpack joins and lists 5GHz Wi-Fi only.

    **Fix:** use a wired connection or the backpack hotspot.

??? failure "After extended use, the Wi-Fi disconnects and the body is hot"
    **Cause:** the backpack is overheating.

    **Fix:** restart the backpack. Check the vent is not blocked and the fan is running; if it recurs, report it for repair.

??? failure "3D views show “3D view unavailable in this browser (WebGL not supported)”"
    **Cause:** the browser cannot use WebGL. The pose views on the monitor and playback pages and the calibration model preview show only this notice; recording and export are unaffected.

    **Fix:** to see 3D views, use a browser or device that supports 3D.<!-- TODO: 是否给出推荐浏览器 / 开启硬件加速的具体说明 -->

## Collection and recording {#record}

??? failure "The record button is gray, or the gripper button is refused (solid yellow LED)"
    **Cause:** a [recording gate](monitor-record.md#record-gates) did not pass; a dialog states which.

    **Fix:**

    - **No project / task**: select a [project and task](monitor-record.md#project-task) at the bottom of the Live monitoring page.
    - **"Pico not ready"**: wait for the headset to connect and the pose dot to turn green.
    - **"Tracker not ready"**: move the grippers back into the headset's view and move them slightly.
    - **No gripper MCU online**: check the gripper cables, see [Power and connectors](#power).
    - **Other messages** (firmware too old, target reached, disk full, coordinate reset failed, trackers swapped, starting pose out of range): see the entries below.

??? failure "Recording refused: “… gripper firmware version … is too old; this Collector version requires 1.2.7 or later”"
    **Cause:** the gripper firmware is too old. Leader and follower grippers need firmware 1.3.1 or later, see the [version baseline](versions.md#baseline).

    **Fix:** upgrade to 1.3.1 as in [Gripper firmware](versions.md#gripper-firmware). Reconnect USB for a leader; reconnect 24V power for a follower, leaving USB connected. Check the version in Device information before recording.

??? failure "Recording refused: “Task '…' has reached its cumulative collection target (N/M)”"
    **Cause:** the target counts **cumulatively**, and **neither uploading nor archiving frees capacity**; see [Picking a project and task](monitor-record.md#project-task).

    **Fix** (any of):

    - raise the task's target count;
    - delete episodes that should not count on the Project page (such as accidental short or suspect episodes);
    - create a new task to count from zero.

??? failure "Recording refused: “Your hands are outside the starting pose range, so recording was blocked”"
    **Cause:** headset modes require both hands to be in the [starting range](monitor-record.md#initial-pose) in front of and below the body at record start; the message names each hand, the direction and the distance in centimetres.

    **Fix:**

    - Look forward, bring both hands back in front of and below the body, naturally apart, hold still and start again.
    - Always out of range on Z: check the project's "Headset mount" matches how the headset is worn; worn around the neck with On head selected, the hands look too high. The mount cannot be changed after creation, so a wrong one requires a new project.
    - A crooked headset, or looking down or turning sideways at the start, also shifts the range.

??? failure "Recording refused: “Could not get valid headset and tracker poses at the same time”"
    **Cause:** within 1.5 seconds the device did not get valid poses from the headset and both trackers at the same time.

    **Fix:** work through [Headset and trackers](#tracker): trackers in view with a blue LED, pose card showing a green dot; move the grippers slightly to wake the trackers, then retry.

??? failure "Recording refused: “The tracker positions are opposite to their left/right gripper bindings” or “Unable to confirm the left/right gripper positions”"
    **Cause:** swapped grippers, wrongly fitted trackers or swapped bindings; left and right also cannot be told apart when the hands are crossed, too close or tracking is unstable.

    **Fix:** look forward, hold your hands apart without crossing, move slightly to wake the trackers and retry. If it still says opposite, check the grippers are in the correct hands, and check tracker fitting and binding as in [Left and right gripper poses are swapped](#tracker).

??? failure "Recording refused: “Failed to reset Pico coordinates before recording”"
    **Cause:** the headset is disconnected, XTac UMI XR is not in the foreground, or the XR version does not support the reset; the reason follows the colon.

    **Fix:** make sure the headset is connected, XTac UMI XR is in the foreground showing "Connected", and its version matches the [version baseline](versions.md#baseline), then retry.

??? failure "Recording refused: “Recording disk is N% used, at the 70% limit”"
    **Cause:** from Collector 0.5.0, new recordings are blocked at 70% recording-disk usage to leave space for exports.

    **Fix:**

    - **Archive**: after exporting (download or upload), [archive](projects-export.md#archive) the data.
    - **Delete**: delete unneeded episodes on the Project page; their MCAP and H264 files go too, and this cannot be undone.
    - Uploading does not free space; click "Archive" as well.

??? failure "The gripper LED turns solid yellow during recording"
    **Cause:** a fatal problem occurred in this episode (for example a camera or required channel dropped), so it is invalid; the LED stays yellow until recording ends.

    **Fix:** stop, delete the episode and record again; check the cable of the feed that dropped.

??? failure "The headset disconnected during recording; the episode was interrupted and marked failed"
    **Cause:** the headset's USB link or connection dropped, or pose / images stopped updating for about 3 seconds; see [Headset disconnects while recording](monitor-record.md#pico-disconnect).

    **Fix:** check the cable from the headset to the backpack's `PICO` port, the headset battery, and that XTac UMI XR is running; for "Tracker connection failed", check the tracker. Recording **does not resume automatically**; start a new one when ready.

??? failure "While recording: “… disconnected, recording terminated”, and the episode is marked failed"
    **Cause:** a gripper, or a wrist fisheye or tactile camera used by this episode, dropped off USB; see [USB device disconnects while recording](monitor-record.md#usb-disconnect).

    **Fix:** check that device's Type-C cable and port, wait for it to come back (its view returns or the gripper LED returns to standby), then start a new recording. If it keeps happening, work through [loose contacts](#power).

??? failure "The recording card shows “Low FPS”, or the episode is marked suspect after stopping"
    **Cause:** a camera's good-frame rate stayed below 90% of nominal, usually a USB cable, port or bandwidth issue; the camera itself reports no error.

    **Fix:** after stopping, replug that camera's cable, confirm on the monitor page that the frame rate is back, then delete the suspect episode and record again.

??? failure "About 5 seconds of lost data after a leader gripper is powered up again"
    **Cause:** known issue. About 0.5 seconds after a leader gripper is powered up and starts streaming, it occasionally stops answering; the Collector reconnects automatically and it recovers in about 5 seconds.

    **Fix:** nothing to do; do not start recording the instant a gripper powers up.

??? failure "A recording failed, with power loss or a system restart as the reason"
    **Cause:** the backpack lost power, or the system or capture service restarted, during recording, so the episode was not finalized.

    **Fix:** the files may be incomplete; delete and record again. If power losses recur, check the power supply and cabling; see [Power and ports](#power).

??? failure "The gripper LED is solid red"
    **Cause:** the backpack reports a system problem (a gripper or camera dropped out, or a required channel is missing); the LED stays red until it clears.

    **Fix:**

    - Reconnect the cable of the feed shown as offline on the Live monitoring page.
    - In [Device information](system.md#device-info), check which camera is marked "(Offline)" and that both gripper MCUs are present.
    - If it persists, power-cycle the backpack.

??? failure "The gripper LED flashes red rapidly"
    **Cause:** the gripper's MCU self-check reports an internal fault (for example a sensor fault); meanwhile it ignores the backpack's LED commands.

    **Fix:** reconnect that gripper's Type-C cable or power-cycle the backpack. If it recurs, note the gripper SN and contact technical support.

??? failure "Buttons do not respond: double-click refused (fast yellow flash), or long press ignored during recording"
    **Cause:** designed state-machine behavior:

    - during recording, a double-click and a right-gripper long press are silently ignored to prevent accidental input;
    - a double-click is refused when there is nothing to delete;
    - a double-click has no effect during the 3-second cooldown after a deletion.

    **Fix:** use the gesture table in [Buttons](gripper.md#buttons); current bindings are at System → [Capture settings](system.md#capture-settings).

??? failure "No voice announcement when recording starts or stops"
    **Cause:** usually muted or volume 0.

    **Fix:** at System → [Capture settings › Voice prompts](system.md#voice), check the switch and volume and click "Preview" next to each line; the page shows which device played the sound and why. If the headset app lacks the audio for a line, it plays through the backpack's speaker.

??? failure "The fisheye view is blurred"
    **Cause:** the focus ring was knocked.

    **Fix:** check both fisheye views before collecting; turn the focus ring back until sharp. Clean a dirty lens with a lint-free cloth; see [Maintenance](../common/maintenance.md).

??? failure "Switching project, gripper calibration, a firmware upgrade or a system update is refused with “Recording in progress”"
    **Cause:** these operations are not allowed while recording.

    **Fix:** stop recording first (Live monitoring page button or a long press on the left gripper).

## Replay, export and data {#export}

??? failure "Playback refused because live preview or an export is using the device"
    **Cause:** playback, live preview and export share the hardware codec. Playback is refused while Live monitoring is open in another tab or device, or an export is running; a camera counts as busy for up to 15 seconds after disconnecting. Starting an export during playback is also refused.

    **Fix:** click "Stop streaming" on the Live monitoring page and close the monitor page in other tabs and devices; wait for any export to finish. Click Playback again after a few seconds.

??? failure "Archived recordings cannot be played back or exported again"
    **Cause:** expected. [Archiving](projects-export.md#archive) deletes the raw files and keeps only the record; "Playback" is grayed out with "Archived; local source files deleted".

    **Fix:** export every required format before archiving. Recordings never uploaded have no copy once archived; the confirmation warns you.

??? failure "The upload finished, but no disk space was freed"
    **Cause:** expected; uploads **keep local files by default**.

    **Fix:** before uploading, select "Automatically archive after upload (delete local source files; keep metadata only)", or click "Archive" in the task's export dialog afterwards. If both formats are needed, export both first.

??? failure "An NFS / FTP upload fails, or “Test read/write” does not pass"
    **Cause:** the target does not meet the requirements, or the path / port is wrong; go by the check's messages.

    **Fix:** at System → [Upload configurations](system.md#upload), check each item:

    - **Target directory**: must already exist (likewise the NFS target subdirectory); the device does not create it.
    - **Permissions**: the NAS or FTP / FTPS service must let the account write, read back, rename and delete.
    - **NFS**: check the protocol version and UID / GID.
    - **FTPS**: check the server address matches the certificate, and whether a private CA is required.
    - Save and click "Test read/write" again. If it still fails, contact technical support with the exact check message, device SN, console version and backend type.

??? failure "Saving an S3 configuration fails: “Virtual-hosted addressing requires a DNS-compatible bucket name”"
    **Cause:** Virtual-hosted-style is selected, but the bucket name has characters not allowed in a host name, such as capitals or underscores.

    **Fix:** if the service supports Path-style, switch to it; if it requires Virtual-hosted-style, use a bucket name with only lowercase letters, digits, hyphens and dots. See [Upload configuration](system.md#upload).

??? failure "A COS upload is refused: “factory SN could not be read” or “Factory SN … cannot be used as a COS directory name”"
    **Cause:** this COS configuration has "Separate directory per device (factory SN)" on, but the device cannot read its factory SN, or the SN is not a valid directory name. To keep devices' data separate, it does not fall back to the shared directory. The configuration list shows "factory SN unavailable".

    **Fix:** note the SN on the body label and contact technical support. To upload urgently, untick "Separate directory per device" under System → [Upload configuration](system.md#upload); data then goes into the shared directory.

??? failure "A COS upload is refused: “This legacy task already has uploads and cannot be split by device”"
    **Cause:** the task was uploaded on an earlier version and keeps its original remote directory, which cannot gain a device level.

    **Fix:** to continue into the original directory, untick "Separate directory per device"; to split by device, create a new task and upload from it.

??? failure "The LeRobot dataset is larger than expected"
    **Cause:** about 0.5GB per hour is normal; size is mostly set by the project's "Export quality".

    **Fix:** plan capacity at this scale; for size-sensitive new projects choose "Compact". Existing projects cannot be changed.

??? failure "After upgrading, exported or uploaded datasets need re-export"
    **Cause:** expected. Old exports are marked stale when export rules change: from 0.4.6, poses are relative to the headset at each episode start and the left-hand TCP uses the mirrored convention; from 0.4.7, each camera takes its own nearest frame and pose and gripper opening are interpolated at the frame time. Raw recordings are unaffected.

    **Fix:** re-export recordings whose raw files remain; keep old exports of archived ones. Do not merge old and new exports into one dataset; tell them apart by `tcp_frame_convention` in `meta/info.json`, see [Export formats](projects-export.md#lerobot).

## Upgrades {#update}

??? failure "Power lost during an upgrade / console unreachable after an update"
    **Cause:** the collection software restarts on update and the page waits up to 90 seconds; if the new version fails to start, the device falls back to the previous one, see [Rollback](versions.md#rollback).

    **Fix:**

    1. Refresh the page.
    2. If still unreachable, power-cycle the backpack.
    3. On the System update page, check the current version and "Last operation / Last error"; if it fell back, import the bundle again.

??? failure "The upgrade bundle fails verification"
    **Cause:** the file is corrupt or incompletely uploaded, the version gap is too large, or the version is older than the current one.

    **Fix:** read "Last error", then download and upload again. For version-skipping upgrades, request intermediate bundles from technical support. A failed verification does not affect the running version.

??? failure "After flashing gripper firmware, the gripper is unstable and frames are silently dropped"
    **Cause:** flashing ends with a soft reset only, so the USB-to-serial chip is not power-cycled and stays degraded.

    **Fix:** after the gripper restarts, reconnect USB for a leader; reconnect 24V power for a follower, leaving USB connected. Then check the firmware version. See [Gripper firmware](versions.md#gripper-firmware).

---

If the problem persists, open System → [Device information](system.md#device-info), click "Export diagnostics" and send the encrypted ZIP to technical support; if the console is unreachable or the download fails, send error screenshots first. The block of readings at the top right opens "System logs". For contact channels and what to include, see [Support and feedback](../common/reference.md#support).
