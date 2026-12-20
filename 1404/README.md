# PS4 14.04 / GoldHEN 2.4b19 — extracted from supplied archive

- Firmware is **14.04**, not 14.4.
- Includes the supplied 14.04 GoldHEN payload (`host/src/ps4/payload.bin`) and JavaScript needed by the 14.04 route.
- Other-firmware payloads and the old `host/src/` Afterglow implementation were excluded; the UI limits execution to 14.04.
- GoldHEN payload SHA-256: `7d5985ae6ffd22d66f2a25dd56d0ce3212f87fdd4e67bd7d309401bba2991870`; original archive labels it **GoldHEN v2.4b19**.
- **NOT VERIFIED AS A WORKING JAILBREAK HOST.** The original ZIP did not include `host/payload.bin`, `host/patches/` and `host/bin/hen_1404.bin` which portions of its 14.04 code refer to. Some are conditional/diagnostic but this package may fail at runtime; no PS4 hardware testing performed.
- The supplied README states PS4 Pro on 14.04 is not supported in this project.
- The original implementation is retained for reference; only the 14.04 UI limit, labels and AppCache list were adjusted. Do not upload this expecting guaranteed execution.
- Original source AGPL-3.0, see LICENSE.
