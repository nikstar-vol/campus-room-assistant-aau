# ESP32-S3-EYE firmware

The [six milestones](esp32-s3-eye-milestones/README.md) are standalone ESP-IDF 5.5.4 projects. Each includes its own source, configuration, build script and prebuilt merged image. The detector milestones include the model and the corresponding ESP-DL patch.

Use [milestone 02](esp32-s3-eye-milestones/02-mqtt-dns/README.md) for a local camera, LCD and detector check in Velxio. Start with [milestone 06](esp32-s3-eye-milestones/06-photo/README.md) for the latest telemetry and room-check implementation. Set credentials in that project's local `main/secrets.h` using the included example.

See the [firmware guide](../docs/FIRMWARE.md) for the implementation and the [build results](esp32-s3-eye-milestones/BUILD-RESULTS.md) for image checksums.
