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
| [cyd-tools](https://github.com/datphanhuu99/cyd-tools) | ESP32 pocket debugger: UART / CAN (slcan) / I2C, SD firmware launcher, system monitor, BLE nav display | ESP-IDF, FreeRTOS, LVGL |
| [DTerm](https://github.com/datphanhuu99/termux-app) | Android terminal for remote machines: SSH hosts, amux sessions, file browser (Termux fork) | Java, Android |
| [sidetranslate](https://github.com/datphanhuu99/sidetranslate) | Browser translator: sidebar, selection popup, bilingual pages, YouTube subtitles | JavaScript, MV3 |
| [super_files](https://github.com/datphanhuu99/super_files) | Nemo file manager fork with "Open SSH Terminal Here" for SFTP folders | C, GTK |

## Experience

- **Robo-Hi**, Software & Embedded Engineer (2026 – present): a pre-start diagnostic tool, ROS/Orocos performance work, vehicle CAN, GNSS RTK
- **ZMP Vietnam**, Software Developer (2022 – 2024): Go services between applications and ECUs, CAN, new sensors, WebRTC streaming
- **Ban Vien Corporation**, Embedded Software Tester (2021): automated C# tests, CAN communication testing
