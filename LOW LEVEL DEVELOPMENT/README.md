# LWM3-S362 Low-Level Development

This folder contains the development resources for the LWM3-S362 ESP32-S3 + SX1262 Meshtastic node.

## Contents

- [`ESP32S3_MESHTASTICS_NO_TCXO/`](./ESP32S3_MESHTASTICS_NO_TCXO/) - the complete Meshtastic firmware source tree. The `lwm3_s362` PlatformIO environment builds the no-TCXO board configuration for the ESP32-S3 and SX1262.
- [`ESP32S3_MESHTASTICS_NO_TCXO.zip`](./ESP32S3_MESHTASTICS_NO_TCXO.zip) - an archived copy of the Meshtastic firmware project.
- [`LWM3-S362.pdf`](./LWM3-S362.pdf) - Revision 1.1 Meshtastic node user manual. It explains the board configuration and SX1262 pin map, building and uploading with PlatformIO on Windows, entering download mode, connecting Android or iOS devices through BLE, sharing channels, testing and troubleshooting, and safe antenna and regional transmit settings.

## Firmware

The firmware project is in `ESP32S3_MESHTASTICS_NO_TCXO/firmware/`. It uses the PlatformIO environment `lwm3_s362`, with 8 MB Quad SPI Flash and no TCXO voltage configuration.

From the firmware directory, build with:

```text
python -m platformio run -e lwm3_s362
```

Upload with the detected COM port:

```text
python -m platformio run -e lwm3_s362 -t upload --upload-port COM3
```
