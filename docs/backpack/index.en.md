# Backpack Kit: the XTac UMI Backpack

The **XTac UMI Backpack** is the Backpack Kit's collection host: the grippers and headset plug straight in, XTac UMI Collector runs on the backpack, and a tablet, phone or computer opens the console in a browser. No computer or site network is needed.

- **One-person operation**: gripper buttons start and stop recording; LEDs and voice prompts report the state.
- **Raw recordings**: each demonstration is saved as one MCAP file, organized by project and task.
- **Delivery**: export per task as a LeRobot dataset or MCAP; download, or upload to ModelScope, S3, FTP, NFS and more.

![The console's Live monitoring page: every camera, the visuotactile images and the poses on one screen](../assets/backpack/monitor-live-en.webp)

[Quickstart](quickstart.md){ .md-button .md-button--primary }
[Compare the two editions](../product/editions.md){ .md-button }

## Where to start {#first-deploy}

Read [Safety and compliance](../product/safety.md) before operating. For a first deployment, work through the table in order; for daily work, follow the [Quickstart](quickstart.md).

| Step | What to do | Details |
|---|---|---|
| 1. Headset setup | Update Pico OS, turn on developer mode, set screen-off and sleep to "Never", pair the two trackers (odd left, even right), install XTac UMI XR | [Pico4 headset and tracker setup](../common/pico4.md) |
| 2. Wiring and power | Grippers → headset → power the backpack on; adapter or power bank | [Unboxing, cabling and power](unbox-connect.md) |
| 3. Open the console | Connect the tablet to the backpack hotspot and browse to `http://192.168.44.1` | [Network and console access](network.md) |
| 4. Connect the headset | Open XTac UMI XR; it connects to the backpack automatically | [Connecting the headset to the backpack](unbox-connect.md#pico-link) |
| 5. Gripper calibration | Calibrate each leader gripper's closed zero and maximum travel once | [Gripper configuration](system.md#gripper) |
| 6. Create a project and task | Choose the capture mode at creation; it cannot be changed later | [Picking a project and task](monitor-record.md#project-task) |
| 7. Upload configuration (optional) | Save the remote account and bind it when creating a project | [Upload configurations](system.md#upload) |

## The console {#console}

Open the backpack's address in a browser to reach the console. The top bar has four pages:

| Page | What it does | Details |
|---|---|---|
| Live monitoring | Every view, pose and opening on one screen; pick a project and task, start / stop recording | [Live monitoring and recording](monitor-record.md) |
| Project | Manage recordings: playback, delete, export, upload, archive | [Projects, playback and export](projects-export.md) |
| Playback | Review recordings whose source files are still on the backpack | [Playback](projects-export.md#playback) |
| System | Device information, gripper calibration and firmware, capture settings, uploads, network, updates, interface language | [System settings](system.md) |

Record with the gripper buttons in daily use: long-press right to start, long-press left to stop, no browser needed. See [Gripper buttons, LEDs and voice](gripper.md).

## System composition {#system}

Every device plugs into the backpack, which stores the raw recordings; datasets are generated per task at export. Hover over (or tap) a block to see its data flow; the buttons above switch between the three [capture modes](system.md#capture-mode).

<div class="tc-arch" data-layout="backpack"><script type="application/json">
{
  "defaultTier": 2,
  "title": "Backpack Kit collection architecture",
  "tiers": [
    "Dual gripper",
    "Dual gripper + stereo headset",
    "Dual gripper + headset right eye"
  ],
  "cols": {
    "dev": "Devices",
    "read": "Backpack · read",
    "core": "Backpack · process",
    "out": "Output",
    "up": "Retrieve and upload"
  },
  "group": "Leader grippers ×2 (left / right)",
  "hint": "Hover over or tap a block to see where its data comes from and goes.",
  "sep": ": ",
  "offNote": " (not used in the selected mode)",
  "legend": [
    "Data and poses",
    "Headset images"
  ],
  "edges": {
    "e-grip": "USB serial",
    "e-tact": "USB",
    "e-wrist": "USB",
    "e-track": "Wireless",
    "e-head": "Type-C cable"
  },
  "nodes": {
    "grip": {
      "title": "MCU · encoder",
      "sub": "Opening · IMU · buttons",
      "desc": "Reports finger angle, IMU and button gestures to the backpack over USB."
    },
    "tact": {
      "title": "Visuotactile ×2",
      "sub": "One per finger",
      "desc": "One per finger, 640×480 at the sensor. From Collector 0.5.0, XHE stores the 700×400 image rectified and color-corrected on the device, at 60fps."
    },
    "wrist": {
      "title": "Wrist camera",
      "sub": "Wrist-view fisheye",
      "desc": "640×480 or 1920×1080 per project; 1080p needs matching calibration. Gripper firmware must be 1.3.1 or later."
    },
    "tracker": {
      "title": "Tracker ×2",
      "sub": "Pico4U",
      "desc": "Mounted on top of each gripper; the headset tracks its 6-DoF pose. Required in every Backpack Kit capture mode."
    },
    "headset": {
      "title": "Headset",
      "sub": "Pico4 Ultra Enterprise",
      "desc": "Runs XTac UMI XR and sends poses over a Type-C cable (wired only); in headset modes it also sends stereo or right-eye images at the project resolution."
    },
    "mcu": {
      "title": "Gripper data",
      "sub": "Opening · IMU · buttons",
      "desc": "Reads the opening and IMU; button gestures control recording."
    },
    "tcam": {
      "title": "Tactile capture",
      "sub": "XHE · 60fps",
      "desc": "Saves raw frames; rectified at export with the sensor's own parameters, in the project's orientation (700 × 400 by default)."
    },
    "fcam": {
      "title": "Fisheye capture",
      "sub": "Raw frames · 30fps",
      "desc": "Saves raw fisheye frames; undistortion parameters are recorded at record start and applied at export."
    },
    "xvr": {
      "title": "Built-in pose service",
      "sub": "Starts with the backpack",
      "desc": "Runs from boot, nothing to start; syncs clocks with the headset before recording, and headset frames carry capture timestamps."
    },
    "enc": {
      "title": "Hardware encoding",
      "sub": "H.264 · preview only",
      "desc": "Encodes each view once and pushes it to every open console for preview; recording uses a separate path, and XHE always records H.264."
    },
    "rec": {
      "title": "Recording",
      "sub": "Buttons or console",
      "desc": "Checks that every camera and the gripper data are ready; records raw frames, opening, IMU and poses, counts bad frames and tracking loss, and reports quality afterwards."
    },
    "console": {
      "title": "Browser console",
      "sub": "Tablet · phone · computer",
      "desc": "Live monitoring, Project, Playback and System settings."
    },
    "mcap": {
      "title": "MCAP raw recording",
      "sub": "One file per episode · NVMe",
      "desc": "One MCAP file per demonstration on the backpack's NVMe data disk, with every raw frame, sensor stream and calibration."
    },
    "export": {
      "title": "Export per task",
      "sub": [
        "XHE MCAP / V1",
        "Pre-checked first"
      ],
      "desc": "XHE: download or upload original MCAP files. V1: export LeRobotDataset v3 or Training MCAP."
    },
    "dl": {
      "title": "Download",
      "sub": "Packed archive",
      "desc": "Pack the export and download it to a tablet or computer."
    },
    "upload": {
      "title": "Upload",
      "sub": [
        "ModelScope · S3",
        "FTP · NFS"
      ],
      "desc": "Upload to a preconfigured ModelScope, S3, FTP / FTPS or NFS backend; local files are kept by default, archive them to free space."
    }
  }
}
</script></div>

## What each frame records {#frame}

Each row of an exported LeRobot dataset is the **observation** from frame t-1 plus the **action** from frame t. Hover over (or tap) a data item to see its source and storage.

<div class="tc-arch" data-diagram="frame"><script type="application/json">
{
  "title": "What makes up one row of a LeRobot dataset exported from the backpack",
  "tiers": [
    "Dual gripper",
    "Dual gripper + stereo headset",
    "Dual gripper + headset right eye"
  ],
  "defaultTier": 2,
  "on": {
    "ltrk": [
      1,
      2,
      3
    ],
    "rtrk": [
      1,
      2,
      3
    ],
    "o_ltcp": [
      1,
      2,
      3
    ],
    "o_rtcp": [
      1,
      2,
      3
    ],
    "a_ltcp": [
      1,
      2,
      3
    ],
    "a_rtcp": [
      1,
      2,
      3
    ],
    "head": [
      2,
      3
    ],
    "o_head": [
      2,
      3
    ],
    "a_head": [
      2,
      3
    ],
    "L_h": [
      2
    ],
    "R_h": [
      2,
      3
    ]
  },
  "keyNames": {
    "L_h": "head_left",
    "R_h": "head_right",
    "o_head": "head.*",
    "a_head": "head.*"
  },
  "cols": {
    "src": "Source",
    "obs": "Observation · frame t-1",
    "act": "Action · frame t",
    "out": "Stored as"
  },
  "groups": {
    "img": "observation.images · {n} streams",
    "state": "observation.state · {n}-D",
    "act": "action · {n}-D"
  },
  "timeline": {
    "caption": "time →",
    "obs": "obs",
    "act": "action",
    "row": "one dataset row"
  },
  "hint": "Hover over or tap a data item, source or storage block to see where it comes from and where it is stored.",
  "sep": ": ",
  "offNote": " (not recorded in the selected mode)",
  "dims": " {n} dimensions in total.",
  "obsNote": " The observation holds frame t-1.",
  "actNote": " The action holds frame t, one step ahead of the observation.",
  "keys": {
    "tactile": "Visuotactile image from one finger of this gripper, rectified at export: 700 × 400 landscape by default (400 × 700 selectable per project), 30fps.",
    "wrist": "This gripper's wrist fisheye view at the project resolution; rectified at export if the project enables wrist fisheye rectification.",
    "headimg": "One headset eye at the project resolution. Stereo mode records both eyes; right-eye mode only the right.",
    "tcp": "Pose of this gripper's tip (midpoint between the fingers) in the world frame: position x, y, z (meters) plus 6-D rotation r1–r6, derived from the tracker pose. Recorded in all three modes.",
    "grip": "This gripper's opening: closed = 0, open = 1.",
    "headpose": "Headset pose in the world frame, same format as tcp.*; written only in headset modes."
  },
  "nodes": {
    "lgrip": {
      "title": "Left gripper",
      "sub": "Tactile · wrist · encoder",
      "desc": "Provides two visuotactile images, the wrist fisheye view and the opening."
    },
    "ltrk": {
      "title": "Left tracker",
      "sub": "Via headset + backpack",
      "desc": "Transformed to the left gripper tip as left_tcp.*, stored in both observation and action. Recorded in all three modes."
    },
    "rgrip": {
      "title": "Right gripper",
      "sub": "Tactile · wrist · encoder",
      "desc": "Provides two visuotactile images, the wrist fisheye view and the opening."
    },
    "rtrk": {
      "title": "Right tracker",
      "sub": "Via headset + backpack",
      "desc": "Transformed to the right gripper tip as right_tcp.*, stored in both observation and action. Recorded in all three modes."
    },
    "head": {
      "title": "Headset",
      "sub": "Stereo camera · head pose",
      "desc": "Provides the headset images (stereo or right eye) and the head pose head.*, stored in both observation and action. Not recorded in Dual gripper mode."
    },
    "mp4": {
      "title": "MP4 video",
      "sub": "videos/ · one key each",
      "desc": "Each image stream is one video key, observation.images.<key>, encoded to MP4 at export and stored under videos/."
    },
    "pq": {
      "title": "Parquet table",
      "sub": [
        "data/ · one row per frame",
        "state + action + index"
      ],
      "desc": "One row per frame: the observation.state and action vectors plus index columns (timestamp, frame index, episode index), stored under data/."
    }
  }
}
</script></div>

- The action leads the observation by one step, so each episode is one frame shorter than the raw recording.
- The poses `*_tcp.*` and `head.*` are 9-D: position x, y, z plus a 6-D rotation. For the convention and origin see [Export formats](projects-export.md#lerobot).
- Dimensions and image streams:

| Capture mode | State / action | Images |
|---|---|---|
| Dual gripper | 20-D each | 6 streams |
| Dual gripper + stereo headset | 29-D each | 8 streams |
| Dual gripper + headset right eye | 29-D each | 7 streams (`head_right` only) |

## Known limitations {#faq}

- At each record start, the headset resets the world frame from that frame's gravity direction; face the work area when you start. See [Startup and frame alignment](../common/pico4.md#pico-frame).
- Playback cannot run alongside live preview or export. See [Playback](projects-export.md#playback).
- The backpack only joins 5GHz Wi-Fi; with 2.4GHz only on site, use a cable or the backpack hotspot.
- Some phones and Windows cannot open the `.local` device name; use the IP address.
- During recording, switching project / task, gripper calibration, firmware upgrades and system updates are refused; stop recording first.

For problems see [Troubleshooting](troubleshooting.md); component versions are in [Versions and upgrades](versions.md).
