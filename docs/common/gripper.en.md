# Gripper connection and serial numbers

The gripper is the same on both editions; wiring and detection are in tabs. See also [Technical specifications](../product/specs.md#specs), [Safety and compliance](../product/safety.md#gripper), [Maintenance](maintenance.md) and [Gripper buttons, LEDs and voice](../backpack/gripper.md) (Backpack Kit).

## Leader gripper connection and use {#install}

=== "Left leader gripper"

    ![Left leader gripper diagram](../assets/hardware/master-left.webp){ width="360" }

=== "Right leader gripper"

    ![Right leader gripper diagram](../assets/hardware/master-right.webp){ width="360" }

The leader gripper is powered and communicates over USB Type-C.

### Before connecting

- Left and right leader grippers, two USB locking cables, and the collection unit (backpack or collection PC; see [Collection PC requirements](../pc/install.md#host-spec)).
- Do not connect a 9V/12V fast-charging adapter directly to the leader gripper.
- Type-C locking end intact, no debris in the port.
- Visuotactile sensor surfaces free of dirt, scratches and looseness.

### Connection steps

![Leader gripper connection diagram](../assets/hardware/master-connection.webp){ width="560" }

1. Plug the Type-C communication cable into the leader gripper body and **tighten the locking screws**.
2. Plug the other end into the collection unit: Backpack Kit left gripper to `UMI-L`, right to `UMI-R`; Developer Kit to a Type-C or Type-A port on the collection PC.

![Leader gripper connected](../assets/hardware/master-connect.webp){ width="480" }

### Power-on and detection

=== "Backpack Kit"

    - LED solid green (standby).
    - The "cameras" counter at the console's top right shows all cameras online, 6 on the gripper side (2 wrist cameras + 4 visuotactile).
    - The "Live monitor" page shows both fisheye views and all four tactile views.
    - Offline cameras are marked "(offline)" on the System → Device info page.

=== "Developer Kit"

    Check the UVC device count with `lsusb`: 6 for bimanual (2 wrist cameras + 4 visuotactile sensors), 3 for a single gripper.

    ```bash
    lsusb
    ```

    ![lsusb output with both grippers connected](../assets/hardware/lsusb.webp){ width="720" }

    Each red box is one leader gripper:

    | Text in the box | What it is | Per leader gripper |
    |---|---|---|
    | `Xense Robotics ... GSPS01…` | Visuotactile sensor | 2 |
    | `Sunplus ... XCA…` | Wrist fisheye camera | 1 |

    - **Telling sides**: by the serial number's last digit (see [Serial numbers and side identification](#sn)); in the picture `…0069`/`…0071` are left, `…0070`/`…0072` right.
    - **Wrong count**: check cable locking and USB contact; if still wrong, see [Hardware faults](../pc/troubleshooting.md#hardware).

A leader gripper must be travel-calibrated before it outputs a normalized opening:

- **Backpack Kit**: console System → Gripper page (write zero closed → write maximum travel fully open).
- **Developer Kit**: see [Gripper calibration (zero + travel)](../pc/calibration.md#41). Uncalibrated grippers are refused; calibrate both sides of a pair.
- Firmware, SDK and repository versions must match; see [You must upgrade to the latest versions](../pc/versions.md#required).

## Follower gripper mounting and connection {#follower-install}

![Follower gripper diagram](../assets/hardware/follower-gripper.webp){ width="360" }

The follower gripper mounts on the robot's end effector and is not side-specific.

### Before mounting

- The robot is stopped and in a safe pose.
- Flange, screws, mounting orientation and payload meet the project requirements.
- 24V adapter, Type-C communication cable and locking parts intact.
- Cables routed clear of joints, the gripper's range of motion and obstacles, with enough slack not to be pulled or tangled during motion.

### Flange mounting

=== "Flange mounting"

    ![Follower gripper flange mounting](../assets/hardware/follower-flange-1.webp){ width="420" }

=== "Flange dimensions"

    ![Follower gripper flange mounting dimensions](../assets/hardware/follower-flange-2.webp){ width="420" }

Adapter hole pattern, mounting frame and gripper models (URDF / MJCF / USD) are in [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description); for the differences between the RS00 and EL05 followers see [Gripper models](coordinates.md#gripper-model).

### Power and communication connection

![Follower gripper connection diagram](../assets/hardware/follower-connection.webp){ width="560" }

1. Connect the 24V power adapter to the gripper body.
2. Plug the screw end of the Type-C locking cable into the body and **tighten the locking screws**.
3. Plug the other end into the collection unit and confirm communication in the software.
4. Before moving, run [Follower gripper → install and self-check](../follower/setup.md#install); run at low speed first to confirm nothing interferes.

![Follower gripper connected](../assets/hardware/follower-connect.webp){ width="480" }

## Power and connection requirements {#power}

| Item | Leader gripper | Follower gripper |
|---|---|---|
| Power | USB Type-C bus power, DC 5V/500mA, no separate supply needed | 24V power adapter; Type-C is communication only |
| Cables | Supplied locking cable: Type-C on the gripper end, Type-C or Type-A on the other | Type-C communication cable + 24V power cable |
| Connect order | Gripper end first and tighten the screws, then the collection unit | 24V power first, then Type-C, and tighten the screws |
| Disconnect order | Collection unit end first, then loosen the screws and unplug the gripper end | Collection unit end first, then cut 24V, then loosen the screws and unplug the gripper-end Type-C |

- Before unplugging, stop collection, recording, robot motion and replay.
- Whole-system power order: Backpack Kit [Connection and disconnection order](../backpack/unbox-connect.md#order), Developer Kit [Power-on and power-off order](../pc/quickstart.md#power-on).
- On an unexpected reboot or failed detection, stop immediately; see [Hardware faults](../pc/troubleshooting.md#hardware).

## Serial numbers and side identification {#sn}

Last digit of the serial's running number: **odd = left, even = right**.

- Applies to grippers, visuotactile sensors, wrist cameras and Pico trackers.
- **Developer Kit**: the collection software assigns sides automatically (see [Device auto-discovery and the odd-left/even-right rule](../pc/host-setup.md#33)); to check by hand, run `lsusb` and read the last digit.
- **Backpack Kit**: the console's System → Device info page shows each gripper's left / right badge and SN.
