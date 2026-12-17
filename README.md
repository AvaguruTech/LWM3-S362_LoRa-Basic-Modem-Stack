# LWM3-S362 LoRa® + BLE 5 / Wi-Fi Combo RF Module

## Introduction

The LWM3-S362 is a compact, multi-protocol wireless RF module made by **LINK LOGIX** (Avaguru Technologies Pvt. Ltd.) for long-range, low-power wireless connectivity in embedded and industrial IoT products. It integrates a Semtech SX1262 sub-GHz LoRa® transceiver with an Espressif ESP32-S3 Dual-Core 32-bit LX7 microprocessor (up to 240 MHz), combining long-range LoRa® / LoRaWAN® with 2.4 GHz Wi-Fi (802.11 b/g/n) and Bluetooth Low Energy (BLE 5).

The module operates in the license-free 860–928 MHz sub-GHz band (IN865: 865–867 MHz) alongside the 2.4 GHz ISM band (2400–2484 MHz). It supports LoRaWAN® Class A, B, and C specifications as well as open-source mesh protocols like **Meshtastic**, Wi-Fi 4, and Bluetooth 5 (LE) / Bluetooth Mesh. Example application areas include smart metering (AMR), home and building automation, wireless alarm and security systems, industrial monitoring and control, long-range smart irrigation, asset tracking, wearables, and off-grid emergency mesh systems. The datasheet specifies a line-of-sight range of up to 5 km; actual range depends on antenna, installation, terrain, and radio conditions.

Key features include:

- Compact 27.52 × 23.34 mm open-board through-hole package (26 pins, 2.00 mm pitch) with dual U.FL antenna receptacles (LoRa® and 2.4 GHz)
- Dual-Core ESP32-S3 MCU (32-bit LX7, up to 240 MHz) with 8 MB Quad SPI Flash as standard (4 MB Flash + 2 MB PSRAM available on MOQ order)
- LoRa® RF output power up to +22 dBm and receiver sensitivity down to -137 dBm (SF12; BW 125 kHz, CR 4/6)
- Wi-Fi 802.11 b/g/n (up to 150 Mbps, +20 dBm typ. TX power) and BLE 5 (1M / 2M / Coded PHY)
- 3.0 V to 3.6 V supply voltage (3.4 V typical) across -40 °C to +85 °C industrial temperature range
- Host interfaces: UART, I2C, SPI, USB OTG (D+/D-), PWM, and ADC
- Deep Sleep current of ~11 µA (RTC running), RX active ~90 mA, and TX peak ~230 mA

See the [LWM3-S362 datasheet](./DS_LWM3-S362_v1.0%20(1).pdf) for complete electrical, RF, pinout, and test report details.

## Manufacturer, purchase, and contact

- **Manufacturer:** [LINK LOGIX](https://link-logix.in/) (Avaguru Technologies Pvt. Ltd.)
- **Address:** 26A, S B Vihar, Swej Farm, New Sanganer Road, Sodala, Jaipur-302019, Rajasthan, India
- **Purchase:** Available exclusively at **Fides Electronics**
- **Phone:** +91 7073254485
- **Email:** [link-logix@avaguru.in](mailto:link-logix@avaguru.in)

## Folder overview

### `LOW LEVEL DEVELOPMENT`

Contains low-level development resources for the LWM3-S362 ESP32-S3 + SX1262 module it also containt the LWM3-S362.pdf  :

- `ESP32S3_MESHTASTICS_NO_TCXO/` - Meshtastic firmware source for the no-TCXO board configuration
- `ESP32S3_MESHTASTICS_NO_TCXO.zip` - archived copy of the Meshtastic firmware project
- [`LWM3-S362.pdf`](./LOW%20LEVEL%20DEVELOPMENT/LWM3-S362.pdf) - 12-page Meshtastic node manual covering the ESP32-S3/SX1262 board overview, verified GPIO pin map, PlatformIO build and Windows upload procedure, download-mode steps, Android/iOS Bluetooth setup, channel configuration and messaging, testing, troubleshooting, antenna safety, and regional transmit-power guidance
- Code development, building, and uploading are done using **VS Code**

### `READY TO USE FIRMWARE IMAGES`

The `READY TO USE FIRMWARE IMAGES/` folder contains prebuilt firmware that can be flashed directly onto the LWM3-S362 module:

- [`lwm3-s362.bin`](./READY%20TO%20USE%20FIRMWARE%20IMAGES/lwm3-s362.bin) - compiled ESP32-S3 Meshtastic firmware for the `lwm3_s362` board target, including the SX1262 LoRa radio configuration
- [`README.md`](./READY%20TO%20USE%20FIRMWARE%20IMAGES/README.md) - flash image details and usage notes

## Exploring the module

The LWM3-S362 combines a sub-GHz LoRa® radio with a high-performance Wi-Fi/BLE microcontroller in a single compact footprint. The SX1262 handles long-range LoRa® communication, while the ESP32-S3 runs the application, wireless networking, and host/sensor interfaces.

A practical way to get started is to review the datasheet for electrical limits, dual U.FL antenna connections, and the 26-pin ESP32-S3 mapping. From there, you can either flash the prebuilt **Meshtastic** image from `READY TO USE FIRMWARE IMAGES/` to immediately set up a mesh node, or open the low-level project in **VS Code** to build and upload your own custom firmware.
