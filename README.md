# 박해진 · Park Haejin

경북대학교 응용생물학 · 컴퓨터학부 인공지능컴퓨팅(복수전공) · 2027년 2월 졸업 예정
임베디드 SW를 공부하고 있습니다. MCU 펌웨어와 임베디드 리눅스 드라이버, 두 프로세서 사이의 통신과 안전 정지를 주로 다룹니다.

## 프로젝트

### [rpi5-camera-bsp](https://github.com/steppenhj/rpi5-camera-bsp) — 카메라를 커널 단부터 다시 올리기
라즈베리파이 5 카메라 모듈 3(IMX708)을 자동 인식 없이 직접 올린 프로젝트

- 디바이스 트리 오버레이 직접 작성 · 실행 중 커널과 같은 시점 소스로 센서 드라이버 빌드 · 기본 모듈 교체
- 드라이버 안 `ktime` 구간 기록으로 병목 확인 — 모드 전환마다 전원 재투입 · 공통 레지스터 재기록
- 전원 관리 수정 백포트 + 카메라 I2C 100 → 400kHz로 모드 전환 **74.7ms → 14.2ms** (양 끝 각 50회 평균 · 백포트만 45.7ms)

`C` `Linux kernel module` `Device Tree` `I2C`

### [Neuro-Drive](https://github.com/steppenhj/Neuro-Drive) — RPi 5 + STM32 분산 제어 RC카
라즈베리파이 5(Linux)가 웹 조종 · 네트워크 · 모드 관리, STM32(FreeRTOS)가 모터 제어 · 안전 정지를 맡는 구조

- 리눅스 유저 공간의 제어 주기 한계로 STM32 분리 · 모터 태스크 `osDelayUntil` 10ms 주기 고정
- 통신 500ms 두절 시 정지하는 감시를 STM32 · 호스트 두 층에 배치 · Return-to-Home 중 오탐은 keep-alive로 해결
- UART 부트로더 직접 구현 — CRC 통과 이미지에만 검증 완료 표시 · 전송이 끊겨도 반쯤 쓴 이미지로 넘어가지 않는 것을 보드에서 확인

`C` `C++17` `FreeRTOS` `STM32F411RE` `STM32F446RE` `Raspberry Pi 5` `UART` `UDP`

### [multi-mcu-can](https://github.com/steppenhj/multi-mcu-can) — STM32 두 노드 CAN 2.0 통신
- F446RE(내장 bxCAN) · F411RE(SPI-MCP2515)를 500kbps 한 버스로 묶어 하트비트 송수신
- 500kbps 선택 — 두 보드 클럭(45MHz · 8MHz)에서 모두 오차 없이 나눠떨어지는 속도
- 전원 · GND → 루프백 → 2노드 순서로 단계별 검증

`C` `STM32 HAL` `bxCAN` `MCP2515` `SPI`

## 자격
정보처리기사(2026) · AWS Certified Cloud Practitioner(2025)

## 연락
hermann8hesse@gmail.com
