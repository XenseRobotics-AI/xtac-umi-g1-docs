# 运动控制

开始前完成[准备与自检](setup.md)，包括[运动自检](setup.md#motion-check)。

!!! danger "会驱动真实电机"
    清空爪子运动范围，手指远离夹爪，随时准备断开 24V。装在机器人上时，先在机器人静止时测试。

## 用键盘控制 {#first-motion}

首次运动建议用键盘控制台。

```bash
python python/examples/gripper_console.py left
```

| 按键 | 作用 |
|---|---|
| `j` / `k` | 张开 / 闭合一步 |
| `o` / `c` | 全开 / 全合 |
| `h` | 停在当前位置 |
| `d` / `e` | 松开电机 / 恢复控制 |
| `f` | 清除故障 |
| `q` 或 `Esc` | 退出 |

默认为阻抗控制；按指定力夹持时加 `--mode force-position --grasp-torque 0.6`（夹持力，单位 N·m，不超过 1.1）。

### 全链路检查 {#full-chain}

SDK 0.4.4 起，控制台加 `--rerun` 可在按键开合的同时，在 [Rerun](https://rerun.io) 中实时查看该从夹爪的全部数据：

```bash
python python/examples/gripper_console.py left --mode force-position --rerun
```

| 曲线 / 画面 | 正常表现 |
|---|---|
| 开度与目标开度 | 空载时跟随目标；夹住物体时停在目标之前 |
| 实测力矩与命令力矩 | 夹住时上升到设定的夹持力 |
| 控制器状态 | 文本记录，夹住时为 `HOLDING_FORCE`，故障为 `FAULT` |
| 腕部相机 | 帧率稳定在 30Hz |
| 视触觉图像、标记点位移、合力 | 夹住物体时有响应，松开后回落 |

投入使用或采集前，夹一个物体逐项检查。相机与查看器在电机使能前打开，**启动时不要碰凝胶**。其余参数（`--no-wrist`、`--save` 等）同 `rerun_viewer.py`，见 [SDK 示例 → 全链路检查](../sdk/index.md#full-chain)。

## 两种控制方式 {#choose}

| | 阻抗控制（默认） | 力位控制 |
|---|---|---|
| 适合 | 跟随开度：遥操作、跟随主夹爪、执行策略 | 以设定的力夹持 |
| 被物体挡住时 | 以 1.1N·m 顶住 | 以设定的夹持力顶住，并报告已夹住 |

开度用 0 到 1 表示：**0 = 闭合，1 = 张开**。

## 在程序里控制 {#basic}

<span id="impedance"></span>

**阻抗控制**

```python
import time
import xense.taccap as t

g = t.FollowerGripper(t.find_follower().mcu_device)
cfg = t.ImpedanceConfig.for_spec(g.motor.get_spec())

g.motor.clear_fault()
with t.ImpedanceController(g, cfg) as c:   # 退出 with 时自动停止并松开电机
    g.motor.enable()
    c.set_target(0.0)                       # 闭合
    time.sleep(2)
    print("开度", c.snapshot().observation.position)
    c.set_target(1.0)                       # 张开
    time.sleep(2)
```

遥操作或执行策略时，在控制循环中每周期调用一次 `c.set_target(开度)`，无需等待。

<span id="force-position"></span>

**力位控制**

仅配置和控制器不同：

```python
cfg = t.ForcePositionConfig.for_spec(g.motor.get_spec())
cfg.grasp_torque_nm = 0.6                   # 夹持力,不超过 1.1 N·m

g.motor.clear_fault()
with t.ForcePositionController(g, cfg) as c:
    g.motor.enable()
    c.set_target(0.0)                       # 闭合夹取
    time.sleep(2)
    print("夹住了" if c.snapshot().holding else "没有夹到东西")
    c.release()                             # 松开
    time.sleep(2)
```

SDK 0.5.0 起：`c.set_target(开度, grip=True)` 将目标开度标记为预期接触位置，用于薄物体夹持；起步与制动加速度可配置，端点运动更平顺。

!!! danger "停止控制或断链时夹爪会松开"
    控制器停止（退出 `with`、程序结束）、控制台按 `d` / `q` 或 USB 断开时，夹爪松开，**夹持物会掉落**。先将物体放到安全位置再停止控制。

!!! warning "长时间夹持会降低夹持力"
    电机发热后固件自动降低输出。持续夹持数十分钟时，将夹持力降至约 0.6N·m。

接口用法与状态字段见[API 与示例](api.md)。

## 故障与恢复 {#fault}

控制器检测到异常时停止并卸力，`c.snapshot().state` 变为 `FAULT`，原因见 `c.snapshot().fault_reason`。排除后依次调用 `g.motor.clear_fault()` 和 `c.reset()` 继续；无法恢复时断电重启夹爪。常见原因见[故障排查](troubleshooting.md#fault)。
