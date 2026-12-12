# Safety and compliance

Applies to both editions. Read it before first use.

!!! danger "Any odor, smoke, obvious overheating, structural damage or damaged cable insulation"
    Cut power and stop using the device immediately. Note the serial number on the body and contact [support](../common/reference.md#support).

## Liabilities and limitations

- Damage from not following this manual, dismantling or modifying the product, non-matching accessories or use outside the specified environment is not covered by the warranty.
- Users assess the real-world safety of the data and of any model trained on it.
- The latest version of the software and documentation applies.

## Environmental requirements

| Item | Requirement |
|---|---|
| Operating temperature | Grippers 0–50°C, backpack 0–40°C; see [Technical specifications](specs.md) |
| Environment | Dry indoor use; keep away from rain, splashes and condensation |
| Interference | Keep away from strong magnetic fields and heat sources; headset tracking needs good lighting without direct strong light |

## Gripper {#gripper}

| Risk | Requirement | Consequence |
|---|---|---|
| Leader gripper power | Use only the supplied Type-C cable to the collection unit (a USB port on the PC, or `UMI-L` / `UMI-R` on the backpack); DC 5V / 500mA | May damage the device |
| Follower gripper power | 24V adapter for power, Type-C for communication only | May damage the hardware |
| Plugging and unplugging cables | Stop collection first; loosen the screws before pulling. Order: [Power and connection requirements](../common/gripper.md#power) | Connector strain, interrupted data |
| Static electricity | Take anti-static precautions when powering up or down and when removing or refitting a sensor | Affects the sensors and communication |
| Sensor surface | Do not touch or squeeze it with anything sharp; do not peel at the bonded face; do not wipe with alcohol or solvents unless confirmed safe; see [Maintenance](../common/maintenance.md#sensor) | Sensor must be replaced |

!!! danger "Never connect a 9V / 12V fast-charge adapter directly to the leader gripper"
    It will destroy the leader gripper's control board.

Before fitting the follower gripper, stop the robot in a safe pose; run the first motion slowly to confirm there is no interference. See [Follower gripper mounting and connection](../common/gripper.md#follower-install) and [Safety notes](../follower/index.md#safety-model).

!!! danger "Gripper firmware: the wrong role means a factory return; power-cycle after flashing"
    - Leader and follower images are not interchangeable. Do not cut power or unplug while flashing.
    - Without a power-cycle, the gripper silently drops frames.
    - After the restart: reconnect USB on the leader; reconnect 24V power on the follower. See [Developer Kit firmware OTA](../pc/versions.md#ota) and [Backpack Kit firmware upgrades](../backpack/versions.md#gripper-firmware).

## The backpack and its power {#backpack-power}

- The `DC` port takes only the supplied 12V 3A (36W) adapter, or the supplied power bank over the supplied 0.3m 12V PD power cable. See [Adapter power](../backpack/unbox-connect.md#adapter) and [Power-bank power](../backpack/unbox-connect.md#powerbank).
- Stop recording before unplugging a gripper (the console's "Stop recording", or a long press on the left gripper).
- Do not add devices to the power bank during collection; the headset may lose power.
- If a port makes poor contact, do not force the connector; note the serial number and send it in for repair.
- Do not block the fan outlet. If overheating drops the Wi-Fi, restart; report it if it recurs.
- Before a Collector OTA, stop recording and upload or export all recordings. See [upgrade compatibility and backup requirements](../backpack/versions.md#bundle).
- The device back end is for technical support only. See [Advanced diagnosis: handled by technical support](../backpack/network.md#ssh).

## Headset and trackers {#headset}

!!! danger "Developer Kit: never restart XTac UMI XR during a collection run"
    A restart or sleep resets the world frame, so episodes in one dataset end up in different frames, undetectably. The Backpack Kit is not affected. See [Startup and frame alignment](../common/pico4.md#pico-frame).

!!! warning "Set both system sleep and screen timeout to \"Never\""
    Set system sleep first, or the screen timeout setting does not take effect. See [Pico4 headset and tracker setup](../common/pico4.md#pico-system).

- Trackers with an odd last serial digit go on the left gripper, even on the right. See [Binding the tracker to the headset](../common/pico4.md#pico-tracker-bind).
- Headset wearing, charging and visual health follow Pico's *PICO 4 Ultra User Guide*.

## Data safety {#data}

- **The console has no login**: anyone on the backpack's network can operate the device and download or delete data. The hotspot password is on the body label.
- **"Delete permanently" cannot be undone**: it removes every recording under the task and its MCAP, H264 and LeRobot export files.
- Local files are kept after upload by default; once [archived](../backpack/projects-export.md#archive) they cannot be replayed or exported. For a local copy, use "Download to device" first.
- Upload credentials are stored on the device and not shown again after saving.
- Choose a "Private (recommended)" repository in the upload configuration; publishing publicly cannot be undone. Uploads to the wrong account can only be handled in the ModelScope web console.
- Developer Kit: add `--private` for a private Hub repository; see [Pushing to the Hugging Face Hub and backup](../pc/dataset.md#64).
- Recordings may capture faces, screens or other personal information; obtain consent beforehand and handle data under local law.

## Compliance statement

- Comply with the laws and regulations where the product is used, including those on radio, data protection and privacy.
- Certification information is given by the markings on the product label and packaging.
- Headset and tracker compliance information is in PICO's official documentation.
