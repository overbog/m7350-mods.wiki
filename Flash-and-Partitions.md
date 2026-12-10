# Flash and partitions

## Linux MTD inventory

**Confirmed on device, November 2026.** The running v5.2 specimen reported
these MTD entries with 128 KiB erase blocks. MTD entry size is not a
physical chip offset. The table gives neither offsets nor permissions.

| MTD | Name | Bytes | Read coverage |
| --- | --- | ---: | --- |
| 0 | sbl | 1,310,720 | Saved |
| 1 | mibib | 1,310,720 | Read stalled, zero bytes |
| 2 | efs2 | 12,582,912 | Untested |
| 3 | tz | 786,432 | Untested |
| 4 | rpm | 393,216 | Untested |
| 5 | aboot | 655,360 | Untested |
| 6 | boot | 8,257,536 | Saved |
| 7 | scrub | 12,451,840 | Untested |
| 8 | modem | 38,010,880 | Saved |
| 9 | misc | 10,616,832 | Saved |
| 10 | recovery | 8,126,464 | Saved |
| 11 | fota | 1,572,864 | Saved |
| 12 | recoveryfs | 15,859,712 | Saved |
| 13 | sec | 262,144 | Untested |
| 14 | system | 156,237,824 | Saved |

## Coverage and failure

**Confirmed on device.** The saved MTD copies exclude NAND out-of-band
data. One read from the live `mibib` partition stalled. USB remained
enumerated while web and shell requests stopped completing. Do not repeat
this read based on the table.

**Offline analysis.** The running root filesystem uses UBIFS on NAND.
Selected firmware components can be compared offline without mounting a
live flash device. An update package does not cover all partitions or
capture per-unit state.

**Inferred.** The saved NAND driver code makes a stalled descriptor while
the NAND lock is held a plausible cause of subsequent storage requests
blocking. No diagnostic trace confirmed that mechanism in the live hang.

**Open.** Complete NAND coverage, a consistent full-chip backup and a
verified restore remain unavailable.
