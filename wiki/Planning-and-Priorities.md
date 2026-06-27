# Planning and Priorities

## Project Priority field

Priority는 "점수 기대값"과 "안전/검차 리스크"를 함께 본다.

| Priority | 기준 | 예시 |
|---|---|---|
| P0 | 참가, 검차, 안전, 주행 중지 기능을 막는 항목 | 브레이크 불량, E-stop 미동작, ASMS 상태 전이 오류 |
| P1 | 예선/본선 점수에 직접 영향을 주는 핵심 기능 | 조향 제어 안정성, localization 실패, 센서 고정 불량 |
| P2 | 반복 테스트와 유지보수를 개선하는 항목 | log 개선, calibration tool, bracket 보강 |
| P3 | 일정 영향이 낮은 개선 | 문서 polish, minor cleanup, 편의 script |

P0는 성능 개발보다 우선한다. 안전 관련 P0는 담당자 배정 전에도 테스트를 중지할 수 있다.

## Issue 분류

| 분류 | 의미 |
|---|---|
| `rule` | 규정 해석, 검차 기준 |
| `mechanical` | frame, suspension, steering, brake, bracket |
| `electrical` | battery, power, wiring, switch, light |
| `autonomous-system` | ASMS, E-stop, AS state |
| `software` | perception, planning, control, logging |
| `test` | bench, low-speed, braking, field |
| `docs` | wiki, checklist, onboarding |

GitHub native Issue Type은 필수로 도입하지 않는다. 현재는 Project Priority와 label 조합만으로 충분히 운용한다.

## Milestone

| Milestone | 완료 기준 |
|---|---|
| Rule Baseline | 규정 기반 P0 요구사항 정리 |
| Rolling Chassis | 기본 차량 구조, 조향, 제동 조립 |
| Electrical Safe Power | 배터리, 전원 차단, 제동등, fuse/relay 기준 확인 |
| ASMS Baseline | AS-On, AS-Emergency, AS-Off 상태 구현 |
| Brake Test Ready | 기계식/자율/E-stop 제동 검사 대비 |
| Low-speed Autonomous | 제한 속도에서 자율 주행 loop 확인 |
| Inspection Ready | 자가 검차 기준표와 차량 evidence 정리 |
| Competition Build | 대회 전 최종 검차, 테스트, 운영 절차 완료 |

## Ready 기준

- 필요한 부품과 도구가 준비되어 있다.
- 작업 전 안전 위험이 확인되어 있다.
- 완료 조건이 측정 가능하다.
- 검차 영향 여부가 표시되어 있다.
- 테스트 gate가 지정되어 있다.

## Done 기준

- 변경이 실제 차량 또는 code에 반영되었다.
- 사진, 측정값, log, PR 중 필요한 증거가 남았다.
- 검차/안전/운영 문서에 영향이 있으면 wiki가 갱신되었다.
- 후속 리스크는 새 Issue로 분리되었다.

