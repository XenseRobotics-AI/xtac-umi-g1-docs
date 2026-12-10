# Documentation release notes {#release-notes}

Matching software and main changes for each documentation version. Changes to the software itself are in [Backpack Kit versions](../backpack/versions.md#history), [Developer Kit versions](../pc/versions.md#whats-new) and [SDK migration](../sdk/index.md#migrate).

<!-- TODO: release date (replace "unreleased" with the actual date at release) -->
## v0.1.5 (unreleased) {#v015}

Matching: Collector 0.5.4, XR 0.4.9, SDK 0.5.1 (EL05 follower, firmware 1.3.1) / 0.5.2 (RS00 follower, firmware 1.3.3), collection v0.1.6.

- Backpack Kit updated to Collector 0.5.4: [highlights for 0.5.1–0.5.4](../backpack/versions.md#history) added; XHE recordings use format 0.3, named `.g1.xhe.mcap` on the device and still `.xhe.mcap` when downloaded or uploaded.
- Upload configuration covers the S3 addressing style and per-device COS directories; the diagnostics package includes logs from the two previous boots.
- The Backpack Kit records the gripper IMU at 200Hz (leader firmware 1.3.0 or later); XHE projects can take H.264 video directly from the headset, which needs XTac UMI XR 0.4.9.
- The FAQ entries on xhe undistortion and the OpenCV script now follow the XHE 0.3 storage layout; the script still reads 0.1 and 0.2 recordings.
- Troubleshooting adds entries for WebGL being unavailable, the COS factory SN, and S3 bucket names.
- Gripper models follow XTac-UMI-Description v0.4.0: new RS00 follower (separate left and right models; teleoperation must compensate its offset from the leader), with EL05 still supported as the earlier model; the follower pages give the matching versions per model (RS00: SDK 0.5.2, firmware 1.3.3; EL05: SDK 0.5.1, firmware 1.3.1); the wrist camera origin is now the lens optical centre on every model, and recorded XHE data is unaffected; see [Gripper models](coordinates.md#gripper-model).

## v0.1.4 (2026-11-30) {#v014}

Matching: Collector 0.5.0, XR 0.4.6, SDK 0.5.1 (firmware 1.3.1), collection v0.1.6.

- New: [XHE data format](../backpack/xhe-format.md) and [FAQ](../product/faq.md).
- Backpack Kit updated to Collector 0.5.0: XHE recording by default, 1080p wrist images, finalization checks, automatic upload; no rollback to 0.4.7. Instructions checked against 0.5.0, with export, upload and the V1 training MCAP format filled in.
- Gripper firmware requirement unified at 1.3.1 or later; Pico OS must be 5.15.8 or later and XTac UMI XR 0.4.6 or later.
- SDK 0.5.0 / 0.5.1 migration notes; Developer Kit visuotactile images no longer mirrored; the follower gripper chapter split into four pages.
- Pages checked against XHE spec 0.2: visuotactile images are the 700×400 rectified on the device, and XHE poses are recorded in the recording-time world frame; glossary adds XHE and V1; the live view documents left / right gripper colors.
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
