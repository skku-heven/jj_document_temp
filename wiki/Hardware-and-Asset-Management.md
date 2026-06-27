# Hardware and Asset Management

## 관리 대상

| 대상 | 예시 | 관리 기준 |
|---|---|---|
| 도면 | frame, bracket, steering, brake | revision과 변경 이유 기록 |
| BOM | 배터리, 모터, 센서, actuator, switch | source, 수량, 규정 영향 기록 |
| Wiring | power, signal, E-stop, brake light | diagram과 사진 관리 |
| Calibration | steering center, brake travel, actuator limit | 날짜, 담당자, 측정값 기록 |
| Test evidence | 사진, 영상, log, measurement sheet | Issue 또는 milestone에 연결 |

## Revision

차량 revision은 다음 단위로 관리한다.

```text
vehicle-rev-a
vehicle-rev-b
vehicle-rev-c
```

Revision이 바뀌는 기준:

- frame 또는 roll hoop 구조 변경
- brake system 변경
- battery mounting 변경
- sensor/actuator mounting 위치 변경
- steering geometry 변경
- ASMS/E-stop wiring 변경

## BOM 기준

BOM에는 다음을 포함한다.

- part name
- specification
- quantity
- supplier
- installed location
- regulation relevance
- replacement history
- owner

안전/검차 관련 부품은 임시 대체품 사용 여부를 명확히 남긴다.

## Wiring 기준

- 고전류 배선과 signal 배선을 구분한다.
- fuse, relay, switch 위치를 diagram에 표시한다.
- 배선 색상 또는 label 규칙을 둔다.
- E-stop, ASMS, brake light 회로는 독립적으로 추적 가능해야 한다.
- 테스트 후 변경한 배선은 사진과 diagram을 같이 갱신한다.

## Sensor and actuator mounting

센서와 액추에이터 장착 변경 시 다음을 남긴다.

- 장착 위치
- 장착 방식
- 운전자 helmet clearance
- vibration risk
- cable strain relief
- weather protection
- calibration 영향
- test result

## Field log

실차 테스트마다 다음을 남긴다.

```markdown
## Field Test YYYY-MM-DD

- Vehicle revision:
- Software branch/commit:
- Driver:
- ASR:
- Safety Owner:
- Goal:
- Changed parameters:
- Passed gate:
- Result:
- Failure:
- Next action:
- Evidence:
```

현장 기록은 완벽한 문장보다 빠른 보존을 우선한다. 이후 정리할 때 Issue와 PR에 연결한다.

