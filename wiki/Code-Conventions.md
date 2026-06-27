# Code Conventions

## Python

- Formatter: `black`, line length 88
- Import order: standard library, third-party, ROS, project local
- Naming: module/function/variable `snake_case`, class `PascalCase`, constant `UPPER_SNAKE_CASE`
- ROS node는 `rospy.loginfo`, `rospy.logwarn`, `rospy.logerr`를 사용한다.
- hardware access code는 mock 가능한 interface 뒤에 둔다.

## C++

- ROS1 Noetic 기준 C++14 이상을 사용한다.
- Formatter: `clang-format`, Google style base, line length 100
- Naming: class/struct `PascalCase`, function/variable `snake_case`, member variable trailing `_`
- Header guard는 `#pragma once`를 사용한다.
- Include order: module header, C/C++ standard, third-party, ROS, project local

## ROS

- Package name: lower `snake_case`
- Topic name: `/snake_case`
- Frame name: REP-103/105 기준
- Launch argument는 기본값과 설명을 둔다.
- Safety 관련 parameter는 launch 시 명시적으로 보이게 둔다.
- 실차 actuator command topic은 raw command와 limited command를 분리한다.

## Config

- YAML key는 `snake_case`로 작성한다.
- vehicle dimension, limit, calibration은 code에 하드코딩하지 않는다.
- missing critical config는 launch 실패로 처리한다.
- field tuning 값은 날짜와 branch를 남긴다.

## Shell

- Shebang: `#!/usr/bin/env bash`
- 시작 옵션: `set -Eeuo pipefail`
- 변수 expansion은 항상 quote한다.
- 실차 실행 script는 현재 branch, commit, config checksum을 출력한다.

## Markdown

- H1은 한 페이지에 하나만 둔다.
- 코드 fence에는 언어를 명시한다.
- 측정값은 날짜와 단위를 같이 적는다.

## Commit

Conventional Commits를 사용한다.

| Type | 의미 |
|---|---|
| `feat:` | 기능 추가 |
| `fix:` | 버그 수정 |
| `docs:` | 문서 |
| `refactor:` | 동작 변경 없는 구조 개선 |
| `test:` | 테스트 추가/수정 |
| `chore:` | 도구, 설정, 의존성 |

Subject는 72자 이하로 작성한다. Body에는 safety, 검차, 테스트 영향이 있으면 반드시 적는다.

