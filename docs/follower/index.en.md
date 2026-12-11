# Follower gripper overview

The follower gripper mounts on the robot's end effector and opens and closes under motor drive to reproduce the motion captured with the leader gripper. This chapter covers controlling it with the `xense.taccap` SDK ([TacCap-Gripper](https://github.com/XenseRobotics-AI/taccap-gripper)), for both the Backpack Kit and the Developer Kit.

The two models work the same way; differences are noted on each page:

- **RS00** (current): SDK **0.5.2**, gripper firmware **1.3.3**.
- **EL05** (earlier, still supported for existing units): SDK **0.5.1**, gripper firmware **1.3.1**.

Features marked “0.4.4 and later” need 0.4.4 or newer.

![XTac UMI G1 follower gripper](../assets/product/follower-scene-front.webp){ width="720" }

## How it differs from the leader gripper {#vs-leader}

| | Leader gripper | Follower gripper |
|---|---|---|
| Purpose | Handheld capture | Mounted on the robot's end effector to open, close and grasp |
| Motor | None | RobStride RS00 (current) or EL05 (earlier) |
| Power | USB Type-C | USB Type-C + **24V** |
| IMU | Yes | Yes (firmware 1.2.17 / SDK 0.4.5 and later) |
| Encoder / buttons | Yes | No |
| Travel calibration | Manual | Automatic at power-on |
| Last letter of the serial number | `m` | `s` |
| Gripper firmware | Paired with RS00: 1.3.3 (SDK 0.5.2); paired with EL05: 1.3.1 (SDK 0.5.1) | RS00: 1.3.3 (SDK 0.5.2); EL05: 1.3.1 (SDK 0.5.1) |

Leader and follower firmware images are versioned independently; both images bundled with SDK 0.5.2 are **1.3.3**, and both bundled with SDK 0.5.1 are **1.3.1**.

![Follower gripper, five views](../assets/product/follower-five-views.webp){ width="720" }

## Serial number {#sn}

Taking `TCGU01A24A0001s` as an example:

- The **last letter** is the role: `m` = leader gripper, `s` = follower gripper. Use it to pick the image when flashing firmware.
- The **last digit of the running number**, just before the role letter (`1` here), gives the side: odd = left, even = right.
    - EL05: mechanically not side-specific; the software uses this digit to tell two units apart.
    - RS00: left and right are different models (gear train mirror-mounted, opening in opposite directions); mount each on its own side.

## Motor {#motor-model}

| Model | Continuous stall rating | Max. speed |
|---|---|---|
| RS00 (current) | 3.6N·m | 33rad/s |
| EL05 (earlier) | 1.1N·m | 50rad/s |

The **continuous stall rating** is the torque the fingers can hold indefinitely against an object; it is also the default grip force and its upper limit.

## Safety notes {#safety-model}

- From firmware 1.2.12 the gripper has a built-in **motion safety envelope** (torque limit, thermal derating) that no program can bypass. **Older firmware lacks this protection**: pressing against something hard can pull down the 24V supply and make the gripper let go. [Upgrade](firmware.md#mcu-ota) to the firmware bundled with the SDK before use.
- When control stops, the program exits or USB disconnects, the gripper releases and drops whatever it is holding.
- After power-on the gripper opens and closes once to calibrate (about 10 seconds). Do not put anything in it or send commands during that time.

## Next steps {#next}

<span id="install"></span><span id="miniforge"></span><span id="apt"></span><span id="clone"></span><span id="env"></span><span id="build"></span><span id="host"></span><span id="discover"></span><span id="self-check"></span><span id="motion-check"></span>

1. Mounting and wiring: [Gripper connection and serial numbers → Follower gripper mounting and connection](../common/gripper.md#follower-install)
2. Install the SDK and run the self-check: [Setup and self-check](setup.md)
3. [Motion control](control.md)
4. Write your own program: [API and examples](api.md)
5. Upgrade firmware: [Firmware and motor upgrades](firmware.md)
6. [Follower gripper troubleshooting](troubleshooting.md)
7. Robot model: [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) (URDF, Xacro, MJCF, USD; ROS 2 supported); for the two follower models see [Gripper models](../common/coordinates.md#gripper-model)
