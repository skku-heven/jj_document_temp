# Testing and Verification

## 테스트 gate

| Gate | 목적 | 통과 기준 |
|---|---|---|
| G0 Static | 도면, wiring, config, code 검토 | P0 규정 위반 없음 |
| G1 Bench | 부품 단위 동작 확인 | 센서/액추에이터/스위치 단독 동작 |
| G2 Jack-up | 바퀴를 띄운 상태에서 구동/조향/제동 확인 | 사람이 위험 구역 밖에 있고 emergency 동작 확인 |
| G3 Low-speed manual | 수동 저속 주행 | 제동, 조향, 전원차단 확인 |
| G4 Low-speed autonomous | 제한 속도 자율 주행 | ASMS/E-stop 동작, command limit 확인 |
| G5 Brake inspection rehearsal | 제동 검사 대비 | 정해진 구역 내 정지 |
| G6 Field mission | K-City 주행 대비 | test owner 승인 |

Gate를 건너뛰지 않는다. 급한 일정일수록 gate를 더 작게 쪼개서 통과한다.

## 테스트 전 중지 조건

다음 중 하나라도 해당하면 실차 자율주행 테스트를 시작하지 않는다.

- E-stop 미동작
- 비상 전원차단 미동작
- 제동등 미동작
- 브레이크 pedal 또는 actuator 이상
- AS state 확인 불가
- Driver 보호 장구 미착용
- Safety Owner 부재
- 주행 구역 통제 불가

## Bench test

Bench에서 확인할 항목:

- sensor data read
- actuator command range
- ASMS input/output
- E-stop RUN/PAUSE
- brake light circuit
- command timeout
- logging

## Jack-up test

Jack-up 테스트는 구동 바퀴가 지면과 접촉하지 않는 상태에서 수행한다.

확인할 항목:

- ASMS Off에서 자율 command 무효
- AS-On에서 command 전달
- AS-Emergency에서 tractive unavailable
- E-stop PAUSE에서 brake engaged
- command timeout에서 safe state
- steering limit 적용

## Low-speed test

초기 자율주행은 속도 제한을 둔다.

- 테스트 구역 확인
- Driver와 ASR 역할 확인
- 원격 E-stop 담당자 배치
- 시작 전 brake test
- 단일 기능만 테스트
- 실패 시 즉시 중지하고 원인 기록

## Braking inspection rehearsal

규정의 제동 검사 유형을 기준으로 rehearsal을 준비한다.

1. E-stop remote braking으로 제동 구역 내 정지
2. 제동 구역 끝 cone을 LiDAR 또는 camera로 인식하여 정지

GPS는 path following에 사용할 수 있으나, 제동 trigger는 검사 조건에 맞춘다.

## Evidence

| 테스트 | Evidence |
|---|---|
| switch test | 영상, 측정 sheet |
| brake test | 정지 거리, 영상, 담당자 |
| ASMS test | state log, 영상 |
| software test | commit, config, rosbag/log |
| field test | field log, video, issue link |

