# Glossary and support

For the Developer Kit's `RobotConfig`, see [RobotConfig options](../pc/recording.md#robotconfig).

## Glossary {#glossary}

| Term | Meaning |
|---|---|
| **XTac UMI G1** | The wearable UMI data-collection gripper, shared by both kits; see [XTac UMI G1](../product/g1.md) |
| **Backpack** | The Backpack Kit's collection unit : an RK3588 compute node running XTac UMI Collector; see [The XTac UMI Backpack](../backpack/index.md) |
| **XTac UMI Collector** | The collection software on the backpack; current release 0.5.4; this documentation covers release candidate 0.6.0-rc.1 |
| **Console** | Collector's browser UI, opened on a tablet, phone or PC connected to the backpack |
| **Project / task / episode** | The Backpack Kit's data hierarchy: tasks (with a language instruction) under a project; one start-to-stop recording is one episode |
| **MCAP** | A file format storing time series by topic: `.xhe.mcap` raw recordings in XHE projects, exported `.train.mcap` in V1 projects |
| **XHE** | Xense Human-Experience, the default recording format from Collector 0.5.0, one `.xhe.mcap` per recording; see [XHE data format](../backpack/xhe-format.md) |
| **V1** | The recording format before 0.5.0, selectable for new projects; only V1 can export LeRobot or Training MCAP, see [Export formats](../backpack/projects-export.md#formats) |
| **OTA bundle** | The Collector upgrade package (`.tar.zst`), applied on the System → System update page; rolls back automatically on failure. For Developer Kit gripper firmware OTA, see [Firmware OTA upgrade](../pc/versions.md#ota) |
| **SoftAP** | The backpack's own Wi-Fi hotspot, SSID `xense-<last 6 of the serial>`, 5GHz only, gateway `192.168.44.1` |
| **TacCap** | The internal name (Tactile Capture) in the package `xense.taccap`, the robot type `taccap_gripper` and the body label; that is, XTac UMI G1 |
| **UMI** | Universal Manipulation Interface, the handheld leader-gripper data-collection paradigm |
| **Leader / Follower** | Leader gripper / follower gripper; the serial number's patch letter `m` = leader, `s` = follower |
| **V2.1** (firmware) | The firmware's **command set** version, not the build number or the frame format (V1.8); it introduced the travel-calibration command → [Three numbering schemes: V2.1 is a command set, not a firmware version](../pc/versions.md#v21) |
| **Odd is left, even is right** | Last serial digit odd → left, even → right, see [Serial numbers and side identification](gripper.md#sn) |
| **GSPS** | Visuotactile sensor (one on each finger), serial number `GSPS01...` |
| **XC** | The wrist UVC camera, serial number `XC...` |
| **XTac UMI XR** | The app on the Pico4 Ultra headset (formerly XenseVR-Toolkit) that sends poses to the collection unit; see [Pico4 headset and tracker setup](pico4.md) |
| **XenseVR PC Service / runtime** | The service on the collection unit that receives poses: started by hand on the Developer Kit, built into Collector on the Backpack Kit |
| **tcp** | Tool Center Point, the end-effector pose (`tcp.x/y/z` + `r1..r6`); see [Coordinate frames](coordinates.md) |
| **6D rotation** | The **first two columns** of the rotation matrix R (world ← body): `r1..r3` = body X axis, `r4..r6` = Y axis; the third column is their cross product → [the convention in detail](../pc/recording.md#53) |
| **shifted-frame** | Shifted-frame pairing: the observation at t-1 goes with the action at t |
| **self-driven** | The device produces both observation and action, with no separate teleoperation end |

## Support and feedback {#support}

- Check troubleshooting first: [Developer Kit](../pc/troubleshooting.md) (includes the FAQ), [Backpack Kit](../backpack/troubleshooting.md).
- Documentation content, links or examples: file an issue in the [docs repository Issues](https://github.com/XenseRobotics-AI/xtac-umi-g1-docs/issues).
- Hardware, firmware, missing items or repairs: contact after-sales with the device SN.

Please include:

- The complete error text and log:
    - Developer Kit: the complete `~/xenselogs/session_<timestamp>.log`; see [Troubleshooting](../pc/troubleshooting.md#logs).
    - Backpack Kit: the encrypted ZIP from System → [Device information](../backpack/system.md#device-info) → "Export diagnostics", with the time of the error; screenshots if export fails.
- Device identity: Backpack Kit, the device SN, collection unit version and each gripper's SN / firmware version from the Device info page; Developer Kit, the `scan_grippers` output and the output of the command in [How to check versions](../pc/versions.md#check-versions).
- Backpack upgrade or startup issues: the backpack OS version or last flashed image name (not the Collector version).
- Steps to reproduce: command or console actions, single or bimanual, tracker on or off.
- Recording issues: the project / task / episode number; provide raw data on request via [Downloading raw recordings](../backpack/projects-export.md#raw-mcap).
- Camera or assembly issues: photos of the connections and the abnormal image.

## References {#references}

Apart from the gripper models, all belong to the Developer Kit; all are open source except `xensesdk` (license not stated). The Backpack Kit's collection software is not open source.

| Resource | URL | Notes |
|---|---|---|
| Data-collection main repo `xense-taccap-lerobot` | <https://github.com/XenseRobotics-AI/xense-taccap-lerobot> | The Developer Kit's collection software and CHANGELOG |
| Gripper SDK `TacCap-Gripper` | <https://github.com/XenseRobotics-AI/taccap-gripper> | Submodule `third_party/taccap-gripper/`; SDK docs in `docs/` |
| Tracker PC service `XenseVR-PC-Service` | <https://github.com/XenseRobotics-AI/xensevr-pc-service> | Not a submodule; installed as a `.deb` into `/opt/apps/roboticsservice`, see [One-shot install](../pc/install.md#24) |
| Visuotactile sensor SDK `xensesdk` | <https://github.com/XenseRobotics/xensesdk> | [Docs site](https://docs.xenserobotics.com/) |
| Gripper models `XTac-UMI-Description` | <https://github.com/XenseRobotics-AI/xtac-umi-description> | URDF, Xacro, MJCF and USD models of the leader (left / right) and follower (RS00) grippers; current release v0.4.2, see [Gripper models](coordinates.md#gripper-model) |
| Local viewer `xense-lerobot-viewer` | <https://github.com/XenseRobotics-AI/xense-lerobot-viewer> | Browse a local LeRobot dataset in the browser |

## Documentation version and matching software {#doc-version}

The documentation version is shown in the page footer and is independent of software versions; for changes, see the [Release notes](release-notes.md). Latest releases: Collector 0.5.4, XTac UMI XR 0.4.9, TacCap SDK 0.5.2 (bundling leader and follower firmware 1.3.3), `xense-taccap-lerobot` 0.1.6, and `lerobot-xense` 0.5.1. Before upgrading, check the [Backpack Kit compatibility requirements](../backpack/versions.md#baseline) or [Developer Kit requirements](../pc/versions.md#required).

| Docs version | xense-taccap-lerobot (Developer Kit collection) | XTac UMI XR (headset app) | XTac UMI Collector (Backpack Kit collection unit) | TacCap-Gripper SDK (gripper SDK) |
|---|---|---|---|---|
| v0.1.6 | v0.1.6 | Newer version (to be released) | 0.6.0 | 0.5.2 |
| v0.1.5 | v0.1.6 | 0.4.9 | 0.5.4 | 0.5.2 |
| v0.1.4 | v0.1.6 | 0.4.6 | 0.5.0 | 0.5.1 |
| v0.1.3 | v0.1.6 | 0.3.9 | 0.4.7 | 0.4.6 |
| v0.1.2 | v0.1.5 | 0.3.6 | 0.4.6 | 0.4.5 |
| v0.1.1 | v0.1.1 | 0.3.3 | 0.4.3 | 0.4.3 |
| v0.1.0 | v0.1.0 | 0.3.2 | 0.4.3 | 0.4.1 |

Gripper firmware ships with the SDK and is not listed separately. For upgrades, see [Developer Kit · Versions and upgrades](../pc/versions.md) and [Backpack Kit · Versions](../backpack/versions.md).

## What this manual covers {#scope}

Covers the gripper hardware through to data on disk (XHE MCAP and V1 exports on the Backpack Kit, `LeRobotDataset` on the Developer Kit); model training, inference and deployment are out of scope.
