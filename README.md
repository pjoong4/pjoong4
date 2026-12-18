<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-scope-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-scope-light.svg" />
  <img alt="Jeonghwan Park — Embedded Firmware, STM32, Hardware Control" src="./assets/hero-scope-dark.svg" width="880" height="196" />
</picture>

<br />

**데이터시트와 물리 신호 레벨에서 원인을 분석하고, 신뢰성 있는 제어 시스템을 설계하는 임베디드 펌웨어 개발자 박정환입니다.**

경상국립대학교 **전기공학과** 전공 · **전기기사 · 정보처리기사** 보유  
**KDT AI캠퍼스 온디바이스AI SW개발 1기** *(2026.07 – 2027.02 수료 예정)*

**STM32(Cortex-M) 기반 하드웨어 제어(모터 · 센서 · FSM)**와 **다중 보드 통신 인터페이스** 구현에 집중하고 있으며,  
Embedded Linux · ROS 2 · On-Device AI 영역까지 시스템 시야를 넓히고 있습니다.

<br />

## Featured Projects

<br />

### [Project-ParkingLot — STM32F411 분산 스마트 주차 및 차단기 제어 펌웨어](https://github.com/pjoong4/Project-ParkingLot)

> <samp>Embedded Firmware · Multi-MCU · Interlock FSM</samp> &nbsp;·&nbsp; <b>출입구 차단기 보드(plMachine) 펌웨어 담당 (4인 팀)</b>

3개의 STM32 보드(`InfoMark`, `ParkingDetect`, `plMachine`)를 고속 UART로 연동한 분산 주차 관리 시스템에서  
1차로 교행 사고를 방지하는 차단기 제어 펌웨어를 전담 구현했습니다.

- **PWM 액추에이터 & 인터록 FSM**  
  `STM32F411` `TIM4` PWM(`PB8`/`PB9`) 입·출차 이중 서보 제어 및 4채널 `HC-SR04` 초음파 센싱 연동,  
  차량 진입 시 반대편 차단기를 강제 잠금·복귀하는 상호 인터록(Interlock) 상태 머신 설계

- **초음파 간섭(Crosstalk) 트러블슈팅**  
  다중 센서 동시 발사로 발생한 오측정(`0cm`/`300cm`)을 데이터시트 기반으로 분석해  
  트리거 주기를 `20ms → 60ms` 순차 폴링으로 재설계하여 오탐지 제거

- **다중 보드 고속 통신 연동**  
  보드 간 `Common GND` 기준 전위 통일, `921600 bps` 고속 UART 및  
  `0xAA 0x55` 헤더 멀티플렉싱(`$PARK`/`$EVENT` + PCM 오디오) 연동 참여

<sub>
  <b>Stack:</b> C · STM32 HAL · TIM PWM · UART (921600 bps) · I2C · I2S · Interlock FSM<br />
  <b>Platform:</b> 3× STM32F411 · HC-SR04 · Servo Motor · INMP441 · LM386 · 1602 LCD
</sub>

<br />

---

<br />

### [Project-Mugunghwa — 다중 보드 연동 인터랙티브 IoT 제어 시스템](https://github.com/pjoong4/Project-Mugunghwa)

> <samp>MCU Firmware · Wireless Comm · Multi-Board IoT</samp> &nbsp;·&nbsp; <b>STM32 · Arduino 펌웨어 담당 (2인 팀)</b>

`Jetson`(비전 관측) ↔ `Raspberry Pi`(TCP 서버 · 경기 제어 · MariaDB) ↔ `STM32`/`Arduino` 분산 IoT 시스템에서  
현장 제어 및 원격 표시 펌웨어를 담당했습니다.

- **다중 보드 액추에이터 · 표시 제어**  
  `STM32` 기반 인형 회전 모터, 시작/중지 하이브리드 버튼, LED · 현장 LCD 제어 및  
  `Arduino` 기반 별도 위치 현황판 LCD 표시 펌웨어 구현

- **무선 통신 프로토콜 동기화**  
  `ESP-01` Wi-Fi TCP 클라이언트 패킷 파싱 및 `Bluetooth` 중계 수신을 구현해  
  서버 경기 명령(`COUNT`, `TIME`, 회전 트리거)과 액추에이터 완료 응답 간 상태 동기화

<sub>
  <b>Stack:</b> C · STM32 HAL · Arduino · UART · ESP-01 Wi-Fi (AT/TCP) · Bluetooth · I2C<br />
  <b>Platform:</b> STM32 · Arduino · Raspberry Pi · NVIDIA Jetson
</sub>

<br />

---

<br />

#### Other Projects

- **[Project-Battery](https://github.com/pjoong4/Project-Battery)** — On-Device Vision AI (폐건전지 4종 실시간 분류, 검증 mAP50 `0.773` / mAP50-95 `0.639`)  
  <sub>Python · YOLOv8 · OpenCV · PySide6</sub>

- **진행 중인 프로젝트 *(완료 후 공개 예정)*** — 온디바이스 AI 및 로보틱스 연동 시스템  
  <sub>STM32 · ROS 2 · Embedded Linux</sub>

<br />

## Practice & Notes

- **[LeetCode](https://github.com/pjoong4/LeetCode)** — C 언어 기반 자료구조 및 비트 연산(Bit Manipulation) 알고리즘 풀이  
  <sub>C</sub>

- **Practice-Firmware *(정리 후 공개 예정)*** — ARM Cortex-M 주변장치(GPIO · Timer · UART · Interrupt) 제어 실습  
  <sub>C · STM32</sub>

<br />

## Technical Stack

- **Languages:** C · C++ · Python

- **MCU & Hardware:** STM32 (F4 / Cortex-M) · Arduino · Raspberry Pi · HC-SR04 · Servo Motor · LCD

- **Interfaces & Control:** UART (921600 bps) · I2C · I2S · Timer PWM · ADC · ESP-01 Wi-Fi · Bluetooth · FSM

- **OS, Robotics & Tools:** Embedded Linux · ROS 2 · OpenCV · YOLOv8 · STM32CubeIDE · Git / GitHub · VS Code

<br />

---

<p align="center">
  <samp>
    <a href="https://github.com/pjoong4">github</a> &nbsp;·&nbsp;
    <a href="https://github.com/pjoong4?tab=repositories">repositories</a> &nbsp;·&nbsp;
    <a href="mailto:pjhdev25@gmail.com">pjhdev25@gmail.com</a>
  </samp>
</p>
