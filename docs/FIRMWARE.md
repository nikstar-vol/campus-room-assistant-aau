# Firmware implementation

The latest project is [06-photo](../firmware/esp32-s3-eye-milestones/06-photo/README.md). Each [milestone](../firmware/esp32-s3-eye-milestones/README.md) has its own ESP-IDF 5.5.4 build. The [MQTT protocol](CONTRACT.md) describes the device's interface.

## Camera and inference

The camera captures 640 × 480 RGB565 frames. The periodic capture loop runs every 20 seconds. The LCD shows the camera preview. ESP-DL letterboxes a frame to 224 × 224 and runs the ESPDet-Pico S8 v1 pedestrian detector once over the full frame. The count comes from the resulting detections. Inference and camera buffers use the board's PSRAM.

The Windows build script enables `VELXIO_SCALAR` for milestones with the detector. Those builds use the portable ESP-DL kernels and an included compatibility patch. See the [earlier simulator tests](dev-notes/VELXIO_AND_BROKER_TESTS.md) and [export verification](../firmware/esp32-s3-eye-milestones/BUILD-RESULTS.md) for the results and their scope.

## Audio and telemetry

A separate FreeRTOS task reads 16 kHz PCM over I²S. It computes a relative RMS-based decibel level about once per second and estimates the fraction of energy in the 45–75 Hz band from an FFT about every five seconds. The noise value is a relative microphone measurement, with no SPL calibration.

The MQTT task attempts a telemetry publish every ten seconds. It skips the publish if the count or audio measurements are stale or unavailable, or if the broker is disconnected.

## Room Check

1. A `run_check` command wakes the camera task. The task waits for a valid frame captured after the request and runs the people detector on that frame.
2. A positive detection returns `occupied`. Camera or inference failures return `error`. Both replies omit the photo.
3. A zero-person detection with valid audio allows the firmware to compute mean brightness and encode that frame as a JPEG. The device checks that the MQTT packet fits its 64 KiB buffer before sending it. A timeout, invalid audio or an oversized photo returns `error`.

The device replies on the `event` topic and echoes the `requestId`. A repeated ID may replay the previous result. The device uses a 29-second budget per check. The photo gate relies on the detector's result, so a missed detection can still lead to an image being sent.

## Serial diagnostics

Open Serial at **115200 baud**. Find local capture and inference in `[CAMERA]` and `[RESULT]`, connectivity in `[WIFI]` and `[MQTT]`, periodic measurements in `[TELEMETRY]` and command replies in `[CHECK]`. The `display` command appears in `[CMD]` while the LCD continues to show the preview.
