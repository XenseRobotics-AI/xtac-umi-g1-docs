# Backpack Kit: the XTac UMI Backpack

The **XTac UMI Backpack** is the Backpack Kit's collection host: the grippers and headset plug in, XTac UMI Collector runs on the backpack, and a tablet browser opens the console. No computer or site network is needed.

- **One-person operation**: gripper buttons control recording, with LED and voice feedback.
- **Raw recordings**: one MCAP file per demonstration, organized by project and task.
- **Delivery**: export per task; download, or upload to ModelScope, S3, FTP, NFS and more.

![The console's Live monitoring page: every camera, the visuotactile images and the poses on one screen](../assets/backpack/monitor-live-en.webp)

[Quickstart](quickstart.md){ .md-button .md-button--primary }
[Compare the two editions](../product/editions.md){ .md-button }

## Where to start {#first-deploy}

Read [Safety and compliance](../product/safety.md) first. Work through the table for a first deployment; daily, follow the [Quickstart](quickstart.md).

| Step | What to do | Details |
|---|---|---|
| 1. Headset setup | Update the system, set the power policy, pair the trackers (odd left, even right), install XTac UMI XR | [Pico4 headset and tracker setup](../common/pico4.md) |
| 2. Wiring and power | Grippers → headset → power the backpack on | [Unboxing, cabling and power](unbox-connect.md) |
| 3. Open the console | Connect the tablet to the backpack hotspot and browse to `http://192.168.44.1` | [Network and console access](network.md) |
| 4. Connect the headset | Open XTac UMI XR; it connects to the backpack automatically | [Connecting the headset to the backpack](unbox-connect.md#pico-link) |
| 5. Gripper calibration | Calibrate each leader gripper once | [Gripper configuration](system.md#gripper) |
| 6. Create a project and task | The capture mode cannot be changed later | [Picking a project and task](monitor-record.md#project-task) |
| 7. Upload configuration (optional) | Save the remote account | [Upload configurations](system.md#upload) |

## The console {#console}

The top bar has four pages:

| Page | What it does | Details |
|---|---|---|
| Live monitoring | Monitor views and poses, start / stop recording | [Live monitoring and recording](monitor-record.md) |
| Project | Playback, delete, export, upload, archive | [Projects, playback and export](projects-export.md) |
| Playback | Review recordings whose source files are still on the backpack | [Playback](projects-export.md#playback) |
| System | Device information, grippers, capture settings, uploads, network, updates | [System settings](system.md) |

Record with the gripper buttons (long-press right to start, left to stop); see [Gripper buttons, LEDs and voice](gripper.md).

## System composition {#system}

Devices plug into the backpack, which stores raw recordings; datasets are generated at export. Hover over or tap a block to see its data flow; the buttons switch [capture modes](system.md#capture-mode).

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
  "hint": "Hover over or tap a block to see its data flow.",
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
      "desc": "Reports opening angle, IMU and buttons over USB."
    },
    "tact": {
      "title": "Visuotactile ×2",
      "sub": "One per finger",
      "desc": "One per finger, 640×480 raw; XHE records the device-rectified 700×400 at 60Hz."
    },
    "wrist": {
      "title": "Wrist camera",
      "sub": "Wrist-view fisheye",
      "desc": "640×480 or 1920×1080; 1080p needs matching calibration (gripper firmware 1.3.1 or later)."
    },
    "tracker": {
      "title": "Tracker ×2",
      "sub": "Pico4 Ultra",
      "desc": "Mounted on top of each gripper; the headset tracks its 6-DoF pose. Required in every mode."
    },
    "headset": {
      "title": "Headset",
      "sub": "Pico4 Ultra Enterprise",
      "desc": "Runs XTac UMI XR and sends poses over a Type-C cable, plus images in headset modes."
    },
    "mcu": {
      "title": "Gripper data",
      "sub": "Opening · IMU · buttons",
      "desc": "Reads the opening and IMU; button gestures control recording."
    },
    "tcam": {
      "title": "Tactile capture",
      "sub": "XHE · 60Hz",
      "desc": "Saves raw frames; rectified at export in the project orientation (700 × 400 by default)."
    },
    "fcam": {
      "title": "Fisheye capture",
      "sub": "Raw frames · 30fps",
      "desc": "Saves raw fisheye frames; undistorted at export."
    },
    "xvr": {
      "title": "Built-in pose service",
      "sub": "Starts with the backpack",
      "desc": "Runs from boot; syncs clocks with the headset before recording."
    },
    "enc": {
      "title": "Hardware encoding",
      "sub": "H.264 · preview only",
      "desc": "Encodes once for every console preview; recording uses a separate path."
    },
    "rec": {
      "title": "Recording",
      "sub": "Buttons or console",
      "desc": "Checks readiness before recording; saves raw data and counts bad frames and tracking loss."
    },
    "console": {
      "title": "Browser console",
      "sub": "Tablet · phone · computer",
      "desc": "Live monitoring, Project, Playback and System settings."
    },
    "mcap": {
      "title": "MCAP raw recording",
      "sub": "One file per episode · NVMe",
      "desc": "One MCAP file per demonstration on the NVMe data disk, with all raw data and calibration."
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
      "desc": "Upload to ModelScope, S3, FTP / FTPS or NFS; local files are kept by default."
    }
  }
}
</script></div>

## What each frame records {#frame}

Each row of an exported LeRobot dataset is the **observation** from frame t-1 plus the **action** from frame t.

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
  "hint": "Hover over or tap a data item to see its source and storage.",
  "sep": ": ",
  "offNote": " (not recorded in the selected mode)",
  "dims": " {n} dimensions in total.",
  "obsNote": " The observation holds frame t-1.",
  "actNote": " The action holds frame t, one step ahead of the observation.",
  "keys": {
    "tactile": "One finger's visuotactile image, rectified at export to 700 × 400 (400 × 700 selectable), aligned to 30fps in the export.",
    "wrist": "Wrist fisheye view at the project resolution; rectified at export if enabled.",
    "headimg": "One headset eye. Stereo mode records both eyes; right-eye mode only the right.",
    "tcp": "Gripper tip pose (midpoint between the fingers) in the world frame: x, y, z (meters) plus 6-D rotation r1–r6. Recorded in all three modes.",
    "grip": "This gripper's opening: closed = 0, open = 1.",
    "headpose": "Headset pose in the world frame, same format as tcp.*; headset modes only."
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
      "desc": "Transformed to the left gripper tip as left_tcp.*, in both observation and action."
    },
    "rgrip": {
      "title": "Right gripper",
      "sub": "Tactile · wrist · encoder",
      "desc": "Provides two visuotactile images, the wrist fisheye view and the opening."
    },
    "rtrk": {
      "title": "Right tracker",
      "sub": "Via headset + backpack",
      "desc": "Transformed to the right gripper tip as right_tcp.*, in both observation and action."
    },
    "head": {
      "title": "Headset",
      "sub": "Stereo camera · head pose",
      "desc": "Provides headset images and the head pose head.*. Not recorded in Dual gripper mode."
    },
    "mp4": {
      "title": "MP4 video",
      "sub": "videos/ · one key each",
      "desc": "Each image stream is one video key, observation.images.<key>, encoded to MP4 under videos/."
    },
    "pq": {
      "title": "Parquet table",
      "sub": [
        "data/ · one row per frame",
        "state + action + index"
      ],
      "desc": "One row per frame: observation.state, action and index columns (timestamp, frame, episode), under data/."
    }
  }
}
</script></div>

- Each episode is one frame shorter than the raw recording.
- Poses `*_tcp.*` and `head.*` are 9-D; conventions in [Export formats](projects-export.md#lerobot).
- Dimensions and image streams:

| Capture mode | State / action | Images |
|---|---|---|
| Dual gripper | 20-D each | 6 streams |
| Dual gripper + stereo headset | 29-D each | 8 streams |
| Dual gripper + headset right eye | 29-D each | 7 streams (`head_right` only) |

## Known limitations {#faq}

- The headset resets the world frame at each record start; face the work area. See [Startup and frame alignment](../common/pico4.md#pico-frame).
- Playback excludes live preview and export. See [Playback](projects-export.md#playback).
- The backpack only joins 5GHz Wi-Fi.
- Some phones and Windows cannot open the `.local` device name; use the IP address.
- Project / task switching, calibration and upgrades are blocked during recording.

For problems see [Troubleshooting](troubleshooting.md); component versions are in [Versions and upgrades](versions.md).
