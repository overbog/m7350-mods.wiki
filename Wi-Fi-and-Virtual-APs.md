# Wi-Fi and virtual APs

## Radio identification

**Confirmed on device.** The SDIO radio reports vendor/device
`024c:818b`. The OEM driver is `rtl8192es.ko`. The package
marking was not legible in the teardown.

## OEM and alternate driver results

**Confirmed on device, 7 November 2026.** The OEM driver exposed
`wlan0`. The tested OEM interface did not produce a second usable AP.
This result is limited to the firmware and control paths tested.

**Offline analysis.** Candidate GPL driver trees exposed VAP-related
code, but those sources did not reproduce the OEM module for the tested
kernel. The project adapted a separate Realtek driver tree to the
platform. See the [source build](https://github.com/overbog/m7350-mods/blob/main/docs/source-build.md)
for provenance and required inputs.

**Confirmed on device.** An early alternate-driver build exceeded the
available memory during initialization. Later reduced builds brought
up a root AP and VAP with simultaneous client associations. Both
SSIDs were visible when MBSSID was enabled before bringing up the
parent AP. Interface creation alone had not established RF visibility.
See the [development journal](https://github.com/overbog/m7350-mods/blob/main/docs/development.md)
for the development history.

**Inferred.** The alternate driver source suggests that late MBSSID
enablement can skip initialization needed by the root AP. The bench
observations support this explanation without proving the register state.

**Open.** Maximum stable AP and client counts, long-duration behavior
under memory pressure and behavior across all board variants remain
unmeasured.
