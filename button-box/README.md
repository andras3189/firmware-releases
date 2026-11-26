# Button Box Firmware

Firmware binaries and changelog for the **Button Box** device family.

---

## Hardware Variants

| Folder | Device Model | Description |
| :--- | :--- | :--- |
| **[`v1/`](v1/)** | **Button Box V1** | 16-button matrix, 4 rotary encoders, RYG status LEDs ([Documentation](https://andras3189.github.io/v1/en/devices/button-box-v1/)) |

---

## Changelog

### v1.1.0
- Initial release:
  - 16-button matrix (4x4) with click, double-click, and long-press events over MQTT.
  - 4 incremental rotary encoders with direction and step reporting.
  - Red / Yellow / Green (RYG) status indicator LEDs.
  - Wi-Fi (with AP setup mode and mesh roaming), MQTT (with SSL/TLS support), NTP time synchronization, and web configuration/OTA portal.
