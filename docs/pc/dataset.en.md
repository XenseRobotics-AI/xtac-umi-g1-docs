# Dataset

## The LeRobotDataset format at a glance {#61}

Collection produces a standard **LeRobotDataset v3.0**. Official docs: [LeRobotDataset v3.0](https://huggingface.co/docs/lerobot/lerobot-dataset-v3), the [recording guide](https://huggingface.co/docs/lerobot/il_robots#record-a-dataset), the [lerobot documentation home](https://huggingface.co/docs/lerobot).

```python
from lerobot.datasets.lerobot_dataset import LeRobotDataset

ds = LeRobotDataset("<your_org>/<your_dataset>")
sample = ds[0]          # one frame: observation + action, all torch tensors
```

Default path: `~/.cache/huggingface/lerobot/<repo_id>/`; change it with `--dataset.root <path>`:

```text
<repo_id>/
├── data/     # parquet (observations, actions and other tabular data)
├── videos/   # mp4 (tactile + wrist camera)
└── meta/     # json/jsonl: info · episodes · stats · tasks · hardware
```

- `meta/info`: `robot_type` is the recording's `--robot.type`; `collection_stack` is always `"xense-taccap-lerobot"`.
- Observation and action keys: [What each frame records](recording.md#53).
- `meta/hardware.json`: the hardware manifest, see [`--robot.id` and the hardware manifest](recording.md#robot-id). `lerobot-edit-dataset` keeps it when deleting or splitting episodes, removing features or converting 8 → 6 cameras; **`merge` is not supported**.

<span id="stats-std"></span>

!!! warning "Datasets recorded before 0.0.8: the image `std` statistic is 0"
    In `meta/stats.json`, image and video `std` is always 0. Recompute the statistics before normalizing by `std`.

## Naming {#naming}

- `repo_id`: lower case, hyphens or underscores, no spaces or non-ASCII; suggested form `<org>/<task>_<variant>_<YYYYMMDD>`, e.g. `Xense/insert_plug_left_20260703`.
- One dataset per task / variant; different tasks or variants get different `repo_id`s.
- One task/variant per dataset.
- Use a short English sentence for `--dataset.single_task`, identical within a dataset.

## Checking the data {#62}

Check with `lerobot-check-dataset`:

```bash
lerobot-check-dataset --repo-id <your_org>/<your_dataset> \
    --root ~/.cache/huggingface/lerobot

# only certain episodes
lerobot-check-dataset --repo-id <your_org>/<your_dataset> --episode-index 0 2 4
```

| Argument | Meaning |
|---|---|
| `repo-id` | Dataset repository id (`<org>/<name>`) |
| `root` | Local root directory (default `~/.cache/huggingface/lerobot`) |
| `episode-index` | Check only these episodes (accepts several, e.g. `0 2 4`) |

It checks `meta/` completeness, Parquet row/index continuity and NaNs, and that video frame counts **exactly** match the declared counts. It also identifies the camera format: bimanual 6 cameras (four tactile + two wrist) or 8 (plus both headset eyes). Other combinations show a `not recognized` warning; other checks are unaffected.

The last line is a summary:

```text
Summary: 0 error(s), 0 warning(s) | Camera format: 6-camera (no headset)
```

Video frame-count mismatches:

| Case | Result | Meaning |
|---|---|---|
| **Fewer** than declared | error (`... frames but episodes declare ... (N missing ...)`) | Episodes reference frames that do not exist |
| **More** than declared | warning (`... more than the ... episodes declare -- unreferenced leftover frames`) | Extra frames (e.g. after deleting episodes); data is usable |

### Bimanual 8 cameras → 6 cameras {#8to6}

A bimanual dataset with the [head camera](recording.md#56) can be converted to 6-camera format (`bi_taccap_gripper`):

```bash
lerobot-edit-dataset \
    --repo_id <your_org>/<dataset_8cam> \
    --new_repo_id <your_org>/<dataset_6cam> \
    --operation.type convert_8_to_6_cameras
```

Headset images and `head.*` dimensions are removed; the result goes to `--new_repo_id` and **the source dataset is unchanged**.

!!! warning "Check the `--repo_id` spelling"
    If not found locally, the dataset is downloaded from the Hub (`--local_files_only` has no effect). Use `--root` to point at the local folder.

## Replay and visualization {#replay}

- Online: after uploading, browse episodes in the [LeRobot Dataset Visualizer](https://huggingface.co/spaces/lerobot/visualize_dataset).
- 3D trajectory: add `--display_data=true` during the [pre-recording preview](recording.md#preview) and view it in Rerun.
- Local: the visualization script bundled with `lerobot`.

## Pushing to the Hugging Face Hub and backup {#64}

Run `lerobot-check-dataset` first. Back up the whole `<repo_id>/` before deleting or moving an important dataset.

!!! warning "Log in to the Hub first"
    Run `hf auth login` (older versions: `huggingface-cli login`) or set `HF_TOKEN`; otherwise authentication fails.

```bash
lerobot-push-dataset-to-hub \
    --repo-id <your_org>/<your_dataset> \
    --dataset-path ~/.cache/huggingface/lerobot/<your_org>/<your_dataset>
```

| Extra flag | Use |
|---|---|
| `--upload-large-folder` | Large dataset |
| `--private` | Private repository |
| `--no-videos` | Without video |

- The uploaded dataset is at `https://huggingface.co/datasets/<repo_id>`.
- A dataset card is generated, and `assets/` (about 12MB) is written to the dataset folder and uploaded.
- Both arguments are required; a wrong path fails with `Cannot find dataset metadata in local directory`.

## Planning and estimating disk usage {#storage-planning}

- Size depends mainly on video bitrate and duration. Raw throughput is about **280MB/s** and cannot be used to estimate disk usage.
- Before a large run, record 2–3 episodes and multiply the measured size by the planned count; check free space regularly during collection:

```bash
du -sh ~/.cache/huggingface/lerobot/<your_org>/<your_dataset>
df -h ~/.cache/huggingface/lerobot          # free space on the target disk
```

## Cleanup and maintenance

Once the dataset is checked and backed up, move it to a quarantine directory first and delete it after confirming:

```bash
mkdir -p /data/lerobot-trash
realpath ~/.cache/huggingface/lerobot/<your_org>/<old_dataset>
du -sh ~/.cache/huggingface/lerobot/<your_org>/<old_dataset>
mv -- ~/.cache/huggingface/lerobot/<your_org>/<old_dataset> /data/lerobot-trash/
```

!!! warning "Check the `realpath` output before moving"
    It must be a single dataset directory; never delete the cache root recursively.

## Collection record {#ledger}

Log one row per dataset. Gripper and tactile SNs are already in `meta/hardware.json`; enter the tracker SN by hand.

| `repo_id` | Task description | Station number `--robot.id` | Gripper / tracker SN | Calibration date | Software version / commit | World-frame session | Integrity check | Episodes / episode length | Notes |
|---|---|---|---|---|---|---|---|---|---|
| `Xense/pick_object_20260703` | `Pick up the object` | `0` (stored in the dataset as `bi_taccap_0`) | `TCGU01A24Z0001m` / `PC2310MLL...` | 2026-07-03 | The `xense-taccap-lerobot v0.1.0` and `xense.taccap <version>` in use at the time | When XTac UMI XR was started / which way the operator faced | `lerobot-check-dataset` passed; list of anomalous episodes | 50 / 15s | Lighting / scene / anomalous episodes |
