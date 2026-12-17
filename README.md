# Haejin Park (박해진)

Embedded software developer working on MCU firmware, embedded Linux drivers, and safe communication between two processors.
Kyungpook National University · Applied Biology, double major in Computer Science (AI Computing) · Graduating Feb 2027
Open to new-grad embedded / firmware roles starting in 2027.

## Projects

### [rpi5-camera-bsp](https://github.com/steppenhj/rpi5-camera-bsp) — Camera bring-up at the kernel level
Brought up the Raspberry Pi 5 Camera Module 3 (IMX708) manually instead of relying on auto-detection.

- Wrote the Device Tree overlay, built the sensor driver from source matching the running kernel, and replaced the stock module
- Found the bottleneck with `ktime` timestamps inside the driver: every mode switch re-powered the sensor and rewrote the common registers
- Backported an upstream power-management fix and raised camera I2C from 100 kHz to 400 kHz: mode switch **74.7 ms → 14.2 ms** (average of 50 runs before and after; 45.7 ms with the backport alone)

`C` `Linux kernel module` `Device Tree` `I2C`

### [Neuro-Drive](https://github.com/steppenhj/Neuro-Drive) — Distributed RC car control with RPi 5 + STM32
Raspberry Pi 5 (Linux) handles web control, networking and mode management; STM32 (FreeRTOS) handles motor control and safe stops.

- Moved motor control to the STM32 because Linux user space could not hold a steady control period; the motor task runs every 10 ms with `osDelayUntil`
- Placed a 500 ms communication-loss stop on both the STM32 and the host
- Fixed false stops during Return-to-Home by watching a server keep-alive instead of operator commands, without loosening the 500 ms limit
- Implemented a UART bootloader: only images that pass CRC are marked valid, and an interrupted transfer never jumps to a half-written image (verified on the board)

`C` `C++17` `FreeRTOS` `STM32F411RE` `STM32F446RE` `Raspberry Pi 5` `UART` `UDP`

### [multi-mcu-can](https://github.com/steppenhj/multi-mcu-can) — Two-node CAN 2.0 between STM32 boards
- Connected an F446RE (built-in bxCAN) and an F411RE (MCP2515 over SPI) on one 500 kbps bus exchanging heartbeats
- Chose 500 kbps because both clocks (45 MHz and 8 MHz) give an exact bit time at that rate
- Verified step by step: power and GND → loopback → two nodes

`C` `STM32 HAL` `bxCAN` `MCP2515` `SPI`

## Certifications
Engineer Information Processing (Korean national IT certification, 2026) · AWS Certified Cloud Practitioner (2025)

## Contact
hermann8hesse@gmail.com
