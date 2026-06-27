# Requirements

## 요구사항을 관리하는 이유

자작자율차는 소프트웨어만으로 완성되지 않는다. 차량 구조, 전장, 제동, 자율주행 상태, 테스트 절차가 서로 맞아야 한다. 요구사항을 관리하는 목적은 문서를 늘리는 것이 아니라, 다음을 막기 위해서다.

- 검차 기준을 놓친 채 제작이 진행되는 상황
- 브레이크, 전원 차단, E-stop 같은 P0 항목이 일정 후반에 발견되는 상황
- 하드웨어 변경이 소프트웨어 가정과 어긋나는 상황
- 테스트 실패 원인이 부품, 배선, code, calibration 중 어디인지 모르는 상황
- 기술보고서 입력 자료와 실제 차량 사양이 달라지는 상황

번호는 모든 아이디어에 붙이지 않는다. 안전, 검차, 인터페이스, 테스트 통과 기준에만 붙인다.

## 요구사항 ID

| Prefix | 범위 |
|---|---|
| `JJ-RULE` | 대회 규정 기반 제약 |
| `JJ-SAFE` | 안전, 운전자 보호, 비상 정지 |
| `JJ-MECH` | frame, suspension, steering, brake |
| `JJ-ELEC` | battery, wiring, switch, light |
| `JJ-AS` | ASMS, E-stop, autonomous state |
| `JJ-SW` | perception, planning, control, logging |
| `JJ-TEST` | 검차, 제동, bench, field test |

## Requirement Card

```markdown
### JJ-SAFE-001: 비상 전원차단 스위치

- Source: 2026 자작자율차 규정 2.14
- Statement: 차량은 두 개 이상의 비상 전원차단 스위치를 갖추고, 모든 전기장치와 전기모터를 차단할 수 있어야 한다.
- Rationale: 비상 상황에서 운전자와 외부 진행요원이 차량 동력을 즉시 차단하기 위함.
- Verification: visual inspection, continuity test, motor stop test, brake light still-on test.
- Owner: electrical
- Status: Draft / Approved / Implemented / Verified
- Linked Issues: #...
```

## 초기 요구사항 목록

| ID | Statement | Verification |
|---|---|---|
| JJ-RULE-001 | 차량은 4륜 구조이며 정지/직진/커브에서 4개 차륜이 모두 접지한다. | visual inspection, low-speed test |
| JJ-MECH-001 | 전장 3.0 m, 전폭 1.7 m 제한을 만족한다. | dimension measurement |
| JJ-MECH-002 | 축거 1.3 m 이상, 윤거 0.7 m 이상을 만족한다. | dimension measurement |
| JJ-MECH-003 | 운전자 제외 중량 150 kgf 이상을 만족한다. | weight measurement |
| JJ-SAFE-001 | 두 개 이상의 비상 전원차단 스위치를 설치한다. | switch test |
| JJ-SAFE-002 | 제동등은 전원 스위치 OFF 상태에서도 동작한다. | brake light test |
| JJ-MECH-010 | 브레이크 페달은 4개 바퀴를 동시에 제동한다. | brake inspection |
| JJ-ELEC-001 | 지정 배터리 외 구동 동력원을 사용하지 않는다. | BOM review, inspection |
| JJ-AS-001 | ASMS는 조향, 제동 액추에이터, 구동 모터의 On/Off가 가능하다. | ASMS functional test |
| JJ-AS-002 | ASMS Off 상태에서는 자율주행 요청으로 차량 동작이 발생하지 않는다. | jack-up test |
| JJ-AS-003 | E-stop RUN은 AS-On, PAUSE는 AS-Emergency로 전환한다. | E-stop test |
| JJ-TEST-001 | 실차 자율주행 전 bench와 jack-up gate를 통과한다. | test checklist |

## 요구사항 상태

| 상태 | 의미 |
|---|---|
| Draft | 아직 해석 또는 source 확인 중 |
| Approved | 구현 기준으로 사용할 수 있음 |
| Implemented | 차량/code/config에 반영됨 |
| Verified | 테스트 증거로 확인됨 |
| Deprecated | 더 이상 사용하지 않지만 이력 보존 |

## 변경 절차

1. 변경 이유와 source를 Issue에 남긴다.
2. 안전/검차 영향 여부를 표시한다.
3. 도면, BOM, code, test 중 영향받는 항목을 나열한다.
4. 필요한 reviewer를 지정한다.
5. 테스트 gate를 통과한 뒤 Done 처리한다.

