# Boot chain and recovery

## Evidence from the running unit

**Confirmed on device, 6 November 2026.** A normal reboot briefly exposed
the LK fastboot interface at USB ID `18d1:d00d`. Read-only queries
reported platform family MDM9607 and kernel name LK. The bootloader's own
device-info response reported locked and not tampered. The unit returned
to OEM USB networking and web service on its own.

**Open.** The query supplied no unique installed LK build identifier or
independent fuse evidence. A reported maximum download size of 69 MiB
does not establish a safe memory budget for a boot image. No image upload
or custom boot was attempted.

## SBL and LK reference images

**Offline analysis.** The saved SBL image contains a multi-stage handoff
with secure-world work before the application bootloader on the examined
path. An offline watchdog analysis identifies a path in that image.
Runtime reachability through every reset mode and the cause of the
observed spontaneous resets remain **open**.

**Offline analysis.** Build 181220's examined update archive does not
include `appsboot.mbn`. Build 201019 contains the same LK candidate as the
examined service archive. The installed `aboot` bytes were not captured.
The candidate builds are therefore references for analysis.

## Recovery limits

**Confirmed on device.** After the NAND read stall, removing battery
power and then starting the unit restored OEM access. A charging screen
or USB enumeration alone was insufficient to show that OEM Linux had
returned. This was recovery from a hang, with no flash restore.

**Open.** A write-free fastboot hold and exit, a custom RAM boot,
an EDL recovery path and a full flash restore were not validated.
Bootloader reference images may change persistent state. Do not use
them as a recovery procedure for this specimen.
