# Network and console access

There are two ways to open the XTac UMI Collector console (below, "the console"): the recommended one is to connect the bundled tablet to the backpack hotspot; you can also cable the tablet to the backpack, which can put both on the site Wi-Fi.

## Identifying the unit: by its label, not by IP {#label}

![The body label: SN, Wi-Fi name, password, IP and mDNS address](../assets/product/backpack-label.webp){ width="420" }

The body label shows the SN, hotspot name and password, IP and mDNS address.

- **Hotspot IP**: `192.168.44.1` is the hotspot's fixed address, usable only on this unit's own hotspot.
- **Site network IP**: differs per unit and changes; never write it into a fixed procedure or configuration file.
- **Identifying a unit**: always by SN (System → [Device information](system.md#device-info)) and hotspot name.

## Recommended: the backpack hotspot {#softap}

1. Join the backpack hotspot from the bundled tablet (or a phone or computer); its name and password are on the body label.
2. Open `http://192.168.44.1` in a browser.

- From Collector 0.5.0, the hotspot is enabled during initial network setup. After you use "Turn on hotspot" in System → [Network / Setup](system.md#wifi), the device remembers it; you can also reach the console with the [tablet over USB](#tablet) first and turn it on there.
- The hotspot is 5GHz only; 2.4GHz-only devices will not see it.
- **iOS / Safari**: type the full `http://` prefix in the address bar.
- **Several backpacks**: check the hotspot name against the body label before joining.
- **No network hopping**: turn off auto-join for other saved networks.

## Alternative: the tablet over USB {#tablet}

Cable the tablet to the backpack's front `HOST1` or `HOST2` port and unlock it. The backpack opens System → Network / Setup on the tablet by itself, with no Wi-Fi to join and no address to type.

![The Network / Setup page the tablet opens over USB](../assets/backpack/tablet-usb-network-settings-en.webp)

- The bundled tablet is authorized on the production line and works as soon as it is plugged in.
- After a tablet factory reset or revoked USB debugging authorization, the page no longer opens; re-authorize as in [Troubleshooting](troubleshooting.md#tablet-adb).

### Putting the backpack on Wi-Fi from the tablet {#tablet-wifi}

Pick the site's 5GHz Wi-Fi on this page and enter its password; the backpack and the tablet **join it together**. Once the backpack is confirmed on the same network, the tablet switches to the backpack's Wi-Fi address automatically and you can unplug the USB cable.

## Device name {#mdns}

On the same network, use the `http://xense-xxxxxx.local` on the label's last line. Rename or turn it off in System → [Network / Setup](system.md#wifi). Windows and some Android phones cannot resolve `.local` names; use the IP from the [network drop-down](#status) instead.

## Joining a site network {#lan}

### Wired {#wired}

- Connect the backpack's Ethernet port to a router LAN port; computers on the same router use the wired IP in the [network drop-down](#status) or the device name.
- **Ubuntu computers**: turn on the Wired switch in the system settings.

![The Ubuntu wired network switch](../assets/backpack/ubuntu-wired.webp){ width="480" }

Set a static IP only when there is no DHCP (backpack cabled straight to a computer) or IT requires a fixed address; see System → [Wired IP](system.md#wifi-wired).

### Site Wi-Fi {#site-wifi}

The backpack only supports 5GHz Wi-Fi.

- **Easiest**: [Wi-Fi setup from the tablet over USB](#tablet-wifi), which joins both together.
- **Backpack alone**: System → [Joining site Wi-Fi](system.md#wifi-site).

## Checking the current network state {#status}

The IP drop-down at the left of the top bar gathers every way into this unit; check it first after a network change.

- **Contents**: the wired IP, the wireless IP and the hotspot it is joined to, its own hotspot's SSID / password / gateway, and the mDNS device name.
- **Collapsed**: shows only the first available address in the order wired > wireless > hotspot; click to see them all.

![The top-bar network drop-down](../assets/backpack/network-dropdown-live-en.webp){ width="320" }

## Choosing a method by scenario {#choose}

| Scenario | Recommended method |
|---|---|
| Everyday collection with the bundled tablet | [Plug the tablet into USB](#tablet); the backpack opens the console for you |
| Lab or fixed workstation with your own router | [Wired](#wired) to a router LAN port, then use the address in the [network drop-down](#status) |
| Customer site, uncontrolled network | [Tablet over USB](#tablet), or turn on the [hotspot](#softap) |
| Site has 5GHz Wi-Fi and several people need access | Use the tablet to [put the backpack on the site Wi-Fi](#site-wifi); PCs on that network reach it directly |
| Backpack wired directly to a laptop, no router | A [static IP](#wired) on the same subnet at each end |

## Still cannot connect {#ssh}

!!! warning "Do not log in to the device back end or change the system configuration yourself"
    The console cannot show those changes, and a bad configuration can lock you out of the device, even through the hotspot.

If you still cannot connect after this page and [Troubleshooting](troubleshooting.md#connect), send [technical support](../common/reference.md#support) the body-label SN, which way in you used (hotspot / device name / wired IP), the addresses in the [network drop-down](#status) and a screenshot of the error.
