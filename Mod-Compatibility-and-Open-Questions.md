# Mod compatibility and open questions

## Established on the specimen

| Capability | Status and scope |
| --- | --- |
| VPN without replacing Linux | **Confirmed on device, November 2026.** L2TP over IPsec brought up PPP. Selected trials also carried remote LAN DHCP and traffic over VXLAN. |
| Separate AP roles | **Confirmed on device.** Routing, bridged traffic and direct LTE were exercised in specific profiles. Radio startup ordering and memory limits matter. |
| Installation and return to OEM | **Confirmed on device.** A bench install persisted across reboot and removal restored the OEM web interface and network mode. See the published test notes for which versions were tested. |
| SMS gateway | **Confirmed on device.** Read-only inbox polling and a host-down alert were tested. The gateway is an application extension to the OEM SMS service. |

See the [bench results](https://github.com/overbog/m7350-mods/blob/main/docs/bench-results.md)
and [build and test guide](https://github.com/overbog/m7350-mods/blob/main/docs/build-and-test.md)
for installation, runtime provenance and results by test configuration.

## Remaining questions

- **Open.** The complete flash backup and restore, physical UART TX
  and logic voltage, exact installed LK, and a safe custom RAM boot.
- **Open.** A working OpenWrt port. **Offline analysis** found some
  upstream platform building blocks, but the examined tree did not
  provide a working board definition, modem integration and radio port.
- **Open.** Cause of an intermittent PPP interruption that recovered
  automatically. A later bounded stability run did not reproduce it.
- **Open.** Behavior of all rebuilt binaries on hardware. Successful
  compilation and a passing host suite do not establish device equivalence.
- **Open.** Compatibility with other firmware releases and board revisions.
