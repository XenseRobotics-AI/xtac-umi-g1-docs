# Follower gripper overview

The follower gripper mounts on the robot's end effector and is opened and closed by a RobStride RS00 motor to reproduce the motion captured with the leader gripper. Control it with the `xense.taccap` SDK ([TacCap-Gripper](https://github.com/XenseRobotics-AI/taccap-gripper)) **0.5.2** and gripper firmware **1.3.3**, on both the Backpack Kit and the Developer Kit.

![XTac UMI G1 follower gripper](../assets/product/follower-scene-front.webp){ width="720" }

## How it differs from the leader gripper {#vs-leader}

| | Leader gripper | Follower gripper |
|---|---|---|
| Purpose | Handheld capture | Mounted on the robot's end effector to open, close and grasp |
| Motor | None | RobStride RS00 |
| Power | USB Type-C | USB Type-C + **24V** |
| IMU | Yes | Yes |
| Encoder / buttons | Yes | No |
| Travel calibration | Manual | Automatic at power-on |
| Last letter of the serial number | `m` | `s` |
| Gripper firmware | 1.3.3 | 1.3.3 |

![Follower gripper, five views](../assets/product/follower-five-views.webp){ width="720" }

## Serial number {#sn}

Taking `TCGU01A24A0001s` as an example:

- The **last letter** is the role: `m` = leader gripper, `s` = follower gripper. Use it to pick the image when flashing firmware.
- The **last digit of the running number**, just before the role letter (`1` here), gives the side: odd = left, even = right. Left and right are different models (gear train mirror-mounted, opening in opposite directions); mount each on its own side.

## Motor {#motor-model}

| Model | Continuous stall rating | Max. speed |
|---|---|---|
| RS00 | 3.6N·m | 33rad/s |

The 3.6N·m continuous stall rating is the default grip force and its upper limit.

## Safety notes {#safety-model}

- The firmware has a built-in **motion safety envelope** (torque limit, thermal derating) that no program can bypass. Older firmware lacks it; [upgrade](firmware.md#mcu-ota) to 1.3.3 before use.
- When control stops, the program exits or USB disconnects, the gripper releases and drops whatever it is holding.
- After power-on the gripper opens and closes once to calibrate (about 10 seconds). Do not put anything in it or send commands during that time.

## Next steps {#next}

<span id="install"></span><span id="miniforge"></span><span id="apt"></span><span id="clone"></span><span id="env"></span><span id="build"></span><span id="host"></span><span id="discover"></span><span id="self-check"></span><span id="motion-check"></span>

1. Mounting and wiring: [Follower gripper mounting and connection](../common/gripper.md#follower-install)
2. [Setup and self-check](setup.md)
3. [Motion control](control.md)
4. [API and examples](api.md)
5. [Firmware and motor upgrades](firmware.md)
6. [Follower gripper troubleshooting](troubleshooting.md)
7. Robot model: [XTac-UMI-Description](https://github.com/XenseRobotics-AI/xtac-umi-description) (URDF, Xacro, MJCF, USD; ROS 2 supported); see [Gripper models](../common/coordinates.md#gripper-model)
