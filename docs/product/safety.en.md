# Safety and compliance

Applies to both editions. Read it before first use; check the relevant section before connecting, powering up or dismantling anything.

!!! danger "Any odor, smoke, obvious overheating, structural damage or damaged cable insulation"
    Cut power and stop using the device immediately. Note the serial number on the body and contact [support](../common/reference.md#support).

## Liabilities and limitations

- Install, use and maintain the product as described in this manual. Damage from not following the instructions, dismantling or modifying the product, non-matching accessories or use outside the specified environment is not covered by the warranty.
- The product is for research and development; users assess the real-world safety of the data and of any model trained on it.
- Software and documentation are updated continuously; the latest version applies.

## Environmental requirements

| Item | Requirement |
|---|---|
| Operating temperature | Grippers 0–50°C, backpack 0–40°C; see [Technical specifications](specs.md) |
| Environment | Dry indoor use; keep away from rain, splashes and condensation |
| Interference | Keep away from strong magnetic fields and heat sources; headset tracking needs good lighting without direct strong light |

## Gripper {#gripper}

During collection the leader gripper's motor is not energized; the operator moves it by hand. Safety centers on power, cabling and the sensor surfaces.

| Risk | Requirement | Consequence |
|---|---|---|
| Leader gripper power | Use only the supplied Type-C cable to the collection unit (a USB port on the collection PC, or `UMI-L` / `UMI-R` on the backpack); bus-powered at DC 5V / 500mA | Out-of-spec power may damage the device |
| Follower gripper power | 24V adapter for power, Type-C for communication only; never use a mismatched or faulty supply | A miswired supply may damage the hardware |
| Plugging and unplugging cables | Stop collection first; loosen the screws before pulling the connector. Order: [Power and connection requirements](../common/gripper.md#power) | Strain on the connector, interrupted data |
| Static electricity | Take anti-static precautions when powering up or down and when removing or refitting a sensor | Affects the sensors and communication |
| Sensor surface | Do not touch, scratch or squeeze it with anything sharp; do not peel at the bonded face; do not wipe with alcohol or solvents unless confirmed safe; see [Maintenance](../common/maintenance.md#sensor) | Elastomer or optical damage means replacing the sensor |

!!! danger "Never connect a 9V / 12V fast-charge adapter directly to the leader gripper"
    Fast-charge voltages will destroy the leader gripper's control board.

Before fitting the follower gripper, stop the robot in a safe pose. Run the first motion slowly to confirm there is no interference; see [Follower gripper mounting and connection](../common/gripper.md#follower-install). For motion safety (such as the gripper releasing when control stops), see [Safety notes](../follower/index.md#safety-model).

!!! danger "Gripper firmware: the wrong role means a factory return; power-cycle after flashing"
    - Leader and follower images are not interchangeable; a wrongly flashed gripper will not start. Do not cut power or unplug while flashing.
    - Without a power-cycle, the gripper reports the correct version but silently drops frames.
    - After the gripper restarts: reconnect USB on the leader; reconnect 24V power on the follower, leaving USB connected. See [Developer Kit firmware OTA](../pc/versions.md#ota) and [Backpack Kit firmware upgrades](../backpack/versions.md#gripper-firmware).

## The backpack and its power {#backpack-power}

- The `DC` port takes only the supplied 12V 3A (36W) adapter, or the supplied power bank over the supplied 0.3m 12V PD power cable. See [Adapter power](../backpack/unbox-connect.md#adapter) and [Power-bank power](../backpack/unbox-connect.md#powerbank).
- Grippers are powered from `UMI-L` / `UMI-R`; follow the order in [Power and connection requirements](../common/gripper.md#power), and stop recording before unplugging (the console's "Stop recording", or a long press on the left gripper).
- Do not add devices to the power bank during collection; an underpowered headset shuts down and stops collection.
- Poor contact on the `DC`, `PICO` or `USB` port is a hardware fault; do not force the connector. Note the serial number on the body and send it in for repair.
- Do not block the fan outlet. Overheating drops the Wi-Fi, and a restart recovers it; check the fan is turning, and report it if it recurs.
- Before a Collector OTA, stop recording and upload or export all recordings. See [upgrade compatibility and backup requirements](../backpack/versions.md#bundle).
- The device back end is for technical support only; do not log in or change the configuration yourself. See [Advanced diagnosis: handled by technical support](../backpack/network.md#ssh).
- Power draw and power-bank runtime: [Technical specifications](specs.md).

## Headset and trackers {#headset}

!!! danger "Developer Kit: never restart XTac UMI XR during a collection run"
    On the Developer Kit the world frame is set when XR starts, so a restart resets it: episodes in one dataset end up in different frames, undetectably. Screen-off or sleep suspends XR the same way. The Backpack Kit resets the world frame at every recording start and is not affected. See [Startup and frame alignment](../common/pico4.md#pico-frame).

!!! warning "Set both the headset's system sleep and its screen timeout to \"Never\""
    Set system sleep first, then screen timeout; otherwise the screen timeout's "Never" does not take effect. See [Pico4 headset and tracker setup](../common/pico4.md#pico-system).

- Trackers with an odd last serial digit go on the left gripper, even on the right; swapped trackers give poses that do not match the grippers. See [Binding the tracker to the headset](../common/pico4.md#pico-tracker-bind).
- Headset wearing, charging and visual health follow Pico's *PICO 4 Ultra User Guide*.

## Data safety {#data}

- **The console has no login**: anyone on the backpack's network (hotspot, wired or site Wi-Fi) can operate the device and download or delete data. The hotspot password is on the body label; take care when the device leaves your hands or joins an uncontrolled network.
- **"Delete permanently" cannot be undone**: it removes every recording under the task and its MCAP, H264 and LeRobot export files from disk; you must type the name to confirm.
- After upload, episodes are marked "Uploaded" and local files are kept by default. They are removed only if you tick clean-up before uploading or [archive](../backpack/projects-export.md#archive) them, after which they cannot be replayed or exported. For a local copy, first choose "Download to device" in the export dialog and collect the archive.
- Upload credentials (ModelScope token, S3 keys, FTP password and so on) are stored on the device and not shown again after saving.
- Choose a "Private (recommended)" repository in the upload configuration; publishing publicly cannot be undone. Uploads to the wrong account can only be handled in the ModelScope web console, so check the bound configuration when creating a project.
- Developer Kit: add `--private` when pushing to a private Hugging Face Hub repository; see [Pushing to the Hugging Face Hub and backup](../pc/dataset.md#64).
- Data is stored only on your local device and the upload destinations you configure. Recordings may capture faces, screens or other personal information; inform the people involved, obtain consent, and handle data under local law.

## Compliance statement

- Comply with the laws and regulations where the product is used, including those on radio, data protection and privacy.
- Certification information is given by the markings on the product label and packaging.
- Headset and tracker compliance information is in PICO's official documentation.
