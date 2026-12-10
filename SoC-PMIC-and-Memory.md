# SoC, PMIC and memory

## Platform identity

**Confirmed on device, November 2026.** The chip marking and Linux CPU
identification are both MDM9207. The inspected cellular front end includes
a Skyworks module marked 77910.

**Offline analysis.** The ARMv7 platform sources and boot artifacts use
MDM9607-family names. The name describes the BSP family in these artifacts
and does not replace the physical chip identification.

![Qualcomm SoC model marking](images/soc-marking.jpg)

| Cellular power amplifier | RF front-end layout |
| --- | --- |
| ![Power amplifier inside its shield compartment](images/rf-power-amplifier.jpg) | ![Board area inside the RF shield frame](images/rf-front-end.jpg) |

## Memory

**Confirmed on device.** The board has an ESMT FM6BD2G1GA-2.5BLCE memory
package. The logs show 128 MiB of configured memory and NAND pages of
2048 bytes with 64 bytes of out-of-band space.

**Offline analysis.** Part identification gives 256 MiB NAND and 128 MiB
mobile DDR2 in one package. The live device tree declares 128 MiB.
The observed Linux MemTotal was about 61 MiB. Firmware-reserved regions,
including modem memory, account for part of the difference.

![Memory package beneath the shield frame](images/memory-package.jpg)

## Power observations

**Confirmed on device, November 2026.** OEM sysfs exposed USB present and
online flags, battery presence and voltage, and charging-related flags.
The inspection did not find standard battery capacity or status attributes
on the tested build. Charging-enabled is a control state, not a direct
measurement of current flowing into the battery.

**Open.** The exact PMIC pad functions and the time to observe external
power loss while the modem stays registered remain unverified.
