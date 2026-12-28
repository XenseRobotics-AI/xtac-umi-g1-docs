# System settings

Open "System" from the console's top bar. On first deployment, complete gripper calibration, upload configuration and network setup.

| Item | Purpose | When |
|---|---|---|
| [Device information](#device-info) | Versions, serial numbers, headset, gripper and camera status | Repairs, checking after an upgrade |
| [Gripper configuration](#gripper) | Gripper opening calibration, firmware upgrade | First deployment, after changing a gripper |
| [Capture settings](#capture-settings) | Project capture configuration, recording shortcut, voice prompts | Checking the config, adjusting voice |
| [Upload configurations](#upload) | Remote upload accounts | Before uploading data |
| [Network / Setup](#wifi) | Hotspot switch, site Wi-Fi, wired IP | Changing venue, multi-user access |
| [Camera parameter packages](#camera-profiles) | Import or restore camera parameters | Technical support provides a new pack |
| [Config code](#config-code) | Generate or paste a config code to set up projects, tasks and upload configurations | Uniform setup across devices |
| [Recording encryption](#encryption) | View encryption status and key fingerprints | Checking whether the device encrypts |
| [TF card](#tf-card) | Copy progress, safely eject | Backing up recordings to a TF card |
| [System update](#update) | Upgrade | When a new version is available |
| [Production self-test](#selftest) (engineering mode) | Whole-device hardware self-test with a report | After flashing or assembly |

**Interface language**{#language}: follows the browser, Chinese or English (other languages fall back to English); switch temporarily in the System page sidebar or the mobile settings; reloading restores it.

!!! warning "Stop recording first"
    While recording, switching project, gripper calibration, firmware upgrades, camera parameter package imports and system updates are refused with "Recording in progress".

## Device information {#device-info}

![Device information page](../assets/backpack/device-info-en.webp)

Read-only: Collector version and device SN, headset status and serial number, each gripper's SN and firmware version, and the camera list (offline ones marked "(Offline)"). When reporting a fault, note the device SN and headset serial number, not the IP.

**Export diagnostics**: click "Export diagnostics" to download an encrypted ZIP (application logs, dmesg, logs from the two previous boots, the network service log of this boot and version information; `network.txt` lists addresses, routes, DNS and Wi-Fi signal) and send it to technical support unchanged. Other information to include is in [Support and feedback](../common/reference.md#support).

**Clean up leftover data**: click "Scan data" to list leftover files and empty folders, tick items and click "Delete selected". Deletion cannot be undone; cleanup is refused while recording or processing data; if told the list has expired, scan again.

## Gripper configuration {#gripper}

![Gripper configuration page](../assets/backpack/gripper-en.webp)

Opening calibration normalizes the gripper opening to 0–1; values are stored in the gripper and shared with the Developer Kit. When to recalibrate: see the Developer Kit's [Gripper calibration (zero + travel)](../pc/calibration.md#41).

One gripper at a time, no skipped steps:

1. Confirm the gripper is online; if it shows "Unsupported", check it is a leader gripper with firmware ≥ 1.2.0.
2. Close it fully and hold, then click "Confirm fully closed" to write the zero.
3. Open it to the mechanical limit and hold, then click "Confirm fully open" to write the maximum travel.
4. When "Gripper opening calibration complete" appears, repeat for the other gripper.

!!! danger "Writing overwrites, and both grippers must be finished"
    Writes cannot be undone. A zero alone leaves the opening unusable; calibrating only one puts left and right on different scales, invisibly in the data.

For "Gripper firmware update", see [Gripper firmware](versions.md#gripper-firmware).

## Capture settings {#capture-settings}

### Current project capture configuration {#capture-mode}

![Current project capture configuration](../assets/backpack/capture-mode-en.webp)

Read-only; chosen when you [create the project](monitor-record.md#project-task) and fixed afterwards.

| Mode | Grippers | Headset | Camera feeds |
|---|---|---|---|
| Dual gripper | 2 grippers | No headset video (headset still tracks pose) | 6 |
| Dual gripper + stereo headset | 2 grippers | PICO stereo pair | 8 |
| Dual gripper + headset right eye | 2 grippers | PICO right eye | 7 |

For the other items, see [Picking a project and task](monitor-record.md#project-task). Selecting a project syncs its settings to the headset automatically; this requires the native 5.1 [headset app](../common/pico4.md#pico-app).

### Wrist fisheye rectification {#undistort}

When on, the wrist view is rectified to straight-line perspective at export; recordings always keep the raw fisheye image.

1080p projects require device-specific 1920×1080 fisheye calibration (gripper firmware 1.3.1 or later). "Not calibrated · rectified with default intrinsics" applies to legacy settings: it uses the lens model's generic parameters, so capture and export work normally with slightly lower precision than per-unit calibration, but it does not replace 1080p calibration.

### Recording shortcut {#keybinding}

With a keyboard on the tablet, click "Bind shortcut" and press a key to start / stop recording with it; "Clear" removes it. The shortcut is stored in the current browser and works only while the console page is open. On site, recording with the [gripper buttons](gripper.md#buttons) is recommended.

### Voice prompts {#voice}

For what is announced, see [Voice prompts](gripper.md#voice-cues). Settings: switch, volume (0–100), language (Chinese or English, following the interface language by default) and audio output:

- **Pico** (default): plays through the headset first, falling back to the backpack speaker.
- **Backpack**: everything plays from the backpack speaker.
- "Pico connection failed" always plays from the backpack.

"Preview" confirms where the sound comes out.

## Upload configurations {#upload}

![Upload configurations page](../assets/backpack/upload-en.webp)

Save remote upload accounts here and bind one when creating a project.

| Kind | Formats | Fields |
|---|---|---|
| ModelScope | LeRobot, MCAP | Owner, Token, visibility for new repositories |
| S3 object storage | LeRobot, MCAP | Bucket, addressing style (Path-style / Virtual-hosted-style), Endpoint, Region, Access Key, Secret Key |
| Tencent Cloud COS | LeRobot, MCAP | Region (such as `ap-guangzhou`), full bucket name including APPID (such as `dataset-1250000000`), SecretId, SecretKey, optional path within the bucket and "Separate directory per device (factory SN)" |
| FTP / FTPS | LeRobot, MCAP | Server, port, username, password, target directory |
| NFS network storage | LeRobot, MCAP | Server, export path, protocol version |
| STS | MCAP only | Server, Account, Project, Project Type |

Uploads go to **`<root>/ project name / mode prefix-task name-date /`**; the prefix and date are added automatically (except for STS).

- **ModelScope**: create a token at [ModelScope](https://www.modelscope.cn/my/overview) under avatar → Account settings → Access tokens; private repositories are recommended.
- **S3**: create the bucket beforehand. Path-style is usual; choose Virtual-hosted-style when the service requires the bucket name in the host name (it must then follow DNS naming rules).
- **Tencent Cloud COS**: create the bucket beforehand; HTTPS is used automatically.
    - Set the path (prefix) per data supplier, such as `vendors/vendor-a`, or leave it empty.
    - With "Separate directory per device (factory SN)" ticked, uploads go to `bucket / path / project name / factory SN / mode prefix-task name-date /`, so several devices can share one configuration.
    - A device whose factory SN cannot be read cannot upload with such a configuration; the list shows "factory SN unavailable".
    - Tasks with earlier-version upload records cannot turn it on; after switching, uploaded recordings are not re-sent and old files are not moved.
    - Upload-only accounts work; each file can be at most 625 GiB.
- **FTP / FTPS**: FTPS is recommended; create the target directory beforehand and write it starting with `/`.
- **NFS**: create the target directory beforehand; the protocol version defaults to "Automatic".

To set one up:

1. "New configuration": enter the name, kind and fields, then save.
2. Click "Validate" or "Test read/write" to confirm the account and directory work.
3. Select it under "Upload backend" when creating a project; for an existing project, bind it on the project's row.

Automatic upload can be set at device and project level: on Ethernet the device uploads while idle, failures retry automatically, and S3 transfers can resume. Credentials are hidden after saving; leaving a field blank when editing keeps the stored value. Uploading is covered in [Export](projects-export.md#export).

!!! warning "Binding the wrong account cannot be undone"
    Data in someone else's account is hard to retrieve, and public publishing is irreversible.

## Network / Setup {#wifi}

![Network / Setup page](../assets/backpack/wifi-en.webp)

To open the console, see [Network and console access](network.md).

| Block | Contents |
|---|---|
| Local hotspot | Hotspot switch, name and password |
| Wireless address | Device name (`.local`); give each backpack a different name |
| Current Wi-Fi | Joined network, IP, "Disconnect and forget" |
| Nearby Wi-Fi | Scan for and join a site network |
| Wired connection | Automatic (DHCP) or static IP |

### Joining site Wi-Fi {#wifi-site}

1. Open the console via the [backpack hotspot](network.md#softap) and go to System → Network / Setup.
2. "Scan again", click the target network, enter the password and connect.
3. The backpack saves the network and reconnects after a restart or a drop.

Only 5GHz networks are listed (2.4GHz would disrupt the backpack hotspot); if the site has only 2.4GHz, use wired or the hotspot.

### Wired IP {#wifi-wired}

Defaults to DHCP. Change it only for a direct cable to a computer or when IT requires a fixed address:

1. Set the mode to "Static IP".
2. Enter the IP with prefix, e.g. `192.168.1.10/24`; leave gateway and DNS blank for a direct cable.
3. "Apply Ethernet configuration".

!!! warning "Changing the wired IP can drop the current page"
    If connected over wired, reopen the console at the new address. If it goes wrong, get in via the hotspot and switch back to "Automatic (DHCP)".

### Wired preferred {#wired-first}

When Ethernet and Wi-Fi are both connected, internet traffic (uploads, DNS, time sync) goes over Ethernet; LAN access from the tablet still prefers Wi-Fi. Unplugging the cable switches back to Wi-Fi automatically. When a cable is plugged in but internet traffic is not going over it, the "Auto-upload when wired" card says so; check that the wired network reaches the internet.

## Camera parameter packages {#camera-profiles}

![Camera parameter packages page](../assets/backpack/camera-profiles-en.webp)

Camera parameter packages (`.xpack`) are built in at the factory; import one only when technical support provides a new pack.

1. Pick the `.xpack` file, click "Upload and apply" and confirm.
2. "Applied" means done; offline cameras pick it up when they come online.
3. If the image looks wrong or you need factory settings: "Restore defaults".

If an import fails, the device keeps its previous parameters.

## Recording encryption {#encryption}

On devices with a preinstalled platform public key, every XHE recording is encrypted as it is written to disk; there is no switch. Devices without the key record unencrypted, as before. Technical support installs the key before delivery.

The "System → Recording encryption" page is read-only:

| Status | Meaning |
|---|---|
| On | Every recording is stored encrypted and can only be decrypted on the platform |
| Off | No platform public key installed; recordings are not encrypted |
| Unavailable, recording is blocked | The public key is missing or corrupted, or the device key is unavailable; to avoid storing plaintext the device refuses to record. Contact technical support |

The page also shows the platform key fingerprint, the device key fingerprint and the device public key. The platform uses the device public key to confirm that recordings come from this device; it can be shared and cannot decrypt anything.

With encryption on:

- Only XHE projects can record; V1 projects are refused.
- Each recording is stored as the encrypted file `<episode ID>.g1.xhe.mcap.encrypt` and the device-signed manifest `<episode ID>.manifest.json`; both must go to the platform together. Removing `.encrypt` gives the decrypted file name. Older recordings named `<episode ID>.xhe.encrypt.mcap` still download and upload as they are, without renaming.
- When a project is created, the device fixes it as encrypted or plain according to the current encryption state; the History page marks encrypted projects and tasks with a lock. Existing projects are not migrated; on an encrypted device, create a new project for encrypted recordings.
- Encrypted recordings cannot be replayed or exported on the device; you can download the encrypted files (per episode, or several at once as a ZIP from task export), upload them (manually, or automatically when wired auto-upload is on), or copy them to a TF card; see [Encrypted recordings](projects-export.md#encrypted).
- System updates and Collector upgrades do not remove the public key.
- Decrypt with the offline decryptor, see [Decrypting encrypted recordings](projects-export.md#decrypt).

## Config code {#config-code}

On "System → Config code", generate one code from the projects, tasks and upload configurations set up on one device; paste it on another device to set them up. Useful for keeping several backpacks identically configured.

- **Generate**: tick the projects to export (with their tasks and the upload configurations they use) and device settings (auto upload, recording quality check, voice prompts), click "Generate" and copy the text starting with `XTAC1.`. Send it only to people who need it.
- **Apply**: paste the code on the target device, click "Check" to see whether each item will be "new", "modified", "unchanged" or "conflict"; when there are no conflicts, click "Apply".
- **Conflicts**: the same name with different capture settings or upload destination blocks the whole code and nothing on the device changes. Matching is by name; codes only create and modify, never delete.
- **Not included**: device bindings, calibration, serial numbers, the recording encryption key and Wi-Fi settings.
- The code contains upload credentials, encoded but not encrypted: anyone who has it can use those credentials. Do not post it in group chats.

## TF card {#tf-card}

For XHE projects with "Copy to TF card after recording" on, recordings are copied to the card in the rear-panel TF slot about 10 seconds after recording stops; the originals on the built-in M.2 drive are kept.

!!! danger "Requires backpack system V1.3.1-rc.2"
    This system is preinstalled only on new devices; existing devices (V1.2.3) do not support TF card copy yet. The V1.2.3 system repartitions and formats unrecognized cards as ext4, so **do not insert cards holding data into these devices**.

- **Turning it on**: when creating an XHE project, tick "Copy to TF card after recording" under advanced options; for existing projects, turn it on in "Edit → Upload backend". Not available for V1 projects.
- **Path**: `taccap/<project>/<task>/<original file name>` on the card.
- **Verification**: after writing, the data is read back from the card and compared byte by byte; only a match counts as copied. Removing or ejecting the card midway leaves no incomplete file on it. Recordings not yet copied are never cleaned up from disk.
- **Encrypted recordings**: the encrypted file and manifest are copied as stored, manifest first.
- **Card format**: exFAT recommended, readable directly on Windows / macOS; FAT32 cannot hold files over 4GB, so longer recordings fail to copy; ext4 cannot be read on Windows / macOS. The device never formats cards.

<!-- TODO(0.6.0): 补「系统 → TF 卡」与「系统 → 录制加密」页截图 -->

The "System → TF card" page (under "Settings" in the mobile version) shows card status, capacity, copy progress and recent entries:

| Status | Action |
|---|---|
| No TF card inserted | Mounted automatically once a card is inserted |
| The TF card is not mounted. Tap Mount to start copying. | Tap "Mount" |
| TF card ready / Copying to the TF card | Normal |
| Safely ejected. You can remove the TF card now. | Remove the card |

Before removing the card, tap "Safely eject" and wait for "Safely ejected". Ejecting during a copy stops the current recording's copy; it is copied again the next time a card is inserted. For card problems see [Troubleshooting](troubleshooting.md#tf-card).

## System update {#update}

See [Versions and upgrades](versions.md#upgrade).


## Production self-test (engineering mode) {#selftest}

In engineering mode the System page shows "Production self-test", which checks the whole device's hardware after flashing or assembly and saves a downloadable JSON report (API `/api/selftest`). Engineering mode is enabled with guidance from technical support. The self-test cannot run during recording; if project configuration sync is using the cameras, the self-test waits up to 20 seconds before starting.

**Options before a run** (this expected configuration is recorded in the report):

| Option | Default | Description |
|---|---|---|
| Gripper configuration | Dual gripper | Dual gripper, left gripper only or right gripper only |
| Require Pico | On | Turn off for the configuration without a headset |
| Require SoftAP | On | Turn off when not testing the hotspot |
| Hotspot connection test | On | During the self-test connect a phone or tablet to the hotspot; it passes once a device connects within 90 seconds and fails on timeout; unavailable with "Require SoftAP" off |
| Require TF card | On | When off, the TF card read/write test is skipped |

Click "Start production self-test" to run the whole round; each item shows "Passed", "Failed" or "Skipped". Camera items capture in parallel, so a whole round takes about 8 seconds (excluding the hotspot connection wait).

**Check items**:

| Item | id | Content |
|---|---|---|
| Device identity | `identity` | Device SN, CPU serial, node ID, mode |
| Data drive mount and capacity | `disk-mount` | `/data` is a separately mounted data drive; also checks free space |
| TF card read/write | `tf-card` | See below |
| Camera enumeration | `cameras-enumerate` | Count of fisheye and visuotactile cameras |
| Frame capture | `camera-capture:<serial>` | Measured frame rate and frames per camera; passes at 90% of nominal or more |
| Gripper MCU | `mcu` | Gripper calibration mask is non-zero |
| Telemetry freshness | `telemetry-freshness` | Sensor telemetry has new data within 1 second |
| MPP hardware encode | `mpp-encode` | Feeds real camera frames to the production encoder |
| OpenCL rectification | `opencl-rectify:<serial>` | Each camera runs the production rectification and encode path with its flash calibration, keeping a source / rectified image pair |
| SoftAP setup hotspot | `softap` | Hotspot `ap0` is up with an IP |
| SoftAP connection test | `softap-client` | A phone or tablet connects to the hotspot during the self-test |
| Camera parameter packages | `xpacks` | Camera parameter packages are present |
| Pico headset | `pico` | Headset pose data is fresh |

- **TF card read/write test**: writes 64 MB to the card, reads it back for a byte-for-byte check and measures speed, then deletes it; it does not format the card or touch existing files. No card fails the item; a read or write below 10 MB/s fails; the test times out at 180 seconds.
- **Camera item ids use the camera serial number** (`camera-capture:<serial>`, `opencl-rectify:<serial>`), so they do not follow `/dev/videoN`; the device node is used only when a camera has no serial or serials collide. Parse report JSON by these ids.
- **Retest**: each item can be retested alone, or use "Retest all failed items". Retest results are merged into the latest report, and replaced results are recorded in its `retests`; if cameras were swapped, the whole camera group reruns automatically; after a service restart, rerun the whole round.
- **Partial run**: reports that ran only some items carry `partial: true` and are marked "Partial run"; their "Passed" does not mean the whole device passed, and a run where nothing was checked is not passed.
- **Report**: "Download JSON report" downloads the whole report (expected configuration, item results and details); "Report history" keeps the latest 50, and clicking a date opens it. Rectification comparison images are kept on the device with the report.
- **Device sticker information**: the bottom of the page lists the device SN, Wi-Fi hotspot name and password, and access URLs; the device label can be printed from it.
