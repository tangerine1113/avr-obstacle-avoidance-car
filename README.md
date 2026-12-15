# ATmega128A 초음파 장애물 회피 자동차

ATmega128A에서 초음파 센서와 DC 모터를 연동한 실습 프로젝트입니다. 버튼으로 수동 조종과 장애물 회피 모드를 전환합니다.

## 시연 영상

https://github.com/user-attachments/assets/968ff738-2dcd-462c-bc4a-08e490d1376c

## 동작

| 모드 | 동작 |
| --- | --- |
| 수동 조종 | UART1에서 F/B/L/R/S를 받아 전진, 후진, 좌회전, 우회전, 정지합니다. 소문자도 지원합니다. |
| 장애물 회피 | 전방 측정 거리가 20 cm를 초과하면 전진하고, 20 cm 이하이면 왼쪽으로 회전합니다. |

좌측·전방·우측 거리를 측정하며, 회피 방향 결정에는 전방 거리만 사용합니다. Timer1의 PWM으로 좌우 DC 모터 구동을 제어합니다.

### 주행 모드와 제어 흐름

버튼 입력 플래그로 버튼을 누르고 있는 동안 모드가 반복 전환되는 것을 방지합니다. 장애물 회피 모드에서는 매 반복마다 전방 거리에 따라 모터 명령을 선택합니다.

```mermaid
flowchart TD
    Manual["수동 조종 · UART1 명령"] -->|"버튼 누름"| Auto["장애물 회피"]
    Auto -->|"버튼 누름"| Manual
    Auto --> Measure{"전방 거리가 20 cm 초과?"}
    Measure -->|"예"| Forward["전진"]
    Measure -->|"아니요"| Left["좌회전"]
```

## 코드 구성

| 파일 | 역할 |
| --- | --- |
| `main.c` | 초기화, 모드 전환, 주행 판단 |
| `ultrasonic.c` | 초음파 센서 트리거 및 에코 펄스 측정 |
| `pwm.c` | Timer1 PWM, 모터 방향 제어 |
| `uart0.c`, `uart1.c` | 측정값 출력, 수동 조종 명령 수신 |
| `button.c`, `led.c` | 버튼 입력, LED 표시 |

## 빌드

Microchip Studio 또는 Atmel Studio에서 `07.AUTO_CAR_MY.cproj`를 엽니다. 프로젝트 설정에 지정된 ATmega128A 디바이스 팩이 설치되어 있는지 확인하고 **Build Solution**을 실행합니다. 펌웨어는 16 MHz 클록 기준입니다.

