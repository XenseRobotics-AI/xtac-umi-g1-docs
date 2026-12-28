# Troubleshooting

Find the cause and fix by symptom, using the voice announcement, the [gripper LEDs](gripper.md#leds) and the Live monitoring page's status dots.

!!! danger "Odor, smoke, obvious overheating, structural damage or damaged cable insulation"
    Cut the power and stop using the device immediately. Note the serial number on the body and contact technical support.

## Power and connectors {#power}

??? failure "The headset loses power during use"
    **Cause:** underpowered, or the power bank stopped output on the original port when a second device was connected.

    **Fix:** choose and wire the power bank as in [Power-bank power](unbox-connect.md#powerbank); connect nothing else to it during collection.

??? failure "Poor contact in the DC, PICO or USB port"
    **Cause:** the board has shifted under load (a hardware fault).

    **Fix:** do not force the connector; note the body SN and contact technical support for repair.

??? failure "A gripper LED is dark, or the log repeatedly shows `mcu ... disconnected / reconnected`"
    **Cause:** poor cable contact, or not plugged into UMI-L / UMI-R. When one gripper drops out, the other shows solid red.

    **Fix:** seat the Type-C cable and tighten the locking screws; if it continues, report the SN and time to technical support.

## Headset and trackers {#tracker}

??? failure "The pose card's status dot is yellow, with “Tracker out of view”, “Tracker not connected” or “Pose stale”"
    **Cause:** the tracker pose is invalid (out of view, tracking fault, not powered on or not paired). "Tracker not connected" means the backpack is not receiving that tracker (not powered on, not paired, or not connected to the headset); "Pico offline" means the headset is not connected to the backpack.

    **Fix:**

    - Move the grippers back into the headset's view.
    - Confirm the trackers show blue, are [paired to the headset](../common/pico4.md#pico-tracker-bind) and are in independent tracking mode.
    - For "Tracker not connected", confirm the tracker is powered on and paired, then check the headset-to-backpack connection.
    - For "Pico offline", check the XTac UMI XR connection; see [The app's screen](../common/pico4.md#pico-toolkit-ui).

??? failure "Cannot start recording after swapping a tracker during a session"
    **Cause:** 0.6.0-rc.6 and earlier remember every tracker seen in the session and require all of them online; after a swap they never all come back, and swapping the original back does not recover it.

    **Fix:** upgrade to 0.6.0-rc.7 or later. An old tracker that has been offline for 3 seconds is removed from the list once enough trackers are online; before upgrading, reconnect the headset. A tracker dropping out during recording still stops recording as before.

??? failure "The pose is online, but the 3D model does not move"
    **Cause:** the tracker app in the headset has not fully started.

    **Fix:** hold the tracker's power button to reactivate it and restart the app in the headset.

??? failure "Left and right gripper poses are swapped"
    **Cause:** trackers fitted or paired on the wrong sides (odd left, even right).

    **Fix:** check against [Reading a tracker SN](../common/pico4.md#pico-tracker-sn) and swap them back.

??? failure "Recording fails or headset settings do not apply after installing or updating the headset app"
    **Reason**: The native 5.1 headset app reports camera settings that need Collector 0.6.0-rc.3 or later; older collectors reject them.

    **Fix**: Upgrade the backpack Collector to 0.6.0 first, then install or update the headset app, see [Native headset app](../common/pico4.md#pico-native).

??? failure "The old “XENSE XR console” or its connection controls are missing on the headset"
    **Reason**: From native 5.1 the app opens straight into full-screen passthrough; connection and settings are in the operation panel in the view.

    **Fix**: Point the right controller at the panel and pick the "XTac 背包" connection mode, then tap "连接". The app configures 6DoF, independent tracking and 60Hz tracking by itself. See [Native headset app](../common/pico4.md#pico-native).

## Connecting and reaching the console {#connect}

<span id="tablet-adb"></span>

??? failure "The tablet does not open the console when connected to the backpack over USB"
    **Cause:** the tablet was factory reset, USB debugging was turned off, or debugging authorizations were revoked.

    **Fix:** for daily use, connect through the [backpack hotspot](network.md#softap) instead. If you need USB, confirm the cable is in `HOST1` / `HOST2`, the tablet is unlocked, and re-enable USB debugging (bundled REDMI Pad 2 SE shown):

    === "1. Developer mode"

        Settings → My device, tap "OS version" about 7 times.

        ![Tap OS version](../assets/backpack/tablet-adb-1-os-version.webp)

    === "2. Developer options"

        Settings → Additional settings → Developer options.

        ![Developer options under Additional settings](../assets/backpack/tablet-adb-2-developer-entry.webp)

    === "3. USB debugging"

        In the Debugging group, turn on "USB debugging".

        ![Turn on USB debugging](../assets/backpack/tablet-adb-3-usb-debugging.webp)

    === "4. Trust the backpack"

        Connect to the backpack. At "Allow USB debugging?", select "Always allow from this computer" and tap Allow.

??? failure "Connected to the backpack hotspot, but the console does not open"
    **Cause:** wrong backpack (every hotspot name starts with `xense-`), the address lacks `http://` (iOS / Safari treats it as a search), or the device cannot resolve `.local`.

    **Fix:**

    - Check the hotspot name matches the body label (the password is on the label too).
    - Enter the full address `http://192.168.44.1`, or the `http://xense-xxxxxx.local` address on the label.
    - If occasionally unresponsive, power-cycle the backpack. Access details: [The backpack hotspot](network.md#softap).

??? failure "Cannot find the backpack hotspot"
    **Cause:** the hotspot is 5GHz only.

    **Fix:** use a 5GHz-capable device, or go through the site network; see [Joining a site network](network.md#lan).

??? failure "A PC cannot open `xense-xxxxxx.local`, but a phone can"
    **Cause:** mDNS resolution on Windows is unreliable.

    **Fix:** use the IP address from the top-bar [network dropdown](network.md#status); on the hotspot, use `http://192.168.44.1`.

??? failure "The console disconnects during collection; Wi-Fi switched to another network"
    **Cause:** the system switched to another saved network.

    **Fix:** turn off "auto-connect" for other networks, or forget them.

??? failure "The backpack's network page cannot find the site Wi-Fi"
    **Cause:** the backpack joins 5GHz Wi-Fi only.

    **Fix:** use a wired connection or the backpack hotspot.

??? failure "After extended use, the Wi-Fi disconnects and the body is hot"
    **Cause:** overheating.

    **Fix:** restart the backpack; check the vent and fan, and report it if it recurs.

??? failure "3D views show “3D view unavailable in this browser (WebGL not supported)”"
    **Cause:** the browser cannot use WebGL; recording and export are unaffected.

    **Fix:** use a browser or device that supports 3D.<!-- TODO: 是否给出推荐浏览器 / 开启硬件加速的具体说明 -->

## Collection and recording {#record}

??? failure "The record button is gray, or the gripper button is refused (solid yellow LED)"
    **Cause:** a [recording gate](monitor-record.md#record-gates) did not pass; a dialog states which.

    **Fix:**

    - **No project / task**: select a [project and task](monitor-record.md#project-task) at the bottom of the Live monitoring page.
    - **"Pico not ready"**: wait for the headset to connect and the pose dot to turn green.
    - **"Tracker not ready"**: move the grippers back into view and move them slightly.
    - **No gripper MCU online**: check the gripper cables, see [Power and connectors](#power).
    - **Other messages**: see the entries below.

??? failure "Recording refused: “Recording encryption is unavailable, so recording is blocked”"
    **Cause:** the device had a platform public key installed, but the key is missing, corrupted or replaced, or the device key is unavailable. To avoid storing plaintext, the device refuses to record.

    **Fix:** check the status under System → [Recording encryption](system.md#encryption) and contact technical support to reinstall the key.

??? failure "Recording refused: “Recording encryption is on: only projects that record in the XHE format can record”"
    **Cause:** encrypted devices do not support V1 projects.

    **Fix:** create an XHE project to record; see [Picking a project and task](monitor-record.md#project-task).

??? failure "The History page marks encrypted recordings with a lock, or says the project and device encryption states differ"
    **Reason**: A device with recording encryption on can only use encrypted projects; a project is fixed as encrypted or plain when created, and existing plain projects are not migrated.

    **Fix**: Create a new project (it will be encrypted), see [Recording encryption](system.md#encryption). The History page marks encrypted projects and tasks "Encrypted".

??? failure "Message: “A cable is connected, but internet traffic is not using Ethernet”"
    **Reason**: The cable is connected but the wired network does not reach the internet, or routing has not switched to Ethernet.

    **Fix**: Check that the wired network reaches the internet. Uploads and time sync switch to Ethernet automatically; LAN access from the tablet still uses Wi-Fi, see [Wired preferred](system.md#wired-first).

??? failure "Encrypted file names differ, or the decryptor does not recognize them"
    **Reason**: From 0.6.0-rc.4 the encrypted file is named `<episode ID>.g1.xhe.mcap.encrypt`; the new decryptor reads the old name `<episode ID>.xhe.encrypt.mcap` too.

    **Fix**: Use the new offline decryptor, see [Decrypting encrypted recordings](projects-export.md#decrypt).

??? failure "A tactile camera feed appears on the wrong camera, or a camera reports an error at record start"
    **Reason**: Camera node numbers swap after re-enumeration; versions before 0.6.0-rc.4 opened the old node.

    **Fix**: Upgrade to Collector 0.6.0; if a camera changes node while starting to record, recording is refused—retry.

??? failure "Recording refused: “… gripper firmware version … is too old; this Collector version requires … or later”"
    **Cause:** gripper firmware below 1.3.3; see the [version baseline](versions.md#baseline).

    **Fix:** upgrade to 1.3.3 as in [Gripper firmware](versions.md#gripper-firmware). Reconnect USB for a leader; reconnect 24V power for a follower, leaving USB connected. Check the version before recording.

??? failure "Recording refused: “Task '…' has reached its cumulative collection target (N/M)”"
    **Cause:** the target counts cumulatively, and **neither uploading nor archiving frees capacity**; see [Picking a project and task](monitor-record.md#project-task).

    **Fix:** raise the target, delete episodes that should not count, or create a new task.

??? failure "Recording refused: “Your hands are outside the starting pose range, so recording was blocked”"
    **Cause:** the hands are outside the [starting range](monitor-record.md#initial-pose); the message gives direction and distance.

    **Fix:**

    - Look forward, bring both hands in front of and below the body, naturally apart, hold still and retry.
    - Always out of range on Z: check the project's "Headset mount" matches how the headset is worn; a wrong mount requires a new project.

??? failure "Recording refused: “Could not get valid headset and tracker poses at the same time”"
    **Cause:** no simultaneous valid poses from the headset and both trackers within 1.5 seconds.

    **Fix:** work through [Headset and trackers](#tracker); move the grippers slightly to wake the trackers and retry.

??? failure "Recording refused: “The tracker positions are opposite to their left/right gripper bindings” or “Unable to confirm the left/right gripper positions”"
    **Cause:** swapped grippers, trackers or bindings, or hands crossed or too close to tell apart.

    **Fix:** hold your hands apart and retry; if it still says opposite, check as in [Left and right gripper poses are swapped](#tracker).

??? failure "Recording refused: “Failed to reset Pico coordinates before recording”"
    **Cause:** the headset is disconnected, XTac UMI XR is not in the foreground, or the XR version does not support the reset.

    **Fix:** make sure XTac UMI XR is in the foreground showing "Connected" and its version matches the [version baseline](versions.md#baseline), then retry.

??? failure "Recording refused: “Recording disk is N% used, at the 70% limit”"
    **Cause:** new recordings are blocked at 70% recording-disk usage to leave space for exports.

    **Fix:** [archive](projects-export.md#archive) exported data, or delete unneeded episodes (cannot be undone). Uploading alone frees no space.

??? failure "The gripper LED turns solid yellow during recording"
    **Cause:** a camera or required channel dropped; the episode is invalid.

    **Fix:** stop, delete and re-record; check the cable of the feed that dropped.

??? failure "The headset disconnected during recording; the episode was interrupted and marked failed"
    **Cause:** see [Headset disconnects while recording](monitor-record.md#pico-disconnect).

    **Fix:** check the cable to the `PICO` port, the headset battery and XTac UMI XR; for "Tracker connection failed", check the tracker. Start a new recording when ready.

??? failure "While recording: “… disconnected, recording terminated”, and the episode is marked failed"
    **Cause:** a gripper or camera dropped off USB; see [USB device disconnects while recording](monitor-record.md#usb-disconnect).

    **Fix:** check that Type-C cable and port and record again once the device is back; if it keeps happening, work through [loose contacts](#power).

??? failure "The recording card shows “Low FPS”, or the episode is marked suspect after stopping"
    **Cause:** usually a USB cable, port or bandwidth issue.

    **Fix:** replug the cable, confirm the frame rate is back, then delete the episode and re-record.

??? failure "After stopping, an episode is marked “Gripper IMU lost N samples” or “Gripper encoder lost N samples”"
    **Reason**: With the native IMU (gripper firmware 1.3.4 and later, 1125Hz), any gap in capture time is counted; encoder firmware before 1.3.4.5 occasionally skipped sequence numbers.

    **Fix**: The episode is still usable and not marked failed. If it happens often, check the gripper cable and power; for encoder losses upgrade gripper firmware to 1.3.4.5 or later. See [XHE data format · Gripper IMU](xhe-format.md#imu-gripper).

??? failure "About 5 seconds of lost data after a leader gripper is powered up again"
    **Cause:** known issue; the Collector reconnects automatically.

    **Fix:** wait about 5 seconds after power-up before recording.

??? failure "A recording failed, with power loss or a system restart as the reason"
    **Cause:** power loss or a service restart during recording; the episode was not finalized.

    **Fix:** delete and re-record; if power losses recur, check [Power and ports](#power).

??? failure "The gripper LED is solid red"
    **Cause:** a gripper or camera dropped out, or a required channel is missing.

    **Fix:** reconnect the offline feed's cable and check "(Offline)" devices in [Device information](system.md#device-info); if it persists, power-cycle the backpack.

??? failure "The gripper LED flashes red rapidly"
    **Cause:** the gripper MCU self-check found a fault.

    **Fix:** reconnect the gripper's Type-C cable or power-cycle; if it recurs, note the SN and contact technical support.

??? failure "Buttons do not respond: double-click refused (fast yellow flash), or long press ignored during recording"
    **Cause:** designed behavior: during recording, double-click and right long press are ignored; double-click is refused with nothing to delete, and ignored for 3 seconds after a deletion.

    **Fix:** see the gesture table in [Buttons](gripper.md#buttons); bindings are at System → [Capture settings](system.md#capture-settings).

??? failure "No voice announcement when recording starts or stops"
    **Cause:** muted or volume 0.

    **Fix:** check the switch and volume at System → [Capture settings › Voice prompts](system.md#voice) and click "Preview".

??? failure "The fisheye view is blurred"
    **Cause:** the focus ring was knocked.

    **Fix:** turn it back until sharp; for a dirty lens see [Maintenance](../common/maintenance.md).

??? failure "Switching project, gripper calibration, a firmware upgrade or a system update is refused with “Recording in progress”"
    **Cause:** not allowed while recording.

    **Fix:** stop recording first.

## Replay, export and data {#export}

??? failure "Message: “Encrypted: no on-device playback”, or export says encrypted recordings are not included"
    **Cause:** the device has [recording encryption](system.md#encryption) on and cannot decrypt on the device.

    **Fix:** download or upload the encrypted file and manifest from the Project page and hand them to the platform for decryption; see [Encrypted recordings](projects-export.md#encrypted).

??? failure "Playback refused because live preview or an export is using the device"
    **Cause:** playback, live preview and export share the hardware codec and exclude each other.

    **Fix:** click "Stop streaming" on the Live monitoring page, close the monitor page on other devices, wait for exports to finish, and retry after a few seconds.

??? failure "Archived recordings cannot be played back or exported again"
    **Cause:** expected; [archiving](projects-export.md#archive) deletes the raw files.

    **Fix:** export every required format before archiving.

??? failure "The upload finished, but no disk space was freed"
    **Cause:** uploads **keep local files by default**.

    **Fix:** before uploading, select "Automatically archive after upload (delete local source files; keep metadata only)", or click "Archive" afterwards.

??? failure "An NFS / FTP upload fails, or “Test read/write” does not pass"
    **Cause:** the target does not meet the requirements, or the path / port is wrong.

    **Fix:** at System → [Upload configurations](system.md#upload), follow the check's messages:

    - The target directory must already exist; the device does not create it.
    - The account needs write, read, rename and delete permission.
    - NFS: check protocol version and UID / GID. FTPS: check the certificate and whether a private CA is needed.
    - If it still fails, contact technical support with the check message, device SN, console version and backend type.

??? failure "Saving an S3 configuration fails: “Virtual-hosted addressing requires a DNS-compatible bucket name”"
    **Cause:** Virtual-hosted-style is selected, but the bucket name has capitals, underscores or similar.

    **Fix:** switch to Path-style, or use a bucket name with only lowercase letters, digits, hyphens and dots; see [Upload configuration](system.md#upload).

??? failure "A COS upload is refused: “factory SN could not be read” or “Factory SN … cannot be used as a COS directory name”"
    **Cause:** "Separate directory per device (factory SN)" is on, but the factory SN is unusable.

    **Fix:** note the body SN and contact technical support. To upload urgently, untick "Separate directory per device" under System → [Upload configuration](system.md#upload).

??? failure "A COS upload is refused: “This legacy task already has uploads and cannot be split by device”"
    **Cause:** the task was uploaded on an earlier version and keeps its original directory.

    **Fix:** untick "Separate directory per device" to continue, or create a new task.

??? failure "The LeRobot dataset is larger than expected"
    **Cause:** about 0.5GB per hour is normal; size is set by "Export quality".

    **Fix:** plan capacity accordingly; choose "Compact" for size-sensitive new projects.

??? failure "After upgrading, exported or uploaded datasets need re-export"
    **Cause:** export rules changed (pose origin and left-hand TCP convention from 0.4.6, time alignment from 0.4.7), so old exports are marked stale.

    **Fix:** re-export recordings whose raw files remain. Do not mix old and new exports in one dataset; tell them apart by `tcp_frame_convention` in `meta/info.json`, see [Export formats](projects-export.md#lerobot).

## TF card {#tf-card}

??? failure "Message: “The TF card's file system is not recognized or not supported”"
    **Cause:** the card is unformatted or uses an unsupported file system. The device never formats cards.

    **Fix:** format it as exFAT on a computer and insert it again.

??? failure "Message: “The TF card is read-only” or “The TF card is mounted but cannot be written to”"
    **Cause:** the card's write-protect switch is on, or the card is damaged.

    **Fix:** turn off the write-protect switch and reinsert the card; if that does not help, replace the card.

??? failure "Copy failed: “the recording is larger than 4 GB, which a FAT32 card cannot hold”"
    **Cause:** FAT32 cannot hold files over 4GB.

    **Fix:** format the card as exFAT. Recordings not yet copied stay on the device and are copied again automatically once the card is back.

??? failure "Copy failed: “the data read back did not match”"
    **Cause:** the card may be damaged. No file for this recording is left on the card.

    **Fix:** replace the card. The device retries automatically later.

??? failure "Message: “Could not eject the TF card. Do not remove it yet.” or “The TF card is in use”"
    **Fix:** tap "Safely eject" again later and remove the card after "Safely ejected" appears.

??? failure "Message: “The TF card mount helper is unavailable”"
    **Fix:** restart the backpack. If it still appears, contact technical support.

## Upgrades {#update}

??? failure "Power lost during an upgrade / console unreachable after an update"
    **Cause:** the software restarts on update and the page waits up to 90 seconds; a failed start [rolls back](versions.md#rollback) automatically.

    **Fix:**

    1. Refresh the page.
    2. If still unreachable, power-cycle the backpack.
    3. Check "Last operation / Last error" on the System update page; if it rolled back, import the bundle again.

??? failure "The upgrade bundle fails verification"
    **Cause:** corrupt file, too large a version gap, or older than the current version.

    **Fix:** read "Last error" and upload a fresh download; for version-skipping upgrades, ask technical support for intermediate bundles. The running version is unaffected.

??? failure "After flashing gripper firmware, the gripper is unstable and frames are silently dropped"
    **Cause:** flashing ends with a soft reset, so the USB-to-serial chip is not power-cycled.

    **Fix:** reconnect USB for a leader; reconnect 24V power for a follower, leaving USB connected. Then check the version; see [Gripper firmware](versions.md#gripper-firmware).

---

If the problem persists, click "Export diagnostics" in System → [Device information](system.md#device-info) and send the encrypted ZIP to technical support; if the console is unreachable, send error screenshots. Contact channels: [Support and feedback](../common/reference.md#support).
