# 文档更新记录 {#release-notes}

各文档版本的配套软件与主要改动。软件变更见[背包版版本](../backpack/versions.md#history)、[PC 版版本](../pc/versions.md#whats-new)与 [SDK 迁移](../sdk/index.md#migrate)。

## v0.1.6（预览，对应 Collector 0.6.0-rc.1） {#v016}

配套：Collector 0.6.0-rc.1（候选版）、XR 新版（待发布）、SDK 0.5.2（固件 1.3.3）、数采 v0.1.6。

- 新增[录制加密](../backpack/system.md#encryption)与[加密录制](../backpack/projects-export.md#encrypted)的取出方式。
- 新增 [TF 卡复制](../backpack/system.md#tf-card)（需背包系统 V1.3.1-rc.2）。
- XHE 录制加入头显麦克风（`/audio/head`），头显直出支持 H.265；[XHE 数据格式](../backpack/xhe-format.md)同步。
- 版本基线、项目设置、开录门槛与故障排查按 0.6.0-rc.1 更新。
- 夹爪模型对齐 XTac-UMI-Description v0.4.2：主夹爪与 RS00 从夹爪新增 IMU 参考坐标系（`<side>_imu_link` / `taccap_imu_link`）；见[夹爪模型](coordinates.md#gripper-model)。

## v0.1.5（2026-12-11） {#v015}

配套：Collector 0.5.4、XR 0.4.9、SDK 0.5.2（固件 1.3.3）、数采 v0.1.6。

- 背包版更新到 Collector 0.5.4（[0.5.1–0.5.4 要点](../backpack/versions.md#history)）；XHE 录制为 0.3 格式，设备上为 `.g1.xhe.mcap`，下载和上传为 `.xhe.mcap`。
- 上传配置补 S3 寻址方式与 COS 按设备分目录；诊断包含前两次启动日志。
- 背包版夹爪 IMU 录制为 200Hz（夹爪固件 1.3.3）；XHE 项目头显可直出 H.264（需 XTac UMI XR 0.4.9）。
- 常见问题的 xhe 去畸变脚本改为 XHE 0.3 存储方式，兼容 0.1 与 0.2 录制。
- 故障排查补 WebGL 不可用、COS 出厂 SN 与 S3 桶名相关条目。
- 夹爪模型对齐 XTac-UMI-Description v0.4.1：RS00 从夹爪（左右分开建模，与主夹爪的偏差在遥操作中补偿）；补腕部相机坐标系定义（安装基准与镜窗外表面视点）；见[夹爪模型](coordinates.md#gripper-model)。
- 背包版夹爪固件基线改为 1.3.3；PC 版改为 SDK 0.5.2 / 固件 1.3.3，补充子模块升级步骤。
- 触觉原生帧率统一为 60Hz。
- 背包推荐接入方式调整为热点优先。
- 全站文字精简。

## v0.1.4（2026-11-30） {#v014}

配套：Collector 0.5.0、XR 0.4.6、SDK 0.5.1（固件 1.3.1）、数采 v0.1.6。

- 新增 [XHE 数据格式](../backpack/xhe-format.md)与[常见问题](../product/faq.md)。
- 背包版更新到 Collector 0.5.0：默认 XHE 录制、1080p 腕部画面、封存检查、自动上传，不能回退到 0.4.7；补导出、上传与 V1 训练 MCAP 格式。
- 夹爪固件要求统一为 1.3.1 及以上；Pico OS 须 5.15.8 及以上，XTac UMI XR 须 0.4.6 及以上。
- SDK 0.5.0 / 0.5.1 迁移要点；PC 版视触觉画面不再左右镜像；从夹爪章节拆为四页。
- 按 XHE 规格 0.2 核对：视触觉图为采集端矫正后的 700×400，XHE 位姿在录制时世界系下记录；术语表补 XHE、V1；监控页补左右爪颜色。
- 更新 TacVerse 数据规模；修正视触觉采样率（60Hz）与从夹爪 IMU 说明。

## v0.1.3（2026-11-10） {#v013}

配套：Collector 0.4.7、XR 0.3.9、SDK 0.4.6、数采 v0.1.6。

- 背包版更新到 Collector 0.4.7：开录要求主夹爪固件 ≥ 1.2.7，USB 断连即停录，新增帧率偏低提示与原始 MCAP 下载。

## v0.1.2（2026-10-28） {#v012}

配套：Collector 0.4.6、XR 0.3.6、SDK 0.4.5、数采 v0.1.5。

- 背包版更新到 Collector 0.4.6：开录初始位姿检查，导出位姿以开录时的头显为原点。
- 新增 SDK 视触觉示例；夹爪固件升到主 1.2.7 / 从 1.2.17。

## v0.1.1（2026-10-13） {#v011}

配套：Collector 0.4.3、XR 0.3.3、SDK 0.4.3、数采 v0.1.1。

- 新增首次使用主机配置与 SDK 从零安装步骤。
- 产品名统一为 XTac UMI；英文页换英文截图；顶栏加版本下拉框。

## v0.1.0（2026-10-07） {#v010}

首个正式版。配套：Collector 0.4.3、XR 0.3.2、SDK 0.4.1、数采 v0.1.0。
