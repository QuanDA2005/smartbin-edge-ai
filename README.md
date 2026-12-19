# SmartBin Edge AI

A two-board waste sorter for organic, recyclable and residual waste. The ESP32 DevKit detects a tray item, requests a prediction over UART and checks the target compartment before driving the two servos. The ESP32-S3 runs MobileNetV2 INT8 locally. Sorting can continue without a network connection.

## Model results

| Model | Evaluation | Accuracy | Macro F1 |
| --- | --- | ---: | ---: |
| [MobileNetV2 FP32, 224 px](smartbin-ai/docs/baselines/baseline-v2-evalfix/metrics.json) | Test, 3,651 images | 97.45% | 97.29% |
| [FP32, 224 px](smartbin-ai/docs/edge/comparison-224.json) | Validation | 97.61% | 97.32% |
| [Simulated INT8, 224 px](smartbin-ai/docs/edge/comparison-224.json) | Validation | 90.19% | 88.38% |
| [Simulated INT8, 160 px](smartbin-ai/docs/edge/comparison-160.json) | Validation | 87.50% | 84.66% |

Quantization reduced validation macro F1 by 8.94 percentage points at 224 px. Accuracy on the physical tray still needs a separate labeled evaluation. The classifier assumes one item and can assign a high score to an empty frame.

See [training and evaluation](smartbin-ai/README.md), [data policy](smartbin-ai/data/POLICY.md) and [model hashes](smartbin-ai/models/manifest.json). Raw images are excluded. Run `python tools/audit_results.py` from the repository root to check the published results.

## Firmware

Build with PlatformIO from the repository root.

```sh
pio run -d firmware/camera-espdl -e s3-224
pio run -d firmware/devkit -e ready2
```

Use `devkit` instead of `ready2` for a station with buttons and a buzzer. Ready2 supports empty-bin calibration over USB at 115200 baud. With all three bins empty, the station idle and the IR sensor clear, send `CAL EMPTY` followed by LF. Verify that all three readings were stored.

[TramLive](tools/tram-live/TramLive.html) uses Web Serial in Chrome or Edge. Connect the S3 for live preview, then connect the DevKit for cycle logs. Closing the preview leaves IR triggering active. The [UART contract](docs/contracts/uart.md) describes the inter-board frames. Standalone diagnostics are in [firmware/bench](firmware/bench).

## Telemetry

Copy `.env.example` to `.env` and configure the broker credentials and station ID. Set `MQTT_HOST` to the broker's LAN address for the DevKit. Rebuild the DevKit after changing its Wi-Fi or MQTT settings. Keep the local environment file and compiled firmware private.

```sh
docker compose up -d --build
```

Open the [dashboard](http://localhost:8080). The backend validates [MQTT messages](backend/src/contract.js), stores telemetry in MongoDB and streams updates to the React client. Use a separate station ID for simulated events.

## Project history

This repository continues the [team project](https://github.com/NgocMinhNgo/aiot-smart-waste-management-system/tree/86509a72ae1d72d45e266f47eeac56cabe038df6). Imported commits reference the corresponding source revisions. QuanDA2005 led the model work and system integration, NgocMinhNgo worked on hardware, lplvnh on backend and telemetry, and bennyy117 on the dashboard.
