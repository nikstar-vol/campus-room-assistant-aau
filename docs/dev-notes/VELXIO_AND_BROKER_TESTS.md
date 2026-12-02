# Velxio and broker tests

Notes from the feasibility and network tests on 28–29 November 2026. These observations refer to early simulator builds. See the [export verification](../../firmware/esp32-s3-eye-milestones/BUILD-RESULTS.md) for the status of the milestone images.

## Board choice (tools/velxio-tests)

Sketches in [tools/velxio-tests](../../tools/velxio-tests/), run in the Velxio simulator.

| Test | Result |
|---|---|
| Wi-Fi `Velxio-GUEST` (open) | Works |
| MQTT CONNECT to public brokers (HiveMQ, Mosquitto test, EMQX) | Accepted |
| HTTP to the internet | Works |
| TLS (MQTT on 8883, HTTPS) | Fails, mbedTLS error -30592 on every handshake |
| ESP32-S3-EYE PSRAM | 8 MB, works |
| Camera | VGA 640x480 RGB565 works. Frames come from the webcam as 320x240, upscaled |
| Microphone (I2S) | Works, test tone or the computer mic |
| TFLite Micro person detection 96x96 | Runs, about 1-2 s per frame |
| Emulated clock | About 0.83x real time, CPU about 5-6x slower than a real ESP32-S3 |

With `fb_count 2` and `CAMERA_GRAB_LATEST` the camera driver prints `cam_hal: FB-OVF` when frames are read rarely, so the firmware uses `fb_count 1` and `CAMERA_GRAB_WHEN_EMPTY`.

## ESP-DL people detector

`pedestrian_detect` (Pico S8 v1) with scalar kernels found 3 people on the reference photo with the same boxes and scores as the CPU reference. The input and all six output CRCs matched bit for bit. About 4.7 s per detection, about 6.5 MB PSRAM free.

## flespi broker tests

The team tested broker permissions with three role tokens. The test checked whether each message was delivered, since a successful subscription acknowledgement alone did not establish delivery.

| Check from Velxio and the test | Result |
|---|---|
| Login to `mqtt.flespi.io:1883` with the `devices` token | Works |
| `check_result` of 20, 40, 64 KB | Arrive complete in about 0.4, 0.7, 1 s, connection stays alive |
| Real 640x480 webcam frame (JPEG q70, 25 KB message) | Arrives complete |
| `cmd` published with the `devices` token | Dropped |
| `devices` subscribes to `event` | flespi answers "granted", but delivers nothing |
| Last will | `offline` published after the board disconnects |

## Firmware upload vs build in Velxio

In these tests, firmware loaded with File → Upload firmware ran the camera, detector and audio. A packet capture showed DHCP and ARP traffic, while the TCP SYN to the broker went unanswered. An earlier build made inside Velxio in ESP-IDF mode connected successfully. See [FIRMWARE.md](../FIRMWARE.md).
