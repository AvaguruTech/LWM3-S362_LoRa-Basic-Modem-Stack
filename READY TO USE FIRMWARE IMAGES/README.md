# LWM3-S362 Ready-to-Use Firmware

This folder contains the prebuilt Meshtastic firmware for the LWM3-S362 ESP32-S3 + SX1262 module.

## Firmware image

| File | Description |
|---|---|
| [`lwm3-s362.bin`](./lwm3-s362.bin) | Prebuilt ESP32-S3 firmware for the LWM3-S362 `lwm3_s362` board target. It provides Meshtastic LoRa mesh messaging and a BLE connection to the Android or iOS Meshtastic app. |

## Configuration

The supplied image is built for:

- ESP32-S3 microcontroller
- SX1262 LoRa radio in crystal/no-TCXO mode
- 8 MB Quad SPI Flash
- 115200 baud serial monitor
- Standard Meshtastic mesh features

## Before flashing

- Connect an appropriate antenna before powering or transmitting.
- Use a USB data cable.
- Close serial monitors and other applications that may be using the board COM port.
- Check the legal LoRa region for the country of use in the Meshtastic app after flashing.

For build settings, board GPIO connections, download-mode steps, phone setup, channel configuration, and troubleshooting, see the [LWM3-S362 user manual](../LOW%20LEVEL%20DEVELOPMENT/LWM3-S362.pdf).
