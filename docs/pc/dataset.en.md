# Dataset

## The LeRobotDataset format at a glance {#61}

Collection produces a standard **LeRobotDataset v3.0** with native Hub streaming. Official docs: [LeRobotDataset v3.0](https://huggingface.co/docs/lerobot/lerobot-dataset-v3), the [recording guide](https://huggingface.co/docs/lerobot/il_robots#record-a-dataset), the [lerobot documentation home](https://huggingface.co/docs/lerobot).

```python
from lerobot.datasets.lerobot_dataset import LeRobotDataset

ds = LeRobotDataset("<your_org>/<your_dataset>")
sample = ds[0]          # one frame: observation + action, all torch tensors
```

The default location is `~/.cache/huggingface/lerobot/<repo_id>/`; use `--dataset.root <path>` to write elsewhere:

```text
<repo_id>/
├── data/     # parquet (observations, actions and other tabular data)
├── videos/   # mp4 (tactile + wrist camera)
└── meta/     # json/jsonl: info · episodes · stats · tasks · hardware
```

- Key `meta/info` fields: `fps`, `features`, `total_episodes`, `total_frames`, `robot_type`, `data_path`, `video_path`. `robot_type` is the recording's `--robot.type`; the following `collection_stack` is always `"xense-taccap-lerobot"`, marking data recorded by this program.
- Temporal queries: `delta_timestamps = {"observation.image": [-1, -0.5, -0.2, 0]}` returns the current frame plus those 1s, 0.5s and 0.2s earlier.
- Per-frame observation and action keys: [What each frame records](recording.md#53).
- `meta/hardware.json` is a separate hardware manifest (upstream `info` is unchanged), see [`--robot.id` and the hardware manifest](recording.md#robot-id). `lerobot-edit-dataset` keeps it when deleting or splitting episodes, removing features, or converting 8 → 6 cameras; **`merge` is refused with an error**, because one manifest cannot describe every episode's sensors after a merge.

<span id="stats-std"></span>

!!! warning "Datasets recorded before 0.0.8: the image `std` statistic is 0"
    In `meta/stats.json`, `std` for image and video features is always 0 (other statistics are correct). Recompute the statistics before normalizing images by `std`.

## Naming {#naming}

- `repo_id` has the form `<org>/<name>`: lower case, hyphens or underscores, no spaces or non-ASCII characters; teams use `<org>/<task>_<variant>_<YYYYMMDD>`, e.g. `Xense/insert_plug_left_20260703`.
- One task/variant per dataset; use a separate `repo_id` for each.
- Use a clear English sentence for `--dataset.single_task`, identical within a dataset (written into `meta/tasks`).

## Checking the data {#62}

`lerobot-check-dataset` is installed with the collection program (Mamba and Docker):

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

What it checks:

- `meta/` is complete and the episode count agrees.
- Parquet row counts and indices are contiguous, with no NaNs.
- Videos exist and frame counts **exactly** match the declared counts.
- **Camera format**: a bimanual dataset is classified as 6 cameras (four tactile plus two wrist) or 8 (plus both headset eyes); the two have different training input dimensions. Other combinations (single gripper, no wrist camera, one eye) show `not recognized` with a warning; other checks are unaffected.

The last line is a summary:

```text
Summary: 0 error(s), 0 warning(s) | Camera format: 6-camera (no headset)
```

Video frame-count mismatches:

| Case | Result | Meaning |
|---|---|---|
| **Fewer** than declared | error (`... frames but episodes declare ... (N missing ...)`) | Episodes reference missing frames; decoding runs past the end of the stream |
| **More** than declared | warning (`... more than the ... episodes declare -- unreferenced leftover frames`) | Unreferenced frames (e.g. after deleting episodes); data is usable |

### Bimanual 8 cameras → 6 cameras {#8to6}

A bimanual dataset recorded with the [head camera](recording.md#56) is in 8-camera format. Convert it to 6-camera format; the recorded type becomes `bi_taccap_gripper`:

```bash
lerobot-edit-dataset \
    --repo_id <your_org>/<dataset_8cam> \
    --new_repo_id <your_org>/<dataset_6cam> \
    --operation.type convert_8_to_6_cameras
```

This removes both headset eye image keys and the `head.*` dimensions from `action` / `observation.state`; **the source dataset is unchanged** and the result goes to `--new_repo_id`. A source that is already 6-camera or has unexpected camera keys is refused with an error.

!!! warning "Check the `--repo_id` spelling"
    If the dataset is not found locally, it is downloaded from the Hugging Face Hub; `--local_files_only` has no effect. Use `--root` to point directly at the local folder.

## Replay and visualization {#replay}

- Online: after uploading, browse episodes in the [LeRobot Dataset Visualizer](https://huggingface.co/spaces/lerobot/visualize_dataset).
- 3D trajectory: add `--display_data=true` during the [pre-recording preview](recording.md#preview) and view it in Rerun.
- Local, frame by frame: open the parquet + mp4 with the visualization script bundled with `lerobot`.

## Pushing to the Hugging Face Hub and backup {#64}

Uploading doubles as off-site backup and delivery. Run `lerobot-check-dataset` first. Back up the whole `<repo_id>/` before deleting or moving an important dataset.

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
- A dataset card (README) is generated, and `assets/` (three card images, about 12MB) is written to the dataset folder and uploaded, even with `--no-videos`.
- `--repo-id` and `--dataset-path` are both required. `--dataset-path` is local only; a wrong path fails with `Cannot find dataset metadata in local directory`.

## Planning and estimating disk usage {#storage-planning}

- Raw bimanual video throughput is about **280MB/s**; this is not the encoded write rate and cannot be used for estimates.
- Per episode ≈ average bitrate of each video stream × duration + Parquet and metadata, depending on camera count, resolution, scene content, `fps`, encoder, bitrate and `episode_time_s`.
- Before a large run, record 2–3 representative episodes and multiply the measured size by the planned count; check free space with `df -h` during collection:

```bash
du -sh ~/.cache/huggingface/lerobot/<your_org>/<your_dataset>
df -h ~/.cache/huggingface/lerobot          # free space on the target disk
```

## Cleanup and maintenance

Before deleting, confirm the dataset passed `lerobot-check-dataset` and is backed up or uploaded. Move it to a quarantine directory first, then delete it in the file manager once confirmed:

```bash
mkdir -p /data/lerobot-trash
realpath ~/.cache/huggingface/lerobot/<your_org>/<old_dataset>
du -sh ~/.cache/huggingface/lerobot/<your_org>/<old_dataset>
mv -- ~/.cache/huggingface/lerobot/<your_org>/<old_dataset> /data/lerobot-trash/
```

!!! warning "Check the `realpath` output before moving"
    It must be the intended single dataset directory. Never delete the cache root recursively.

## Collection record {#ledger}

Log one row per dataset. Gripper and tactile SNs are already in `meta/hardware.json`; the record is for offline lookup only, and the dataset wins on conflict. Enter the tracker SN by hand.

| `repo_id` | Task description | Station number `--robot.id` | Gripper / tracker SN | Calibration date | Software version / commit | World-frame session | Integrity check | Episodes / episode length | Notes |
|---|---|---|---|---|---|---|---|---|---|
| `Xense/pick_object_20260703` | `Pick up the object` | `0` (stored in the dataset as `bi_taccap_0`) | `TCGU01A24Z0001m` / `PC2310MLL...` | 2026-07-03 | The `xense-taccap-lerobot v0.1.0` and `xense.taccap <version>` in use at the time | When XTac UMI XR was started / which way the operator faced | `lerobot-check-dataset` passed; list of anomalous episodes | 50 / 15s | Lighting / scene / anomalous episodes |
