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

**STM32(Cortex-M) 기반 하드웨어 제어**(모터 · 센서 · FSM)와 **임베디드 통신 인터페이스** 구현에 집중하며, 데이터시트와 물리 신호 레벨에서 원인을 분석해 신뢰성 있는 펌웨어를 설계합니다.

## Featured Projects

### [Project-ParkingLot](https://github.com/pjoong4/Project-ParkingLot) — STM32F411 스마트 주차장 출입구 차단기 제어 펌웨어

**역할:** 출입구 차단기 보드(`plMachine`) 제어 펌웨어 담당 (4인 팀) · **분야:** Embedded Firmware · STM32F411 · Interlock FSM

4인 팀 스마트 주차 관리 시스템에서 1차로 교행 사고를 방지하는 출입구 차단기 보드(`plMachine`)의 서보 제어 · 인터록 FSM · 센서 연동 펌웨어를 구현했습니다.

- **이중 서보 PWM 제어:** STM32F411 `TIM4` PWM(PB8/PB9)으로 입·출차 SG90 서보 2대를 구동하고, 경과 시간(`dt`) 기반 Non-blocking 등속 펄스 보간을 구현했습니다.
- **상호 인터록 FSM:** 연속 다중 차량 통행 카운트(`s_lane_count`), 양방향 상호 인터록(Interlock), 15초 무감지 자동 영점 복구(Watchdog Auto-Zero) 상태 머신을 설계했습니다.
- **초음파 간섭 해소:** 4채널 HC-SR04 동시 발사 간섭(Crosstalk) 오측정을 `HAL_GetTick` 기반 20ms → 60ms Non-blocking Round-Robin 순차 폴링과 연속 감지 디바운싱으로 해결했습니다.
- **비상 제어 & CI:** `PA10` EXTI 하드웨어 인터럽트 비상 수동 개폐(250ms 디바운싱 · 중복 카운트 방지 락), 2채널 RGB LED 경광등 제어, ARM GCC CMake CI 빌드 통합을 구현했습니다.

| 구분 | 구성 |
| :--- | :--- |
| **Stack** | C · STM32 HAL · TIM PWM · EXTI · GPIO · DWT · Interlock FSM · CMake |
| **Hardware** | STM32F411 (NUCLEO-F411RE) · SG90 Servo (×2) · HC-SR04 (×4) · RGB LED (×2) |

---

### [Project-Mugunghwa](https://github.com/pjoong4/Project-Mugunghwa) — STM32 · Arduino 인터랙티브 IoT 제어 펌웨어

**역할:** STM32 · Arduino 제어 펌웨어 담당 (2인 팀) · **분야:** MCU Firmware · Wireless Comm · Multi-Board Control

Raspberry Pi TCP 서버와 연동되는 인터랙티브 게임 시스템에서 현장 제어 보드(`stm32/game_controller`)와 원격 현황판(`arduino/game_controller`) 펌웨어를 구현했습니다.

- **STM32 현장 제어:** `TIM3` PWM(PA6) 인형 회전 서보 FSM(180°/0°, `SysTick` 1ms 스텝·직접 모드), `TIM1` PWM RGB LED 상태 표시, 하드웨어 RC 및 150ms SW 쿨다운/락 디바운싱 기반 시작·중지 버튼(PB4/PB5)을 구현했습니다.
- **Software I2C 드라이버:** PB8/PB9 GPIO Open-Drain Software I2C Bit-Banging 기반 16×2 LCD(PCF8574/HD44780) 드라이버를 직접 작성했습니다.
- **Wi-Fi TCP 통신 (STM32):** `ESP-01`(USART6, 38400 bps) AT/TCP 클라이언트 통신 · `+IPD` 패킷 파서 · 10초 주기 재접속 감시를 구현해 회전 명령과 완료 응답(`MOTOR@FRONT@OK` / `MOTOR@REAR@OK`)을 동기화했습니다.
- **Bluetooth 현황판 (Arduino):** `HC-06`(SoftwareSerial, 9600 bps) 수신 패킷(`COUNT`, `TIME`, `RESET`, `STOP`) 검증 · `APPLIED` ACK 응답 및 원격 16×2 I2C LCD 표시를 구현했습니다.

| 구분 | 구성 |
| :--- | :--- |
| **Stack** | C · C++ (Arduino) · STM32 HAL · TIM PWM · UART · ESP-01 Wi-Fi (AT/TCP) · Bluetooth (HC-06) · Software I2C |
| **Hardware** | STM32F411 (NUCLEO-F411RE) · Arduino Uno · ESP-01 · HC-06 · SG90 Servo · 16×2 I2C LCD · RGB LED |

## Other Projects

| 프로젝트 | 주요 내용 | 기술 스택 |
| :--- | :--- | :--- |
| **[care-robot](https://github.com/carebot-team/care-robot)**<br>*(팀 · 진행 중)* | **HW · FW · ROS 2 / Gazebo 담당** — TurtleBot3 Waffle 기반 돌봄 로봇의 전원 분배 결선·하드웨어 통합 및 STM32(NUCLEO-F411RE) 펌웨어(디스플레이 제외), AI 담당자의 RL World Model을 3D Gazebo Harmonic(`gazebo_world/`)에서 직접 학습·검증하고 결과를 피드백하는 ROS 2 제어 환경 구축 | C · C++ · Python · STM32 · ROS 2 · Gazebo |
| **[Project-Battery](https://github.com/pjoong4/Project-Battery)**<br>*(2인 팀)* | **데이터셋 · 모델 학습 담당** — 폐건전지 4종(9V · AA · AAA · COIN) 학습 데이터셋 병합·클래스 통합 및 YOLOv8s 1~4차 반복 학습 (`train-4` 검증 mAP50 0.744 / mAP50-95 0.639, 최고 mAP50 0.773) | Python · YOLOv8 |
| **[Project-BuckConverter](https://github.com/pjoong4/Project-BuckConverter)**<br>*(개인)* | 150 V 출력 전압을 100 V로 강압하는 Buck 컨버터 설계 후, PSIM 시뮬레이션으로 정상 동작 검증 | MATLAB · PSIM |

## Practice

- **[LeetCode](https://github.com/pjoong4/LeetCode)** — C 언어 기반 자료구조 · 비트 연산(Bit Manipulation) 알고리즘 풀이

## Technical Stack

| 영역 | 기술 |
| :--- | :--- |
| **Languages** | C · C++ · Python · MATLAB |
| **MCU** | STM32 (F4 / Cortex-M4) · Arduino · Raspberry Pi4 |
| **Interfaces** | TIM PWM · EXTI · GPIO · UART · I2C (HW / SW Bit-Banging) · ESP-01 Wi-Fi (AT/TCP) · Bluetooth (HC-06) |
| **Tools** | VSCode · STM32CubeMX · CMake · Git / GitHub · PuTTY |

---

<p align="center">
  <a href="https://github.com/pjoong4">GitHub</a> &nbsp;·&nbsp;
  <a href="https://github.com/pjoong4?tab=repositories">Repositories</a> &nbsp;·&nbsp;
  <a href="mailto:pjhdev25@gmail.com">pjhdev25@gmail.com</a>
</p>
