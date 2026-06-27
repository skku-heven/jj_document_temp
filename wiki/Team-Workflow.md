# Team Workflow

## 역할

| 역할 | 책임 |
|---|---|
| Team Lead | 일정, 우선순위, 규정 해석, 대외 제출, 최종 승인 |
| Vehicle Lead | 프레임, 구동계, 조향, 제동, 검차 준비 |
| Electrical Lead | 배터리, 전원 차단, 배선, 제동등, 센서 전원 |
| Autonomous Lead | ASMS, E-stop, perception/planning/control 통합 |
| Safety Owner | 테스트 gate, 위험 평가, 중지 권한 관리 |
| Driver | 수동 주행, 비상 대응, 보호 장구 확인 |
| ASR | 자율주행 시스템과 ASMS/E-stop 운영 책임 |
| Task Owner | Issue 단위 구현, 제작, 검증 증거 책임 |
| Reviewer | 설계, 코드, 안전성, 재현성 확인 |

현장 테스트에서는 Safety Owner, Driver, ASR의 중지 판단이 모든 작업보다 우선한다.

## 작업 흐름

```
Need / Rule / Defect / Test finding
        ↓
Issue
        ↓
Backlog
        ↓
Ready
        ↓
In progress
        ↓
Design / Build / Code
        ↓
Review
        ↓
Test gate
        ↓
Done
```

하드웨어 작업도 Issue로 관리한다. 부품 제작, 배선 변경, 센서 bracket 수정, 브레이크 세팅 변경은 모두 재현 가능한 기록을 남긴다.

## Issue 작성 기준

좋은 Issue는 다음을 가진다.

- 변경 대상: frame, brake, steering, wiring, ASMS, software, test 중 하나
- 완료 조건: 측정값, 사진, test result, PR, 도면 갱신 등
- 안전 영향: 없음, 낮음, 높음
- 검차 영향: 없음, 가능성 있음, 직접 영향
- 테스트 gate: bench, jack-up, low-speed, braking, field 중 하나

## 실차 변경 승인

다음 변경은 작업 전 review가 필요하다.

- 브레이크 계통
- 조향 계통
- 배터리, 전원 차단, 고전류 배선
- ASMS/E-stop
- 센서/액추에이터 장착 위치
- 차량 치수, 중량, 롤 후프, 방화벽
- control limit, emergency behavior

## PR 기준

- 소프트웨어 변경은 draft PR로 시작한다.
- 설정 파일, calibration, launch 변경도 PR 대상이다.
- 실차 테스트에서 나온 임시 튜닝은 `field/<date>` branch에 남긴다.
- `dev`에 들어가는 변경은 review와 test evidence가 필요하다.

## 테스트 운영

테스트 전:

- 테스트 목표 확인
- 차량 상태 확인
- Driver, ASR, Safety Owner 확인
- E-stop과 비상 전원차단 확인
- 주행 구역과 중지 신호 확인

테스트 후:

- 결과 요약
- 실패 원인
- 변경한 parameter
- 사진, log, video, bag 위치
- 다음 action

## 신규 합류 체크리스트

- 대회 규정의 안전 관련 항목 읽기
- 차량 주변 작업 안전 교육
- GitHub Issue/PR 흐름 확인
- 현재 차량 architecture 확인
- emergency stop 위치와 중지 절차 확인
- 첫 작업은 문서, bench test, 비안전 critical 작업부터 시작

