# Product line and configuration comparison

Both editions use the same grippers and headset and produce the same data. The Backpack Kit is turnkey, for large-scale field collection; the Developer Kit is open source, for research and algorithm teams that need to customize.

## How the two differ

| | Backpack Kit · XTac UMI Backpack | Developer Kit · XTac UMI G1 Developer Kit |
|---|---|---|
| Compute | The backpack | Your own x86 workstation, NVIDIA GPU recommended |
| Interface | Browser console (tablet) | Terminal + Rerun preview |
| Headset link | Type-C to the backpack, wired only | Type-C to the workstation, wired by default |
| Recording control | Gripper buttons or console | `lerobot-record` command line |
| Capture modes | Bimanual, optionally with headset stereo or right-eye images | Single gripper or bimanual, optionally with headset images |
| On disk | One MCAP per episode | LeRobotDataset v3 |
| Export and upload | Export per task as LeRobotDataset v3 / MCAP; download or upload to ModelScope, S3, FTP, NFS and more | Push to the Hugging Face Hub |
| Upgrades | Import an update package in the console | Update the repo or image |
| Customization | Not open source | Open source (Apache-2.0); change the code, connect your own robot |
| For | Data factories and field collection teams | Research and algorithm teams |

## Box contents and wiring {#kit}

=== "Backpack Kit"

    | Item | Qty | Spec and notes |
    |---|---|---|
    | XTac UMI G1 leader gripper | 2 | One left and one right, told apart by the last digit of the serial number: odd is left, even is right |
    | Leader gripper cable | 2 | Type-C to Type-C, 1.5m; locking at the gripper end, other end to the backpack's `UMI-L` / `UMI-R` |
    | Pico4 Ultra Enterprise headset | 1 | With controllers and trackers (mounted on the leader grippers) |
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
    | Leader gripper cable | 2 | Type-C to Type-A, USB 2.0, 3m; locking at the gripper end |
    | Pico4 Ultra Enterprise headset | 1 | With controllers and trackers (mounted on the leader grippers) |
    | Tracker charging dock | 1 | Three-way |
    | Headset cable | 1 | Type-C to Type-C, 1.5m, headset to the collection PC |

    With the optional follower grippers you also get:

    | Item | Qty | Spec and notes |
    |---|---|---|
    | XTac UMI G1 follower gripper | 2 | One left and one right, mounted on the robot's end effector |
    | 24V power adapter | 2 | 24V 2.5A, 4.5m lead with ferrite, one per follower |
    | Cable sleeve | 1 | 3m, for routing cables along the arm |

    You supply the collection PC; see [Collection PC requirements](../pc/install.md#host-spec). Wiring:

    - **Leader grippers × 2**: on separate USB buses, see [USB bandwidth budget](../pc/host-setup.md#usb-budget).
    - **Headset × 1**: Type-C to the PC, see [Network connection](../common/pico4.md#pico-network).

    Power-up order and first collection: [Developer Kit quickstart](../pc/quickstart.md#power-on).

## Common questions

??? question "Can data from both editions be trained together?"

    Yes, both are LeRobotDataset v3; compare each `meta/info.json` before merging.

??? question "Can the Backpack Kit be customized?"

    Only lightly (exported data, upload configuration, capture settings). To change the collection logic or connect your own robot, choose the Developer Kit.

??? question "Does the Developer Kit need an NVIDIA GPU?"

    Recommended. Without one it still records, but saving is slower and frames drop more easily; see [Collection PC requirements](../pc/install.md#host-spec) and [Recording on a collection PC with no NVIDIA GPU](../pc/recording.md#no-gpu).

??? question "Is the headset required?"

    On the Backpack Kit, yes. On the Developer Kit it is optional when recording gripper data only.

??? question "Can a phone be the Backpack Kit console?"

    Yes, any browser works; see [Network and console access](../backpack/network.md).

??? question "Does the Backpack Kit need internet access?"

    Not for collection. Uploading to ModelScope or S3 needs internet; FTP / NFS only needs the same LAN.

## After-sales support

- **Missing or damaged items**: contact after-sales for a replacement; do not substitute other cables or power supplies.
- **Problems in use**: check troubleshooting first; if unresolved, contact after-sales via [Support and feedback](../common/reference.md#support).
