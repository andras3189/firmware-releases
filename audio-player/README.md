# Audio Player Firmware

Firmware binaries and changelog for the **Audio Player** device family.

---

## Hardware Variants

Choose the folder matching your hardware revision (you can verify your model on the device web portal under `/info`):

| Folder | Device Model | Description |
| :--- | :--- | :--- |
| **[`v0/`](v0/)** | **Audio Player V0** | 12V prototype hardware with onboard SHT40 sensor & RGB LED ([Documentation](https://andras3189.github.io/v1/en/devices/audio-player-v0/)) |
| **[`v1/`](v1/)** | **Audio Player V1** | 5V PCB hardware with onboard SHT40 sensor & RGB LED ([Documentation](https://andras3189.github.io/v1/en/devices/audio-player-v1/)) |
| **[`v1s/`](v1s/)** | **Audio Player V1 S** | 5V PCB hardware without SHT40 sensor ([Documentation](https://andras3189.github.io/v1/en/devices/audio-player-v1s/)) |

---

## Changelog

### v1.4.0

#### New Features
- **High Precision Time Sync:** New *High Precision Time Sync* section on `/settings` (disabled by default). When enabled, the device measures the time from a single, preferably local NTP server every 10–60 seconds with outlier filtering, and scheduled playback (`startAt`) uses this time, so playback starts at the same moment on multiple devices. Its status is shown on `/info`, and `<topic>/telemetry` gets the `rtt` and `td` fields (ms) ([Documentation](https://andras3189.github.io/v1/en/modules/high-precision-time/)).
- **Device Log Page (`/log`):** New **Log** menu item on the web portal showing the latest firmware messages with the device uptime, updated every second while the page is visible. The log level (`Error`, `Warning`, `Info`, `Debug`, default: `Info`) is selectable on the page and saved. The raw log is available as plain text at `/log/data`. The log is kept in memory: about 490 lines, lost on power loss ([Documentation](https://andras3189.github.io/v1/en/modules/settings/#device-log)).
- **Automatic Firmware Rollback:** A firmware installed via `/update` becomes permanent only after it has run for 60 seconds with a working web portal. If the device crashes, freezes or loses power before that, it boots the previous firmware again ([Documentation](https://andras3189.github.io/v1/en/how-to/firmware-update/#automatic-rollback)).
- **Wi-Fi Power Saving Setting:** Wi-Fi modem power saving can be switched off with *Wi-Fi Power Saving (Modem Sleep)* under *Wi-Fi Settings* on `/settings` (default: enabled); switching it off may reduce network latency ([Documentation](https://andras3189.github.io/v1/en/modules/wifi/#settings)).
- **Optional NTP Servers:** *NTP Server 2* and *NTP Server 3* under *NTP Settings* on `/settings` are optional and empty by default; only *NTP Server 1* is required ([Documentation](https://andras3189.github.io/v1/en/modules/time/#settings)).
- **NTP Information on `/info`:** The *NTP Information* section shows the last successful built-in SNTP sync and the countdown to the next one ([Documentation](https://andras3189.github.io/v1/en/modules/time/#web-ui-info-page)).

#### Fixes & Improvements
- **Audio Distortion on Loud Parts:** The audio was sent to the amplifier in left-justified format instead of I2S, so every sample arrived shifted by one bit: the signal was doubled and samples above half scale wrapped around, which distorted loud music and high volume. Playback is now clean up to full scale.
- **Task Watchdog for Audio and File Storage:** A hung playback, download or file operation now restarts the device instead of leaving it silent.
- **Audio State Races:** Fixed a `stop` command that could be overwritten by the running audio task, and state changes that could be lost between two quick commands.
- **Download CPU Usage:** Download and upload loops now yield while waiting for data, so they no longer keep a CPU core busy.
- **MQTT SSL Default:** Without a saved value, the web portal showed *Use SSL* checked while the device connected without SSL, so saving the settings switched SSL on unnoticed; both now default to disabled.
- **Log Noise:** NTP and SHT40 sensor errors are logged only once until the connection or the reading recovers, and the Wi-Fi/MQTT state changes are logged instead of LED colors.

#### Upgrade Notes & Rollback
- Upload the `.bin` file for your hardware variant via the device web portal (`http://<DEVICE_IP>/update`), and do not unplug the device in the first minute after the update.
- **NTP fallback servers:** If the NTP settings were never saved on the device, *NTP Server 2* and *NTP Server 3* are empty after upgrading (previously `time.nist.gov` and `time.cloudflare.com` were used). Enter them under *NTP Settings* on `/settings` if you want fallback servers.
- **Volume:** Because of the audio format fix, the same volume setting is about **6 dB quieter** than before (the previous firmware doubled the signal). Raise the volume if needed: it now plays clean up to the maximum.
- **Synchronized playback:** High precision time sync is disabled after upgrading; enable it and set a local NTP server under *High Precision Time Sync* on `/settings`.
- **Breaking (MQTT):** `system.unixTimestamp` in `<topic>/status` is now in **milliseconds** (was seconds). Update the MQTT consumers (e.g. openHAB items, rules) that read it.

---

### v1.3.0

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

### v1.2.0

#### New Features
- **MP3 Playback Support (`.mp3`):** In addition to WAV, MP3 files can now be played from internal flash storage (`playFile`) and remote HTTP/HTTPS URLs (`playHost`).
- **Extended WAV Support (`.wav`):** Added support for 8-bit, 16-bit, 24-bit, and 32-bit integer PCM, as well as 32-bit IEEE float WAV files (mono and stereo), including extended headers and arbitrary RIFF metadata chunks.
- **Pause & Resume (`pause` / `resume`):**
  - The `<topic>/command/audio` topic now accepts `pause` and `resume` commands alongside `stop`.
  - Added `"paused": true/false` to the `audio` object in `<topic>/status` JSON messages.
- **Time-based Prebuffer Settings (`ms`):** Local file and URL stream prebuffer settings in the web portal are now configured in milliseconds (`ms`) instead of bytes (default: `500 ms` for local files, `2000 ms` for network streams).

#### Fixes & Improvements
- **Audio Fade & Volume:** Dynamic fade-in/fade-out scaling based on sample rate and channel count (synchronized across stereo channels); fixed volume decrement underflow and negative MQTT volume handling.
- **HTTP & Buffering Reliability:** Enforced `206 Partial Content` validation on HTTP `Range` resume and fixed false stream read timeouts while the ring buffer is full.
- **Telemetry Error Counters:** Replaced `audio_buf_errors` in `<topic>/telemetry` with separate `audio_in_errors` (download errors) and `audio_out_errors` (playback/decode errors) counters.
- **File Storage Module:** Prevented concurrent file operations, guaranteed final status publication on upload completion (`remaining: 0`), and ensured proper stream closure on invalid `Content-Length`.

#### Upgrade Notes & Rollback
- Upload the `.bin` file for your hardware variant via the device web portal (`http://<DEVICE_IP>/update`).
- After upgrading, verify the prebuffer values (`ms`) under *Audio Settings* on the `/settings` page.
- If you need to revert for any reason, you can flash the **v1.1.0** `.bin` from your model's folder back at any time via `/update`.

---

### v1.1.0
- Initial release:
  - 10-sink priority WAV audio playback from internal LittleFS flash storage (`playFile`) and HTTP/HTTPS streams (`playHost`), with scheduled start (`startAt`).
  - Onboard LittleFS file storage management (`upload`, `delete`, `list`) via MQTT.
  - Wi-Fi (with AP setup mode and mesh roaming), MQTT (with SSL/TLS support), NTP time synchronization, SHT40 sensor telemetry (v0/v1), RGB status LED, and web configuration/OTA portal.
