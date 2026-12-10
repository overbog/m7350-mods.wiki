# LTE and SMS

## LTE and modem services

**Confirmed on device.** The reference build uses `rmnet_data0` for
the observed mobile IPv4 path. The OEM filesystem contains Qualcomm
QMI libraries, client tools and serial-multiplexer device nodes.
The OEM `mobile` daemon and SMS web pages were present.

**Offline analysis.** The OEM service handles WMS indications,
acknowledgments and multipart assembly. SQLite `/data/config/SMS.db`
stores application messages. The `sms` and `raw` tables include
decoded message fields and metadata. The OEM frontend has separate
actions for reading, sending, deleting, marking read and querying
send status.

**Open.** The precise inbound policy for SIM versus modem storage and
the coexistence of a second WMS client with the OEM daemon were not
proved. Presence of serial-multiplexer nodes does not identify a usable
AT interface.

## Mod coexistence

**Confirmed on device, November 2026.** The mod's local SQLite read-only
backend saw inbox rows without changing read flags or opening an OEM
web session. The tested host-down rule submitted one SMS and receipt was
confirmed. See the [public SMS guide](https://github.com/overbog/m7350-mods/blob/main/docs/sms-automations.md)
for rule and API usage.

**Offline analysis.** The OEM library exposes native SMS send and
result functions. Their presence does not establish a safe independent
caller. The native send path and a power-loss SMS remain **open**.
