# Technical specifications

Wiring: [Gripper connection and serial numbers](../common/gripper.md). Editions: [Product line and configuration comparison](editions.md).

## Leader gripper {#specs}

| Parameter | Specification |
|---|---|
| Structure | Two-finger gripper, one left and one right |
| Dimensions | 145 × 186 × 170mm |
| Weight | About 370g |
| Payload | 2.5kg maximum |
| Opening travel | 0–150mm (each unit's calibrated value applies) |
| Visuotactile sensors | 2 (one per finger), see [Visuotactile sensor](#sensor) |
| Wrist fisheye camera | 190° field of view, 640×480 and 1920×1080, both at 30fps |
| IMU | 9-axis: accelerometer and gyroscope up to 1125Hz, magnetometer 100Hz (via the [SDK](../sdk/index.md#migrate)); the Backpack Kit records at 200Hz (gripper firmware 1.3.3), and from gripper firmware 1.3.4 the native IMU records every sample at 1125Hz by default |
| Opening encoder | 100Hz |
| Connector and power | USB Type-C (locking), DC 5V / 500mA bus power, no internal battery |
| Operating temperature | 0–50°C |

### Visuotactile sensor {#sensor}

Xense GS-PS visuotactile sensor; see the [product page](https://www.xenserobotics.com/product/367/detail/23).

| Parameter | Specification |
|---|---|
| Imaging | Tri-color illumination |
| Sensing area | 623mm² |
| Elastomer thickness | 2–5mm |
| Image resolution | 640 × 480 |
| Sampling rate | 60Hz |
| Range | 0–25N |
| Force accuracy | 0.2N |
| Deformation accuracy | 0.1mm |
| Modalities | 3D shape, 6-axis force, 3D force distribution, slip detection |

Backpack Kit XHE records the rectified, color-corrected 700×400 image at 60fps; aligned LeRobot datasets are 30fps.

## Follower gripper {#follower}

| Parameter | Specification |
|---|---|
| Structure | Two-finger gripper, mounted on the robot's end effector |
| Dimensions | See [Gripper models](../common/coordinates.md#gripper-model) |
| Motor | RobStride RS00 |
| Continuous stall torque | 3.6N·m |
| Left / right | Left and right are different models (gear train mirror-mounted) |
| Opening angle | 0–70° |
| Control | Impedance control (default), force-position control |
| Connector and power | USB Type-C for communication + 24V power adapter (24V 2.5A) |
| SDK and gripper firmware | TacCap-Gripper SDK 0.5.2, firmware 1.3.3 |
| Operating temperature | 0–50°C |

Usage: [Follower gripper](../follower/index.md). Flange interface, frames and 3D models: [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description).

### Headset video specifications {#headset-video}

| Mode | Resolution and frame rate | Notes |
|---|---|---|
| **Stereo (per eye)** | **1280×960 @ 30 fps** | Records one stream per eye. This baseline mode was verified in long-duration tests with Collector 0.6.0 RC1/RC2. [Long-duration test report](https://applink.feishu.cn/client/chat/open?openChatId=oc_bfe404446d330a5904f00cb73eee0abb&position=246) |
| **Right eye only** | **1920×1440 @ 30 fps** | Records a single stream from the right eye. This setting comes from an older specification shown in a screenshot. Support in Collector 0.5.0 is still unverified. [Updated compatibility notes](https://applink.feishu.cn/client/chat/open?openChatId=oc_bfe404446d330a5904f00cb73eee0abb&position=353) |
| **Optional XHE settings (per eye)** | **1920×1440 @ 60 fps**, **2560×1920 @ 30/60 fps**, **3248×2464 @ 30 fps** | Requires **an XHE project, Collector 0.6.0-rc.3 or later, and a 5.1-series native headset app**. High-resolution or 60 fps settings require H.264 or H.265 encoding for headset video. In stereo mode, the resolution and frame rate apply to each eye. **3248×2464 is limited to 30 fps.** [Collector settings and compatibility requirements](https://applink.feishu.cn/client/chat/open?openChatId=oc_bfe404446d330a5904f00cb73eee0abb&position=353) · [Stereo headset test results](https://applink.feishu.cn/client/chat/open?openChatId=oc_bfe404446d330a5904f00cb73eee0abb&position=354) |

## Tracking and synchronization {#tracking}

| Parameter | Specification |
|---|---|
| Pose source | Pico4 Ultra Enterprise headset + trackers, 6-DoF |
| Pose streaming | [XTac UMI XR](../common/pico4.md#pico-app) native 5.1 (100Hz; trackers 100Hz, SDK IMU 200Hz) |
| Positioning accuracy | < 3mm |
| Multi-device time sync | 5ms |
| Coordinate frame | X forward, Y left, Z up, see [Coordinate frames](../common/coordinates.md) |

## The backpack {#backpack}

The Backpack Kit's collection unit; see [The XTac UMI Backpack](../backpack/index.md).

| Parameter | Specification |
|---|---|
| Processor | RK3588 |
| Storage | eMMC system disk + 1TB NVMe data disk (recordings and exports); the TF card slot can back up recordings automatically (requires system V1.3.1-rc.2); see [TF card](../backpack/system.md#tf-card) |
| Disk-full rule | New recordings are blocked at 70% data-disk usage |
| Exported data size | LeRobot dataset about 0.5GB per hour |
| Power | 12V 3A power adapter, or a 20000mAh power bank through a 12V PD power cable |
| Power draw | About 20W |
| Power-bank runtime | About 3–3.5 hours |
| Network | Ethernet; Wi-Fi (5GHz); built-in 5GHz hotspot |
| Ports | `UMI-L` / `UMI-R` (leader grippers), `PICO` (headset), `DC IN`, `HOST1` / `HOST2` (USB), Ethernet, TF slot, `HDMI`, headphone jack; see [Connectors](../backpack/unbox-connect.md#ports) |
| Operating temperature | 0–40°C |
| Environment | Indoor; not waterproof, avoid rain, splashes and dust |

Body label: see [Identifying the unit: by its label, not by IP](../backpack/network.md#label).
