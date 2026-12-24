<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-scope-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-scope-light.svg" />
  <img alt="Jeonghwan Park — Embedded Firmware, Hardware Control, Communication Interfaces" src="./assets/hero-scope-dark.svg" width="880" />
</picture>

<p>
  <a href="mailto:pjhdev25@gmail.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Email-pjhdev25%40gmail.com-1961D6?style=flat-square&logo=gmail&logoColor=white&labelColor=38414C" />
      <source media="(prefers-color-scheme: light)" srcset="https://img.shields.io/badge/Email-pjhdev25%40gmail.com-0969DA?style=flat-square&logo=gmail&logoColor=white&labelColor=24292F" />
      <img src="https://img.shields.io/badge/Email-pjhdev25%40gmail.com-1961D6?style=flat-square&logo=gmail&logoColor=white&labelColor=38414C" alt="Email: pjhdev25@gmail.com" />
    </picture>
  </a>
</p>

경상국립대학교 **전기공학과** 전공 · **전기기사 · 정보처리기사** 보유 · **KDT AI캠퍼스 온디바이스AI SW개발 1기** (2026.07 – 2027.02 수료 예정)

**STM32(Cortex-M) 기반 하드웨어 제어**(모터 · 센서 · FSM)와 **임베디드 통신 인터페이스** 구현에 집중하며, 데이터시트와 물리 신호 레벨에서 원인을 분석해 신뢰성 있는 펌웨어에 관심이 있습니다.

## Featured Projects

### [Project-ParkingLot](https://github.com/pjoong4/Project-ParkingLot) — STM32F411 스마트 주차장 차단기 제어 펌웨어
> 1차로 교행 사고 방지용 출입구 차단기(`plMachine`) 제어 펌웨어 담당 *(4인 팀)*

- **서보 & 인터록 FSM:** `TIM4` PWM 이중 SG90 서보 Non-blocking 등속 제어, 다중 차량 카운트 · 상호 인터록 · 15초 자동 영점 복구 FSM 구현
- **초음파 간섭 해소:** 4채널 HC-SR04 동시 발사 간섭을 Non-blocking Round-Robin 순차 폴링과 연속 감지 디바운싱으로 해결
- **비상 제어 & CI:** `EXTI` 하드웨어 인터럽트 비상 수동 개폐, 2채널 RGB LED 경광등 제어 및 ARM GCC CMake CI 빌드 통합

`C` · `STM32F411 (HAL)` · `TIM PWM` · `EXTI` · `FSM` · `CMake`

---

### [Project-Mugunghwa](https://github.com/pjoong4/Project-Mugunghwa) — STM32 · Arduino 인터랙티브 IoT 제어 펌웨어
> Raspberry Pi TCP 서버 연동 현장 제어 보드(STM32) 및 원격 현황판(Arduino) 펌웨어 담당 *(2인 팀)*

- **현장 제어 (STM32):** `TIM3` PWM 인형 회전 서보 FSM, `TIM1` PWM RGB LED 상태 표시, HW/SW 디바운싱 버튼 제어 구현
- **Software I2C 드라이버:** GPIO Open-Drain Bit-Banging 기반 16×2 LCD(PCF8574/HD44780) 드라이버 직접 구현
- **무선 통신 연동:** STM32–`ESP-01`(Wi-Fi AT/TCP) 명령·응답 동기화 및 재접속 감시, Arduino–`HC-06`(Bluetooth) 원격 현황판 패킷 처리

`C` · `C++` · `STM32F411 (HAL)` · `Arduino` · `SW I2C` · `Wi-Fi (ESP-01)` · `Bluetooth (HC-06)`

## Other Projects

| 프로젝트 | 요약 | 스택 |
| :--- | :--- | :--- |
| **[care-robot](https://github.com/carebot-team/care-robot)** *(팀 · 진행 중)* | TurtleBot3 Waffle 기반 돌봄 로봇 HW 통합 · STM32 펌웨어 및 ROS 2 / Gazebo 강화학습 검증 환경 구축 | `C/C++` `Python` `STM32` `ROS 2` `Gazebo` |
| **[Project-Battery](https://github.com/pjoong4/Project-Battery)** *(2인 팀)* | 폐건전지 4종(9V · AA · AAA · COIN) 데이터셋 통합 및 YOLOv8s 분류 모델 반복 학습 (mAP50 0.744) | `Python` `YOLOv8` |
| **[Project-BuckConverter](https://github.com/pjoong4/Project-BuckConverter)** *(개인)* | 150V → 100V 강압 DC-DC Buck 컨버터 제어기 설계 및 PSIM 스위칭 시뮬레이션 검증 | `MATLAB` `PSIM` |

## Practice

- **[LeetCode](https://github.com/pjoong4/LeetCode)** — C 언어 기반 자료구조 · 비트 연산(Bit Manipulation) 알고리즘 풀이

## Technical Stack

| 영역 | 기술 |
| :--- | :--- |
| **Languages** | <img src="./assets/stack/c.svg" height="22" alt="C" /> <img src="./assets/stack/cpp.svg" height="22" alt="C++" /> <img src="./assets/stack/python.svg" height="22" alt="Python" /> <img src="./assets/stack/matlab.svg" height="22" alt="MATLAB" /> |
| **MCU** | <img src="./assets/stack/stm32-f4-cortex-m4.svg" height="22" alt="STM32 F4 / Cortex-M4" /> <img src="./assets/stack/arduino.svg" height="22" alt="Arduino" /> <img src="./assets/stack/raspberry-pi-4.svg" height="22" alt="Raspberry Pi 4" /> |
| **Interfaces** | <img src="./assets/stack/tim-pwm.svg" height="22" alt="TIM PWM" /> <img src="./assets/stack/exti.svg" height="22" alt="EXTI" /> <img src="./assets/stack/gpio.svg" height="22" alt="GPIO" /> <img src="./assets/stack/uart.svg" height="22" alt="UART" /> <img src="./assets/stack/i2c.svg" height="22" alt="I2C" /> <img src="./assets/stack/wi-fi.svg" height="22" alt="Wi-Fi" /> <img src="./assets/stack/bluetooth.svg" height="22" alt="Bluetooth" /> |
| **Tools** | <img src="./assets/stack/ubuntu.svg" height="22" alt="Ubuntu" /> <img src="./assets/stack/vscode.svg" height="22" alt="VSCode" /> <img src="./assets/stack/stm32cubemx.svg" height="22" alt="STM32CubeMX" /> <img src="./assets/stack/cmake.svg" height="22" alt="CMake" /> <img src="./assets/stack/git.svg" height="22" alt="Git" /> <img src="./assets/stack/github.svg" height="22" alt="GitHub" /> |

---

<p align="center">
  <a href="https://github.com/pjoong4">GitHub</a> &nbsp;·&nbsp;
  <a href="https://github.com/pjoong4?tab=repositories">Repositories</a> &nbsp;·&nbsp;
  <a href="mailto:pjhdev25@gmail.com">pjhdev25@gmail.com</a>
</p>
