# Documentation release notes {#release-notes}

Matching software and main changes for each documentation version. Software changes are in [Backpack Kit versions](../backpack/versions.md#history), [Developer Kit versions](../pc/versions.md#whats-new) and [SDK migration](../sdk/index.md#migrate).

## v0.1.6 (preview, for Collector 0.6.0-rc.1) {#v016}

Matching: Collector 0.6.0-rc.1 (release candidate), newer XR (to be released), SDK 0.5.2 (firmware 1.3.3), collection v0.1.6.

- Added [recording encryption](../backpack/system.md#encryption) and how to retrieve [encrypted recordings](../backpack/projects-export.md#encrypted).
- Added [TF card copy](../backpack/system.md#tf-card) (requires backpack system V1.3.1-rc.2).
- XHE recordings add the headset microphone (`/audio/head`), and headset-encoded video supports H.265; [XHE data format](../backpack/xhe-format.md) updated accordingly.
- Version baseline, project settings, recording checks and troubleshooting updated for 0.6.0-rc.1.
- Gripper models follow XTac-UMI-Description v0.4.2: IMU reference frames added to the leader and RS00 follower grippers (`<side>_imu_link` / `taccap_imu_link`); see [Gripper models](coordinates.md#gripper-model).

## v0.1.5 (2026-12-11) {#v015}

Matching: Collector 0.5.4, XR 0.4.9, SDK 0.5.2 (firmware 1.3.3), collection v0.1.6.

- Backpack Kit updated to Collector 0.5.4 ([0.5.1–0.5.4 highlights](../backpack/versions.md#history)); XHE recordings use format 0.3: `.g1.xhe.mcap` on the device, `.xhe.mcap` when downloaded or uploaded.
- Upload configuration covers the S3 addressing style and per-device COS directories; the diagnostics package includes logs from the two previous boots.
- The Backpack Kit records the gripper IMU at 200Hz (gripper firmware 1.3.3); XHE projects can record H.264 encoded by the headset (needs XTac UMI XR 0.4.9).
- The FAQ's xhe undistortion script follows the XHE 0.3 storage layout and also reads 0.1 and 0.2 recordings.
- Troubleshooting adds entries on unavailable WebGL, the COS factory SN and S3 bucket names.
- Gripper models follow XTac-UMI-Description v0.4.1: RS00 follower (separate left and right models; its offset from the leader is compensated in teleoperation); wrist camera frames documented (mount datum and lens-window viewpoint); see [Gripper models](coordinates.md#gripper-model).
- Backpack Kit gripper firmware baseline moves to 1.3.3; Developer Kit moves to SDK 0.5.2 / firmware 1.3.3, with submodule upgrade steps added.
- Native tactile frame rate unified at 60Hz.
- Recommended backpack access changed to hotspot first.
- Text trimmed across the site.

## v0.1.4 (2026-11-30) {#v014}

Matching: Collector 0.5.0, XR 0.4.6, SDK 0.5.1 (firmware 1.3.1), collection v0.1.6.

- New: [XHE data format](../backpack/xhe-format.md) and [FAQ](../product/faq.md).
- Backpack Kit updated to Collector 0.5.0: XHE recording by default, 1080p wrist images, finalization checks, automatic upload; no rollback to 0.4.7. Export, upload and the V1 training MCAP format added.
- Gripper firmware requirement unified at 1.3.1 or later; Pico OS must be 5.15.8 or later and XTac UMI XR 0.4.6 or later.
- SDK 0.5.0 / 0.5.1 migration notes; Developer Kit visuotactile images no longer mirrored; the follower gripper chapter split into four pages.
- Checked against XHE spec 0.2: visuotactile images are the 700×400 rectified on the device, and XHE poses are recorded in the recording-time world frame; glossary adds XHE and V1; the live view documents left / right gripper colors.
- TacVerse figures updated; visuotactile rate (60Hz) and follower IMU corrected.

## v0.1.3 (2026-11-10) {#v013}

Matching: Collector 0.4.7, XR 0.3.9, SDK 0.4.6, collection v0.1.6.

- Backpack Kit updated to Collector 0.4.7: leader firmware ≥ 1.2.7 to record, recording stops on USB disconnect, low frame-rate warnings and raw MCAP download.

## v0.1.2 (2026-10-28) {#v012}

Matching: Collector 0.4.6, XR 0.3.6, SDK 0.4.5, collection v0.1.5.

- Backpack Kit updated to Collector 0.4.6: start pose check; exported poses relative to the headset at record start.
- SDK visuotactile examples added; gripper firmware moves to leader 1.2.7 / follower 1.2.17.

## v0.1.1 (2026-10-13) {#v011}

Matching: Collector 0.4.3, XR 0.3.3, SDK 0.4.3, collection v0.1.1.

- First-use host setup and from-scratch SDK installation added.
- Product name unified as XTac UMI; English screenshots on English pages; version menu in the header.

## v0.1.0 (2026-10-07) {#v010}

First release. Matching: Collector 0.4.3, XR 0.3.2, SDK 0.4.1, collection v0.1.0.
