# Button Box Firmware

Firmware binaries and changelog for the **Button Box** device family.

---

## Hardware Variants

| Folder | Device Model | Description |
| :--- | :--- | :--- |
| **[`v1/`](v1/)** | **Button Box V1** | 16-button matrix, 4 rotary encoders, RYG status LEDs ([Documentation](https://andras3189.github.io/v1/en/devices/button-box-v1/)) |

---

## Changelog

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
- If you need to revert for any reason, you can flash the **v1.2.0** `.bin` from your model's folder back at any time via `/update`.

---

### v1.1.0
- Initial release:
  - 16-button matrix (4x4) with click, double-click, and long-press events over MQTT.
  - 4 incremental rotary encoders with direction and step reporting.
  - Red / Yellow / Green (RYG) status indicator LEDs.
  - Wi-Fi (with AP setup mode and mesh roaming), MQTT (with SSL/TLS support), NTP time synchronization, and web configuration/OTA portal.
