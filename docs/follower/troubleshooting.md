# 从夹爪故障排查

先运行[自检](setup.md#self-check)。本页**断电重启**指拔下 24V 电源线，约 2 秒后插回，USB 线不用拔。

## 无法找到或打开设备 {#connect}

??? failure "扫描不到从夹爪"
    - 接好 USB 与 24V，`lsusb` 中应有 `1a86:55d2`，否则换线缆或 USB 口。
    - 完成[主机配置](setup.md#host)。
    - 关闭数采及其他占用夹爪的程序后重新扫描。
    - 仍显示 `Role.Unknown` 或序列号为空时，联系[技术支持](../common/reference.md#support)。

??? failure "报错 `2 plugged-in grippers report side=Left`"
    同侧同时连接了主、从夹爪。改用从夹爪完整序列号，例如 `follower_status.py TCGU01A24A0001s`。

??? failure "报错 `从爪固件版本过低,必须升级后才能使用本 SDK`"
    固件低于 1.2.5。[升级夹爪固件](firmware.md#mcu-ota)后断电重启。

??? failure "提示 `从爪固件 ... 低于 1.2.11` 或 `follower firmware ... is below 1.2.11`，或控制中突然不响应、夹持力下降"
    旧固件在控制串口溢出后收不到命令。[升级夹爪固件](firmware.md#mcu-ota)到 1.3.3 后断电重启。

??? failure "`hello()` 显示的版本不是 0.5.2，或 `import` 报错"
    未激活正确环境、SDK 未重新编译，或子模块未更新。

    - 单独安装的 SDK：新开终端执行 `mamba activate taccap`，在 `TacCap-Gripper` 目录重新[编译安装](setup.md#build)。
    - PC 版数采环境：按[仓库与子模块更新](../pc/versions.md#repo-update)把 SDK 子模块切到 v0.5.2 并重跑安装脚本。只执行 `git submodule update` 会回到 v0.1.6 固定的 v0.5.1。克隆见[克隆仓库与子模块](../pc/install.md#22)。

## 自检异常 {#self-check}

??? failure "报错 `gripper config is not calibrated`"
    上电自动标定未完成（爪子被遮挡或 24V 未接）。清除障碍、接好 24V 后断电重启，待自动开合一次后重试。

??? failure "数据帧率明显低于 100Hz，或未显示 `OK`"
    关闭其他占用夹爪的程序，更换线缆或 USB 口，断电重启后重新自检。

??? failure "`get_spec()` 显示的电机型号不是 RS00"
    停止使用，联系[技术支持](../common/reference.md#support)。

??? failure "打开时警告电机 CAN ID 不符，或力位控制夹不紧"
    电机 CAN ID 须为 17（左）/ 18（右），而非出厂默认的 127。联系[技术支持](../common/reference.md#support)设置。

## 启动控制时报错 {#start-errors}

??? failure "报错 `ValueError: ... exceeds ...` 或 `RuntimeError: ... stored motor startup torque limit ...`"
    配置中的力矩超出电机额定值。用 `for_spec(g.motor.get_spec())` 生成配置，夹持力不超过 3.6N·m。仍报错时联系[技术支持](../common/reference.md#support)。

??? failure "刚上电时报错 `SysBusy`，或电机无响应"
    夹爪在上电后约 10 秒内自动标定。等自动开合一次并停止后再开始控制。

## 运动中出现故障 {#fault}

??? failure "控制器进入 `FAULT`"
    查看 `c.snapshot().fault_reason`：

    - `motor status stream stale`：数据中断，通常是 USB 断开或 24V 掉电。检查接线后断电重启。
    - `motor status reports a fault`：运行 `print(g.motor.fault_report())` 查看详情。
    - 其他：记录报错原文。

    排除后调用 `g.motor.clear_fault()` 和 `c.reset()` 继续。反复出现时联系[技术支持](../common/reference.md#support)，附上 `fault_report()` 的输出。

??? failure "夹持硬物时夹爪突然松开，USB 断开"
    固件过旧，运动安全包络未生效。断电重启，[升级固件](firmware.md#mcu-ota)，再按[运动自检](setup.md#motion-check)确认显示 `ENFORCED`，并确认 24V 适配器符合规格。

??? failure "长时间夹持后夹持力下降"
    电机发热后固件自动降低输出，属保护机制。降低夹持力或缩短夹持时间，见[运动控制](control.md#force-position)。

??? failure "启动其他脚本后，正在控制的夹爪松开"
    脚本启动时扫描设备会中断控制程序。控制期间不要启动其他夹爪程序或示例脚本。
