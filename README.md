# Campus Room Assistant · ESP32-S3-EYE firmware

I worked on the ESP32-S3-EYE firmware for Campus Room Assistant at the **AAU AI Hackathon 2026**. I was part of **`$ ping india`**, the team that took on the **Infineon challenge**. The prototype uses an ESP32-S3-EYE to estimate room occupancy and relative noise. The [original team repository](https://github.com/Nazar4568/campus-room-assistant-aau) contains the full booking and campus-map demo.

## What the device does

- Captures a 640 × 480 camera frame, shows a preview on the LCD and counts people locally with the quantized **ESPDet-Pico S8 v1** model.
- Measures relative noise from the I²S microphone and uses an FFT to estimate how much audio energy is in the 45–75 Hz hum band.
- Publishes occupancy, noise, hum and device status over MQTT.
- On a `run_check` command, runs detection on a fresh frame and can send a JPEG of that same frame when the detector reports zero people and the other checks pass. An occupied or failed check returns an event without a photo.

My work focused on getting person detection running in Velxio and integrating the board with the MQTT demo. The detector builds use portable ESP-DL kernels because the optimized ESP32-S3 kernels caused problems in the simulator. The firmware runs one inference pass over the full frame.

## Try it in Velxio

1. Open an **ESP32-S3-EYE** project in Velxio and upload the [milestone 02 merged image](firmware/esp32-s3-eye-milestones/02-mqtt-dns/firmware-02-mqtt-dns.bin).
2. Enable the simulated camera, then open Serial at **115200 baud**.
3. Look for `[RESULT]` with a people count and for the camera preview on the LCD. This check uses the board locally and needs no broker credentials.

Earlier tests reached the broker through Velxio's native ESP-IDF build path. Uploading a merged image worked for local checks, but broker TCP connections failed in those tests. See [the Velxio test notes](docs/dev-notes/VELXIO_AND_BROKER_TESTS.md) for the observed results.

## Build the latest milestone

Install **ESP-IDF 5.5.4** and Git, then run these commands from an activated ESP-IDF PowerShell. Use a short checkout path on Windows.

```powershell
git clone --branch firmware-only https://github.com/nikstar-vol/campus-room-assistant-aau.git
cd campus-room-assistant-aau/firmware/esp32-s3-eye-milestones/06-photo
.\build.ps1
```

The first build fetches pinned Espressif components and applies the included ESP-DL patch. The script writes the merged image to `build/firmware.bin` for flash offset `0x0`. A [prebuilt milestone 06 image](firmware/esp32-s3-eye-milestones/06-photo/firmware-06-photo.bin) is available for local checks.

For MQTT, copy `main/secrets.h.example` to `main/secrets.h` in that milestone, enter your own Wi-Fi and broker settings, then rebuild. A binary built with real credentials contains those credentials. Keep the header and private binary local. The [MQTT guide](docs/CONTRACT.md) shows which topics to subscribe to and how to send a room check with an MQTT client.

## Explore the project

| Start here | What's inside |
| --- | --- |
| [Six milestones](firmware/esp32-s3-eye-milestones/README.md) | Network diagnostics, camera and MQTT, people telemetry, Room Check, audio and photo delivery |
| [Firmware implementation](docs/FIRMWARE.md) | Camera, inference, audio and the Room Check path |
| [MQTT protocol](docs/CONTRACT.md) | Topic directions, payload examples and a manual broker check |
| [Build results](firmware/esp32-s3-eye-milestones/BUILD-RESULTS.md) | Clean-build records, binary hashes and runtime verification status |
| [Velxio test sketches](tools/velxio-tests/README.md) | Early camera, microphone, inference and network experiments |
