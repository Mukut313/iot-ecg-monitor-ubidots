# IoT ECG Monitor (Ubidots)

Samples an ECG front-end and publishes timestamped values to Ubidots over MQTT.

**Category:** Health Monitoring · **Board:** ESP32 DevKit

## Overview

An ESP32 reads the analog output of an ECG amplifier and sends small batches of samples with NTP-based timestamps to a Ubidots dashboard.

## Features

- MQTT publishing with automatic reconnect
- NTP time stamps
- Batched samples

## Components

| Qty | Component |
|----:|-----------|
| 1 | ESP32 DevKit |
| 1 | AD8232 ECG module |
| 3 | ECG electrodes and lead |
| 1 | Battery or power bank |

## Circuit

![ECG monitor wiring](docs/circuit.svg)

| Module | Module pin | ESP32 DevKit pin |
|---|---|---|
| AD8232 | 3.3V | 3V3 |
| AD8232 | GND | GND |
| AD8232 | OUTPUT | GPIO36 (VP) |

> **Power:** Battery power only while electrodes are attached.

## Software setup

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Install the **esp32 by Espressif Systems** package from *Boards Manager*.
3. Select **Tools → Board → ESP32 Dev Module**.

### Libraries

- PubSubClient
- NTPClient

## Configuration

Set `WIFISSID`, `PASSWORD` and your Ubidots `TOKEN`. `DEVICE_LABEL` and `VARIABLE_LABEL` name the data on the dashboard.

## Build and upload

1. Clone or download this repository.
2. Open `iot_ecg_monitor/iot_ecg_monitor.ino` in the Arduino IDE.
3. Install the libraries listed above with **Library Manager**.
4. Enter your Wi-Fi and Ubidots details.
5. Select the board and port, then click **Upload**.

## Usage

Attach electrodes as shown on the module, power from a battery and open the `esp32` device in Ubidots.

## How it works

Four samples spaced about 150 ms apart are packed into one JSON message.

## Repository layout

```
iot-ecg-monitor-ubidots/
├── docs/
│   └── circuit.svg
├── iot_ecg_monitor/
│   └── iot_ecg_monitor.ino
├── .gitignore
└── README.md
```

## Known limitations

- The sample rate is far too low to show a true ECG waveform; this demonstrates the cloud pipeline.

## Safety

**Not a medical device.** Never connect electrodes to a person while the circuit is powered from mains, directly or through a plugged-in computer.

## Author

[Mukut313](https://github.com/Mukut313)
