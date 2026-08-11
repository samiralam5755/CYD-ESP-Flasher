# CYD ESP Flasher Station

<p align="center">
  <img src="https://img.shields.io/badge/Device-CYD--2432S028R-blue?style=for-the-badge&logo=espressif" alt="Device">
  <img src="https://img.shields.io/badge/Framework-ESP--IDF%20v5.3.2-red?style=for-the-badge&logo=espressif" alt="Framework">
  <img src="https://img.shields.io/badge/Status-Proprietary%20%2F%20Closed%20Source-orange?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/Author-Samir%20Alam-purple?style=for-the-badge" alt="Author">
</p>

<p align="center">
  <a href="https://quadever-launcher.onrender.com/flasher?app=1786419813977" target="_blank">
    <img src="https://img.shields.io/badge/🚀%20FLASH%20NOW%20IN%20BROWSER-WEB%20FLASHER-00C853?style=for-the-badge&logo=googlechrome&logoColor=white" height="42" alt="Direct Web Flash"/>
  </a>
  &nbsp;&nbsp;
  <a href="https://quadever-launcher.onrender.com/apps/1786419813977" target="_blank">
    <img src="https://img.shields.io/badge/📥%20DOWNLOAD%20.BIN%20FIRMWARE-DIRECT%20DOWNLOAD-007ACC?style=for-the-badge&logo=espressif&logoColor=white" height="42" alt="Download BIN"/>
  </a>
</p>

---

## ⚡ Overview

**CYD ESP Flasher Station** is an all-in-one, standalone hardware flashing and diagnostic tool built specifically for the **CYD (Cheap Yellow Display - ESP32-2432S028R)**. It Help to program, backup, inspect, and audit target ESP32-family microcontrollers (ESP32, ESP32-S2, ESP32-S3, ESP32-C3, ESP8266) **on-the-go without needing a PC**.

> [!IMPORTANT]
> **Copyright Notice & License Status**  
> This project is **Proprietary & Closed-Source Software** developed by **Samir Alam (QuadEver)**. All rights reserved.commercial resale of the source code or binary firmware is strictly prohibited.

---

## 🔥 Key Features

### 1. 🚀 Standalone & Multi-Bin Hardware Flashing
- **PC-Free Operation**: Flash target microcontrollers directly from `.bin` files stored on an SD Card.
- **Multi-Bin Target Flasher**: Configure up to 4 binary payload slots with custom memory offsets (e.g., Bootloader `@0x1000`, Partition Table `@0x8000`, NVS `@0x9000`, Main App `@0x10000`).
- **On-Screen Hex Keypad**: Input any custom hexadecimal offset address directly on the touchscreen.
- **High-Speed Transmission**: Switch between transmission speeds: `115200`, `230400`, `460800`, and `921600` baud.

### 2. 🛡️ Target Hardware Diagnostics & eFuse Security Audit
- **Automatic Chip Recognition**: Auto-detect connected target chip models (`ESP32`, `ESP32-S2`, `ESP32-S3`, `ESP32-C3`, `ESP8266`) and set recommended offsets automatically.
- **eFuse Factory MAC Reader**: View the target's unique 6-byte hardware factory MAC address.
- **SPI Flash Memory Auto-Detect**: Identifies external SPI flash capacity (2MB, 4MB, 8MB, 16MB, 32MB) and vendor profile (Winbond, GigaDevice, etc.).
- **Security Audit Overview**: Real-time eFuse inspection for:
  - **Flash Encryption**: Identifies if target firmware is encrypted or plaintext readable.
  - **Secure Boot V1/V2**: Reports secure boot state.
  - **JTAG Port Lock**: Checks if hardware debugging JTAG is unlocked or permanently disabled.

### 3. 🔍 Live NVS Inspector (Partition `0x9000`)
- **On-Screen Key-Value Explorer**: Dump and parse target Non-Volatile Storage (NVS) partitions live over UART.
- **Type Decoding**: Automatically decodes string parameters (e.g., stored WiFi SSIDs, passwords, system keys), integers (`u8`, `u16`, `u32`, `i8`, `i16`, `i32`), and binary BLOBs.
- **Multi-Page Table Navigation**: Clean paginated UI table with automatic text truncation to prevent visual overlapping.

### 4. 💾 Sector-Wise Target Flash Dumper & Backup
- Read and save raw target flash partitions directly to the SD Card:
  - 📦 **Full Flash Dump** (`0x000000` ➔ `/sdcard/dump_full.bin`)
  - 🚀 **Main Application Dump** (`0x010000` ➔ `/sdcard/dump_app.bin`)
  - ⚙️ **NVS Config Data** (`0x009000` ➔ `/sdcard/dump_nvs.bin`)
  - 📁 **SPIFFS / File System** (`0x290000` ➔ `/sdcard/dump_fs.bin`)
  - 🔧 **Bootloader Dump** (`0x001000` / `0x000000` ➔ `/sdcard/dump_bootloader.bin`)

### 5. 🧹 Full Chip Erase & Blank Check
- Complete chip memory erasure with live percentage terminal feedback.
- 0xFF blank-check verification algorithm to ensure entire flash memory sectors are completely cleared.

### 6. 🌐 Integrated SoftAP Web Manager
- Built-in WiFi Access Point (`CYD-Flasher`) accessible at `http://192.168.4.1`.
- Wirelessly upload `.bin` firmware files to the SD Card from any phone or computer browser.

---

## 🛠️ Hardware Wiring & Pinout

CYD ESP Flasher utilizes the host **CYD-2432S028R** hardware pins to communicate with the target MCU via UART2:

| CYD Host Pin | Function | Target MCU Pin Connection | Description |
| :--- | :--- | :--- | :--- |
| **GPIO 27** | UART2 TX | Target **RXD0** (GPIO 3 / GPIO 44) | UART Data Transmit |
| **GPIO 35** | UART2 RX | Target **TXD0** (GPIO 1 / GPIO 43) | UART Data Receive |
| **GPIO 4** | RST Output | Target **EN / RST** | Active-LOW Target Reset Control |
| **GPIO 22** | BOOT Output | Target **IO0 / BOOT** | Active-LOW Bootloader Mode Trigger |
| **5V / 3.3V** | Power | Target **VCC** | Target Power Supply |
| **GND** | Ground | Target **GND** | Common Ground (Mandatory) |

---

## 🎨 User Interface & Design System

- **Screen Resolution**: 320×240 pixels (Landscape mode)
- **Design Language**: Modern dark-mode aesthetic with custom RGB565 color tokens (`#081020` background, `#0E1B38` panels, high-contrast cyan & green accents).

---

## 📦 Firmware Release & Web Flashing

<div align="center">

| 🚀 Web Browser Flasher | 📥 Firmware Download |
| :---: | :---: |
| <a href="https://quadever-launcher.onrender.com/flasher?app=1786419813977" target="_blank"><img src="https://img.shields.io/badge/FLASH_NOW-WEB_FLASHER-00C853?style=for-the-badge&logo=googlechrome&logoColor=white" height="40" alt="Flash in Browser"/></a> | <a href="https://quadever-launcher.onrender.com/apps/1786419813977" target="_blank"><img src="https://img.shields.io/badge/DOWNLOAD-CYD__ESP__FLASHER.BIN-007ACC?style=for-the-badge&logo=espressif&logoColor=white" height="40" alt="Download BIN"/></a> |
| *Flash directly to CYD via Web Serial* | *Download `.bin` file for SD Card OTA Launcher* |

</div>

---

## 👤 Author & Credits

- **Developer**: Samir Alam
- **Brand / Studio**: QuadEver
- **Hardware Platform**: Cheap Yellow Display (CYD-2432S028R)
- **Framework**: ESP-IDF v5.3.2 (Espressif Systems)

---

<p align="center">
  <b>© 2026 Samir Alam (QuadEver). All Rights Reserved. Proprietary Firmware.</b>
</p>
