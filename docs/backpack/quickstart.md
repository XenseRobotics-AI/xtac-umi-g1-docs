# 一页速通

从开机到导出第一份数据集。开始前确认：

- 头显系统已升级、XTac UMI XR 已安装、两只追踪器已配对，见 [Pico4 头显与追踪器](../common/pico4.md)。
- 主夹爪已标定，见 系统 → [夹爪配置](system.md#gripper)。

## 接线与上电 {#power-on}

1. 两只主夹爪分别接背包的 `UMI-L` 和 `UMI-R` 口。
2. 用 Pico → Pack 连接线把头显接到背包的 `PICO` 口。
3. 背包供电：固定工位接电源适配器，移动采集接充电宝。

![充电宝供电接线：左右主夹爪与头显接数采背包，充电宝接背包 DC 口](../assets/product/backpack-wiring-powerbank-diagram.webp)

## 打开控制台 {#console}

1. 平板连接背包热点（仅 5GHz），热点名与密码见机身标签。
2. 浏览器访问 `http://192.168.44.1`。

连不上见[故障排查](troubleshooting.md#connect)。

## 连接头显 {#headset}

1. 面朝作业方向戴好头显。
2. 打开 XTac UMI XR，自动连接背包，网络状态显示「连接成功」。

![XTac UMI XR 控制台：连接方式选 XTac，连接成功](../assets/pico4/xr-console-xtac.webp){ width="560" }

每次开录时头显重置世界坐标系，开录时应面朝作业方向；采集期间重启 XR 不影响数据。

## 选择项目与任务 {#project}

1. 在「实时监控」页底部选择项目和任务，或选「新建项目…」/「新建任务…」。
2. 新建项目默认双夹爪、头显双目鱼眼、XHE 格式；需要 Training MCAP 或 LeRobot 时选 V1，见[项目与任务设置](monitor-record.md#project-task)。
3. 新建任务时填写清晰的自然语言指令。

## 开录前检查 {#checks}

- **相机画面**：各路都有图像，鱼眼清晰。
- **位姿视图**：随手移动，左右未接反。
- **夹爪开合度**：随实际开合变化。

![实时监控页](../assets/backpack/monitor-live.webp)

「录制」按钮不可用时页面会写明原因，见[开录门槛](monitor-record.md#record-gates)。

## 用夹爪按键录制 {#record}

| 操作 | 按键 | 反馈 |
|---|---|---|
| 开始录制 | 右爪长按 | 灯转绿色呼吸 |
| 停止录制 | 左爪长按 | 白灯闪一次，已保存；数据可疑时黄灯脉冲 3 次 |
| 删除上一条 | 左爪双击，再双击确认 | 第一次双击后紫灯闪烁等待确认，删除后紫灯常亮 3 秒 |

完整手势、灯语与语音见[夹爪按键、指示灯与语音](gripper.md)。

## 导出与上传 {#export}

在控制台「项目」页选中任务，点「导出」：

1. **预检**：自动检查完整性，未通过时按提示处理。
2. **去向**：下载压缩包，或上传到已配置的后端（ModelScope、S3、FTP、NFS）。
3. **格式**：XHE 项目导出原始 `.xhe.mcap`；V1 项目选 LeRobotDataset v3 或 Training MCAP。

详见[项目、导出与上传](projects-export.md)。
