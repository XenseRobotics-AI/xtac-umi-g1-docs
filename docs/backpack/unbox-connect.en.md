# Unboxing, cabling and power

Connect the grippers, the headset and power. When the leader gripper LEDs are solid green, open the console via [Network and console access](network.md).

## Unboxing checks {#unbox}

Box contents are listed in [Product line and configuration comparison](../product/editions.md). Before cabling, check:

1. **Leader grippers (XTac UMI G1)**
    - One left, one right: an odd last serial digit means left, even means right; see [Serial numbers and side identification](../common/gripper.md#sn).
    - Type-C locking connectors are undamaged and the gripper ports are clear.
2. **Backpack body label**: shows the SN, hotspot name and password, and device name, needed to identify the unit and get online. Do not remove it; see [Identifying the unit: by its label, not by IP](network.md#label).
3. **Headset**: set up per [Pico4 headset and tracker setup](../common/pico4.md): developer mode on, screen timeout and sleep set to "Never", both trackers paired, XTac UMI XR installed.

## The backpack's ports {#ports}

![Backpack connector locations](../assets/product/backpack-ports-drawing.webp){ width="900" }

| No. | Connector | Location | Purpose |
|---|---|---|---|
| ① | `DC IN` | Rear panel | 12V power input: the supplied 12V 3A adapter or the power bank |
| ② | Ethernet | Rear panel | Wired network, DHCP by default, static IP settable on the System page |
| ③ | TF | Rear panel | TF card slot, not used day to day |
| ④ | `HDMI` | Rear panel | Video out, not used day to day |
| ⑤ | Headphone | Rear panel | 3.5mm headphone jack |
| ⑥ | `UMI-L` | Left side | Left leader gripper, Type-C locking cable, also powers the gripper |
| ⑦ | `UMI-R` | Right side | Right leader gripper, Type-C locking cable, also powers the gripper |
| ⑧ | `PICO` | Front panel | Pico4 Ultra Enterprise headset, Type-C; XR connects automatically when opened |
| ⑨ ⑩ | `HOST1` / `HOST2` | Front panel | USB host ports for a tablet or other devices |

### Waist belt {#belt}

The belt holds the backpack and the power bank.

![Waist belt structure](../assets/product/backpack-belt-drawing.webp){ width="720" }

- Check everything is secure before putting it on.
- Leave cable slack so movement does not pull on a connector.
- Do not cover the vents.

## Connection and disconnection order {#order}

The order is fixed: grippers → headset → power up the backpack.

1. **Grippers**: plug the screw end of the Type-C locking cable into the gripper and tighten it; plug the other end into UMI-L (left) or UMI-R (right). The cable also powers the gripper.
2. **Headset**: connect the headset cable (Pico → Pack) to the backpack's PICO port.
3. **Power up**: connect the adapter or power bank to the DC port. A solid green gripper LED means standby (LED patterns: [Gripper buttons, LEDs and voice](gripper.md#buttons-leds)); then plug the tablet into a `HOST` port to open the console, see [Recommended: the tablet over USB](network.md#tablet).

Disconnect in reverse: stop recording, unplug the backpack end, then loosen the screws and unplug the gripper end. Take anti-static precautions when plugging cables or switching power.

!!! warning "Tighten the gripper end before connecting the backpack end"
    Loose screws let the cable work free and the gripper drops out (the log repeats `mcu ... disconnected / reconnected`); the recording is lost.

## Choosing the power source {#power}

The two options differ only in the backpack's power source:

| | Adapter power | Power-bank power |
|---|---|---|
| Where | Fixed station with a socket | Mobile collection |
| Source | 12V 3A power adapter on mains | The power bank in the box (20000mAh, 45W) |
| Cable into the backpack's DC port | The adapter's own lead | 0.3m 12V PD power cable, using the power bank's 12V output |

The backpack cannot fully cover the headset's draw, so the headset battery still drains at a net of about 1–2W and shuts down when empty. Charge the headset fully before starting and watch its battery icon on long sessions (set it to always show under [power policy](../common/pico4.md#pico-system)).

### Adapter power {#adapter}

![Adapter wiring: left and right grippers to the sides of the backpack, the headset's Type-C to the PICO port, the adapter to the DC port](../assets/product/backpack-wiring-adapter-en.webp)

Plug the 12V 3A adapter into the backpack's `DC` port, then into the mains.

### Power-bank power {#powerbank}

![Power-bank wiring: left and right grippers to the sides of the backpack, the headset to the PICO port, the power bank to the DC port over the 0.3m 12V PD power cable](../assets/product/backpack-wiring-powerbank-en.webp)

Connect the power bank to the backpack's `DC` port with the 0.3m 12V PD power cable. The backpack draws about 20W and runs about 3–3.5 hours; see [Technical specifications](../product/specs.md#backpack).

!!! warning "Do not add devices to a power bank during collection"
    Some power banks cut an existing output when a second device is plugged in, and the backpack loses power.

## Connecting the headset to the backpack {#pico-link}

1. **Connect**: the headset connects to the backpack by cable only. Open XTac UMI XR and it connects automatically (connection "XTac" by default, address `192.168.100.1`).
2. **Status icons**: when tracking accuracy degrades or the backpack link drops, XR and the console's Live monitoring page both show an icon; the fold button is at the top right of XR, see [The app's screen](../common/pico4.md#pico-toolkit-ui).
3. **Get in position**: each recording start resets the [world frame](../common/pico4.md#pico-frame) from the current frame, so face the working direction when you start.

!!! danger "Leave the headset cable alone while recording"
    Any looseness stops and fails the current recording; see [Headset disconnects while recording](monitor-record.md#pico-disconnect).

## Checks after powering up {#verify}

Once the console is open, check the following; if any is wrong, check the cabling:

1. **Camera count**: the "Cameras" counter at the top right shows online / total; "Dual gripper" mode should read 6 / 6. One missing usually means a gripper cable is not tightened or not fully seated.
2. **Gripper LEDs**: normally solid green. Rapid red flash: gripper self-check failed. Solid red: the backpack detected the gripper dropping out.
3. **Capture mode**: the project's [capture mode](system.md#capture-mode) matches the wiring ("Dual gripper", "Dual gripper + stereo headset" or "Dual gripper + headset right eye"; shown on the System page). With the headset connected, the pose view on the Live monitoring page should follow your hand; see [Camera and pose checks](monitor-record.md#checks).

If nothing happens at power-up or the headset keeps dropping out, try another cable and port first; otherwise see [Troubleshooting](troubleshooting.md#power).
