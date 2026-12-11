# 固件与电机升级

从夹爪有两份固件：**夹爪固件**（随 SDK 附带）和**电机固件**（由技术支持提供，仅在其要求时升级）。都要升级时，先刷夹爪固件，再刷电机固件。

## 查看版本 {#check-version}

夹爪固件版本见[自检](setup.md#self-check)输出的 `[fw]` 行；电机固件见[电机固件版本](#motor-version)。

| 夹爪固件版本 | 说明 |
|---|---|
| 1.3.3 | 随 SDK 0.5.2 附带，用于 **RS00 从夹爪**，命令集 V2.12。修复 1125Hz IMU 采样丢点、失能后电机偶发重新使能。 |
| 1.3.1 | 随 SDK 0.5.0 / 0.5.1 附带，用于 **EL05 从夹爪**，命令集 V2.11。640×480 与 1920×1080 分别存储鱼眼标定；支持 IMU 校准与磁力计采集，优化初始化和回零。 |
| 1.2.17 | 随 SDK 0.4.5 / 0.4.6 附带，须升级到 1.3.1；设备时间戳为 1MHz 时基，主机须 SDK 0.4.5 及以上 |
| 1.2.16 | 随 SDK 0.4.3 / 0.4.4 附带，可以使用 |
| 1.2.11 – 1.2.15 | 可以使用，建议升级 |
| 1.2.5 – 1.2.10 | 能打开但 SDK 提示升级；控制串口偶发溢出后收不到命令、夹持力下降，**必须升级** |
| 低于 1.2.5 | SDK 拒绝打开，必须先升级 |

## 升级夹爪固件 {#mcu-ota}

!!! danger "刷错固件会让夹爪无法启动"
    从夹爪只能刷 `slave` 固件，主夹爪只能刷 `master` 固件，刷错只能返厂。**刷之前确认序列号最后一个字母是 `s`。**

```bash
# 1. 确认序列号以 s 结尾
python -c "from xense.taccap import scan_grippers
for g in scan_grippers(): print(g.side, g.role, g.firmware_sn)"

# 2. 刷写,按提示确认(只接着一只从夹爪时)
python python/examples/ota_update.py slave

# 3. 断电重启(见下)

# 4. 自检,确认版本
python python/examples/follower_status.py left
```

- 接多只从夹爪时，在角色后加左右只刷一只：`python python/examples/ota_update.py slave left`（SDK 0.5.0 起）。
- 按型号选 SDK：RS00 用 SDK 0.5.2（刷入 1.3.3），EL05 用 SDK 0.5.1（刷入 1.3.1）。
- 刷写约 1 秒，之后夹爪自动重启。
- 升级至 1.3.1 及以上保留电机参数、电机型号、夹爪配置和原有 640×480 标定；旧设备的 1920×1080 标定槽为空，使用前须完成该分辨率标定。
- 固件与夹爪角色不符时脚本拒绝刷写，**不要加 `--force` 强制**。
- 刷写中断不会损坏夹爪，原固件继续运行，重刷即可。

### 刷完必须断电重启 {#power-cycle}

**拔下 24V 电源线，等约 2 秒再插回，USB 线不用拔。** 主控板和电机都由 24V 供电，只拔 USB 不会重启。不断电重启时夹爪看似正常，但会丢数据。

## 升级电机固件 {#motor-ota}

需要夹爪固件 1.2.8 或以上，无需拆下电机。

1. 把电机切换到升级模式：

    ```bash
    python -c "import xense.taccap as t
    g = t.FollowerGripper(t.find_follower().mcu_device)
    g.motor.switch_protocol(t.MotorProtocol.Private)"
    ```

2. 断电重启（拔插 24V）。
3. 刷写技术支持提供的固件文件：

    ```bash
    python python/examples/motor_ota_update.py el05-1.0.5.0.4.bin left --model EL05
    ```

    以上为 EL05 示例；RS00 电机使用技术支持提供的 RS00 固件文件。按提示输入 `yes` 开始；提示 `confirm the nameplate` 时，确认电机铭牌与型号一致。

4. 断电重启。上电后夹爪自动开合一次即升级成功。夹爪固件 1.2.14 及以上时，脚本会把新电机固件版本记入夹爪，之后可随时[查看](#motor-version)。

- 脚本提示电机仍在升级模式，或断电重启后夹爪不自动开合时，运行下列命令切回并断电重启，否则从夹爪无法控制：

    ```bash
    python -c "import xense.taccap as t
    g = t.FollowerGripper(t.find_follower().mcu_device)
    g.motor.switch_protocol(t.MotorProtocol.Mit)"
    ```

- 脚本报 `no reply` 时，断电重启后重新刷写。

## 电机固件版本 {#motor-version}

| 电机 | 最低电机固件 | 低版本的症状 |
|---|---|---|
| RS00 | 0.0.3.32 | 运动抖动 |
| EL05 | 1.0.5.0.4（随 SDK 附带） | 速度反馈异常 |

SDK 附带 EL05 电机固件 **1.0.5.0.4**，不附带 RS00 电机固件。需要时向[技术支持](../common/reference.md#support)获取。

查看版本（需夹爪固件 1.2.14 及以上；不要在控制运行时执行，读取可能让电机停下）：

```bash
python -c "import xense.taccap as t
g = t.FollowerGripper(t.find_follower().mcu_device)
print(g.motor.motor_version())"
```

输出形如 `MotorVersion(1.0.5.0.4, flash: ...)`，`flash` 表示读取的是夹爪中保存的记录。显示 `invalid` 表示夹爪中尚无记录，请联系技术支持。
