# Branching and Releases

## Branch

| Branch | 역할 | Base | Merge |
|---|---|---|---|
| `main` | stable, release 기준 | - | - |
| `dev` | 통합 branch | `main` | - |
| `feat/issue-<N>-<slug>` | Issue 기반 기능 작업 | `dev` | squash merge |
| `fix/issue-<N>-<slug>` | Issue 기반 버그 수정 | `dev` | squash merge |
| `field/<YYYY-MM-DD>` | 실차 현장 튜닝과 실험 | `dev` | 승격 시 merge commit |
| `hotfix/<slug>` | 대회 직전 긴급 수정 | `main` 또는 freeze branch | main/dev 반영 |

## Field branch

실차 테스트에서는 빠른 튜닝과 기록 보존이 중요하다. `field/<YYYY-MM-DD>` branch는 현장 실험을 위한 branch다.

```bash
git checkout dev
git pull
git checkout -b field/2026-07-01
```

Field branch 기준:

- 현장에서는 작은 commit을 자주 남긴다.
- commit message가 거칠어도 테스트 조건과 결과는 남긴다.
- 좋은 결과만 정리해서 `dev`로 승격한다.
- 승격 PR은 merge commit으로 field history를 보존할 수 있다.
- safety 관련 변경은 현장 branch에 머물더라도 Issue에 남긴다.

## PR

- 기본 base는 `dev`이다.
- 처음에는 draft PR로 만든다.
- 완료 조건, 테스트 결과, 남은 리스크를 본문에 적는다.
- 하드웨어 변경이 연결되면 사진, 측정값, test log를 첨부한다.
- ASMS, E-stop, brake, steering 관련 PR은 관련 owner review가 필요하다.

## Freeze branch

검차 또는 대회 제출 후보가 생기면 freeze branch를 만든다.

```text
freeze/jj-inspection-candidate-YYYY-MM-DD
freeze/jj-competition-candidate-YYYY-MM-DD
```

Freeze branch에서는 다음 변경만 허용한다.

- 검차 또는 안전 P0 fix
- 주최 측 공지 반영
- operator/test script 오류 수정
- 대회 직전 설정 고정

## Release tag

```text
jj-inspection-ready-YYYYMMDD
jj-brake-test-ready-YYYYMMDD
jj-competition-final-YYYYMMDD
```

Tag에는 vehicle revision, software commit, config checksum, test gate 결과를 적는다.

