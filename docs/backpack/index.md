# 背包版：XTac UMI 数采背包

**XTac UMI 数采背包**是背包版的采集主机：夹爪与头显直接接入，背包运行 XTac UMI Collector，用平板浏览器打开控制台，不需要电脑或现场网络。

- **单人作业**：夹爪按键控制录制，指示灯与语音反馈。
- **原始记录**：每条示范一个 MCAP 文件，按项目与任务管理。
- **交付**：按任务导出，下载或上传到 ModelScope、S3、FTP、NFS 等。

![控制台实时监控页：各路相机、视触觉与位姿同屏](../assets/backpack/monitor-live.webp)

[一页速通](quickstart.md){ .md-button .md-button--primary }
[对比两种配置](../product/editions.md){ .md-button }

## 从哪开始 {#first-deploy}

操作前先读[安全与合规](../product/safety.md)。首次部署按下表完成，日常按[一页速通](quickstart.md)。

| 步骤 | 做什么 | 详见 |
|---|---|---|
| 1. 头显配置 | 升级系统、电源策略、配对追踪器（左奇右偶）、安装 XTac UMI XR | [Pico4 头显与追踪器](../common/pico4.md) |
| 2. 接线与供电 | 夹爪 → 头显 → 背包上电 | [开箱、接线与供电](unbox-connect.md) |
| 3. 打开控制台 | 平板连接背包热点，浏览器访问 `http://192.168.44.1` | [网络与控制台入口](network.md) |
| 4. 头显连背包 | 打开 XTac UMI XR，自动连接背包 | [头显接背包](unbox-connect.md#pico-link) |
| 5. 夹爪标定 | 每只主夹爪标定一次 | [夹爪配置](system.md#gripper) |
| 6. 建项目与任务 | 采集模式建完不能改 | [选项目与任务](monitor-record.md#project-task) |
| 7. 上传配置（可选） | 保存远端账号 | [上传配置](system.md#upload) |

## 控制台 {#console}

顶栏四个页面：

| 页面 | 做什么 | 详见 |
|---|---|---|
| 实时监控 | 画面与位姿监控，开始 / 结束录制 | [实时监控与录制](monitor-record.md) |
| 项目 | 回放、删除、导出、上传、归档 | [项目、回放与导出](projects-export.md) |
| 回放 | 查看仍保留本地源文件的录制 | [回放](projects-export.md#playback) |
| 系统 | 设备信息、夹爪、采集设置、上传、网络、更新 | [系统设置](system.md) |

日常用夹爪按键录制（右爪长按开始，左爪长按停止），见[夹爪按键、指示灯与语音](gripper.md)。

## 数采系统组成 {#system}

设备接到背包，背包保存原始记录，导出时生成数据集。悬停或点按模块查看数据流向；按钮切换[采集模式](system.md#capture-mode)。

<div class="tc-arch" data-layout="backpack"><script type="application/json">
{
  "defaultTier": 2,
  "title": "数采背包版数采系统架构",
  "tiers": [
    "双爪",
    "双爪 + 头显双目",
    "双爪 + 头显右单目"
  ],
  "cols": {
    "dev": "设备",
    "read": "数采背包 · 读取",
    "core": "数采背包 · 处理",
    "out": "输出",
    "up": "取回与上传"
  },
  "group": "主夹爪 ×2（左 / 右）",
  "hint": "悬停或点按模块查看数据流向。",
  "sep": "：",
  "offNote": "（当前模式不使用）",
  "legend": [
    "数据与位姿",
    "头显画面"
  ],
  "edges": {
    "e-grip": "USB 串口",
    "e-tact": "USB",
    "e-wrist": "USB",
    "e-track": "无线",
    "e-head": "Type-C 有线"
  },
  "nodes": {
    "grip": {
      "title": "主控板 · 编码器",
      "sub": "开合 · IMU · 按键",
      "desc": "经 USB 上报开合角度、IMU 与按键。"
    },
    "tact": {
      "title": "视触觉传感器 ×2",
      "sub": "左右指各一",
      "desc": "每指一个，原图 640×480；XHE 记录采集端矫正后的 700×400，60Hz。"
    },
    "wrist": {
      "title": "腕部相机",
      "sub": "手腕视角鱼眼",
      "desc": "640×480 或 1920×1080；1080p 需匹配标定（夹爪固件 ≥ 1.3.1）。"
    },
    "tracker": {
      "title": "运动追踪器 ×2",
      "sub": "Pico4 Ultra",
      "desc": "装在夹爪顶部，由头显跟踪 6-DoF 位姿，所有模式都需要。"
    },
    "headset": {
      "title": "头显",
      "sub": "Pico4 Ultra 企业版",
      "desc": "运行 XTac UMI XR，经 Type-C 有线送出位姿，录头显画面的模式下还送出画面。"
    },
    "mcu": {
      "title": "夹爪数据",
      "sub": "开合 · IMU · 按键",
      "desc": "读取开合与 IMU；按键手势控制录制。"
    },
    "tcam": {
      "title": "触觉采集",
      "sub": "XHE · 60Hz",
      "desc": "保存原始画面，导出时按项目方向矫正（默认 700 × 400）。"
    },
    "fcam": {
      "title": "鱼眼采集",
      "sub": "原始画面 · 30fps",
      "desc": "保存原始鱼眼画面，导出时去畸变。"
    },
    "xvr": {
      "title": "内置位姿服务",
      "sub": "随背包启动",
      "desc": "开机即运行，开录前与头显对时。"
    },
    "enc": {
      "title": "硬件编码",
      "sub": "H.264 · 仅用于预览",
      "desc": "编码一次供所有控制台预览；录制走独立链路。"
    },
    "rec": {
      "title": "录制",
      "sub": "按键或控制台触发",
      "desc": "开录前检查各路就绪；保存原始数据并统计坏帧与追踪丢失。"
    },
    "console": {
      "title": "浏览器控制台",
      "sub": "平板 · 手机 · 电脑",
      "desc": "实时监控、项目、回放与系统设置。"
    },
    "mcap": {
      "title": "MCAP 原始记录",
      "sub": "每条一个文件 · NVMe",
      "desc": "每条示范一个 MCAP 文件，存于 NVMe 数据盘，含全部原始数据与标定。"
    },
    "export": {
      "title": "按任务导出",
      "sub": [
        "XHE MCAP / V1",
        "导出前自动预检"
      ],
      "desc": "XHE 可下载或上传原始 MCAP；V1 可导出 LeRobotDataset v3 或 Training MCAP。"
    },
    "dl": {
      "title": "下载到本地",
      "sub": "打包取回",
      "desc": "导出结果打包下载到平板或电脑。"
    },
    "upload": {
      "title": "上传到远端",
      "sub": [
        "ModelScope · S3",
        "FTP · NFS"
      ],
      "desc": "上传到 ModelScope、S3、FTP / FTPS 或 NFS；默认保留本地文件。"
    }
  }
}
</script></div>

## 每帧记录什么 {#frame}

导出的 LeRobot 数据集每一行由第 t-1 帧的**观测**和第 t 帧的**动作**组成。

<div class="tc-arch" data-diagram="frame"><script type="application/json">
{
  "title": "数采背包导出的 LeRobot 数据集每一行的组成",
  "tiers": [
    "双爪",
    "双爪 + 头显双目",
    "双爪 + 头显右单目"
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
    "src": "来源",
    "obs": "观测 · 第 t-1 帧",
    "act": "动作 · 第 t 帧",
    "out": "落盘"
  },
  "groups": {
    "img": "observation.images · {n} 路",
    "state": "observation.state · {n} 维",
    "act": "action · {n} 维"
  },
  "timeline": {
    "caption": "时间 →",
    "obs": "观测",
    "act": "动作",
    "row": "数据集的一行"
  },
  "hint": "悬停或点按数据项查看来源与存储位置。",
  "sep": "：",
  "offNote": "（当前模式不录）",
  "dims": "共 {n} 维。",
  "obsNote": "观测记第 t-1 帧的值。",
  "actNote": "动作记第 t 帧的值，领先观测一步。",
  "keys": {
    "tactile": "一根手指的视触觉图像，导出时矫正为 700 × 400（项目可选 400 × 700），导出对齐到 30fps。",
    "wrist": "腕部鱼眼画面，分辨率按项目设置；开启矫正时导出矫正后画面。",
    "headimg": "头显单眼画面。双目模式录两眼，右单目模式只录右眼。",
    "tcp": "夹爪末端（两指中点）在世界系下的位姿：x、y、z（米）加 6-D 旋转 r1–r6。三种模式都录。",
    "grip": "该夹爪的开合度，闭合 = 0、张开 = 1。",
    "headpose": "头显在世界系下的位姿，格式同 tcp.*，仅录头显画面的模式写入。"
  },
  "nodes": {
    "lgrip": {
      "title": "左夹爪",
      "sub": "触觉 · 腕相机 · 编码器",
      "desc": "提供两路视触觉图像、腕部鱼眼画面和开合度。"
    },
    "ltrk": {
      "title": "左追踪器",
      "sub": "经头显与背包",
      "desc": "换算到左夹爪末端得到 left_tcp.*，观测和动作各一份。"
    },
    "rgrip": {
      "title": "右夹爪",
      "sub": "触觉 · 腕相机 · 编码器",
      "desc": "提供两路视触觉图像、腕部鱼眼画面和开合度。"
    },
    "rtrk": {
      "title": "右追踪器",
      "sub": "经头显与背包",
      "desc": "换算到右夹爪末端得到 right_tcp.*，观测和动作各一份。"
    },
    "head": {
      "title": "头显",
      "sub": "双目相机 · 头部位姿",
      "desc": "提供头显画面和头部位姿 head.*。「双爪」模式不录。"
    },
    "mp4": {
      "title": "MP4 视频",
      "sub": "videos/ · 每路一个键",
      "desc": "每路画面一个视频键 observation.images.<键名>，编码为 MP4，存于 videos/。"
    },
    "pq": {
      "title": "Parquet 表",
      "sub": [
        "data/ · 每帧一行",
        "state + action + 索引"
      ],
      "desc": "每帧一行：observation.state、action 与时间戳、帧序号、集序号等索引，存于 data/。"
    }
  }
}
</script></div>

- 每集比原始帧数少 1 帧。
- 位姿 `*_tcp.*` 与 `head.*` 为 9 维，约定见[导出格式](projects-export.md#lerobot)。
- 维数与画面路数：

| 采集模式 | 观测状态 / 动作 | 画面 |
|---|---|---|
| 双爪 | 各 20 维 | 6 路 |
| 双爪 + 头显双目 | 各 29 维 | 8 路 |
| 双爪 + 头显右单目 | 各 29 维 | 7 路（只有 `head_right`） |

## 已知限制 {#faq}

- 每次开录头显重置世界坐标系，开录时面朝作业方向，见[启动与坐标系对齐](../common/pico4.md#pico-frame)。
- 回放与实时预览、导出互斥，见[回放](projects-export.md#playback)。
- 背包只连 5GHz WiFi。
- 部分手机与 Windows 打不开设备名（`.local`），改用 IP 地址。
- 录制中不能切换项目 / 任务、标定、升级。

遇到问题见[故障排查](troubleshooting.md)；各组件版本见[版本与升级](versions.md)。
