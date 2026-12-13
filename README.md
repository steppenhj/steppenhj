# 박해진 · Park Haejin

경북대학교 응용생물학 · 컴퓨터학부 인공지능컴퓨팅(복수전공) · 2027년 2월 졸업 예정
임베디드 SW를 공부하고 있습니다. MCU 펌웨어와 임베디드 리눅스 드라이버, 두 프로세서 사이의 통신과 안전 정지를 주로 다룹니다.

## 프로젝트

### [rpi5-camera-bsp](https://github.com/steppenhj/rpi5-camera-bsp) — 카메라를 커널 단부터 다시 올리기
라즈베리파이 5 카메라 모듈 3(IMX708)을 자동 인식 없이, 직접 쓴 디바이스 트리 오버레이와 직접 빌드한 센서 드라이버로 다시 올렸습니다.

- 드라이버 안에 `ktime` 구간 기록을 넣어, 모드 전환 때마다 전원을 다시 켜고 공통 레지스터를 다시 쓰는 구간이 병목인 것을 찾았습니다.
- 전원 관리 수정을 지금 커널로 백포트하고 카메라 I2C를 100 → 400kHz로 올려, 모드 전환 1회를 **74.7ms → 14.2ms** 로 줄였습니다(양 끝 각 50회 평균 · 백포트만 했을 때 45.7ms).

`C` `Linux kernel module` `Device Tree` `I2C`

### [Neuro-Drive](https://github.com/steppenhj/Neuro-Drive) — RPi 5 + STM32 분산 제어 RC카
라즈베리파이 5(Linux)가 웹 조종·네트워크·모드 관리를, STM32(FreeRTOS)가 모터 제어와 안전 정지를 맡는 RC카입니다.

- 리눅스 유저 공간에서는 제어 주기를 보장할 수 없어 STM32를 분리했고, 모터 태스크는 `osDelayUntil` 로 10ms 주기를 고정했습니다.
- 통신이 500ms 끊기면 정지하는 감시를 STM32와 호스트 두 층에 뒀습니다. Return-to-Home 중 명령이 없는 구간을 두절로 오인하는 문제는 keep-alive로 갈랐습니다.
- UART 부트로더를 직접 짰습니다. CRC를 통과한 이미지에만 검증 완료 표시를 남겨, 전송이 중간에 끊겨도 반쯤 쓴 이미지로 넘어가지 않는 것을 보드에서 확인했습니다.

`C` `C++17` `FreeRTOS` `STM32F411RE` `STM32F446RE` `Raspberry Pi 5` `UART` `UDP`

### [multi-mcu-can](https://github.com/steppenhj/multi-mcu-can) — STM32 두 노드 CAN 2.0 통신
- F446RE(내장 bxCAN)와 F411RE(SPI로 MCP2515)를 500kbps 한 버스에 묶어 하트비트를 주고받았습니다. 500kbps는 두 보드 클럭(45MHz · 8MHz)에서 모두 오차 없이 나눠떨어져서 골랐습니다.
- 전원·GND → 루프백 → 2노드 순서로, 아래 단계가 확인되기 전엔 다음 단계를 올리지 않았습니다.

`C` `STM32 HAL` `bxCAN` `MCP2515` `SPI`

## 자격
정보처리기사(2026) · AWS Certified Cloud Practitioner(2025)

## 연락
hermann8hesse@gmail.com
