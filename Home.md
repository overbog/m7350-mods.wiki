# TP-Link M7350(EU) v5.2 reference

**Confirmed on device, November 2026.** The inspected PCB is marked M7350(EU)
v5.2. The OEM web API identifies the hardware family as v5.0. The installed
software was 1.0.10 Build 181220 Rel.1066n with Linux 3.18.20. The web API
label does not establish interchangeability between board revisions.

This wiki describes one specimen. Pages use these evidence labels:

- **Confirmed on device** means a physical observation or live readback.
- **Offline analysis** means inspection of saved firmware, source or bench captures.
- **Inferred** means an interpretation with remaining uncertainty.
- **Open** means the result has not been established for this specimen.

Start with [[Disassembly]], [[Board and Test Pads|Board-and-Test-Pads]] or
[[Firmware and Kernel|Firmware-and-Kernel]]. See the project's
[build guide](https://github.com/overbog/m7350-mods/blob/main/docs/build-and-test.md)
and [device bench results](https://github.com/overbog/m7350-mods/blob/main/docs/bench-results.md)
for mod installation and measured behavior.

**Confirmed on device.** The mod retains the OEM kernel and services.
Keep the router on an isolated segment. See the project's
[security limitations](https://github.com/overbog/m7350-mods#readme).
