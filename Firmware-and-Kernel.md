# Firmware and kernel

## Reference release

**Confirmed on device, November 2026.** OEM status reports
1.0.10 Build 181220 Rel.1066n. The saved kernel banner identifies
Linux 3.18.20, GCC 4.9.2, PREEMPT and a 20 December 2018 build date.

**Offline analysis.** The reference archive's entire 4,524,032-byte
`boot.img` matched the prefix of the saved boot partition; the trailing
partition padding was not compared. Later 200330 and 201019 archives were inspected
offline. Their presence does not establish compatibility of their
bootloader or modules with a live specimen. See the
[archive catalog](https://github.com/overbog/m7350-mods/blob/main/docs/archives.md).

## OEM feature inventory

| Finding | Evidence |
| --- | --- |
| PPP, IPv4 XFRM core, AES, policy routing, filter and NAT are present | **Offline analysis** of saved OEM config |
| L2TP PPP components ship as modules | **Offline analysis** of the saved module inventory |
| ESP, XFRM user control and several supporting crypto facilities are absent from the stock configuration | **Offline analysis** of saved OEM config |
| Generic TUN and standard 802.1Q support are unset | **Offline analysis** of saved OEM config |
| Loading modules is supported. A matching version string alone does not establish ABI compatibility | **Offline analysis** of config, exports and module comparison |

## Extending the kernel

**Offline analysis.** Building 802.1Q externally failed against the
matching config because `struct net_device` lacks the VLAN field and
the OEM receive path uses a stub. A module build with a different config
cannot establish that the running kernel supports VLAN termination.

**Confirmed on device.** A separately prepared IPsec module set and
userspace established a bench VPN on the OEM kernel. This observation
applies to the tested artifacts. See the
[source build](https://github.com/overbog/m7350-mods/blob/main/docs/source-build.md)
for the current build inputs and test boundaries.
