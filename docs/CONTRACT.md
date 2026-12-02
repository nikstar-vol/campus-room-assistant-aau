# Device MQTT protocol · v1

This guide describes [milestone 06](../firmware/esp32-s3-eye-milestones/06-photo/README.md). Milestone 03 uses a people-only telemetry payload. Milestone 04 adds `run_check` and milestone 05 adds audio telemetry.

The device uses MQTT 3.1.1 over plain TCP and sends UTF-8 JSON with `"v": 1`. The broker host, port, username, password, room ID and device ID come from the milestone's `main/secrets.h`. The MQTT client ID equals the device ID. Use a private test broker or account for the demo.

## Topics

All topics start with `aau-hack-ping_india/rooms/{roomId}/`. The example room is `a-2-14`. All messages use QoS 0.

| Suffix | Direction | Payload |
| --- | --- | --- |
| `status` | Device → subscriber | Retained `online` message and retained `offline` last will |
| `telemetry` | Device → subscriber | `people` (integer), `noise` (relative dB), `hum` (fraction from 0 to 1) |
| `cmd` | Publisher → device | `run_check` or `display` |
| `event` | Device → subscriber | `check_result` with the matching `requestId` |

An online device publishes:

```json
{"v":1,"deviceId":"eye-01","state":"online","fw":"0.3.4-photo"}
```

A periodic measurement looks like this:

```json
{"v":1,"deviceId":"eye-01","people":2,"noise":48.5,"hum":0.12}
```

## Send a room check

1. Connect the device and an MQTT client to the same broker. Give the device permission to publish `status`, `telemetry` and `event`, and to subscribe to `cmd` for its room. Give the test client the opposite permissions. In Velxio, enable the camera and microphone so the firmware can produce fresh measurements.
2. Subscribe to `aau-hack-ping_india/rooms/a-2-14/status`, `aau-hack-ping_india/rooms/a-2-14/telemetry` and `aau-hack-ping_india/rooms/a-2-14/event`. Confirm `online` before sending a command.
3. Publish this JSON to `aau-hack-ping_india/rooms/a-2-14/cmd` with the retain flag off. Use a new request ID for each new check.

```json
{"v":1,"cmd":"run_check","requestId":"chk-1"}
```

An occupied result looks like this:

```json
{"v":1,"deviceId":"eye-01","type":"check_result","requestId":"chk-1","status":"occupied","people":1}
```

When the check succeeds with zero people detected, `status` is `ok`. The event includes `people: 0`, audio measurements, `brightness` (0–255) and a `photo` object with `format: "jpeg"`, `width: 640`, `height: 480` and Base64 `data`. A result with `status: "error"` reports a `reason` such as `audio_invalid`, `check_timeout` or `payload_too_large`. An occupied or failed result contains no photo.

The optional `display` command accepts a JSON payload such as `{"v":1,"cmd":"display","lines":["A 2.14","FREE"]}`. The firmware logs the payload to Serial.
