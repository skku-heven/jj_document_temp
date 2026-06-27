# Autonomous System Conventions

## ASMS

ASMS는 Autonomous System Master Switch다. 차량의 자율주행 시스템을 제어하는 상위 safety gate로 설계한다.

ASMS는 다음 장치의 On/Off를 제어할 수 있어야 한다.

- steering actuator
- brake actuator
- tractive motor

ASMS는 일반 master switch와 구별되도록 외부에 `AS` 표시를 둔다.

## ASMS Off 기준

ASMS Off 상태에서는 다음을 만족한다.

- 자율주행 시스템 요청으로 조향, 제동, 기타 차량 동작이 발생하지 않는다.
- 센서와 차량 상태 데이터는 계속 동작할 수 있다.
- 수동 주행이 가능하다.
- 우발적 작동을 방지하기 위해 Off 상태 유지 또는 lock 기능을 둔다.

## Autonomous state

| State | Tractive System | Steering Actuator | Brake Actuator | 의미 |
|---|---|---|---|---|
| AS-On | available | available | available | 자율주행 가능 |
| AS-Emergency | unavailable | available 또는 unavailable | engaged | 비상 상태, 제동력 부여 |
| AS-Off | unavailable | unavailable | unavailable | 수동 주행 |

상태 전이는 software log와 외부 indicator로 확인 가능해야 한다.

## Start and finish sequence

1. 경기 시작 전 차량은 AS-Emergency 상태다.
2. 약 5초 후 E-stop 장치에서 `RUN` 신호를 받는다.
3. 차량은 AS-On으로 전환해 주행한다.
4. 결승점 통과 후 AS-Emergency로 수동 전환할 수 있다.
5. 시스템 오작동 또는 돌발 상황 발생 시 AS-Emergency로 전환하고 Emergency Brake System을 활성화한다.

## E-stop

| Mode | State |
|---|---|
| RUN | AS-On |
| PAUSE | AS-Emergency |

E-stop 기준:

- 코스 안에서 원격 제어 가능해야 한다.
- 비상정지 버튼은 2개 이상 설치한다.
- 버튼은 외부에서 쉽게 작동할 수 있는 위치에 둔다.
- 작동 시 차량은 PAUSE, 즉 AS-Emergency로 전환한다.

## ASR

ASR은 Autonomous System Responsible이다.

책임 범위:

- 자율주행 시스템 전체 운영
- 차량 작동 및 이동 시 자율주행 시스템 책임
- ASMS control
- 외부 자율주행 control 가능 여부 확인
- 테스트 전 AS state와 E-stop 확인

ASR은 Driver와 별도로 선정한다. 규정상 같은 인원이 될 수 있더라도, 테스트 운영에서는 가능하면 역할을 분리한다.

## Sensor and component mounting

- 센서와 구성 요소는 필요에 의해 탈부착 가능한 항목을 제외하고 단단히 고정한다.
- 어떤 상황에서도 운전자 헬멧과 접촉하지 않아야 한다.
- 모든 센서와 구성 요소는 롤 후프 최상단과 네 타이어 바깥 모서리가 만드는 공간 안에 둔다.
- 추가 허용 공간은 최대 지상 500 mm, 전면 타이어 전방 700 mm 이하로 관리한다.
- GPS 안테나와 신호 수신용 안테나는 예외적으로 공간을 초과해 장착할 수 있다.

## Software safety rule

자율주행 software는 ASMS와 E-stop을 우회하지 않는다.

- command publisher는 AS state를 확인한다.
- command timeout 시 안전 상태로 전환한다.
- brake command와 tractive command conflict를 방지한다.
- emergency state에서는 brake engaged가 우선한다.
- log에는 AS state, E-stop state, actuator enable, command timestamp를 남긴다.

