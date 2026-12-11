# 网络与控制台入口

打开 XTac UMI Collector 控制台（下称控制台）有两种方式：推荐用随箱平板连接背包热点；也可以用数据线把平板接到背包，同时让背包和平板接入现场 WiFi。

## 设备识别：看标签，不记 IP {#label}

![机身标签：SN、WiFi 名、密码、IP 与 mDNS 地址](../assets/product/backpack-label.webp){ width="420" }

机身标签印有 SN、热点名与密码、IP 及 mDNS 地址。

- **热点 IP**：`192.168.44.1` 是热点固定地址，只在连接本机热点时可用。
- **现场网络 IP**：每台设备不同且会变，不要写进固定流程或配置文件。
- **认机**：统一用 SN（系统 → [设备信息](system.md#device-info)）和热点名。

## 推荐方式：连接背包热点 {#softap}

1. 用随箱平板（或手机、电脑）连接背包热点，名称与密码见机身标签。
2. 在浏览器中访问 `http://192.168.44.1`。

- 自 Collector 0.5.0 起，首次配网时默认开启热点。在 系统 → [网络 / 配网](system.md#wifi) 点「开启热点」后设备会记住该设置；也可先[平板插 USB](#tablet) 进入控制台再开启。
- 热点只有 5GHz，仅支持 2.4GHz 的设备搜不到。
- **iOS / Safari**：地址栏必须输入完整的 `http://` 前缀。
- **多台背包**：连接前核对热点名与机身标签一致。
- **防止跳网**：关闭其他已保存网络的「自动连接」。

## 另一种方式：平板插 USB {#tablet}

用数据线把平板接到背包前面板 `HOST1` 或 `HOST2` 口并解锁平板，背包会自动在平板上打开 系统 → 网络 / 配网 页，无需连 WiFi 或输入地址。

![平板插 USB 后自动打开的网络 / 配网页](../assets/backpack/tablet-usb-network-settings.webp)

- 随箱平板已在产线授权，插上即用。
- 平板恢复出厂或撤销 USB 调试授权后不再自动打开，按[故障排查](troubleshooting.md#tablet-adb)重新授权。

### 用平板给背包配网 {#tablet-wifi}

在该页选择现场 5GHz WiFi 并输入密码，背包和平板**同时接入**。确认背包已在同一网络后，平板自动切换到背包的 WiFi 地址，即可拔掉 USB 线。

## 设备名访问 {#mdns}

同一网络下可用标签最后一行的 `http://xense-xxxxxx.local` 访问。改名或关闭在 系统 → [网络 / 配网](system.md#wifi)。Windows 与部分安卓手机无法解析 `.local`，改用[网络下拉](#status)里的 IP。

## 接入现场网络 {#lan}

### 有线接入 {#wired}

- 背包网口接路由器 LAN 口，同一路由器下的电脑用[网络下拉](#status)里的有线 IP 或设备名访问。
- **Ubuntu 电脑**：在系统设置里打开 Wired 开关。

![Ubuntu 有线网络开关](../assets/backpack/ubuntu-wired.webp){ width="480" }

仅在没有 DHCP（背包与电脑网线直连）或 IT 要求固定地址时配置静态 IP，见 系统 → [有线 IP](system.md#wifi-wired)。

### 现场 WiFi 接入 {#site-wifi}

背包只支持 5GHz WiFi。

- **最简单**：[平板插 USB 配网](#tablet-wifi)，背包和平板一起接入。
- **只配背包**：系统 → [连现场 WiFi](system.md#wifi-site)。

## 核对当前网络状态 {#status}

顶栏左侧的 IP 下拉汇总本机全部入口，换网后先看这里。

- **内容**：有线 IP、无线 IP 与所连热点、自身热点的 SSID / 密码 / 网关、mDNS 设备名。
- **折叠时**：只显示按 有线 > 无线 > 热点 取到的第一个可用地址，点开查看全部。

![顶栏网络下拉](../assets/backpack/network-dropdown-live.webp)

## 按场景选择接入方式 {#choose}

| 场景 | 推荐方式 |
|---|---|
| 日常采集，用随箱平板 | [平板插 USB](#tablet)，背包自动打开控制台 |
| 实验室 / 固定工位，自备路由器 | [有线](#wired)接路由器 LAN 口，用[网络下拉](#status)里的地址访问 |
| 客户现场，网络不可控 | [平板插 USB](#tablet)，或开启[热点](#softap) |
| 现场有 5GHz WiFi，多人同时访问 | 平板把背包[配上现场 WiFi](#site-wifi)，同网电脑直接访问 |
| 背包与笔记本网线直连，无路由器 | 两侧各配同网段[静态 IP](#wired) |

## 仍连不上 {#ssh}

!!! warning "不要自行登录设备后台或改动系统配置"
    控制台看不到这些改动，配置错误可能连热点入口都会失去。

按本页与[故障排查](troubleshooting.md#connect)处理后仍连不上，把机身 SN、所用入口（热点 / 设备名 / 有线 IP）、[网络下拉](#status)里的地址和报错截图发给[技术支持](../common/reference.md#support)。
