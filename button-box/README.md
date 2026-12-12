# Button Box Firmware

Firmware binaries and changelog for the **Button Box** device family.

---

## Hardware Variants

| Folder | Device Model | Description |
| :--- | :--- | :--- |
| **[`v1/`](v1/)** | **Button Box V1** | 16-button matrix, 4 rotary encoders, RYG status LEDs ([Documentation](https://andras3189.github.io/v1/en/devices/button-box-v1/)) |

---

## Changelog

### v1.3.0

#### New Features
- **Device Log Page (`/log`):** New **Log** menu item on the web portal showing the latest firmware messages with the device uptime, updated every second while the page is visible. The log level (`Error`, `Warning`, `Info`, `Debug`, default: `Info`) is selectable on the page and saved. The raw log is available as plain text at `/log/data`. The log is kept in memory: about 60 lines, lost on power loss ([Documentation](https://andras3189.github.io/v1/en/modules/settings/#device-log)).
- **Automatic Firmware Rollback:** A firmware installed via `/update` becomes permanent only after it has run for 60 seconds with a working web portal. If the device crashes, freezes or loses power before that, it boots the previous firmware again ([Documentation](https://andras3189.github.io/v1/en/how-to/firmware-update/#automatic-rollback)).
- **Wi-Fi Power Saving Setting:** Wi-Fi modem power saving can be switched off with *Wi-Fi Power Saving (Modem Sleep)* under *Wi-Fi Settings* on `/settings` (default: enabled); switching it off may reduce network latency ([Documentation](https://andras3189.github.io/v1/en/modules/wifi/#settings)).
- **Optional NTP Servers:** *NTP Server 2* and *NTP Server 3* under *NTP Settings* on `/settings` are optional and empty by default; only *NTP Server 1* is required ([Documentation](https://andras3189.github.io/v1/en/modules/time/#settings)).
- **NTP Information on `/info`:** The *NTP Information* section shows the last successful built-in SNTP sync and the countdown to the next one ([Documentation](https://andras3189.github.io/v1/en/modules/time/#web-ui-info-page)).

#### Fixes & Improvements
- **MQTT SSL Default:** Without a saved value, the web portal showed *Use SSL* checked while the device connected without SSL, so saving the settings switched SSL on unnoticed; both now default to disabled.
- **Log Noise:** NTP errors are logged only once until the connection recovers, and the Wi-Fi/MQTT state changes are logged instead of LED colors.

#### Upgrade Notes & Rollback
- Upload the `.bin` file for your hardware variant via the device web portal (`http://<DEVICE_IP>/update`), and do not unplug the device in the first minute after the update.
- **NTP fallback servers:** If the NTP settings were never saved on the device, *NTP Server 2* and *NTP Server 3* are empty after upgrading (previously `time.nist.gov` and `time.cloudflare.com` were used). Enter them under *NTP Settings* on `/settings` if you want fallback servers.
- **Breaking (MQTT):** `system.unixTimestamp` in `<topic>/status` is now in **milliseconds** (was seconds). Update the MQTT consumers (e.g. openHAB items, rules) that read it.

---

### v1.2.0

#### New Features
- **Web Admin Interface Authentication (HTTP Basic Auth):** Added optional HTTP Basic Authentication under the new *Web Admin Interface* section on `/settings`, allowing an administrator username and password to be configured to protect the device web portal and OTA update endpoints.

#### Fixes & Improvements
- **Native ESP-IDF HTTP Server (`esp_http_server`):** Replaced the synchronous Arduino `WebServer` with ESP-IDF's native HTTP server running in its own background task and `esp_timer`-based deferred reboots. Web portal requests no longer block the main loop, HTML pages are streamed in chunks without dynamic `String` allocations, POST forms are parsed in-place, and `/favicon.ico` now returns `204 No Content`.
- **Flash Wear Reduction on Save:** Configuration values in NVS (`Preferences`) and the MQTT CA certificate in LittleFS (`/mqtt_ca.crt`) are now written only when their value actually changes.
- **HTML Escaping on `/settings` and `/info`:** All rendered setting values and device information fields are now HTML-escaped (`&`, `<`, `>`, `"`, `'`), preventing broken inputs when field values contain special characters.
- **64-bit Uptime & `millis()` Rollover Fixes:**
  - Fixed `<topic>/telemetry` `uptime` counter wrapping around after ~49.7 days by switching from 32-bit `millis()` to the 64-bit hardware timer (`esp_timer_get_time()`).
  - Fixed timestamp comparisons to handle 32-bit `millis()` overflow safely.

#### Upgrade Notes & Rollback
- Upload the `.bin` file for your hardware variant via the device web portal (`http://<DEVICE_IP>/update`).
- By default, web admin authentication remains disabled after upgrading; you can enable it and set an administrator username and password under *Web Admin Interface* on the `/settings` page.
- If you need to revert for any reason, you can flash the **v1.1.0** `.bin` from your model's folder back at any time via `/update`.

---

### v1.1.0
- Initial release:
  - 16-button matrix (4x4) with click, double-click, and long-press events over MQTT.
  - 4 incremental rotary encoders with direction and step reporting.
  - Red / Yellow / Green (RYG) status indicator LEDs.
  - Wi-Fi (with AP setup mode and mesh roaming), MQTT (with SSL/TLS support), NTP time synchronization, and web configuration/OTA portal.
