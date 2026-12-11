# 标定与自检

一次性完成：标定主夹爪零点与行程，确认追踪器链路正常。

## 夹爪标定（零点 + 行程） {#41}

`gripper.pos` 是归一化开度：`0.0` 为完全闭合（第 1 步锁存的零点），`1.0` 为完全张开（第 2 步写入的行程上限）。两个值存在 MCU flash，断电或换主机无需重标。

- **仅主夹爪**：从夹爪自 V1.9 起上电自动标定（闭合、张开到堵转），`gripper.pos` 按 `gripper_open_rad` 归一化。
- **固件**：命令集 ≥ V2.1（leader ≥ 1.2.0 / follower ≥ 1.1.0，[区别](versions.md#v21)）。

### 何时需要标定

| 情况 | 表现 | 谁发现 |
|---|---|---|
| 从未标定 | 采集程序**拒绝连接**主夹爪，报错附带标定命令 | 程序 |
| 失准（拆装编码器、改动机械限位、擦除固件） | 能连接，但完全张开时 `gripper.pos` 达不到 `1.0` | 用户在预览中确认，见[确认标定生效](#413) |

未标定时的报错：

```text
This leader gripper has no encoder-max calibration, so its jaw travel is unknown
and gripper.pos cannot be computed (...).

Calibrate it once, then re-run:

    python third_party/taccap-gripper/python/examples/calibrate.py <left|right>
```

!!! danger "双夹爪必须两侧都标"
    只标一侧会使 `left_gripper.pos` 与 `right_gripper.pos` 刻度不一致，且数据中无法察觉。

### 标定步骤

两台各运行一次（路径相对 xense-taccap-lerobot 工作区；在 SDK 仓库中为 `python/examples/calibrate.py`）：

```bash
python third_party/taccap-gripper/python/examples/calibrate.py left
python third_party/taccap-gripper/python/examples/calibrate.py right
```

- **侧别**：按固件 SN 判定（非 CH343 芯片序列号），与采集规则相同。同侧扫到两台时报错并列出两个 SN。
- **指定某台**：传入固件 SN，如 `calibrate.py TCGU01A28Z0024m`。

固件版本不足时脚本退出且不做修改，先按[固件 OTA 升级](versions.md#ota)升级：

```text
✗ encoder-max calibration needs command set >= V2.1 (leader >= 1.2.0); this gripper reports 1.1.0.
  Nothing was changed. Flash it first: ...
```

版本满足后，按提示完成两步：

1. 完全闭合 → 回车。脚本发送 `SetEncoderZero` 锁存零点并校验残差（容差 ±0.01rad）。
2. 完全张开到机械极限 → 回车。角度直接写入 MCU flash 的 `EncoderMaxCal`，无二次确认；随后显示 10Hz 实时读数。

!!! warning "先到位，再按 Enter"
    固件在收到命令的瞬间锁存读数，之后再移动无效。

输出示例（已标定过的会多一行 `existing span: … — will be overwritten`）：

```text
================================================================
  TacCap leader-gripper encoder calibration
================================================================
  requested    : left  (resolved by side)
  firmware SN  : TCGU01A28Z0031m
  side         : Left
  mcu serial   : 5C96089694
  mcu device   : /dev/serial/by-id/usb-1a86_USB_Dual_Serial_5C96089694-if02
  visible      : TCGU01A28Z0032m (Right), TCGU01A28Z0031m (Left)

Step 1/2: hold the gripper FULLY CLOSED.
  → press [Enter] when held closed:
  post-latch reading: raw=+0.0058 rad (+0.33°)   cooked=+0.0058
  ✓ zero latched OK (|raw post-zero| ≤ 0.010 rad)

Step 2/2: open the gripper to its MECHANICAL LIMIT.
  → press [Enter] when fully open:
  fully-open reading: +1.1486 rad  (+65.81°)
  ✓ stored: max_rad = 1.1486 rad (65.81°)
```

- **闭合恒为 0**：无 `gripper_closed_rad` 配置；负漂移钳位到 0（原始值见 `raw_position_rad`），超过 -0.1rad 时限频告警。
- **字段**：`position_rad` 仍为原始弧度，归一化值在新增的 `position` 字段。

### 确认标定生效 {#413}

1. 启动日志中每侧连接时打印：

    ```text
    [left]  Jaw normalised by the firmware's encoder-max calibration
    ```

2. [预览](recording.md#preview)时加 `--display_data=true`，在 Rerun 标量面板确认 `gripper.pos` 完全张开为 **1.0**、完全闭合为 **0.0**。

!!! warning "完全张开明显达不到 1.0 时重新标定"
    如只到 `0.8` 左右，说明行程上限已失准，程序不会报错。用同一命令重标。

## Pico4 Ultra 追踪器自检

追踪器无需标定，侧别按 SN 自动匹配，绑定见[Pico4 头显与追踪器](../common/pico4.md#pico-tracker-bind)。以下命令只读，用于确认链路与装配。

```bash
python -m lerobot.robots.taccap_gripper.check_tracker
# 指定某个 tracker SN(形如 PC2310MLL3200496G):
python -m lerobot.robots.taccap_gripper.check_tracker <tracker SN>
# 换算到该侧夹爪末端:
python -m lerobot.robots.taccap_gripper.check_tracker --side right
```

以 10Hz 打印 `raw`（追踪器位姿）与 `ee`（夹爪末端位姿）。挥动夹爪时 `raw xyz` 应平滑变化，SN 应与预期一致（[读取追踪器 SN](../common/pico4.md#pico-tracker-sn)）。

- **安装变换**：已内置左右两套，无需设置；`--side` 选择侧别，不加时 `ee` 与 `raw` 相同。
- **支点检查**：两指中点抵住固定点并转动握柄，`ee xyz` 应基本不变，`raw xyz` 大幅变化。
