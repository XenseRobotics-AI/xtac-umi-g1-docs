# Installation

Install `xense-taccap-lerobot` and the three hardware SDKs; the install is done when `lerobot-info` runs. Then complete [Host setup](host-setup.md), or the grippers will not open.

- **Verified**: Ubuntu 22.04.5 / 24.04.4 LTS (amd64), kernel 6.8 / 6.14 / 7.0 series, Python `3.12.13` (≥ 3.12 required), environment name `xense-taccap`.
- Package versions follow [Versions and upgrades](versions.md).

## Collection PC requirements {#host-spec}

An underpowered PC drops frames silently (33.3ms per frame at 30fps).

| | **Minimum** | **Recommended** |
|---|---|---|
| CPU | Intel **12th-gen i7** or better (or an AMD equivalent) | Intel **Core Ultra 9 275HX** (24 cores) or equivalent |
| Memory | **8GB** | **32GB** |
| GPU | NVIDIA **RTX 3060 / 8GB VRAM** or better | NVIDIA **RTX 5060 Laptop / 8GB VRAM** or better |
| GPU driver | **≥ 570.144** | Same |
| Disk | 512GB SSD | **1TB NVMe SSD** |
| USB | **One gripper** (3 cameras) can share a single USB 2.0 bus | **Bimanual** (6 cameras) split across **two USB 2.0 buses** (two independent host controllers) |
| OS | Ubuntu 22.04 / 24.04 LTS, **amd64** | Ubuntu 24.04 LTS |

- **CPU**: a 12th-gen i7 is the lowest verified to sustain 30fps.
- **GPU**: `--dataset.vcodec=auto` encodes H.264 on the GPU; without one, see [Recording on a collection PC with no NVIDIA GPU](recording.md#no-gpu). Check the driver: `nvidia-smi --query-gpu=driver_version,name --format=csv,noheader`.
- **Memory**: use 32GB with `--display_data` or when processing data while collecting.
- **Disk**: do not record to a spinning disk or a USB external drive; see [Planning and estimating disk usage](dataset.md#storage-planning).
- **USB**: see [USB bandwidth budget](host-setup.md#usb-budget).

## Choosing an install path {#choose}

Both paths produce the same environment and need internet access; later pages use Mamba commands.

| | **Mamba (from source)** (default) | **Docker image** |
|---|---|---|
| Contents | Source repo; you build the environment | Prebuilt image + install script |
| Time | Longer (SDKs compiled locally) | Depends on pulling the image (about 21GB) |
| NVIDIA GPU | Not required; without one you are on the [degraded recording path](recording.md#no-gpu) | **Required**, driver ≥ 570.144 |
| Isolation | A Mamba environment on the host | In a container; host unaffected |
| Editing the code | Easy | Awkward |
| Offline / proxy | — | Offline via the `.tar` delivery bundle; proxy via `XENSE_PROXY_URL` |

=== "Mamba (from source)"

    ### System packages {#apt}

    ```bash
    sudo apt install -y build-essential cmake pkg-config git curl
    sudo apt install -y libusb-dev    # cameras do not connect with a stale libusb, see the box below
    sudo apt install -y v4l-utils     # not needed to record, but this is how you debug a camera
    ```

    - `setup_env.sh` stops if build tools are missing; a missing `libusb-dev` or `v4l-utils` only warns.
    - `v4l2-ctl --list-formats-ext` is for debugging [a camera that will not open](troubleshooting.md#usb-bandwidth).
    - System `ffmpeg` and `libudev-dev` are not needed.

    !!! warning "Install `libusb-dev` and update it with the kernel"
        With a missing or stale libusb, cameras fail at `connect()` and the error does not mention libusb (the camera stack loads `libusb-0.1.so.4`). After a kernel upgrade, run this and reboot:

        ```bash
        sudo apt update && sudo apt install -y --only-upgrade libusb-dev libusb-1.0-0
        ```

    ### Install Miniforge

    ```bash
    curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
    bash Miniforge3-$(uname)-$(uname -m).sh
    ```

    ### Clone the repo and its submodules {#22}

    !!! warning "Without a GitHub SSH key, run this before cloning"
        The submodule uses an SSH URL; switch to HTTPS:

        ```bash
        git config --global url."https://github.com/".insteadOf "git@github.com:"
        ```

    Clone recursively at the tag:

    ```bash
    git clone \
      --branch v0.1.6 \
      --recurse-submodules \
      https://github.com/XenseRobotics-AI/xense-taccap-lerobot.git
    cd xense-taccap-lerobot
    ```

    Missing submodules: `git submodule update --init --recursive --progress`. Rebuild `xense.taccap` after every submodule update, see [Updating the repo and submodules](versions.md#repo-update).

    | Package | Source |
    |---|---|
    | `xense.taccap` (tactile gripper SDK) | The only submodule, [`third_party/taccap-gripper`](https://github.com/XenseRobotics-AI/taccap-gripper) |
    | `xensesdk` (visuotactile sensor SDK) | Installed automatically by `setup_env.sh --install` |
    | `xensevr_pc_service_sdk` (Pico4U) | Python bindings in the main repo; the C SDK (`PXREARobotSDK.h` + `libPXREARobotSDK.so`) comes from the [XenseVR PC Service `.deb`](#24) and is updated only with the `.deb` |

    ### Create and activate the environment

    The default name is `xense-taccap`; append a custom name after `--mamba`:

    ```bash
    ./setup_env.sh --mamba
    mamba activate xense-taccap
    ```

    ### One-shot install {#24}

    ```bash
    ./setup_env.sh --install
    ```

    Updates the environment from `conda_environment.yaml`, installs the main package, `xensesdk` and XenseVR PC Service, then builds `xensevr_pc_service_sdk` and `xense.taccap`. PC Service `.deb`:

    - **Download**: from the [v0.2.1 release](https://github.com/XenseRobotics-AI/xensevr-pc-service/releases/tag/v0.2.1) (about 110MB); `$XENSEVR_DEB_URL` overrides the URL, and a failed download stops the install. Offline, point `$XENSEVR_DEB` at a local file.
    - **Install**: `sudo dpkg -i` into `/opt/apps/roboticsservice`; skipped if the same version is installed.
    - **Version**: the [headset stereo view and head pose](recording.md#56) need PC Service ≥ v0.2.0; v0.2.0 builds the bindings against the old C SDK, so install v0.2.1.

    ### Verify the install {#25}

    Success when all three packages import:

    ```bash
    python -c 'import xensevr_pc_service_sdk; print("xensevr_pc_service_sdk OK ->", xensevr_pc_service_sdk.__file__)'
    python -c 'import xensesdk; print("xensesdk OK ->", xensesdk.__file__)'
    python -c 'import xense.taccap; print("xense.taccap OK ->", xense.taccap.__file__)'
    ```

    Confirm the devices are discovered:

    ```bash
    lerobot-find-cameras
    lerobot-info
    ```

    With the [head camera](recording.md#56), check one more item; `False` means an outdated version, so re-run `./setup_env.sh --install`:

    ```bash
    python -c 'import xensevr_pc_service_sdk as xrt; print("pico camera API:", hasattr(xrt, "has_pico_camera_frame"))'
    ```

    Optional: confirm the codec dependencies (PyAV is pinned to `15.1.0`):

    ```bash
    python -c 'import torchcodec; print("torchcodec OK ->", torchcodec.__version__)'
    python -c 'import av; print("PyAV OK ->", av.__version__)'
    ```

=== "Docker image"

    ### Image contents and host requirements {#docker}

    - **Contents**: the full `xense-taccap` environment, the CUDA user-space libraries, the collection program and the three hardware SDKs (XenseSDK, TacCap-Gripper, the Pico4 bindings); XenseVR PC Service starts on launch.
    - **Privileges**: the container runs in **privileged mode** and shares the host's network and IPC; use it only on a trusted host.
    - **Host**: Ubuntu 22.04 / 24.04 **amd64**, **NVIDIA driver ≥ 570.144** (check with `nvidia-smi --query-gpu=driver_version --format=csv,noheader`); the script does not install drivers.

    ### One-shot image install {#ghcr}

    The image is public; pulling needs no login:

    ```text
    ghcr.io/xenserobotics-ai/xense-taccap-lerobot
    ```

    Run as a normal user (not root):

    ```bash
    git clone --branch v0.1.6 https://github.com/XenseRobotics-AI/xense-taccap-lerobot.git
    cd xense-taccap-lerobot
    ./docker/install_customer.sh
    ```

    The script, in order: checks the system and driver → installs Docker and the NVIDIA Container Toolkit as needed (and registers the NVIDIA runtime) → installs the [ModemManager blocking rule](host-setup.md#32) → pulls the image → runs a smoke test. [Remove `brltty`](host-setup.md#brltty) manually.

    ```bash
    # Behind a proxy
    XENSE_PROXY_URL=http://127.0.0.1:7897 ./docker/install_customer.sh

    # Offline: ask your Xense contact or distributor for the image .tar bundle, drop it in the repo root
    # or pass it as the first argument; the script then verifies and imports it
    ./docker/install_customer.sh xense-taccap-lerobot-0.1.6-linux-amd64.tar
    ```

    ### Pin a version before you record {#docker-pin}

    The default `latest` changes with each release. Before real collection, pin the tag in `.env` at the repo root:

    ```dotenv
    LEROBOT_IMAGE_TAG=0.1.6
    ```

    Check the resolved tag, then pull:

    ```bash
    docker compose config --images
    docker compose pull
    ```

    For limitations of tags `0.0.5` and earlier, see [Troubleshooting · Docker image](troubleshooting.md#docker).

    ### Host setup after installing {#docker-host}

    On the host, **type these one at a time** (`newgrp` opens a subshell that swallows any commands pasted after it):

    ```bash
    newgrp docker                    # make docker group membership active in this terminal
    xhost +si:localuser:root         # needed to show Rerun and other windows from the container
    ```

    - Without `newgrp docker` you get `permission denied`; logging out and back in also works.
    - `docker` group membership is close to root; add only collection users. Revoke when done: `xhost -si:localuser:root`.

    ### Enter the container and verify

    ```bash
    docker compose run --rm xense-taccap
    ```

    Success when all four imports pass and the GPU is visible:

    ```bash
    python -c 'import torch; print(torch.__version__, torch.cuda.is_available())'
    python -c 'import xensesdk; print("xensesdk ->", xensesdk.__file__)'
    python -c 'import xense.taccap; print("taccap ->", xense.taccap.__file__)'
    python -c 'import xensevr_pc_service_sdk; print("pico4 ->", xensevr_pc_service_sdk.__file__)'
    ```

    The Pico4 bindings and the daemon must be the same version:

    ```bash
    python -c 'import importlib.metadata as M; print("pico4 ->", M.version("xensevr_pc_service_sdk"))'
    dpkg-query -W -f='daemon -> ${Version}\n' xensevr-pc-service
    ```

    ```text
    pico4 -> 0.2.1
    daemon -> 0.2.1
    ```

    !!! warning "If the two versions differ, do not record with this image"
        Tracker data may be wrong. Switch to another tag and `docker compose pull` again, or contact Xense or your distributor.

    Confirm the devices are discovered:

    ```bash
    lerobot-find-cameras
    lerobot-info
    ```

    ### Where the data lives, and why removing the container does not lose it {#docker-data}

    Four directories live on volumes and survive container removal:

    | Path in container | Volume | Contents |
    |---|---|---|
    | `/data` | `lerobot-data` | Datasets (`HF_LEROBOT_HOME=/data/lerobot`) |
    | `/root/.xensesdk` | `xensesdk-cache` | Sensor configuration cache; do not delete (avoids re-reading flash and USB re-enumeration) |
    | `/root/.cache/huggingface` | `huggingface-cache` | Hugging Face cache |
    | `/root/.cache/torch` | `torch-cache` | Torch cache |

    The host path `/var/lib/docker/volumes/xense-taccap-lerobot_<volume>/_data` is root-owned; view it through the container:

    ```bash
    docker compose run --rm xense-taccap bash -lc 'ls -la /data/lerobot'
    ```

    !!! danger "Do not run `docker volume prune`"
        With `--rm` containers, the data volume is normally unused and will be deleted permanently. Clean up with `docker image prune` and `docker builder prune`.

    Export to the host:

    ```bash
    mkdir -p export
    docker compose run --rm --no-deps \
        --entrypoint /bin/bash \
        -v "$PWD/export:/export" \
        xense-taccap \
        -lc "cp -a /data/lerobot /export/ && chown -R $(id -u):$(id -g) /export"
    ```

    All three parts are required:

    - `--entrypoint /bin/bash`: skips the startup script's `chmod 0700`.
    - `chown` in the same command: otherwise exported files are root-owned.
    - `mkdir -p export` first: otherwise the mount point is root-owned.

    Data recorded by `0.0.5` and earlier exports as `0600`; to make it readable for other users, append:

    ```bash
        && chmod -R u+rwX,go+rX /export
    ```

    !!! warning "Do not use `--user` to copy as yourself"
        - `docker compose run --user ...` still runs the startup script and fails with `chmod: changing permissions of '/tmp/xdg-runtime': Operation not permitted`.
        - Videos recorded by `0.0.5` and earlier are `-rw------- root`, so every `.mp4` reports `Permission denied`; from `0.0.6` on they are written as `0644`, and existing files are unchanged.

    ### Writing data straight to a host directory {#docker-data-dir}

    Set it in `.env` (not `compose.yaml`, which conflicts on `git pull`):

    ```dotenv
    LEROBOT_DATA_DIR=/home/<user>/.cache/huggingface/docker_data
    ```

    A value with `/` is a bind mount, otherwise a named volume; the default is `lerobot-data`. Confirm with `docker compose config` before recording; data goes to `<that directory>/lerobot/`.

    !!! warning "A bind mount does not change file ownership"
        Recording runs as root, so files are root-owned. Hand them back with the command below or `sudo chown -R "$(id -u):$(id -g)" ~/.cache/huggingface/docker_data`:

        ```bash
        docker compose run --rm --no-deps --entrypoint /bin/bash --user 0:0 \
            xense-taccap -lc "chown -R $(id -u):$(id -g) /data"
        ls -ln ~/.cache/huggingface/docker_data/lerobot
        ```

    Compose passes the host's `/dev` and `/run/udev` through for [device auto-discovery](host-setup.md#33).

    To [push to the Hub](dataset.md#64) from the container, put the token in `.env` instead of running `hf auth login`:

    ```dotenv
    HF_TOKEN=hf_xxxxxxxxxxxxxxxx
    ```

    ### Graphics inside the container {#docker-gui}

    The default is `WGPU_BACKEND=vulkan`. If no Rerun window appears, complete the [`xhost` authorization](#docker-host), then confirm the GPU is visible in the container with `vulkaninfo --summary`.

    !!! warning "Do not change `runtime: nvidia` in `compose.yaml` to `gpus: all`"
        `gpus: all` does not inject the Vulkan ICD, so Rerun fails with `WGPU error: Failed to create surface for any enabled backend`. `runtime: nvidia` needs the NVIDIA runtime registered; otherwise see [Troubleshooting · Docker image](troubleshooting.md#docker).

    Without a Pico4U you can skip XenseVR PC Service (log: `/tmp/xensevr-service.log`):

    ```bash
    START_XENSEVR_SERVICE=0 docker compose run --rm xense-taccap
    ```
