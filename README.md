# ESP32-S3 JBD BMS Monitor

A simple, local-only web dashboard to monitor your **JBD (Xiaoxiang) Smart BMS** battery data using an **ESP32-S3**.

This project acts as a wireless bridge, translating Bluetooth Low Energy (BLE) BMS data into a clean, real-time web dashboard hosted on your local network.

## Features

- **Real-time Monitoring:** View battery voltage, current, and capacity without opening your phone app.
- **Detailed Diagnostics:** Includes individual cell voltages, BMS temperatures, and cycle counts.
- **Local-Only:** No cloud dependencies; all data stays on your local network.
- **Auto-Discovery:** Uses ESPHome for easy integration and stable BLE management.

## Hardware Requirements

- **Microcontroller:** ESP32-S3 (N16R8 or any ESP32-S3 development board).
- **Battery:** JBD (Xiaoxiang) Smart BMS with built-in Bluetooth.

## Installation

1. **Install ESPHome:** Ensure you have ESPHome installed on your computer.
2. **Clone this Repository:** Download or clone this folder to your local machine.
3. **Configure:** Edit `config.yaml` to include your WiFi credentials and your BMS MAC address.
4. **Flash:** Connect your ESP32-S3 and run the following command in your terminal:
   ```bash
   esphome run config.yaml
   ```

```

## Usage

Once the firmware is flashed, the device will connect to your WiFi.

1. Locate the IP address of the ESP32 in your router's device list or the ESPHome logs.
2. Open your web browser and navigate to `http://<YOUR-ESP32-IP>`.
3. You will see a dashboard with your battery's live statistics.

## Important Notes

* **Bluetooth Exclusivity:** A JBD BMS can only support one active Bluetooth connection at a time. Ensure your phone's app is **disconnected** before the ESP32 attempts to connect.
* **Security:** If you plan to publish your configuration, please use a `secrets.yaml` file to hide your WiFi password.

## Hardware Architecture

The ESP32-S3 acts as a high-speed gateway between the Bluetooth protocol of your battery and your local WiFi network.

## License

This project is open-source. Feel free to modify and use it as you see fit.

```
