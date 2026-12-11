# 版本与升级

完整变更见 [CHANGELOG](https://github.com/XenseRobotics-AI/xense-taccap-lerobot/blob/main/CHANGELOG.md)。

## 必须升级到最新版本 {#required}

!!! warning "采集前必须升级到下表版本"
    `gripper.pos` 归一化依赖[命令集 V2.1](#v21) 以上固件、SDK 0.5.2 镜像（修复了[已知缺陷](#ota-when)）和行程标定。主夹爪缺标定或固件过低会被拒绝连接；其它不配套组合照常录制，但数据有误。

| 组件 | 最低要求 | 怎么查 |
|---|---|---|
| `xense-taccap-lerobot` | `0.5.1+xtac.0.1.6` | `pip show lerobot` |
| `xense.taccap` SDK | **0.5.2** | `python -c "import xense.taccap as t; print(t.__version__)"` |
| 夹爪固件 | 主、从夹爪 **≥ 1.3.3**（随 SDK 0.5.2 附带） | [`calibrate.py`](calibration.md#41) 或[直接读取](#check-versions) |
| 每台 leader 的编码器标定 | 零点 + 行程上限已写入 flash | [夹爪标定](calibration.md#41) |
| Pico OS（头显系统） | **≥ 5.15.8** | 头显 设置 → 通用 → 关于；见 [Pico4 头显与追踪器](../common/pico4.md) |
| XTac UMI XR（头显应用） | **≥ 0.4.6** | 头显应用库；见[安装 XTac UMI XR](../common/pico4.md#pico-app) |
| XenseVR PC Service | ≥ v0.2.0，装机用 v0.2.1 | `dpkg -s xensevr-pc-service` 的 `Version` |

按以下顺序升级，步骤见[仓库与子模块更新](#repo-update)、[固件 OTA](#ota)、[夹爪标定](calibration.md#41)：

```mermaid
flowchart LR
    A[拉仓库 + 子模块] --> B[重新编译 xense.taccap] --> C[刷固件 OTA] --> D[每台 leader 标定]
```

- 已采数据无需重采；与新数据混用前确认两批 `gripper.pos` 刻度一致。
- 升级后重做环境验证、设备自检，并录一条短 episode 校验。

## 版本兼容基线

主机硬件见[采集主机配置要求](install.md#host-spec)。

| 组件 | 支持范围 / 约束 | 已验证基线 |
|---|---|---|
| 操作系统 / 架构 | Ubuntu 22.04 / 24.04，amd64 | 22.04.5 / 24.04.4，x86_64 |
| Linux 内核 | 不构成约束 | 6.8 / 6.14 / 7.0 |
| NVIDIA 驱动 | ≥ 570.144 | 570.144 / 580.126.09 / 595.71.05 |
| Python | ≥ 3.12 | 3.12.13 |
| PyTorch | `torch>=2.2.1,<2.11.0`;`torchvision>=0.21.0,<0.26.0` | 2.10.0 / 0.25.0 |
| `torchcodec` | `>=0.2.1,<0.11.0`，自动对齐 torch | 0.10.0 |
| PyAV | `av>=15.0.0,<16.0.0` | 15.1.0 |
| `rerun-sdk` | `>=0.24.0,<0.27.0` | 0.26.2 |
| `opencv-python` | `==4.12.0.88` | 4.12.0.88 |
| NumPy | `>=1.26.4` | 2.2.6 |
| `xense-taccap-lerobot` | 基于 lerobot 0.5.1，版本号 `0.5.1+xtac.0.1.6` | `v0.1.6` |
| `xense.taccap` SDK | 子模块 `third_party/taccap-gripper` | 0.5.2（tag `v0.5.2`） |
| 夹爪固件 | 主、从夹爪 ≥ 1.3.3 | 1.3.3，命令集 V2.12，随 SDK 0.5.2 提供，以 `firmware/manifest.json` 为准 |
| `xensesdk` | 由安装脚本提供 | 2.1.2 |
| XenseVR PC Service(`.deb`) | ≥ v0.2.0（转发[头显相机](recording.md#56)帧） | v0.2.1 |
| `xensevr_pc_service_sdk` | 在主仓库内，链接 `.deb` 的 C SDK | 0.2.1 |

`.deb`（`/opt/apps/roboticsservice/SDK`）是 Pico4 C SDK 的唯一来源，`--install` 不更新它。

## 三套编号：V2.1 是命令集，不是固件版本 {#v21}

| 编号 | 当前值 | 是什么 |
|---|---|---|
| 帧格式 | `V1.8` | 帧的字节格式 |
| **命令集** | **`V2.12`**（固件 1.3.3）；行程标定最低要求为 `V2.1` | 固件实现的命令；行程标定的 `EncoderMaxCal` 由 V2.1 引入 |
| 固件构建号 | leader ≥ 1.2.0 / follower ≥ 1.1.0 | 支持 V2.1 的最低版本 |

## 如何查版本 {#check-versions}

固件版本需用 `GetVersion` 读取：

```bash
python - <<'EOF'
import xense.taccap as t
from xense.taccap import scan_grippers, LeaderGripper, Cmd
print("xense.taccap", t.__version__, "(需要 >= 0.5.2)")
for ep in scan_grippers():
    g = LeaderGripper(mcu_device=ep.mcu_device)   # 只读版本,主从夹爪通用
    ack = g.transport.send_cmd(Cmd.GetVersion, b"", 500)
    print(f"  {ep.firmware_sn}  {ep.side.name:5}  fw={ack.data[0]}.{ack.data[1]}.{ack.data[2]}")
EOF
```

刷固件前的输出示例（刷完应为 1.3.3）：

```text
xense.taccap 0.5.2 (需要 >= 0.5.2)
  TCGU01A28Z0023m  Left   fw=1.2.5
  TCGU01A28Z0024m  Right  fw=1.2.5
```

主从夹爪都用 `LeaderGripper` 打开（`FollowerGripper` 会拒绝固件低于 1.2.5 的从夹爪），未标定也能读取。

其余组件：

```bash
python - <<'EOF'
import importlib.metadata as M
for p in ("lerobot", "taccap-gripper", "xensesdk", "torch", "torchvision",
          "torchcodec", "av", "rerun-sdk", "opencv-python", "numpy"):
    try:
        print(f"{p:16} {M.version(p)}")
    except M.PackageNotFoundError:
        print(f"{p:16} 未安装")
EOF
nvidia-smi --query-gpu=driver_version,name --format=csv,noheader      # 需 >= 570.144
dpkg -s xensevr-pc-service 2>/dev/null | grep -E '^(Package|Version|Architecture):'
python -c "import xensevr_pc_service_sdk as xrt; print('pico camera API:', hasattr(xrt, 'has_pico_camera_frame'))"
```

夹爪 SN 与角色见[自检](quickstart.md#self-check)。

## 更新要点 {#whats-new}

每次更新版本后**必须重跑 `./setup_env.sh --install`**，见[仓库与子模块更新](#repo-update)。

### SDK 0.5.2 / 固件 1.3.3（2026-12-04） {#whats-new-sdk052}

数采仓库仍为 0.1.6，需手动把 SDK 子模块升到 v0.5.2 并刷固件，见[仓库与子模块更新](#repo-update)；修复 1125Hz IMU 丢样。

### 0.1.6 {#whats-new-016}

2026-11-25 发布，配套 `lerobot-xense` 0.5.1。

- 夹爪 SDK 升到 **0.5.1**，附带固件 **1.3.1**，请[刷固件](#ota)。腕部相机 640×480 与 1920×1080 分别存储鱼眼内参。SDK 变化见 [SDK · 从旧版本迁移](../sdk/index.md#migrate)。
- **视触觉画面方向修正**：PC 版视触觉图原先与背包版左右镜像，现已一致。新旧录制不要混入同一数据集；旧数据左右翻转一次即与新版一致。
- 支持录制从夹爪（`--robot.role=follower`），只读，不使能电机。
- 支持 1920×1080 腕部相机：`--robot.wrist_camera_width=1920 --robot.wrist_camera_height=1080`。
- 识别新型号视触觉模组（如 `GSPS01A29Z0023m`）和序列号末位为大写 `S` 的腕部相机。
- SDK 0.4.6 起丢弃从夹爪固件 1.2.17 重发的重复帧，推送模式下状态帧恢复 100Hz。

### 0.1.5 {#whats-new-015}

- 合并数据集（`lerobot-edit-dataset` 的 merge / `aggregate_datasets`）不再把定长列（`action`、`observation.state`）写成变长列；此前合并的数据集重新合并即可修复。

### 0.1.4 {#whats-new-014}

- 夹爪 SDK 升到 0.4.5，附带固件主夹爪 **1.2.7** / 从夹爪 **1.2.17**，请[刷固件](#ota)。
- 设备时间戳改为 1MHz 时基：先升级到数采 0.1.4 再刷固件；数据格式不变。

### 0.1.3 {#whats-new-013}

!!! warning "头显的数据集字段改名，与旧数据不兼容"
    `left_head` / `right_head` 改为 `head_left` / `head_right`（`videos/` 下目录同步改名），`head_camera.*` 改为 `head.*`，与背包版导出一致。下游代码需改用新名字。

- 夹爪 SDK 升到 0.4.4，新增视触觉与全链路检查示例，见 [SDK 示例](../sdk/index.md#tactile)。
- Docker 镜像内附第三方许可证声明（0.1.2 起）。

### 0.1.1 {#whats-new-011}

- 夹爪 SDK 升到 0.4.3。
- 从夹爪力位控制（`ForcePositionController`）跟随连续目标更平顺，跟踪延迟增加约 10–15ms。

### 0.1.0 {#whats-new-010}

- **是否录头显由 `--robot.type` 决定**：`xtac_umi_g1` 含头显双目与头部位姿，`bi_taccap_gripper` 不录头显，见[录制](recording.md#52)。
- 夹爪 SDK 升到 0.4.1。
- `meta/info.json` 新增 `collection_stack`，见[数据集](dataset.md#61)。
- `lerobot-check-dataset` 严格校验视频帧数：少帧报错、多帧告警。
- Docker 镜像支持语音播报。
- 仓库、子模块与镜像地址迁到 `XenseRobotics-AI` 组织。

## 仓库与子模块更新 {#repo-update}

数采仓库 v0.1.6 的子模块固定在 SDK v0.5.1，需再手动升到 v0.5.2：

```bash
# 1. 更新数采仓库
git fetch --tags --force
git checkout v0.1.6
git submodule update --init --recursive --progress
./setup_env.sh --install     # 对齐依赖并重编 xense.taccap

# 2. 把 SDK 子模块升到 v0.5.2
git -C third_party/taccap-gripper fetch --tags
git -C third_party/taccap-gripper checkout v0.5.2
./setup_env.sh --install     # 重编 xense.taccap
python -c "import xense.taccap as t; print(t.__version__)"   # 应为 0.5.2
```

之后每次执行 `git submodule update`，子模块都会回到 v0.5.1，需重做第 2 步。

!!! warning "拉完子模块必须重新编译 `xense.taccap`"
    否则 `import xense.taccap` 会报 `AttributeError: module 'xense.taccap._taccap_native' has no attribute 'GripperAutoCalConfig'` 一类错误。可重跑 `./setup_env.sh --install`，或只重建 SDK（无需 sudo）：

    ```bash
    cd ~/xense-taccap-lerobot
    LIBRARY_PATH="${CONDA_PREFIX}/lib" \
      uv pip install -e third_party/taccap-gripper --no-deps --no-build-isolation
    python -c "import xense.taccap as t; print(t.__version__)"
    ```

<span id="submodule-ssh"></span>

!!! warning "子模块地址是 SSH 形式"
    没有 GitHub SSH key 的机器先[改走 HTTPS](install.md#22)。**不要执行 `git submodule sync`**，它会切回 SSH。[Docker 路径](install.md#docker)不受影响。

## 固件 OTA 升级 {#ota}

### 我需要刷吗 {#ota-when}

满足任一条即需刷写：

- [`calibrate.py`](calibration.md#41) 报 `needs command set >= V2.1` 退出；
- 主夹爪连不上，报错提示先做 OTA；
- 固件低于 1.3.3（见[从夹爪固件版本表](../follower/firmware.md#check-version)）。

### 怎么刷

!!! warning "先升级 SDK，再刷固件"
    - 先把子模块升到 SDK 0.5.2，再用它刷写到 1.3.3。
    - 镜像版本以 `firmware/manifest.json` 的 `version` 为准，不要从 SDK 版本号推断。

镜像位于 `third_party/taccap-gripper/firmware/`：

```bash
python -c "import json;m=json.load(open('third_party/taccap-gripper/firmware/manifest.json'));[print(i['file'],i['version']) for i in m['images'].values()]"
```

| 镜像 | 适用角色 |
|---|---|
| `tc-gu-01-master-1.3.3.bin` | 主夹爪（SN 末位 `m`） |
| `tc-gu-01-slave-1.3.3.bin` | 从夹爪（SN 末位 `s`） |

按角色而非左右手选择镜像；一套设备的两只通常都是主夹爪。

```bash
# 1. 确认每只夹爪的角色
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.firmware_sn, '->', 'master' if g.firmware_sn.endswith('m') else 'slave')"

# 2. 刷写:插着的每只夹爪各刷自己角色的镜像
python third_party/taccap-gripper/python/examples/ota_update.py --all

# 3. 断电重插后,按"如何查版本"的脚本读回实际刷上的版本
```

- 第 3 步用[如何查版本](#check-versions)的脚本确认固件为 1.3.3。
- 升级保留电机参数和夹爪配置；使用 1920×1080 前须完成对应鱼眼标定。
- 最后[检查开合标定](calibration.md#41)，缺失则补做。
- 写入约 1 秒，重启约 1–3 秒；传输失败不会刷坏。

其它用法：

- 只插一只夹爪时只写角色：`ota_update.py master` / `ota_update.py slave`。
- 同角色多只中刷一只，加左右：`ota_update.py master left` / `ota_update.py slave right`；也可写镜像文件名加左右或 SN：`ota_update.py tc-gu-01-master-1.3.3.bin left`。

!!! danger "刷错角色会导致夹爪无法启动，需返厂恢复"
    `ota_update.py` 遇到角色不符会拒绝，不要加 `--force` 强制。升级期间不要断电或拔线。

!!! danger "刷完必须断电重插一次"
    否则可能丢状态帧。等夹爪重启完成后：

    - 主夹爪：拔插 USB 线。
    - 从夹爪：拔下 24V 电源线，约 2 秒后插回，USB 线不用拔。
