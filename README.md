# Haejin Park (박해진)

I build embedded software that runs on real boards — MCU firmware, embedded Linux drivers, and safe communication between processors. I track problems down by measuring, not guessing.

## Projects

### [rpi5-camera-bsp](https://github.com/steppenhj/rpi5-camera-bsp) — Camera mode switch 81% faster, fixed in the kernel driver
Raspberry Pi 5 · Camera Module 3 (IMX708) · Linux kernel 6.12

- Brought the camera up without auto-detection: wrote the Device Tree overlay and built the sensor driver from source matching the running kernel
- Timed three points inside the driver with `ktime`: every mode switch re-powered the sensor and rewrote 48 common registers
- Backported an upstream power-management fix, then raised I2C from 100 kHz to 400 kHz: **74.7 ms → 14.2 ms** (50 runs each)

`C` `Linux kernel module` `Device Tree` `I2C`

### [Neuro-Drive](https://github.com/steppenhj/Neuro-Drive) — A robot that stops itself when the link drops
Raspberry Pi 5 (Linux, C++17) + STM32 (FreeRTOS) · distributed RC car

- Split the work: the Pi handles web control and Return-to-Home; the STM32 runs motor control every 10 ms (`osDelayUntil`)
- Both boards stop the robot if commands stop for 500 ms
- When Return-to-Home tripped the watchdog, kept the 500 ms limit and changed what it watches: operator commands → a server keep-alive
- UART bootloader for OTA updates: only CRC-checked images are marked valid, and an interrupted transfer never boots a half-written image

`C` `C++17` `FreeRTOS` `STM32F411RE` `STM32F446RE` `UART` `UDP`

### [multi-mcu-can](https://github.com/steppenhj/multi-mcu-can) — Two different CAN controllers on one bus
STM32F446RE (bxCAN) + STM32F411RE (MCP2515 over SPI) · CAN 2.0 · 500 kbps

- Wrote the MCP2515 driver from the datasheet, register by register
- Chose 500 kbps because both clocks (45 MHz and 8 MHz) give an exact bit time
- Brought it up in stages — power and GND → loopback → two nodes — and verified heartbeats both ways

`C` `STM32 HAL` `bxCAN` `MCP2515` `SPI`

## About
- Kyungpook National University — Applied Biology, double major in Computer Science (AI Computing), graduating Feb 2027
- Engineer Information Processing (Korean national IT certification) · AWS Certified Cloud Practitioner
- Open to new-grad embedded / firmware roles from 2027 · hermann8hesse@gmail.com
