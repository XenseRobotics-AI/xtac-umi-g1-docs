# System settings

Open "System" from the console's top bar. A first deployment needs gripper calibration, upload configuration and network setup.

| Item | Purpose | When |
|---|---|---|
| [Device information](#device-info) | Versions, serial numbers, headset, gripper and camera status | Repairs, checking after an upgrade |
| [Gripper configuration](#gripper) | Gripper opening calibration, firmware upgrade | First deployment, after changing a gripper |
| [Capture settings](#capture-settings) | Project capture configuration, recording shortcut, voice prompts | Checking the config, adjusting voice |
| [Upload configurations](#upload) | Remote upload accounts | Before uploading data |
| [Network / Setup](#wifi) | Hotspot switch, site Wi-Fi, wired IP | Changing venue, multi-user access |
| [Camera parameter packages](#camera-profiles) | Import or restore camera parameters | Technical support provides a new pack |
| [System update](#update) | Upgrade | When a new version is available |

**Interface language**{#language}: follows the browser, Chinese or English (other languages fall back to English). Switch temporarily in the System page sidebar or the mobile settings; reloading restores "Follow browser".

!!! warning "Stop recording first"
    While recording, switching project, gripper calibration, gripper firmware upgrades, camera parameter package imports and system updates are refused with "Recording in progress". Stop recording on the Live monitoring page first.

## Device information {#device-info}

![Device information page](../assets/backpack/device-info-en.webp)

Read-only; "Refresh" at the top right reloads it.

- **Collector**: software version, build time, device SN (matches the body label).
- **Headset**: online status, headset serial number, XUMI software version, resolution and camera parameters, current project's headset mount.
- **Grippers**: SN and firmware version of each gripper.
- **Cameras**: camera list, offline ones marked "(Offline)".

When reporting a fault, note the device SN and headset serial number, not the IP (it changes).

**Export diagnostics**: click "Export diagnostics" to download an encrypted ZIP (application logs, kernel log dmesg, system and collection-service logs from the two previous boots, version information) and send it to technical support unchanged; it can also explain unexpected restarts. Other information to include is in [Support and feedback](../common/reference.md#support).

**Clean up leftover data**: click "Scan data" to list leftover files and empty folders that belong to no valid recording (grouped as "Recording files", "H264 archives" and "Export files"), tick items and click "Delete selected".

- Deletion cannot be undone.
- Cleanup is refused while recording or processing data.
- If told the list has expired, scan again.

## Gripper configuration {#gripper}

![Gripper configuration page](../assets/backpack/gripper-en.webp)

Opening calibration normalizes the gripper opening to 0–1: write the zero when closed and the maximum travel when fully open. Values are stored in the gripper, survive power loss and moving to another backpack, and are the same values the Developer Kit calibration script writes. When to recalibrate: see the Developer Kit's [Gripper calibration (zero + travel)](../pc/calibration.md#41).

One gripper at a time, no skipped steps:

1. Confirm the gripper is online; if it shows "Unsupported", check it is a leader gripper with firmware ≥ 1.2.0.
2. Close it fully and hold, then click "Confirm fully closed" to write the zero.
3. Open it to the mechanical limit and hold, then click "Confirm fully open" to write the maximum travel.
4. When "Gripper opening calibration complete" appears, repeat for the other gripper.

!!! danger "Writing overwrites, and both grippers must be finished"
    Writes cannot be undone. A zero alone leaves the opening unusable; calibrating only one gripper puts left and right on different scales, invisibly in the data.

"Gripper firmware update" is further down the same page; see [Gripper firmware](versions.md#gripper-firmware).

## Capture settings {#capture-settings}

### Current project capture configuration {#capture-mode}

![Current project capture configuration](../assets/backpack/capture-mode-en.webp)

Read-only view of the current project's capture configuration, chosen when you [create the project](monitor-record.md#project-task) and fixed afterwards.

| Mode | Grippers | Headset | Camera feeds |
|---|---|---|---|
| Dual gripper | 2 grippers | No headset video (headset still tracks pose) | 6 |
| Dual gripper + stereo headset | 2 grippers | PICO stereo pair | 8 |
| Dual gripper + headset right eye | 2 grippers | PICO right eye | 7 |

The other items (PICO resolution and image source, headset mount, export quality, wrist fisheye rectification, tactile rectified-image export orientation) are explained in [Picking a project and task](monitor-record.md#project-task). Projects created before 0.4.6 show the headset mount as "On head (not specified, legacy project)".

Selecting a project syncs its settings to the headset automatically. From Collector 0.5.0, headset modes and status checks require a compatible newer [headset app](../common/pico4.md#pico-app).

### Wrist fisheye rectification {#undistort}

When on, the wrist view is rectified to straight-line perspective at export; recordings always keep the raw fisheye image.

1080p projects require device-specific 1920×1080 fisheye calibration (gripper firmware 1.3.1 or later). The default-intrinsics message below describes legacy settings and does not replace 1080p calibration. "Not calibrated · rectified with default intrinsics" means the lens model's generic parameters are used; capture and export work normally, slightly less precisely than per-unit calibration.

### Recording shortcut {#keybinding}

With a keyboard on the tablet, click "Bind shortcut" and press a key to start / stop recording with it; "Clear" removes it.

- The shortcut is stored in the current browser; another tablet needs binding again.
- It works only while the console page is open and does not fire while typing in an input box.

On site, recording with the [gripper buttons](gripper.md#buttons) is recommended.

### Voice prompts {#voice}

What is announced and when: see [Voice prompts](gripper.md#voice-cues). Four settings:

- **Switch**: one-click mute.
- **Volume**: 0–100.
- **Language**: Chinese or English, following the interface language by default.
- **Audio output**:
    - **Pico** (default): plays through the headset first; if the headset is not connected, unsupported or playback fails, the backpack speaker plays instead.
    - **Backpack**: all prompts and tones play from the backpack speaker, from the next prompt after saving.
    - "Pico connection failed" always plays from the backpack.

"Preview" confirms where the sound comes out.

## Upload configurations {#upload}

![Upload configurations page](../assets/backpack/upload-en.webp)

Save named remote upload accounts here; bind one when creating a project and exports no longer ask for it.

| Kind | Formats | Fields |
|---|---|---|
| ModelScope | LeRobot, MCAP | Owner, Token, visibility for new repositories |
| S3 object storage | LeRobot, MCAP | Bucket, addressing style (Path-style / Virtual-hosted-style), Endpoint, Region, Access Key, Secret Key |
| Tencent Cloud COS | LeRobot, MCAP | Region (such as `ap-guangzhou`), full bucket name including APPID (such as `dataset-1250000000`), SecretId, SecretKey, optional path within the bucket and "Separate directory per device (factory SN)" |
| FTP / FTPS | LeRobot, MCAP | Server, port, username, password, target directory |
| NFS network storage | LeRobot, MCAP | Server, export path, protocol version |
| STS | MCAP only | Server, Account, Project, Project Type |

Uploads go to **`<root>/ project name / mode prefix-task name-date /`**; the device adds the prefix and date (except for STS).

- **ModelScope**: create a token at [ModelScope](https://www.modelscope.cn/my/overview) under avatar → Account settings → Access tokens; private repositories are recommended.
- **S3**: create the bucket beforehand. Path-style is the usual addressing style; choose Virtual-hosted-style when the service requires the bucket name in the host name (it must then follow DNS naming rules). Configurations saved before the upgrade stay on Path-style.
- **Tencent Cloud COS**: create the bucket beforehand; HTTPS is used automatically.
    - Set the path (prefix) per data supplier, such as `vendors/vendor-a`, or leave it empty.
    - With "Separate directory per device (factory SN)" ticked, uploads go to `bucket / path / project name / factory SN / mode prefix-task name-date /`, so several devices can share one configuration.
    - New configurations have it ticked; configurations saved before the upgrade keep their original directories until you edit them and tick it.
    - A device whose factory SN cannot be read cannot upload with such a configuration; the list shows "factory SN unavailable".
    - Tasks with earlier-version upload records cannot turn it on. After switching, tasks start in the new directory, recordings already uploaded in the same format are not re-sent, and old files are not moved.
    - Upload-only accounts work; each file can be at most 625 GiB.
- **FTP / FTPS**: FTPS is recommended; create the target directory beforehand and write it starting with `/`.
- **NFS**: create the target directory beforehand; the protocol version defaults to "Automatic".

To set one up:

1. "New configuration": enter the name, choose the kind, fill in the fields and save.
2. Click "Validate" or "Test read/write" to confirm the account and directory work.
3. Select it under "Upload backend" when creating a project; for an existing project, bind it on the project's row.

From Collector 0.5.0, automatic upload can be set at device and project level: on Ethernet the device uploads while idle, failures retry automatically, and S3 transfers can resume.

Credentials are hidden after saving; leaving a field blank when editing keeps the stored value. Uploading is covered in [Export](projects-export.md#export).

!!! warning "Binding the wrong account cannot be undone"
    Data in someone else's account is hard to retrieve, and public publishing is irreversible. Check the bound configuration when creating a project.

## Network / Setup {#wifi}

![Network / Setup page](../assets/backpack/wifi-en.webp)

Ways to open the console are in [Network and console access](network.md); this section covers changing settings.

| Block | Contents |
|---|---|
| Local hotspot | Hotspot switch, name and password |
| Wireless address | Device name (`.local`); give each backpack a different name |
| Current Wi-Fi | Joined network, IP, "Disconnect and forget" |
| Nearby Wi-Fi | Scan for and join a site network |
| Wired connection | Automatic (DHCP) or static IP |

### Joining site Wi-Fi {#wifi-site}

Use this when the site has 5GHz Wi-Fi and several devices need to reach the backpack.

1. Open the console from the tablet (USB) or the [backpack hotspot](network.md#softap) and go to System → Network / Setup.
2. "Scan again", click the target network, enter the password and connect.
3. The backpack saves the network and reconnects after a restart or a drop (reconnecting after a drop from Collector 0.5.0, together with improved hotspot channel management).

Only 5GHz networks are listed (2.4GHz would disrupt the backpack hotspot). If the site has only 2.4GHz, use wired or the hotspot.

### Wired IP {#wifi-wired}

Defaults to DHCP and works as soon as it is plugged into a router. Change it only for a direct cable to a computer or when IT requires a fixed address:

1. Set the mode to "Static IP".
2. Enter the IP with prefix, e.g. `192.168.1.10/24`; leave gateway and DNS blank for a direct cable.
3. "Apply Ethernet configuration".

!!! warning "Changing the wired IP can drop the current page"
    If connected over wired, reopen the console at the new address. If it goes wrong, get in via the tablet or hotspot and switch back to "Automatic (DHCP)".

## Camera parameter packages {#camera-profiles}

![Camera parameter packages page](../assets/backpack/camera-profiles-en.webp)

A camera parameter package (`.xpack`) is built in at the factory; import one only when technical support provides a new pack.

1. Pick the `.xpack` file, click "Upload and apply" and confirm.
2. "Applied" means done; offline cameras pick it up when they come online.
3. If the image looks wrong or you need factory settings: "Restore defaults".

If an import fails, the device keeps its previous parameters.

## System update {#update}

See [Versions and upgrades](versions.md#upgrade).
