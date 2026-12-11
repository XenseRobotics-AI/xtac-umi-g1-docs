# Product line and configuration comparison

Both editions use the same XTac UMI G1 grippers and Pico4 Ultra Enterprise headset and produce the same data:

- **Backpack Kit**: the backpack runs all collection and a tablet browser is the console; turnkey, for large-scale field collection.
- **Developer Kit (open source)**: grippers and headset connect directly to your workstation and record with open-source LeRobot; for research and algorithm teams that need to customize.

## How the two differ

| | Backpack Kit · XTac UMI Backpack | Developer Kit · XTac UMI G1 Developer Kit |
|---|---|---|
| Compute | The backpack in the box | Your own x86 collection PC, NVIDIA GPU recommended |
| Interface | Browser console; a tablet is enough | Terminal + Rerun preview window |
| Headset link | Type-C to the backpack, wired only | Type-C to the collection PC, wired by default |
| Recording control | Mainly the gripper buttons; the console works too | `lerobot-record` command line |
| Capture modes | Bimanual, optionally with headset stereo or right-eye images | Single gripper or bimanual, optionally with headset images |
| On disk | One MCAP raw recording per episode | LeRobotDataset v3 directly |
| Export and upload | Export per task as LeRobotDataset v3 / MCAP; download, or upload to ModelScope, S3, FTP, NFS and more | Push to the Hugging Face Hub |
| Upgrades | Import an update package in the console | Update the repo or image |
| Customization | Not open source; build on the exported data | Open source (Apache-2.0); change the code, hook up your own robot |
| For | Large-scale data factories and field collection teams | Research and algorithm teams with their own training pipelines |

## Box contents and wiring {#kit}

=== "Backpack Kit"

    | Item | Qty | Spec and notes |
    |---|---|---|
    | XTac UMI G1 leader gripper | 2 | One left and one right, told apart by the last digit of the serial number: odd is left, even is right |
    | Leader gripper cable | 2 | Type-C to Type-C, 1.5m, one per side; locking connector at the gripper end, the other end into the backpack's `UMI-L` / `UMI-R` |
    | Pico4 Ultra Enterprise headset | 1 | With controllers and trackers; the trackers mount on top of the two leader grippers |
    | Tracker charging dock | 1 | Three-way |
    | Headset cable (Pico → Pack) | 1 | Type-C to Type-C, 1.5m, headset to the backpack's `PICO` port |
    | Backpack | 1 | Compute node with a built-in 5GHz hotspot (off by default) |
    | Waist belt | 1 | For wearing the backpack |
    | 12V power adapter | 1 | 12V 3A, 1.5m lead, into the backpack's `DC` port |
    | Power bank | 1 | 20000mAh, 45W |
    | 12V PD power cable | 1 | 0.3m, power bank to the backpack's `DC` port |
    | Tablet | 1 | 6GB + 128GB, with case; serves as the console |
    | Type-C charging plug | 1 | PD fast charging, 100W |

    Adapter for a fixed station, power bank for mobile collection:

    === "Adapter power (fixed station)"

        ![Adapter wiring: the headset to the PICO port, the left and right grippers to UMI-L / UMI-R, the adapter to DC](../assets/product/backpack-wiring-adapter-diagram-en.webp)

    === "Power bank (mobile collection)"

        ![Power-bank wiring: both leader grippers and the headset to the backpack, the power bank to the backpack's DC port](../assets/product/backpack-wiring-powerbank-diagram-en.webp)

    - Wiring: [Adapter power](../backpack/unbox-connect.md#adapter), [Power-bank power](../backpack/unbox-connect.md#powerbank)
    - Power safety: [The backpack and its power](safety.md#backpack-power)
    - Opening the console: [the tablet over USB](../backpack/network.md#tablet), or [the backpack hotspot](../backpack/network.md#softap) without a tablet

=== "Developer Kit"

    | Item | Qty | Spec and notes |
    |---|---|---|
    | XTac UMI G1 leader gripper | 2 | One left and one right, told apart by the last digit of the serial number: odd is left, even is right |
    | Leader gripper cable | 2 | Type-C to Type-A, USB 2.0, 3m; locking connector at the gripper end |
    | Pico4 Ultra Enterprise headset | 1 | With controllers and trackers; the trackers mount on top of the two leader grippers |
    | Tracker charging dock | 1 | Three-way |
    | Headset cable | 1 | Type-C to Type-C, 1.5m, headset to the collection PC |

    With the optional follower grippers you also get:

    | Item | Qty | Spec and notes |
    |---|---|---|
    | XTac UMI G1 follower gripper | 2 | One left and one right, mounted on the robot's end effector |
    | 24V power adapter | 2 | 24V 2.5A, 4.5m lead with ferrite, one per follower |
    | Cable sleeve | 1 | 3m, for routing cables along the arm |

    You supply the collection PC; see [Collection PC requirements](../pc/install.md#host-spec). Three cables in total:

    - **Leader grippers × 2**: Type-C to USB-A, into USB-A ports on the PC; put the two grippers on separate USB buses, see [USB bandwidth budget](../pc/host-setup.md#usb-budget).
    - **Headset × 1**: Type-C to Type-C to the PC (wired network sharing), see [Network connection](../common/pico4.md#pico-network).

    Power-up order and first collection: [Developer Kit quickstart](../pc/quickstart.md#power-on).

## Common questions

??? question "Can data from both editions be trained together?"

    Yes; both are LeRobotDataset v3. Camera keys and field layout differ slightly, so compare each `meta/info.json` before merging.

??? question "Can the Backpack Kit be customized?"

    Only lightly, through the exported data, upload configuration and capture settings. To change the collection logic or connect your own robot, choose the Developer Kit.

??? question "Does the Developer Kit need an NVIDIA GPU?"

    Recommended for production collection; see [Collection PC requirements](../pc/install.md#host-spec). It records without one, but saving is slower and frames drop more easily; see [Recording on a collection PC with no NVIDIA GPU](../pc/recording.md#no-gpu).

??? question "Is the headset required?"

    On the Backpack Kit, yes: every capture mode relies on the headset and trackers for poses. On the Developer Kit it is optional when recording gripper data only (tactile, wrist views, opening).

??? question "Can a phone be the Backpack Kit console?"

    Yes. Any device with a browser can open the console; see [Network and console access](../backpack/network.md).

??? question "Does the Backpack Kit need internet access?"

    Not for collection; the backpack has its own hotspot. Uploading to ModelScope or S3 needs internet access; FTP / NFS on your LAN only needs the same LAN.

## After-sales support

- **Missing or damaged items**: contact after-sales for a replacement; do not substitute other cables or power supplies.
- **Problems in use**: check your edition's troubleshooting page first; if unresolved, contact after-sales with the device serial numbers and logs described in [Support and feedback](../common/reference.md#support).
