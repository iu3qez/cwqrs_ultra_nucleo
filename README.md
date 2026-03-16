# CWQRS Ultra Nucleo

Drop-in substitute board for STM32 Nucleo-32 (G431KB) with an ESP32-S3 co-processor.

## Overview

This board plugs into an Arduino Nano / Nucleo-32 socket and adds:

- **STM32G431KBT6** — the same MCU as the original Nucleo-G431KB
- **ESP32-S3-WROOM-1-N16R2** — WiFi/BLE co-processor with 16MB flash, 2MB PSRAM
- **USB-C** connector for power and data
- **Power OR-ing** via Schottky diodes (1N5817W) — board can be powered from USB-C or from the Nucleo +5V rail
- **SGM2212 3.3V LDO** for clean 3.3V supply to both MCUs

## Pinout

The board exposes the standard Nucleo-32 / Arduino Nano connector (2x15 pin headers, CN3/CN4).

## Built with

- [atopile](https://atopile.io) — electronics design in code
