# Networking and USB

## OEM layout

**Confirmed on device, reference firmware.** The normal USB identity
`2357:0005` exposes RNDIS and mass storage. The OEM IPv4 gateway is
`192.168.0.1`. In Factory, `rndis0` and `wlan0` belong to
`bridge0`. One saved OEM firewall readback showed a DROP policy on
INPUT and explicit allowances for the local bridge and established flows.
The rule listing describes a specific runtime state.

## USB roles with the mod

**Confirmed on device, November 2026.** The tested Home profile can
assign the USB port to different bridges. Its L2 role needs the profile's
L2 tunnel enabled.

| Mode or USB role | USB interface membership | Path |
| --- | --- | --- |
| Factory | bridge0 | OEM LTE gateway |
| Home, L3 | bridge0 | Routed VPN |
| Home, L2 | bridge2 | Remote Ethernet over VXLAN |
| Home, LTE | bridge3 | Direct LTE, local gateway `192.168.4.1` |

**Confirmed on device.** A mode transition can move RNDIS to a bridge
with a different IPv4 subnet. Tests observed stale neighbor state and
separately a stale DHCP lease. A gateway announcement can refresh a
neighbor entry but does not force the client to renew its lease.

## Tagged frames

**Offline analysis.** The OEM RNDIS receive code limits Ethernet frames
to 1514 bytes before FCS. With one tag that leaves 1496 bytes of payload
within this limit. Host-side transport and kernel VLAN support are
different questions.

**Confirmed on device, 10 November 2026.** One tagged frame was seen in
the completed USB OUT capture. Untagged controls received replies. The
tagged request did not. No return tag was observed.

**Open.** Delivery of that tagged frame to the gadget's network stack,
and preservation of tags in both directions, were not established.
For OEM 802.1Q support see [[Firmware and Kernel|Firmware-and-Kernel]].
