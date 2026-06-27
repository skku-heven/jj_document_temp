# 자작자율차 운영 기준

## 기본 정보

| 항목 | 기준 |
|---|---|
| 대회 부문 | 대학생 AI·S/W 모빌리티 경진대회 자작자율차 부문 |
| 대상 프로젝트 | 실제 코드 저장소 생성 후 연결 |
| 평가 구조 | K-City 예선 30%(300점), K-City 본선 70%(700점) |
| 핵심 제약 | 팀 자체 설계·제작 차량, 지정 배터리/모터/센서/액추에이터, 검차와 제동 검사 통과 |
| Simulator | MORAI를 운영 기준으로 사용하지 않음 |

## 운영 원칙

1. 안전과 규정 준수를 기능 개발보다 우선한다.
2. 차량 구조, 전장, 자율주행 시스템은 변경 이력과 검증 증거를 남긴다.
3. 실차 테스트는 gate를 통과한 범위에서만 진행한다.
4. 현장 튜닝은 빠르게 하되, `dev`에 들어가는 변경은 PR과 review를 거친다.
5. 운전자, ASR, 테스트 담당자는 매 테스트 전에 역할과 중지 권한을 확인한다.

## 처음 합류한 사람이 읽을 순서

1. [[Rules-and-Constraints]]
2. [[Vehicle-Safety-and-Inspection]]
3. [[Autonomous-System-Conventions]]
4. [[Testing-and-Verification]]
5. [[Team-Workflow]]
6. [[Code-Conventions]]
7. [[Branching-and-Releases]]

## 문서 맵

| 문서 | 목적 |
|---|---|
| [[Rules-and-Constraints]] | 일정, 배점, 참가 인원, 차량 제작 제약 |
| [[Vehicle-Safety-and-Inspection]] | 치수, 브레이크, 배터리, 보호 장구, 검차 기준 |
| [[Autonomous-System-Conventions]] | ASMS, E-stop, AS state, ASR 책임 범위 |
| [[Hardware-and-Asset-Management]] | 도면, BOM, 배선, 센서/액추에이터, 변경 이력 |
| [[Software-and-Control-Conventions]] | 실차 소프트웨어 인터페이스와 제어 안전 기준 |
| [[Testing-and-Verification]] | bench, jack-up, low-speed, braking, field test gate |
| [[Team-Workflow]] | Issue, PR, review, 실차 테스트 운영 절차 |
| [[Planning-and-Priorities]] | Priority field와 milestone 운용 |
| [[Requirements]] | 요구사항 card와 변경 관리 |
| [[SRR-Outline]] | 요구사항 검토 절차 |
| [[Code-Conventions]] | Python, C++, ROS, config, commit 기준 |
| [[Branching-and-Releases]] | 개발 branch와 실차 field branch 기준 |
| [[External-References]] | 원문 규정 링크 |

## 가장 중요한 리스크

| 리스크 | 관리 기준 |
|---|---|
| 검차 불합격 | 제작 기준을 요구사항과 체크리스트로 관리 |
| 제동 검사 실패 | 기계식 브레이크, 액추에이터, E-stop 테스트를 독립 gate로 운영 |
| ASMS/E-stop 오동작 | 상태 전이와 비상 제동을 소프트웨어/전장/운영 절차에서 중복 확인 |
| 기술보고서와 차량 불일치 | 주요 사양 변경 시 차량, 도면, 요구사항, 보고서 입력 자료를 함께 갱신 |
| 현장 튜닝 손실 | `field/<date>` branch와 test log로 이력 보존 |

