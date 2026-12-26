# Hi, I'm Phan Huu Dat

**Embedded Software Engineer** working on autonomous vehicles at Robo-Hi (formerly ZMP Vietnam).
I write STM32 firmware on FreeRTOS and bare-metal, and connect it to Linux / ROS vehicle software over CAN.

[Portfolio](https://datphanhuu99.github.io/portfolio/) · [CV (PDF)](https://datphanhuu99.github.io/portfolio/cv.pdf) · [LinkedIn](https://linkedin.com/in/dat-phan-huu-b6375b273) · datphanhuu99@gmail.com

## What I work with

- **Firmware:** Embedded C, C++, FreeRTOS, CMSIS-RTOS2, bare-metal, STM32 HAL, DMA, interrupts, PWM, ADC, FOC motor control
- **Hardware:** STM32 (F1, F4, G4), ESP32
- **Interfaces:** CAN, UART, SPI, I2C
- **Robotics and Linux:** ROS, Orocos RTT, GNSS RTK, Go, Python, Docker, WebRTC
- **Debug and test:** SWD/JTAG, OpenOCD, GDB, logic analyzer, oscilloscope, host unit tests with CMake

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| Multi-MCU ECU System | A FreeRTOS core ECU and a bare-metal power ECU, with a watchdog, degraded-mode startup and a fuel gauge | STM32F413, STM32F105, CAN, UART DMA + COBS/CRC, SPI |
| FOC Motor Control | 16 kHz current loop, encoder speed control, cogging feedforward | STM32G431, AS5047P, SPI DMA |
| [ecu-config-platform](https://github.com/datphanhuu99/ecu-config-platform) | Web platform to configure and monitor ECU boards over UART | FastAPI, React, PostgreSQL |
| [cyd-tools](https://github.com/datphanhuu99/cyd-tools) | Launcher and UART/CAN/I2C debug tools (slcan) for the ESP32 CYD board | C, ESP32 |
| [openhaystack-esp32](https://github.com/datphanhuu99/openhaystack-esp32) | Apple Find My compatible trackers on ESP32 | C, Swift |
| [esp_ota](https://github.com/datphanhuu99/esp_ota) | Over-the-air firmware updates for ESP32 | ESP-IDF |

## Experience

- **Robo-Hi**, Software & Embedded Engineer (2026 – present): a pre-start diagnostic tool, ROS/Orocos performance work, vehicle CAN, GNSS RTK
- **ZMP Vietnam**, Software Developer (2022 – 2024): Go services between applications and ECUs, CAN, new sensors, WebRTC streaming
- **Ban Vien Corporation**, Embedded Software Tester (2021): automated C# tests, CAN communication testing

<sub>I also build developer tools, such as an Android SSH terminal (termux-app) and a browser translator (sidetranslate).</sub>
