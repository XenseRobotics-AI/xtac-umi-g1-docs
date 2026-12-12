# 数据集

## LeRobotDataset 格式速览 {#61}

采集产出标准 **LeRobotDataset v3.0**。官方文档：[LeRobotDataset v3.0](https://huggingface.co/docs/lerobot/lerobot-dataset-v3)、[录制指南](https://huggingface.co/docs/lerobot/il_robots#record-a-dataset)、[lerobot 文档首页](https://huggingface.co/docs/lerobot)。

```python
from lerobot.datasets.lerobot_dataset import LeRobotDataset

ds = LeRobotDataset("<your_org>/<your_dataset>")
sample = ds[0]          # 单帧:观测 + 动作,均为 torch tensor
```

默认路径 `~/.cache/huggingface/lerobot/<repo_id>/`，可用 `--dataset.root <path>` 修改：

```text
<repo_id>/
├── data/     # parquet(观测/动作等表格数据)
├── videos/   # mp4(触觉 + 腕相机)
└── meta/     # json/jsonl:info · episodes · stats · tasks · hardware
```

- `meta/info`：`robot_type` 即录制时的 `--robot.type`，`collection_stack` 固定为 `"xense-taccap-lerobot"`。
- 观测与动作键：[每帧记录内容](recording.md#53)。
- `meta/hardware.json`：硬件清单，见 [`--robot.id` 与硬件清单](recording.md#robot-id)。`lerobot-edit-dataset` 删集、拆分、去特征、8 → 6 相机转换会保留它；**不支持合并（`merge`）**。

<span id="stats-std"></span>

!!! warning "0.0.8 之前录的数据集：图像的 `std` 统计量是 0"
    `meta/stats.json` 中图像和视频的 `std` 恒为 0。按 `std` 归一化前需重新计算统计量。

## 命名规范 {#naming}

- `repo_id`：小写、连字符或下划线、无空格与中文，建议 `<org>/<任务>_<变体>_<YYYYMMDD>`，如 `Xense/insert_plug_left_20260703`。
- 一个数据集只含一个任务 / 变体，不同任务或变体用不同 `repo_id`。
- 一个数据集只含一个任务/变体。
- `--dataset.single_task` 用英文短句，同一数据集内保持一致。

## 数据校验 {#62}

用 `lerobot-check-dataset` 检查：

```bash
lerobot-check-dataset --repo-id <your_org>/<your_dataset> \
    --root ~/.cache/huggingface/lerobot

# 只查某几集
lerobot-check-dataset --repo-id <your_org>/<your_dataset> --episode-index 0 2 4
```

| 参数 | 含义 |
|---|---|
| `repo-id` | 数据集仓库 id(`<org>/<name>`) |
| `root` | 本地根目录（默认 `~/.cache/huggingface/lerobot`） |
| `episode-index` | 只检查指定集（可多值，如 `0 2 4`） |

检查 `meta/` 完整性、parquet 行与索引连续性及 NaN、视频帧数是否与声明**完全相等**，并识别相机格式：双臂 6 相机（四路触觉 + 两路腕相机）或 8 相机（加头显双目）。其他组合显示 `not recognized` 告警，不影响其余检查。

最后一行为汇总：

```text
Summary: 0 error(s), 0 warning(s) | Camera format: 6-camera (no headset)
```

视频帧数不符时：

| 情况 | 结果 | 含义 |
|---|---|---|
| 比声明**少** | error（`... frames but episodes declare ... (N missing ...)`） | episode 引用了不存在的帧 |
| 比声明**多** | warning（`... more than the ... episodes declare -- unreferenced leftover frames`） | 多余帧（如删过集），不影响使用 |

### 双臂 8 相机 → 6 相机 {#8to6}

带[头显相机](recording.md#56)的双臂数据集可转为 6 相机格式（`bi_taccap_gripper`）：

```bash
lerobot-edit-dataset \
    --repo_id <your_org>/<dataset_8cam> \
    --new_repo_id <your_org>/<dataset_6cam> \
    --operation.type convert_8_to_6_cameras
```

删除头显图像与 `head.*` 维度，结果写到 `--new_repo_id`，**原数据集不变**。

!!! warning "确认 `--repo_id` 拼写"
    本地找不到时会从 Hub 下载（`--local_files_only` 无效）。可用 `--root` 指向本地目录。

## 回放与可视化 {#replay}

- 在线：上传 Hub 后用 [LeRobot Dataset Visualizer](https://huggingface.co/spaces/lerobot/visualize_dataset) 逐集查看。
- 3D 轨迹：[开录前预览](recording.md#preview)时加 `--display_data=true`，在 Rerun 中查看。
- 本地：用 `lerobot` 自带的可视化脚本。

## 上传 Hugging Face Hub 与备份 {#64}

上传前先运行 `lerobot-check-dataset`。重要数据集删除或迁移前备份整个 `<repo_id>/`。

!!! warning "先登录 Hub"
    执行 `hf auth login`（旧版可用 `huggingface-cli login`）或设置 `HF_TOKEN`，否则鉴权失败。

```bash
lerobot-push-dataset-to-hub \
    --repo-id <your_org>/<your_dataset> \
    --dataset-path ~/.cache/huggingface/lerobot/<your_org>/<your_dataset>
```

| 追加参数 | 用途 |
|---|---|
| `--upload-large-folder` | 大数据集 |
| `--private` | 私有仓库 |
| `--no-videos` | 不传视频 |

- 上传后地址为 `https://huggingface.co/datasets/<repo_id>`。
- 自动生成数据集卡片，并在数据集目录写入 `assets/`（约 12MB）一并上传。
- 两个参数均必填；路径错误报 `Cannot find dataset metadata in local directory`。

## 磁盘规划与估算 {#storage-planning}

- 体积主要取决于视频码率与时长。原始吞吐约 **280MB/s**，不能用于估算落盘量。
- 大批量采集前先录 2–3 条，按实测体积乘计划集数估算；采集中定期检查剩余空间：

```bash
du -sh ~/.cache/huggingface/lerobot/<your_org>/<your_dataset>
df -h ~/.cache/huggingface/lerobot          # 看目标盘剩余空间
```

## 清理与维护

确认已校验并备份后，先移到隔离目录，确认无误再删除：

```bash
mkdir -p /data/lerobot-trash
realpath ~/.cache/huggingface/lerobot/<your_org>/<old_dataset>
du -sh ~/.cache/huggingface/lerobot/<your_org>/<old_dataset>
mv -- ~/.cache/huggingface/lerobot/<your_org>/<old_dataset> /data/lerobot-trash/
```

!!! warning "移动前核对 `realpath` 输出"
    必须是单个数据集目录，不要递归删除缓存根目录。

## 采集台账 {#ledger}

每个数据集记一行。夹爪与触觉 SN 已在 `meta/hardware.json` 中，追踪器 SN 需手工填写。

| `repo_id` | 任务描述 | 工位号 `--robot.id` | 夹爪 / 追踪器 SN | 标定时间 | 软件版本 / commit | 世界系会话 | 完整性检查 | 集数 / 单集时长 | 备注 |
|---|---|---|---|---|---|---|---|---|---|
| `Xense/pick_object_20260703` | `Pick up the object` | `0`（数据集里记为 `bi_taccap_0`） | `TCGU01A24Z0001m` / `PC2310MLL...` | 2026-07-03 | 采集当时的 `xense-taccap-lerobot v0.1.0` 与 `xense.taccap <版本>` | XTac UMI XR 启动时间 / 操作者朝向 | `lerobot-check-dataset` 通过；异常 episode 列表 | 50 / 15s | 光照/场景/异常集 |
