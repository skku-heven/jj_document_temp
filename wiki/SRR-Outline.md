# SRR Outline

SRR은 차량 제작, 자율주행 시스템, 테스트 계획이 같은 요구사항을 기준으로 움직이는지 확인하는 절차다.

## 1. Scope

- 대상 대회 부문
- 대상 차량 revision
- 대상 software branch
- 검토 milestone
- 검토에서 제외하는 항목

## 2. Source Documents

- 2026 자작자율차 부문 규정
- 대회 공지
- 차량 도면
- BOM
- wiring diagram
- ASMS/E-stop diagram
- test log

## 3. Competition Constraints

- 팀 구성과 운전자 조건
- 차량 치수와 중량
- 지정 배터리와 모터
- 브레이크와 제동등
- 운전자 보호 장구
- 비상 전원차단
- ASMS와 E-stop
- 검차와 제동 검사

## 4. System Context

```text
Sensors
  ↓
Perception / Localization
  ↓
Planning
  ↓
Control
  ↓
ASMS gate
  ↓
Steering / Brake / Tractive system
```

ASMS와 E-stop은 자율주행 software보다 상위의 safety gate로 설계한다.

## 5. Functional Requirements

| Area | 확인할 질문 |
|---|---|
| Mechanical | 치수, 접지, 롤 후프, 방화벽, bracket이 규정과 맞는가 |
| Electrical | 배터리, 전원 차단, 제동등, 배선 보호가 안전한가 |
| Brake | 수동 제동과 자율/E-stop 제동이 독립적으로 검증되는가 |
| ASMS | AS-On, AS-Emergency, AS-Off 상태가 명확한가 |
| Software | control command가 safety gate를 우회하지 않는가 |
| Test | 실차 주행 전 gate가 충분한가 |

## 6. Interface Requirements

- sensor input
- steering actuator command
- brake actuator command
- tractive enable
- ASMS state
- E-stop RUN/PAUSE
- driver/manual override
- logging and telemetry

## 7. Non-functional Requirements

- emergency stop latency
- brake stopping distance
- command timeout behavior
- wiring robustness
- water protection
- test reproducibility
- operator clarity

## 8. Verification Matrix

| Requirement | Test | Evidence | Owner |
|---|---|---|---|
| JJ-SAFE-001 | switch/motor stop test | video + checklist | electrical |
| JJ-MECH-001 | dimension measurement | measurement sheet | vehicle |
| JJ-AS-003 | E-stop RUN/PAUSE test | log + video | autonomous |

## 9. Risks and Decisions

- 검차 해석이 필요한 항목
- 부품 수급 리스크
- 구조 변경 리스크
- field tuning으로만 검증 가능한 항목
- 주행 전 반드시 닫아야 하는 P0

## 10. Exit Criteria

- P0 safety 요구사항이 owner와 test를 가진다.
- 검차 관련 요구사항이 checklist에 반영되어 있다.
- ASMS/E-stop 상태 전이가 표로 정리되어 있다.
- 실차 테스트 gate와 중지 조건이 정의되어 있다.
- 다음 milestone의 P0/P1 Issue가 Project에 반영되어 있다.

