# 一页速通

开始前确认：

- 硬件已接好 → [夹爪连接](../common/gripper.md#install)
- 已进入采集环境（`mamba activate xense-taccap` 或 Docker 容器） → [安装](install.md)
- 主机已完成首次配置（否则夹爪连不上） → [主机配置 · 首次使用必做](host-setup.md#first-use)
- 每只主夹爪已标定 → [夹爪标定](calibration.md#41)
- 仓库、SDK 与夹爪固件均为最新版本 → [必须升级到最新版本](versions.md#required)

## 1. 上电与连接 {#power-on}

1. 插上夹爪 USB。
2. 头显用有线连接电脑，**关闭电脑 WiFi**（见[网络连接](../common/pico4.md#pico-network)）。
3. 打开头显，短按追踪器电源键至蓝灯亮起。
4. 启动 XenseVR PC Service：`/opt/apps/roboticsservice/runService.sh`
5. **与机器人朝向一致**打开 XTac UMI XR，连接方式选「USB网络」→「连接」，网络状态显示「连接成功」。

<div class="tc-pair" markdown>

<figure class="tc-shot" markdown>
![夹爪经 USB 连接到电脑](../assets/hardware/master-connection.webp)
<figcaption>夹爪经 USB Type-C 连接电脑</figcaption>
</figure>

<figure class="tc-shot" markdown>
![XTac UMI XR 控制台：连接方式选 USB网络，连接成功](../assets/pico4/xr-console-usb.webp)
<figcaption>XTac UMI XR 网络状态变为「连接成功」</figcaption>
</figure>

</div>

!!! warning "采集期间不要重启 XR"
    世界原点会重置，同一数据集内的位姿将无法对齐。

下电时先停止录制并等当前 episode 存盘，再按相反顺序关闭（拔线顺序见[供电与连接要求](../common/gripper.md#power)）。

## 2. 自检 {#self-check}

```bash
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.side.name, g.role.name, repr(g.firmware_sn))"
```

每只夹爪一行且序列号非空。异常见[故障排查](troubleshooting.md)。

## 3. 预览检查

启动前把追踪器置于头显视野内。

=== "② 带腕部位姿"

    ```bash
    lerobot-teleoperate \
        --robot.type=bi_taccap_gripper \
        --robot.id=0 \
        --fps=30 \
        --display_data=true
    ```

    ![Rerun 实时预览：四路视触觉、左右腕部相机与状态、动作曲线](../assets/dataset/rerun-bi-taccap-gripper.webp)

=== "③ 完全体"

    ```bash
    lerobot-teleoperate \
        --robot.type=xtac_umi_g1 \
        --robot.id=0 \
        --fps=30 \
        --display_data=true
    ```

    ![Rerun 实时预览：四路视触觉、头显双目、左右腕部相机与动作曲线](../assets/dataset/rerun-xtac-umi-g1.webp)

开合夹爪，确认画面、触觉和位姿都在更新，按 Ctrl+C 退出。

- ① 只有夹爪（不需要 PC Service）：在 ② 的命令里加 `--robot.enable_tracker=false`。
- 单夹爪：`--robot.type=taccap_gripper`；两只都接着时加 `--robot.side=left` 或 `right`。
- `--robot.id` 必填，填工位号（`0`、`1`…）。

检查表见[开录前预览](recording.md#preview)。

## 4. 正式录制

参数**与预览保持一致**；③ 完全体把类型换成 `xtac_umi_g1`。

```bash
lerobot-record \
    --robot.type=bi_taccap_gripper \
    --robot.id=0 \
    --dataset.repo_id=<你的org>/<数据集名> \
    --dataset.single_task='Pick up the object' \
    --dataset.num_episodes=1 \
    --dataset.fps=30 \
    --dataset.episode_time_s=120 \
    --dataset.reset_time_s=60 \
    --dataset.push_to_hub=false
```

② 记录 6 路画面、开合度和夹爪位姿；③ 再加头显双目与头部位姿：

<figure class="tc-shot tc-shot--narrow" markdown>
![八路画面与数据键的对应](../assets/dataset/sensor-key-map.webp)
<figcaption>八路画面及其在数据集里的键名</figcaption>
</figure>

全部参数见[录制参数](recording.md#params)。

## 5. 检查与上传

```bash
# 检查数据集完整性
lerobot-check-dataset --repo-id <你的org>/<数据集名>

# 需要时上传到 Hugging Face Hub
lerobot-push-dataset-to-hub \
    --repo-id <你的org>/<数据集名> \
    --dataset-path ~/.cache/huggingface/lerobot/<你的org>/<数据集名> \
    --upload-large-folder
```

数据集结构见[数据集](dataset.md)。
