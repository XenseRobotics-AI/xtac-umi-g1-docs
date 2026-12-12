# 固件与电机升级

从夹爪有两份固件：**夹爪固件**（随 SDK 附带）和**电机固件**（由技术支持提供，仅在其要求时升级）。都要升级时，先刷夹爪固件，再刷电机固件。

## 查看版本 {#check-version}

夹爪固件版本见[自检](setup.md#self-check)输出的 `[fw]` 行；电机固件见[电机固件版本](#motor-version)。

| 夹爪固件版本 | 说明 |
|---|---|
| 1.3.3 | 当前版本，随 SDK 0.5.2 附带，命令集 V2.12 |
| 1.3.1 | 随 SDK 0.5.0 / 0.5.1 附带 |
| 1.2.17 | 随 SDK 0.4.5 / 0.4.6 附带，须升级到 1.3.3 |
| 1.2.16 | 随 SDK 0.4.3 / 0.4.4 附带，可以使用 |
| 1.2.11 – 1.2.15 | 可以使用，建议升级 |
| 1.2.5 – 1.2.10 | SDK 提示升级；夹爪可能收不到命令、夹持力下降，**必须升级** |
| 低于 1.2.5 | SDK 拒绝打开，必须先升级 |

## 升级夹爪固件 {#mcu-ota}

!!! danger "刷错固件会让夹爪无法启动"
    从夹爪只能刷 `slave` 固件，主夹爪只能刷 `master` 固件，刷错只能返厂。**刷之前确认序列号最后一个字母是 `s`。**

用 SDK 0.5.2 刷写（刷入 1.3.3）：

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

- 接多只从夹爪时，在角色后加左右只刷一只：`python python/examples/ota_update.py slave left`。
- 刷写约 1 秒，之后夹爪自动重启。电机参数、夹爪配置和 640×480 标定会保留；1920×1080 标定槽为空的设备，使用该分辨率前须完成标定。
- 脚本拒绝刷写时，**不要加 `--force` 强制**。
- 刷写中断不会损坏夹爪，重刷即可。

### 刷完必须断电重启 {#power-cycle}

**拔下 24V 电源线，等约 2 秒再插回，USB 线不用拔。** 只拔 USB 不会重启；不断电重启时夹爪看似正常，但会丢数据。

## 升级电机固件 {#motor-ota}

需要夹爪固件 1.2.8 或以上，无需拆下电机。RS00 电机固件不随 SDK 附带，向[技术支持](../common/reference.md#support)获取。

一次升级要把**同一条命令运行两遍**，每遍之后都断电重启：

```bash
python python/examples/motor_ota_update.py rs00-0.0.3.32.bin left
```

1. 第一遍：脚本把电机切到私有协议后退出。输入 `yes` 确认，然后断电重启，等约 10 秒。
2. 第二遍：脚本刷写、校验并把新版本记入夹爪，RS00 自动回到 MIT 协议。输入 `yes` 确认，完成后断电重启。
3. 上电后夹爪自动开合一次即升级成功。

保持镜像原文件名，脚本据此核对电机型号和版本。若某一遍中途停止、电机仍在私有协议，从夹爪将无法控制，用下列命令切回 MIT 并断电重启：

```bash
python python/examples/motor_ota_update.py --to-mit left
```

## 电机固件版本 {#motor-version}

| 电机 | 最低电机固件 | 低版本的症状 |
|---|---|---|
| RS00 | 0.0.3.32 | 运动抖动 |

查看版本（需夹爪固件 1.2.14 及以上；不要在控制运行时执行，读取可能让电机停下）：

```bash
python -c "import xense.taccap as t
g = t.FollowerGripper(t.find_follower().mcu_device)
print(g.motor.motor_version())"
```

输出形如 `MotorVersion(0.0.3.32, flash: ...)`，`flash` 表示读取的是夹爪中保存的记录。显示 `invalid` 表示尚无记录，请联系技术支持。
