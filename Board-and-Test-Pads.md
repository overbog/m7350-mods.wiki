# Board and test pads

## Board

**Confirmed on device, November 2026.** The PCB label identifies M7350(EU)
v5.2 and revision 2FA-1. The cellular RF front end, central Qualcomm SoC and
memory package sit in separate shield regions. The Wi-Fi area is on the
display side by a printed antenna. The specimen has SIM and microSD
slots, a display, side buttons and battery spring contacts.

## Pad observations

**Confirmed on device.** The close-up by the USB area shows a bottom pad
pair identified during the teardown as USB D+/D−. Two pads near the PMIC
have no measured signal assignment. The SoC-area close-up shows one
upper pad and part of a right-side pad. Two further pads were reported
beneath the left shield frame. The available photo does not show both.

| USB and PMIC area | SoC area |
| --- | --- |
| ![USB and PMIC-area pad close-up](images/pmic-usb-pads.jpg) | ![Upper and partially visible right SoC pads](images/soc-shield-pads.jpg) |

## UART

**Offline analysis.** The saved Linux command line names
`ttyHSL0,115200,n8`. The console configuration is consistent with 115200 baud,
8N1. A pin number in a source file does not establish a PCB pad position.

**Open.** No physical UART pinout, logic voltage or early boot serial
capture has been verified. Pad count, nearby components and photographs
from other revisions do not establish UART. Connecting a transmitter or
power lead to an unassigned pad risks damage.
