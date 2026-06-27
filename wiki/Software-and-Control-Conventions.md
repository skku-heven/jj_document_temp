# Software and Control Conventions

## 기본 원칙

1. 자작자율차 부문 code는 MORAI 실행을 전제로 설계하지 않는다.
2. sensor, actuator, ASMS, E-stop은 실제 hardware interface를 기준으로 추상화한다.
3. safety gate는 software convenience보다 상위에 둔다.
4. test 가능한 작은 node로 나눈다.
5. calibration과 limit은 code가 아니라 config로 관리한다.

## Node layer

```text
drivers/
  sensor drivers
  actuator drivers
  ASMS/E-stop interface

state_estimation/
  localization
  vehicle state

perception/
  lane/object/free-space

planning/
  route/behavior

control/
  steering/brake/tractive command

safety/
  AS state monitor
  command timeout
  emergency stop behavior

logging/
  telemetry
  rosbag/event log
```

## Topic convention

초기 topic은 다음 기준으로 시작한다. 실제 hardware 확정 후 갱신한다.

| Topic | 의미 |
|---|---|
| `/vehicle/state` | vehicle speed, steering, brake, mode |
| `/as/state` | AS-On, AS-Emergency, AS-Off |
| `/estop/state` | RUN, PAUSE, fault |
| `/control/command` | target steering, brake, tractive command |
| `/control/limited_command` | safety limit 적용 후 command |
| `/diagnostics` | node/hardware diagnostic |

## Control safety

control node는 다음을 만족해야 한다.

- AS state가 허용하지 않으면 actuator command를 내보내지 않는다.
- stale sensor input을 감지한다.
- command timeout을 감지한다.
- steering, brake, tractive limit을 config로 둔다.
- emergency state에서는 brake engaged가 우선한다.
- manual override와 autonomous command conflict를 log로 남긴다.

## Config

```yaml
vehicle:
  wheelbase_m: 0.0
  max_steering_rad: 0.0
  max_speed_mps: 0.0
safety:
  command_timeout_s: 0.2
  require_as_on: true
  emergency_brake_on_fault: true
```

확정되지 않은 값은 `0.0`으로 두지 않는다. 실제 코드에서는 missing config가 launch 실패로 이어져야 한다.

## Logging

실차 주행 log에는 다음을 포함한다.

- git commit
- vehicle revision
- config checksum
- AS state
- E-stop state
- control command
- limited command
- actuator feedback
- diagnostic status
- fault transition

주행 실패는 video만으로 분석하지 않는다. software log와 hardware observation을 같이 남긴다.

