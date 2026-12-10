# OEM userspace and web interface

## Process and file layout

**Confirmed on device, reference firmware.** The OEM web service runs
under lighttpd. The document root is `/WEBSERVER/www`. The OEM
`mobile` process runs alongside the web service. The browser loads
separate status, advanced settings and SMS templates.

**Offline analysis.** The saved web tree contains `web_cgi` and SMS pages
under `SMSHTML`. The browser makes authenticated requests to the OEM
backend. Its HTML and JavaScript identify page behavior, while native
daemons implement modem and configuration operations.

## Sessions and overlays

**Confirmed on device, November 2026.** A new OEM login could displace an
open web session. Automated polling that opened OEM sessions made the
browser lose its session. The later local read-only inbox backend
coexisted with a logged-in browser during a 15-minute test. All 90
inbox reads succeeded with zero observed OEM login requests from the
poller. A send still uses the OEM session path.

**Confirmed on device.** The mod can overlay selected files and remove
that overlay to expose the OEM web interface. That preserves the OEM
web stack. See the [bench results](https://github.com/overbog/m7350-mods/blob/main/docs/bench-results.md)
and [licensing notes](https://github.com/overbog/m7350-mods/blob/main/docs/licensing.md).

**Open.** These observations do not constitute a security audit of the
OEM web service or its authentication design.
