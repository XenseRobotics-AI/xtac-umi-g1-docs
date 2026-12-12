# 安装

安装 `xense-taccap-lerobot` 与三个硬件 SDK，再完成[主机配置](host-setup.md)。已验证 Ubuntu 22.04.5 / 24.04.4 LTS（amd64）、Python `3.12.13`（要求 ≥ 3.12），版本见[版本与升级](versions.md)。

## 采集主机配置要求 {#host-spec}

配置不足时静默丢帧（30fps 下每帧 33.3ms）。

| | **最低要求** | **推荐配置** |
|---|---|---|
| CPU | Intel **12 代 i7** 及以上（或同级 AMD） | Intel **Core Ultra 9 275HX**（24 核）或同级 |
| 内存 | **8GB** | **32GB** |
| GPU | NVIDIA **RTX 3060 / 8GB 显存**及以上 | NVIDIA **RTX 5060 Laptop / 8GB 显存**及以上 |
| 显卡驱动 | **≥ 570.144** | 同左 |
| 硬盘 | 512GB SSD | **1TB NVMe SSD** |
| USB | **单夹爪**（3 路相机）同一条 USB 2.0 总线即可 | **双夹爪**（6 路相机）分挂**两条 USB 2.0 总线**（两个独立主控制器） |
| 系统 | Ubuntu 22.04 / 24.04 LTS，**amd64** | Ubuntu 24.04 LTS |

- **GPU**：无 NVIDIA 显卡见[没有 NVIDIA GPU 怎么录](recording.md#no-gpu)。查驱动：`nvidia-smi --query-gpu=driver_version,name --format=csv,noheader`。
- **内存**：开 `--display_data` 或边采边处理时用 32GB。
- **硬盘**：不要录到机械硬盘或 USB 移动硬盘，见[磁盘规划](dataset.md#storage-planning)。
- **USB**：见 [USB 带宽预算](host-setup.md#usb-budget)。

## 选择安装方式 {#choose}

两种方式均需外网；后续各页命令按 Mamba 书写。

| | **Mamba 源码安装**（默认） | **Docker 交付镜像** |
|---|---|---|
| 内容 | 源码仓库，自建环境 | 现成镜像 + 安装脚本 |
| 耗时 | 较长（现编译 SDK） | 取决于拉取镜像（约 21GB）的网速 |
| NVIDIA GPU | 非必需，没有时只能[降级录制](recording.md#no-gpu) | **必需**，驱动 ≥ 570.144 |
| 环境隔离 | 主机的 Mamba 环境 | 容器内，不影响主机 |
| 改代码 | 方便 | 不方便 |
| 离线 / 代理 | — | 离线用 `.tar` 交付包；代理用 `XENSE_PROXY_URL` |

=== "Mamba 源码安装"

    ### 系统依赖包 {#apt}

    ```bash
    sudo apt install -y build-essential cmake pkg-config git curl
    sudo apt install -y libusb-dev    # libusb 不够新,相机就是连不上,见下面这条
    sudo apt install -y v4l-utils     # 采集用不到,但排查相机全靠它
    ```

    `v4l2-ctl --list-formats-ext` 用于排查[相机打不开](troubleshooting.md#usb-bandwidth)。

    !!! warning "`libusb-dev` 必须安装，并随内核更新"
        否则相机在 `connect()` 失败，报错不提 libusb。内核升级后执行并重启：

        ```bash
        sudo apt update && sudo apt install -y --only-upgrade libusb-dev libusb-1.0-0
        ```

    ### 安装 Miniforge

    ```bash
    curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
    bash Miniforge3-$(uname)-$(uname -m).sh
    ```

    ### 克隆仓库与子模块 {#22}

    !!! warning "没有 GitHub SSH key 的机器，克隆前先执行"


        ```bash
        git config --global url."https://github.com/".insteadOf "git@github.com:"
        ```

    ```bash
    git clone \
      --branch v0.1.6 \
      --recurse-submodules \
      https://github.com/XenseRobotics-AI/xense-taccap-lerobot.git
    cd xense-taccap-lerobot
    ```

    漏了子模块：`git submodule update --init --recursive --progress`。v0.1.6 的子模块为 SDK v0.5.1，安装后按[仓库与子模块更新](versions.md#repo-update)升到 v0.5.2。

    | 包 | 来源 |
    |---|---|
    | `xense.taccap`（触觉夹爪 SDK） | 唯一的子模块 [`third_party/taccap-gripper`](https://github.com/XenseRobotics-AI/taccap-gripper) |
    | `xensesdk`（视触觉传感器 SDK） | `setup_env.sh --install` 自动安装 |
    | `xensevr_pc_service_sdk`（Pico4） | Python 绑定在主仓库；C SDK（`PXREARobotSDK.h` + `libPXREARobotSDK.so`）来自 [XenseVR PC Service `.deb`](#24)，只随 `.deb` 更新 |

    ### 创建并激活环境

    自定义环境名追加在 `--mamba` 后：

    ```bash
    ./setup_env.sh --mamba
    mamba activate xense-taccap
    ```

    ### 一键安装 {#24}

    ```bash
    ./setup_env.sh --install
    ```

    安装全部依赖并编译 SDK。XenseVR PC Service 从 [v0.2.1 release](https://github.com/XenseRobotics-AI/xensevr-pc-service/releases/tag/v0.2.1) 下载（约 110MB）并装到 `/opt/apps/roboticsservice`；离线时用 `$XENSEVR_DEB` 指向本地 `.deb`。[头显双目与头部位姿](recording.md#56)需 PC Service ≥ v0.2.0。

    ### 验证安装 {#25}

    三个包都能 import 即成功，再确认设备能被发现：

    ```bash
    python -c 'import xensevr_pc_service_sdk; print("xensevr_pc_service_sdk OK ->", xensevr_pc_service_sdk.__file__)'
    python -c 'import xensesdk; print("xensesdk OK ->", xensesdk.__file__)'
    python -c 'import xense.taccap; print("xense.taccap OK ->", xense.taccap.__file__)'
    ```

    ```bash
    lerobot-find-cameras
    lerobot-info
    ```

    使用[头显相机](recording.md#56)时再查一项，`False` 需重跑 `./setup_env.sh --install`：

    ```bash
    python -c 'import xensevr_pc_service_sdk as xrt; print("pico camera API:", hasattr(xrt, "has_pico_camera_frame"))'
    ```

    可选：确认编解码依赖：

    ```bash
    python -c 'import torchcodec; print("torchcodec OK ->", torchcodec.__version__)'
    python -c 'import av; print("PyAV OK ->", av.__version__)'
    ```

=== "Docker 交付镜像"

    ### 镜像内容与主机要求 {#docker}

    - **内容**：完整采集环境和三个硬件 SDK，启动时自动运行 XenseVR PC Service。
    - **权限**：容器以**特权模式**运行，只在可信主机上使用。
    - **主机**：Ubuntu 22.04 / 24.04 **amd64**，**NVIDIA 驱动 ≥ 570.144**，脚本不会安装驱动。

    ### 一键安装镜像 {#ghcr}

    镜像公开，拉取无需登录：

    ```text
    ghcr.io/xenserobotics-ai/xense-taccap-lerobot
    ```

    以普通用户（非 root）执行：

    ```bash
    git clone --branch v0.1.6 https://github.com/XenseRobotics-AI/xense-taccap-lerobot.git
    cd xense-taccap-lerobot
    ./docker/install_customer.sh
    ```

    脚本安装 Docker、NVIDIA Container Toolkit 和 [ModemManager 屏蔽规则](host-setup.md#32)，并拉取镜像；`brltty` 需手动[卸载](host-setup.md#brltty)。

    ```bash
    # 走代理
    XENSE_PROXY_URL=http://127.0.0.1:7897 ./docker/install_customer.sh

    # 离线:向交付渠道要镜像 .tar 包,放进仓库根目录或作为第一个参数传入,脚本改为校验并导入
    ./docker/install_customer.sh xense-taccap-lerobot-0.1.6-linux-amd64.tar
    ```

    ### 录数据前先把版本钉死 {#docker-pin}

    正式采集前在仓库根目录 `.env` 中固定 tag（默认 `latest` 会变化）：

    ```dotenv
    LEROBOT_IMAGE_TAG=0.1.6
    ```

    核对 tag 后拉取：

    ```bash
    docker compose config --images
    docker compose pull
    ```

    固定在 `0.0.5` 及更早版本的限制见[故障排查](troubleshooting.md#docker)。

    ### 安装后的主机设置 {#docker-host}

    在宿主机上**逐条输入**（`newgrp` 会开子 shell，吞掉后续粘贴的命令）：

    ```bash
    newgrp docker                    # 让 docker 组权限在当前终端生效
    xhost +si:localuser:root         # 要在容器里显示 Rerun 等窗口
    ```

    - 未执行 `newgrp docker` 会报 `permission denied`。
    - `docker` 组权限接近 root，只加入采集用户。用完撤销授权：`xhost -si:localuser:root`。

    ### 进入容器与验证

    ```bash
    docker compose run --rm xense-taccap
    ```

    四个 import 通过、GPU 可见即成功：

    ```bash
    python -c 'import torch; print(torch.__version__, torch.cuda.is_available())'
    python -c 'import xensesdk; print("xensesdk ->", xensesdk.__file__)'
    python -c 'import xense.taccap; print("taccap ->", xense.taccap.__file__)'
    python -c 'import xensevr_pc_service_sdk; print("pico4 ->", xensevr_pc_service_sdk.__file__)'
    ```

    Pico4 绑定和守护进程版本须一致：

    ```bash
    python -c 'import importlib.metadata as M; print("pico4 ->", M.version("xensevr_pc_service_sdk"))'
    dpkg-query -W -f='daemon -> ${Version}\n' xensevr-pc-service
    ```

    ```text
    pico4 -> 0.2.1
    daemon -> 0.2.1
    ```

    !!! warning "两行版本不一致时不要用该镜像录数据"
        换一个 tag 重新 `docker compose pull`，或联系交付渠道。

    确认设备能被发现：

    ```bash
    lerobot-find-cameras
    lerobot-info
    ```

    ### 数据放在哪、为什么删容器不丢 {#docker-data}

    以下目录挂载在 volume 上，删除容器不影响：

    | 容器内路径 | volume | 内容 |
    |---|---|---|
    | `/data` | `lerobot-data` | 数据集（`HF_LEROBOT_HOME=/data/lerobot`） |
    | `/root/.xensesdk` | `xensesdk-cache` | 传感器配置缓存，不要删除（避免重读 flash 和 USB 重新枚举） |
    | `/root/.cache/huggingface` | `huggingface-cache` | Hugging Face 缓存 |
    | `/root/.cache/torch` | `torch-cache` | Torch 缓存 |

    宿主机路径为 `/var/lib/docker/volumes/xense-taccap-lerobot_<卷名>/_data`（属 root），也可通过容器查看：

    ```bash
    docker compose run --rm xense-taccap bash -lc 'ls -la /data/lerobot'
    ```

    !!! danger "不要用 `docker volume prune`"
        数据卷会被永久删除。清理用 `docker image prune` 和 `docker builder prune`。

    导出到宿主机（命令各部分均不能省）：

    ```bash
    mkdir -p export
    docker compose run --rm --no-deps \
        --entrypoint /bin/bash \
        -v "$PWD/export:/export" \
        xense-taccap \
        -lc "cp -a /data/lerobot /export/ && chown -R $(id -u):$(id -g) /export"
    ```

    `0.0.5` 及更早版本录的数据需其他用户可读时，在末尾追加：

    ```bash
        && chmod -R u+rwX,go+rX /export
    ```

    !!! warning "不要改用 `--user` 拷贝"
        会报 `chmod: changing permissions of '/tmp/xdg-runtime': Operation not permitted`，旧数据的 `.mp4` 还会报 `Permission denied`。

    ### 让数据直接落在宿主机目录 {#docker-data-dir}

    在 `.env` 中指定（不要改 `compose.yaml`，避免 `git pull` 冲突）：

    ```dotenv
    LEROBOT_DATA_DIR=/home/<user>/.cache/huggingface/docker_data
    ```

    录制前用 `docker compose config` 确认；数据位于 `<该目录>/lerobot/`。

    !!! warning "bind mount 不改变文件属主"
        录制以 root 运行，录完用下面的命令交还属主：

        ```bash
        docker compose run --rm --no-deps --entrypoint /bin/bash --user 0:0 \
            xense-taccap -lc "chown -R $(id -u):$(id -g) /data"
        ls -ln ~/.cache/huggingface/docker_data/lerobot
        ```

    Compose 透传宿主机 `/dev`，供[设备自动发现](host-setup.md#33)使用。

    在容器内[上传 Hub](dataset.md#64)前，把 token 写进 `.env`：

    ```dotenv
    HF_TOKEN=hf_xxxxxxxxxxxxxxxx
    ```

    ### 容器里的图形界面 {#docker-gui}

    Rerun 窗口不显示时，先完成 [`xhost` 授权](#docker-host)，再在容器内用 `vulkaninfo --summary` 确认显卡可见。

    !!! warning "不要把 `compose.yaml` 中的 `runtime: nvidia` 改为 `gpus: all`"
        否则 Rerun 报 `WGPU error: Failed to create surface for any enabled backend`。其它问题见[故障排查](troubleshooting.md#docker)。

    不接 Pico4 时可不启动 XenseVR PC Service：

    ```bash
    START_XENSEVR_SERVICE=0 docker compose run --rm xense-taccap
    ```
