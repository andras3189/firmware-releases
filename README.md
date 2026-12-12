# ESP32 Smart Home Firmware Releases

Official firmware binaries (`.bin`) and release notes for ESP32-based smart home devices.

* **Documentation:** [https://andras3189.github.io/v1/en/](https://andras3189.github.io/v1/en/)

---

## Devices

| Device Family | Hardware Variants | Latest Version | Folder |
| :--- | :--- | :--- | :--- |
| **[Audio Player](audio-player/)** | `v0`, `v1`, `v1s` | `v1.4.0` | [`audio-player/`](audio-player/) |
| **[Button Box](button-box/)** | `v1` | `v1.3.0` | [`button-box/`](button-box/) |

---

## How to Update (OTA)

1. Download the `.bin` file matching your exact hardware model from the device folder above.
2. Open the device web portal in your browser: `http://<DEVICE_IP>`
3. Click **Firmware update** (`/update`), select the downloaded `.bin` file, and upload it.
4. The device will flash the firmware and reboot automatically.
5. Do not unplug the device in the first minute: a new firmware becomes permanent only after 60 seconds of running, until then a restart boots the previous firmware again.
