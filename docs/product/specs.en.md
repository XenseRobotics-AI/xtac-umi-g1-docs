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
| Gripper IMU | Six axes at 1125 Hz (3-axis accelerometer + 3-axis gyroscope). The 3-axis magnetometer runs independently at 100 Hz. Native mode supports recording every sample to disk. Legacy firmware mode records at 200 Hz |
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
| Range | 0–25N |
| Force accuracy | 0.2N |
| Deformation accuracy | 0.1mm |
| Modalities | 3D shape, 6-axis force, 3D force distribution, slip detection |
| G1 tactile camera input | Up to 640×480 @ 120 fps, MJPEG |
| Backpack Kit XHE tactile recording | 60 fps. Rectified images default to 700×400, with 400×700 available |
| V1 LeRobot export | 30 fps |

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

## Tracking and synchronization {#tracking}

| Parameter | Specification |
|---|---|
| Pose source | Pico4 Ultra Enterprise headset + trackers, 6-DoF |
| Pose streaming | [XTac UMI XR](../common/pico4.md#pico-app) native 5.1 reports headset and tracker poses at 100 Hz |
| Headset IMU | Read at 200 Hz. XHE records each inertial sample. Output is at 100 Hz |
| Tracker inertial data | Read at 200 Hz per tracker |
| <span id="headset-video">Headset video specifications</span> | Stereo (per eye): 1280×960 @ 30 fps<br>Right eye only: 1920×1440 @ 30 fps<br>Optional XHE settings (per eye): 1920×1440 @ 60 fps, 2560×1920 @ 30/60 fps, 3248×2464 @ 30 fps<br>XHE settings require Collector 0.6.0, a 5.1-series native headset app, and headset-encoded H.264 or H.265 video |
| Positioning accuracy | < 3mm |
| Multi-device time sync | 5ms |
| Recording start and cue | Data streams share a common recording start time. The wait for the start cue is capped at 2.5 seconds |
| Coordinate frame | X forward, Y left, Z up, see [Coordinate frames](../common/coordinates.md) |

## The backpack {#backpack}

The Backpack Kit's collection unit; see [The XTac UMI Backpack](../backpack/index.md).

| Parameter | Specification |
|---|---|
| Processor | RK3588 |
| Storage | eMMC system disk + 1TB NVMe data disk (recordings and exports); the TF card slot can back up recordings automatically (requires system V1.3.1-rc.2); see [TF card](../backpack/system.md#tf-card) |
| Disk-full rule | New recordings are blocked at 70% data-disk usage |
| Recording encryption | Devices with [recording encryption](../backpack/system.md#encryption) enabled encrypt XHE recordings as they are written |
| Offline decryption | Use the [offline decryptor](../backpack/projects-export.md#decrypt) to decrypt encrypted recordings |
| Headset audio | XHE supports headset microphone recording |
| Exported data size | LeRobot dataset about 0.5GB per hour |
| Power | 12V 3A power adapter, or a 20000mAh power bank through a 12V PD power cable |
| Power draw | About 20W |
| Power-bank runtime | About 3–3.5 hours |
| Network | Ethernet; Wi-Fi (5GHz); built-in 5GHz hotspot |
| Ports | `UMI-L` / `UMI-R` (leader grippers), `PICO` (headset), `DC IN`, `HOST1` / `HOST2` (USB), Ethernet, TF slot, `HDMI`, headphone jack; see [Connectors](../backpack/unbox-connect.md#ports) |
| Operating temperature | 0–40°C |
| Environment | Indoor; not waterproof, avoid rain, splashes and dust |

Body label: see [Identifying the unit: by its label, not by IP](../backpack/network.md#label).
