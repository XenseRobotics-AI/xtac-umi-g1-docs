# Glossary and support

Terms, feedback channels, related repositories and the version matching table shared by both kits. For the Developer Kit's `RobotConfig`, see [RobotConfig options](../pc/recording.md#robotconfig).

## Glossary {#glossary}

| Term | Meaning |
|---|---|
| **XTac UMI G1** | The wearable UMI data-collection gripper, shared by both kits; see [XTac UMI G1](../product/g1.md) |
| **Backpack** | The Backpack Kit's collection unit (XTac UMI Backpack): an RK3588 compute node that connects the grippers and the headset and runs XTac UMI Collector; see [The XTac UMI Backpack](../backpack/index.md) |
| **XTac UMI Collector** | The collection software on the backpack, handling recording, replay, export and device management; current release 0.5.4, the System page is authoritative |
| **Console** | Collector's browser UI (live monitor, projects, system pages), opened from a tablet, phone or PC connected to the backpack |
| **Project / task / episode** | The Backpack Kit's data hierarchy: tasks under a project, each with a LeRobot language instruction; one start-to-stop recording is one episode |
| **MCAP** | A file format storing multi-stream time series by topic, used for Backpack Kit recordings and exports: `.xhe.mcap` raw recordings in XHE projects, raw recordings and exported `.train.mcap` in V1 projects |
| **XHE** | Xense Human-Experience, the default recording format for new projects from Collector 0.5.0; each recording is written as one `.xhe.mcap` holding the raw layer only; see [XHE data format](../backpack/xhe-format.md) |
| **V1** | The recording format before 0.5.0, still selectable for new projects; only V1 projects can export a LeRobot dataset or Training MCAP, see [Export formats](../backpack/projects-export.md#formats) |
| **OTA bundle** | The Backpack Kit's Collector upgrade package (`.tar.zst`), uploaded, verified, applied and rebooted into on the console's System → System update page; rolls back automatically on failure. For Developer Kit gripper firmware OTA, see [Firmware OTA upgrade](../pc/versions.md#ota) |
| **SoftAP** | The backpack's always-on Wi-Fi hotspot, SSID `xense-<last 6 of the serial>`, 5GHz only, gateway `192.168.44.1`; a fallback entry point independent of the site network |
| **TacCap** | The name inside the package `xense.taccap`, the robot type `taccap_gripper` and the backpack's body label (Tactile Capture); the product name is XTac UMI G1 |
| **UMI** | Universal Manipulation Interface, the handheld leader-gripper data-collection paradigm |
| **Leader / Follower** | Leader gripper / follower gripper; the serial number's patch letter `m` = leader, `s` = follower |
| **V2.1** (firmware) | The firmware's **command set** version. Not the build number (leader `≥ 1.2.0` / follower `≥ 1.1.0` and higher all support it), and not the frame format (V1.8). The travel-calibration command arrived in V2.1 → [Three numbering schemes: V2.1 is a command set, not a firmware version](../pc/versions.md#v21) |
| **Odd is left, even is right** | The last digit of the 4-digit serial number: odd → left, even → right; applies to grippers, sensors and trackers, see [Serial numbers and side identification](gripper.md#sn) |
| **GSPS** | Visuotactile sensor (one on each finger), serial number `GSPS01...` |
| **XC** | The wrist UVC camera, serial number `XC...` |
| **XTac UMI XR** | The VR client app on the Pico4U headset (formerly XenseVR-Toolkit) that sends headset and tracker poses to the collection unit; the Developer Kit establishes the world frame at its launch, the Backpack Kit resets it at each recording start; see [Pico4 headset and tracker setup](pico4.md) |
| **XenseVR PC Service / runtime** | The service on the collection unit that receives headset poses, XTac UMI XR's counterpart (the service kept its old name): started by hand on the Developer Kit's collection PC, built into Collector on the Backpack Kit |
| **tcp** | Tool Center Point, the end-effector pose (`tcp.x/y/z` + the 6D rotation `r1..r6`); the frame is in [Coordinate frames](coordinates.md) |
| **6D rotation** | The **first two columns** of the rotation matrix R (world ← body): `r1..r3` = first column = the body X axis expressed in the world frame, `r4..r6` = second column = the Y axis. The third column is their cross product and can be recovered → [the convention in detail](../pc/recording.md#53) |
| **shifted-frame** | Shifted-frame pairing: the observation at t-1 goes with the action at t |
| **self-driven** | The device itself produces both the observation and the demonstrated action; there is no separate teleoperation end |

## Support and feedback {#support}

- Check troubleshooting first: [Developer Kit](../pc/troubleshooting.md) (includes the FAQ), [Backpack Kit](../backpack/troubleshooting.md).
- Documentation content, links or examples: file an issue in the [docs repository Issues](https://github.com/XenseRobotics-AI/xtac-umi-g1-docs/issues).
- Hardware, firmware, missing items or repairs: contact our after-sales team with the device SN.

Please include:

- The complete error text, plus the matching log:
    - Developer Kit: the complete log for that run, `~/xenselogs/session_<timestamp>.log` (not just the last few lines); see [Troubleshooting](../pc/troubleshooting.md#logs).
    - Backpack Kit: System → [Device information](../backpack/system.md#device-info) → "Export diagnostics"; attach the encrypted ZIP and the approximate time of the error. If the console is unreachable or the download fails, attach error screenshots; screenshots of the top-bar "System logs" panel help too.
- Device identity: on the Backpack Kit, the device SN, Collector version and each gripper's SN / firmware version from the console's System → Device info page; on the Developer Kit, the side / role / firmware_sn output of `scan_grippers` and the output of the command in [How to check versions](../pc/versions.md#check-versions).
- Backpack system upgrade or startup issues: the backpack OS version or the name of the last image flashed, or state that it is unknown; the Collector version does not identify the OS version.
- Steps to reproduce: the full command or console actions, single or bimanual, and whether the tracker was enabled.
- Recording issues: the project / task / episode number; if technical support requests raw data, provide it via [Downloading raw recordings](../backpack/projects-export.md#raw-mcap).
- Camera or hardware assembly issues: photos of the connections and of the abnormal image.

## References {#references}

Apart from the gripper models, the repositories below belong to the Developer Kit; all are open source except `xensesdk` (license not stated). The Backpack Kit's collection software is not open source and is not listed.

| Resource | URL | Notes |
|---|---|---|
| Data-collection main repo `xense-taccap-lerobot` | <https://github.com/XenseRobotics-AI/xense-taccap-lerobot> | The Developer Kit's collection software; ships the device notes and the CHANGELOG |
| Gripper SDK `TacCap-Gripper` | <https://github.com/XenseRobotics-AI/taccap-gripper> | Submodule `third_party/taccap-gripper/`; SDK docs in `docs/` |
| Tracker PC service `XenseVR-PC-Service` | <https://github.com/XenseRobotics-AI/xensevr-pc-service> | Not a submodule; installed as a `.deb` into `/opt/apps/roboticsservice`, see [One-shot install](../pc/install.md#24) |
| Visuotactile sensor SDK `xensesdk` | <https://github.com/XenseRobotics/xensesdk> | [Docs site](https://docs.xenserobotics.com/) |
| Gripper models `XTac-UMI-Description` | <https://github.com/XenseRobotics-AI/xtac-umi-description> | URDF, Xacro, MJCF and USD models of the leader (left / right) and follower grippers (RS00, current; EL05, earlier), including the follower flange adapter; for ROS 2 and plain Python; current release v0.4.0, see [Gripper models](coordinates.md#gripper-model) |
| Local viewer `xense-lerobot-viewer` | <https://github.com/XenseRobotics-AI/xense-lerobot-viewer> | Open source; browse a local LeRobot dataset in the browser |

## Documentation version and matching software {#doc-version}

The documentation version, shown in the page footer, is independent of software and firmware versions. The table lists the matching software for each documentation version; for changes, see the [Release notes](release-notes.md). The latest releases are Collector 0.5.4, XTac UMI XR 0.4.9, TacCap SDK 0.5.2 (bundling leader and follower firmware 1.3.3; the EL05 follower stays on SDK 0.5.1 and firmware 1.3.1), `xense-taccap-lerobot` 0.1.6, and `lerobot-xense` 0.5.1. Before upgrading, check the [Backpack Kit compatibility requirements](../backpack/versions.md#baseline) or [Developer Kit requirements](../pc/versions.md#required).

| Docs version | xense-taccap-lerobot (Developer Kit collection) | XTac UMI XR (headset app) | XTac UMI Collector (Backpack Kit collection unit) | TacCap-Gripper SDK (gripper SDK) |
|---|---|---|---|---|
| v0.1.5 | v0.1.6 | 0.4.9 | 0.5.4 | 0.5.2 (EL05 follower 0.5.1) |
| v0.1.4 | v0.1.6 | 0.4.6 | 0.5.0 | 0.5.1 |
| v0.1.3 | v0.1.6 | 0.3.9 | 0.4.7 | 0.4.6 |
| v0.1.2 | v0.1.5 | 0.3.6 | 0.4.6 | 0.4.5 |
| v0.1.1 | v0.1.1 | 0.3.3 | 0.4.3 | 0.4.3 |
| v0.1.0 | v0.1.0 | 0.3.2 | 0.4.3 | 0.4.1 |

The gripper firmware ships with the SDK (SDK 0.5.1 ships leader and follower 1.3.1) and is not listed separately. For upgrades, see [Developer Kit · Versions and upgrades](../pc/versions.md) and [Backpack Kit · Versions](../backpack/versions.md).

## What this manual covers {#scope}

This manual covers the gripper hardware through to data on disk: XHE MCAP recordings and V1 Training MCAP or LeRobot exports on the Backpack Kit, a `LeRobotDataset` on the Developer Kit. Model training, inference and deployment are out of scope; see those projects' own documentation.
