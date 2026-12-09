# 제품 GCS용 MAVLink 메시지 설계안

[Plan.md](Plan.md)의 손발사형·캐터펄트형 제품 공통 계획이다. 기준은 PX4 `pd_1180` 브랜치다. 아래 메시지 이름과 필드는 설계 초안이며, 메시지 ID와 dialect XML은 아직 확정하지 않는다.

**1차 IMU 점검 범위는 커스텀 상태 메시지 2개, 커스텀 명령 0개다.** 무장, 엘레본 시험, 파라미터 읽기·쓰기, IMU 보정 시작은 기존 MAVLink 경로를 사용한다. 커스텀으로 추가할 부분은 `Plan.md` 8절의 한 화면 IMU 점검에 필요한 **현재 점검 결과**와 **재접속 후 복원 가능한 보정 상태**다. 먼저 표준 메시지로 얻을 수 있는 정보를 확인하고, 같은 요구사항을 충족하는 기존 수단이 있으면 해당 커스텀 메시지는 추가하지 않는다.

IMU 점검·보정 화면과 기본 QGroundControl 및 제품 GCS의 작업 흐름은 5절에 정리한다. **컴파스 3자세 정식 보정의 비교 시험은 별도 범위**이며, 6절에서 전용 시작 명령과 상태 보고를 정의한다.

## 1. 기능별 메시지 선택

| Plan.md | 기능 | 기존 MAVLink / PX4 경로 | 커스텀 판단 |
| --- | --- | --- | --- |
| §1·§4 | GNSS, 대기속도, 기본 비행 상태 | `GPS_RAW_INT`로 fix와 수신기 정확도, `ESTIMATOR_STATUS`로 추정 유효성, `VFR_HUD.airspeed`로 대기속도 표시. GNSS fix와 EKF의 실제 GNSS 융합 여부는 구분한다. 이 브랜치에서 센서 기반 대기속도가 아닌 경우 `VFR_HUD.airspeed`는 `NaN`이다. | 기본 표시는 불필요. 센서 영점과 응답은 기존 보정 절차·로그로 확인한다. 실제 융합·대기속도 소스의 전용 라이브 표시가 필수라면 표준 스트림 지원 확인 후 별도 검토. |
| §2·§7·§10 | 제품 모델·부품 구성 표시, 펌웨어 호환성 | `HEARTBEAT`로 기체 발견, `AUTOPILOT_VERSION`으로 보드·버전 확인, `PARAM_REQUEST_READ` → `PARAM_VALUE`로 `SYS_AUTOSTART`와 도입한 출고 식별값 조회. 설정 화면은 `COMPONENT_METADATA`와 MAVLink FTP 메타데이터를 사용한다. | 제품별 아이콘에는 불필요. 아래 프로필 대응표와 기존 파라미터 프로토콜을 사용한다. |
| §3·§5 | 발사 대기와 무장 거부 구분 | `HEARTBEAT`로 무장·모드, `EVENT`로 원인과 발사 감지기 알림. 상세 발사 상태는 현재 PX4 내부의 `launch_detection_status`를 참조한다. | 로그·이벤트로 충분하면 불필요. 재접속 시에도 이어지는 실시간 발사 단계 화면이 필요하면 `PAPY_LAUNCH_STATUS` 검토. |
| §5 | 무장 거부·비행 준비 안내 | `COMMAND_ACK`, `EVENT` 및 이벤트 메타데이터, `SYS_STATUS`의 prearm 비트, `HEARTBEAT`. 필요하면 `MAV_CMD_RUN_PREARM_CHECKS`로 검사 보고 갱신. `STATUSTEXT`는 보조 안내. | 불필요. ACK의 수락·거부, 실패 원인, 실제 무장 상태를 각각 표시한다. RC를 통한 무장 시도에는 GCS 명령 ACK가 없다. |
| §6 | 엘레본 개별·조합 점검과 작업자 판정 | 개별 시험에 `MAV_CMD_ACTUATOR_TEST`(310), `COMMAND_ACK`, `HEARTBEAT`, `EXTENDED_SYS_STATE`. 작업자 판정은 GCS 체크리스트에 저장한다. 조합 시험의 309번은 `development.xml`의 WIP 명령이다. | 1차 불필요. 조합 시험은 기존 절차로 시작하고 309번은 양쪽 빌드 지원과 기체 시험을 확인한 뒤 검토한다. ACK는 제어면이 실제로 움직였다는 증거가 아니다. |
| §7 | 파라미터 표시·쓰기 제한 | `PARAM_REQUEST_READ`, `PARAM_SET`, `PARAM_VALUE`, PX4 메타데이터 `readOnly`. 이 브랜치는 잠긴 항목에 `PARAM_ERROR`의 `MAV_PARAM_ERROR_READ_ONLY`를 전송한다. | 불필요. 표시 목록은 GCS, 쓰기 권한은 PX4가 적용한다. `PARAM_VALUE` 읽기값이 요청값과 일치하는지 확인하고, 재부팅 후 유지 여부는 따로 검증한다. |
| §8 | 보정 없이 한 화면 IMU 점검 | 기존 무장 검사 보고, `SYS_STATUS`, `ESTIMATOR_STATUS`, `CAL_GYRO*`·`CAL_ACC*` 파라미터. 파라미터는 보정값이지 현재 장착된 센서의 실시간 목록이 아니다. | **1차 `PAPY_IMU_CHECK_STATUS`**. 현재 장치 ID와 보정값 일치, 데이터 최신성, 정지 여부, 센서 간 일치, 추정 상태를 PX4가 판정해 전달한다. |
| §8 | IMU 보정 시작·진행·완료·저장 | `MAV_CMD_PREFLIGHT_CALIBRATION`으로 자이로(`param1=1`) 또는 가속도계(`param5=1`) 시작. 이 브랜치의 `COMMAND_ACK`는 시작 수락을 뜻하며 기존 QGC는 `[cal]` `STATUSTEXT`로 진행을 표시한다. | **1차 `PAPY_IMU_CAL_STATUS`**. 시작 명령은 그대로 두고, 자세별 완료·작업 상태·저장 결과만 구조화한다. |
| §8 | 컴파스 6자세·3자세 정식 보정 비교 | 기본 QGC의 `MAV_CMD_PREFLIGHT_CALIBRATION`(`param2=1`)과 기존 6자세 절차는 유지한다. | **별도 시험용 `MAV_CMD_PAPY_MAG_CAL_3POSE`**. 기존 명령이나 파라미터 변경으로 3자세 정식 보정을 시작하지 않는다. 진행·복원에는 6절의 상태 메시지를 검토한다. |

표준 스트림과 메타데이터 지원은 대상 보드의 빌드 및 링크 프로파일에서 확인한다. [MAVLink 공통 정의](https://mavlink.io/en/messages/common.html) · [MAVLink Events](https://mavlink.io/en/services/events.html) · [Component Metadata](https://mavlink.io/en/services/component_metadata.html) · [309번 WIP 명령](https://mavlink.io/en/messages/development.html#MAV_CMD_ACTUATOR_GROUP_TEST) · [PX4 대기속도 스트림](src/modules/mavlink/streams/VFR_HUD.hpp) · [PX4 파라미터 처리](src/modules/mavlink/mavlink_parameters.cpp) · [PX4 보정 진행 텍스트](src/modules/commander/calibration_messages.h)

### 제품 식별과 아이콘 표시

표준 MAVLink에는 손발사형·캐터펄트형을 직접 구분하는 메시지가 없다. 두 제품 모두 `HEARTBEAT.type`은 `MAV_TYPE_FIXED_WING`을 사용하고, 발사 감지 설정이나 이벤트는 제품 모델을 판별하는 데 사용하지 않는다. `AUTOPILOT_VERSION.product_id`도 이 브랜치에서는 비행제어 보드의 USB 제품 ID이므로 동체 모델 ID로 사용하지 않는다. [MAVLink 공통 정의](https://mavlink.io/en/messages/common.html) · [PX4 고정익 이륙 모드](https://docs.px4.io/v1.18/en/flight_modes_fw/takeoff) · [PX4 버전 메시지 송신](src/modules/mavlink/mavlink_main.cpp)

1. **연결한 기체의 값을 읽는다.** autopilot의 `HEARTBEAT`를 수신하면 기본 고정익 아이콘을 먼저 표시한다. 해당 기체에 `PARAM_REQUEST_READ`로 `SYS_AUTOSTART`를 요청하고 송신 `sysid`·`compid`와 `param_id`가 일치하는 `PARAM_VALUE`를 사용한다. 보드 및 펌웨어 호환성은 `AUTOPILOT_VERSION`으로 확인한다. 재접속·재부팅 또는 기체 전환 시 이전 판정을 그대로 사용하지 않고 새로 확인한다. [MAVLink 파라미터 프로토콜](https://mavlink.io/en/services/parameter.html)
2. **선택된 설정을 제품 프로필에 매핑한다.** [Plan.md](Plan.md) 2절의 배포 버전별 대응표를 사용한다. GCS 프로필에는 에어프레임 ID, 모델명, SVG 아이콘, 호환 보드·펌웨어와 허용 부품 구성을 연결한다. 한 제품의 세 조합이 같은 에어프레임 ID를 쓰면 그 ID만으로 부품 구성을 확정하지 않는다. 아래 이름은 설명용이며 실제 ID는 PX4에서 확정한다.

   | 에어프레임 설정 | 지도·기체 목록 아이콘 | 기체 상세 |
   | --- | --- | --- |
   | 손발사형 `HAND_A` / `HAND_B` / `HAND_C` 또는 공통 설정 | 손발사형 상면 실루엣 SVG | 손발사형 모델명과 선택된 에어프레임. 전용 설정이면 설정상 부품 구성도 표시한다. |
   | 캐터펄트형 `CAT_A` / `CAT_B` / `CAT_C` 또는 공통 설정 | 캐터펄트형 상면 실루엣 SVG | 캐터펄트형 모델명과 선택된 에어프레임. 전용 설정이면 설정상 부품 구성도 표시한다. |
   | 응답 대기·시간 초과·미등록 ID로 모델 확인 불가 | 기본 고정익 아이콘 | `모델 확인 중` 또는 `모델 미확인`. 이전 기체나 기본 제품의 프로필을 대신 적용하지 않는다. |

3. **등록된 모델·부품을 선택된 설정과 구분한다.** 해당 빌드가 `PAPY_MODEL_ID` 또는 `PAPY_HW_VARIANT`를 제공하면 같은 파라미터 프로토콜로 읽는다. 유효한 `PAPY_MODEL_ID`가 있으면 등록된 동체 모델로 아이콘을 선택하고, `SYS_AUTOSTART`는 선택된 설정으로 별도 표시한다. `PAPY_HW_VARIANT`는 확인된 모델의 부품표에서 서보·모터·ESC의 조합으로 매핑해 `등록된 부품 구성`으로 표시한다. 두 값 모두 실시간 감지 정보가 아니다. 등록 정보가 없으면 설정이 가리키는 부품은 `설정상 부품 구성`으로만 표시한다. 등록된 모델·부품 조합과 선택된 설정이 맞지 않으면 불일치와 양쪽 값을 표시하고 제품 전용 설정 편집을 비활성화한다.
4. **아이콘을 기체별로 갱신한다.** 지도 아이콘은 제품별 상면 실루엣을 같은 화면 기준 크기로 표시한다. QGroundControl 커스텀 빌드에서는 `VehicleMapItem.qml`의 이미지 소스를 기체별 프로필 변경에 반응하는 속성에 연결한다. upstream의 `vehicleImageOpaque`는 `CONSTANT`이므로 플러그인의 반환값만 바꿔서는 파라미터 수신 후의 자동 갱신을 보장하지 않는다. [QGC 지도 마커](https://github.com/mavlink/qgroundcontrol/blob/master/src/FlightMap/MapItems/VehicleMapItem.qml) · [QGC Vehicle 속성](https://github.com/mavlink/qgroundcontrol/blob/master/src/Vehicle/Vehicle.h)

**통과 조건.** 두 제품과 각 부품 구성에서 맞는 아이콘과 상세 정보가 표시된다. 응답이 늦으면 기본 아이콘에서 해당 기체의 아이콘으로 전환되고, 타임아웃·미등록 ID에서 추정으로 다른 제품 아이콘을 표시하지 않는다. 두 제품 동시 연결, 활성 기체 전환, 재연결, 선택 파라미터 미지원, 같은 ID를 공유하는 구성, 등록 정보와 설정 불일치를 검증한다. 이 기능에는 커스텀 MAVLink 메시지나 주기적인 제품 정보 스트림이 필요하지 않다.

## 2. 1차 커스텀 메시지

### `PAPY_IMU_CHECK_STATUS` — 현재 IMU 점검 결과

**PX4 → GCS.** 현재 기체의 필수 IMU에 대한 전체 점검 스냅샷이다. GCS 메시지 수신 자체는 점검을 시작하거나 무장을 허용하지 않는다. PX4는 기존 건강 검사·센서 상태를 재사용하고, 기체별 보정 ID와 실제 감지된 ID의 일치 여부 및 최신성을 확인한다. GCS는 같은 임계값을 복제하지 않고 수신한 상태를 안내 문구로 바꾼다. 출고 기록에 필요한 센서별 ID와 상세 값은 기존 파라미터·로그를 사용한다. [IMU 상태](msg/VehicleImuStatus.msg) · [센서 선택](msg/SensorSelection.msg) · [IMU 일치 상태](msg/SensorsStatusImu.msg) · [PX4 건강 검사](src/modules/commander/HealthAndArmingChecks/HealthAndArmingChecks.cpp)

| 필드 | 형식 | 의미 |
| --- | --- | --- |
| `time_boot_ms` | `uint32_t` | 해당 판정을 생성한 부팅 후 시각(ms). 이전 판정을 다시 보낼 때는 판정 시각을 유지한다. |
| `state` | `uint8_t` enum | `UNKNOWN=0`, `WAITING`, `PASS`, `ACTION_REQUIRED`, `CALIBRATING`. `PASS`는 필수 검사 전체가 현재 유효할 때만 사용한다. |
| `reason_flags` | `uint32_t` bitmask | `MOVING`, `DATA_STALE`, `SENSOR_MISSING`, `CAL_MISSING`, `CAL_ID_MISMATCH`, `IMU_INCONSISTENT`, `ESTIMATOR_NOT_READY` 후보. 여러 원인을 동시에 전달한다. 값 `0` 자체는 통과가 아니다. |
| `calibration_required_mask` | `uint8_t` bitmask | 자이로(bit 0), 가속도계(bit 1). 보정이 필요하다고 판정한 센서를 표시한다. 비트가 없어도 점검 실패는 가능하며, 재보정이 필요한 것과 지금 시작할 수 있는 것은 구분한다. |

기체가 움직이거나 데이터가 늦으면 `WAITING`과 이유를 표시한다. 센서 누락·장착·불일치 등 원인에 따라 점검이나 정비를 안내하며, 단순히 문제가 있다고 임의로 보정부터 실행하지 않는다. IMU 점검의 `PASS`는 전체 무장 검사 통과나 발사 준비 완료를 의미하지 않는다.

### `PAPY_IMU_CAL_STATUS` — IMU 보정 진행과 저장 결과

**PX4 → GCS.** 현재 보정 세션 또는 마지막 종료 세션의 스냅샷이다. PX4 보정 작업에서 실제 단계 전환 및 저장 결과를 발행한다. GCS에서 수신한 `[cal]` 문구를 재해석해 이 메시지를 만드는 방식은 사용하지 않는다. [Commander 명령 처리](src/modules/commander/Commander.cpp) · [자이로 보정](src/modules/commander/gyro_calibration.cpp) · [가속도계 보정](src/modules/commander/accelerometer_calibration.cpp)

| 필드 | 형식 | 의미 |
| --- | --- | --- |
| `time_boot_ms` | `uint32_t` | 스냅샷 생성 시점의 부팅 후 시각(ms). |
| `session_id` | `uint32_t` | PX4가 작업 시작 시 부여하는 부팅 내 세션 번호. `0`은 조회할 활성·종료 세션이 없음. |
| `initiator_sysid`, `initiator_compid` | 각 `uint8_t` | 시작 명령을 보낸 컴포넌트의 ID. PX4 내부에서 시작했거나 시작 주체를 확인할 수 없으면 `0/0`. 이 필드는 세션 식별용이며 권한을 부여하지 않는다. |
| `sensor` | `uint8_t` enum | `NONE=0`, `GYRO`, `ACCEL`. 한 번에 한 작업만 실행한다. |
| `state` | `uint8_t` enum | `IDLE=0`, `WAITING_STILL`, `WAITING_ORIENTATION`, `SAMPLING`, `SAVING`, `SUCCEEDED`, `FAILED`, `CANCELLED`. |
| `progress_pct` | `uint8_t` | `0..100`은 작업 진척도, `255`는 알 수 없음. `100`만으로 성공 처리하지 않는다. |
| `orientation` | `uint8_t` enum | `NONE=0`, `UPRIGHT`, `INVERTED`, `NOSE_DOWN`, `NOSE_UP`, `LEFT_WING_DOWN`, `RIGHT_WING_DOWN`. 기체 기준이며 자이로 작업에는 `NONE`을 사용한다. |
| `completed_orientation_mask` | `uint8_t` bitmask | 위 자세 순서대로 bit 0–5. 샘플 수집을 끝낸 자세만 세트한다. 자이로 작업에는 `0`. |
| `failure_reason` | `uint8_t` enum | `NONE=0`, `MOTION`, `TIMEOUT`, `SENSOR_IO`, `SAVE_FAILED`, `OTHER` 후보. 실패한 단계의 원인이 확인된 경우에만 구체적인 값을 보낸다. |
| `storage_state` | `uint8_t` enum | `NOT_APPLICABLE=0`, `PENDING`, `SAVED`, `FAILED`. `SAVED`는 선택된 영구 저장소에서 쓰기 성공을 확인했다는 뜻이며 재부팅 후 유지 확인은 별도다. |

- 시작은 `MAV_CMD_PREFLIGHT_CALIBRATION`으로 한 작업씩 요청한다. `COMMAND_ACK` 수락과 새 세션 상태를 따로 처리한다. GCS 자체 작업에는 알려진 이전 세션과 다른 `session_id`, 시작 주체 및 센서가 일치하는 세션을 연결한다. 다른 GCS가 시작한 작업은 표시할 수 있지만 자동으로 다음 보정 단계를 실행하지 않는다. ACK 시간 초과 시 자동으로 다시 시작하지 않고 현재 스냅샷부터 확인한다. 현재 브랜치의 기존 보정 취소 처리도 재사용하며, 취소 ACK와 실제 `CANCELLED` 전환을 구분한다. [보정 취소 처리](src/modules/commander/calibration_routines.cpp)
- 종료 상태는 다음 IMU 보정 시작 또는 재부팅까지 조회할 수 있게 한다. GCS는 해당 작업의 `SUCCEEDED`와 `SAVED`를 확인한 뒤, 새 `PAPY_IMU_CHECK_STATUS`로 현재 센서와 적용된 보정값을 다시 확인한다. 자이로 작업 성공은 ACCEL까지 통과했다는 뜻이 아니다. 재시도 시 이미 성공하고 현재도 유효한 보정 작업을 반복하지 않는다.
- 연결이 끊겨도 기존 PX4 작업이 끝났다고 가정하지 않는다. GCS는 후속 단계와 통과 표시를 보류한다. 재연결하면 기체와 부팅 맥락을 재확인하고 현재 상태를 다시 조회한다. 이전 세션과 같은 부팅인지 확인할 수 없으면 이전 작업의 성공으로 연결하지 않는다.

## 3. 요구 확정 후 추가할 후보

| 후보 | 추가 조건 | 범위 |
| --- | --- | --- |
| `PAPY_PRODUCT_INFO` | `SYS_AUTOSTART`와 선택 식별 파라미터·빌드 호환표·컴포넌트 메타데이터로도 별도 기능 탐색 요구를 충족할 수 없을 때 | PX4 → GCS. `product_id`, `feature_flags`, 제품 프로토콜 버전 후보. 제품별 아이콘만을 위해서는 추가하지 않는다. 기체 고유 ID·펌웨어 버전은 가능한 한 `AUTOPILOT_VERSION`에서 읽고 중복 전송하지 않는다. 기능 비트는 그 기능의 지원 여부이지 현재 실행 허가가 아니다. |
| `PAPY_LAUNCH_STATUS` | 현장에서 대기·감지/모터 억제·정상 이륙 제어 상태를 실시간으로 구분하고, 새로 연결한 GCS에서도 복원해야 할 때 | PX4 → GCS. `time_boot_ms`, 유효 여부, `launch_detection_status`의 단계 및 선택 제어면 잠금 상태. `STATE_FLYING`은 제어 상태 이름이며 실제 레일 이탈이나 모터 회전을 보증하지 않는다. 이탈·인터록 상태는 기체에 검증 가능한 별도 신호가 있을 때만 필드로 포함한다. 제어 명령이나 인터록 해제 요청은 이 메시지에 넣지 않는다. |
| `MAV_CMD_PAPY_CONFIRM_ELEVON_CHECK` + `PAPY_ELEVON_CHECK_STATUS` | 작업자 점검을 제품 GCS 밖의 RC·다른 GCS에서도 PX4가 무장 조건으로 강제해야 할 때 | GCS → PX4 확인 명령과 PX4 → GCS 유효 상태를 분리한다. PX4가 현재 점검 세션·설정과 일치하는 확인만 반영한다. 설정 변경·재부팅 시 결과 무효화와 정비 후 재검사 정책까지 확정한다. GCS 로컬 체크리스트만 필요하면 둘 다 만들지 않는다. |

발사 감지기는 기본 대기값으로 초기화되며 일반 비행 구간에서도 `STATE_FLYING`을 사용할 수 있다. 발사 단계 화면에 노출하려면 현재 모드에서 발사 상태가 유효한지 따로 판정한다. [발사 상태 uORB 정의](msg/LaunchDetectionStatus.msg) · [상태 발행 코드](src/modules/fw_mode_manager/FixedWingModeManager.cpp)

## 4. 전송과 구현 검증

- **조회와 스트리밍.** 첫 연결·재연결에는 대상 autopilot에 `MAV_CMD_REQUEST_MESSAGE`로 상태 스냅샷을 요청한다. 필요할 때만 `MAV_CMD_SET_MESSAGE_INTERVAL`로 구독하고 화면을 닫을 때 해제한다. 벤치 초기값은 점검 상태 1 Hz, 보정 중 2 Hz를 후보로 두고 링크에서 확인한다. 단발 조회는 새 uORB 업데이트가 없어도 최신 유효 스냅샷 또는 명시적인 `UNKNOWN`/`IDLE`을 답할 수 있게 한다. 조회 메시지와 ACK의 도착 순서에 의존하지 않는다. [MAVLink 명령 규격](https://mavlink.io/en/services/command.html) · [이 브랜치의 요청 처리](src/modules/mavlink/mavlink_receiver.cpp)
- **캐시와 유효성.** 송신 `sysid`/`compid`, 확인 가능한 기체 고유 ID, 부팅 맥락과 최근 유효 상태를 함께 관리한다. 링크 끊김, 기체 교체, 재부팅 또는 상태 만료 시 이전 통과 표시를 무효화한다. 수신 시간은 링크의 최신성, `time_boot_ms`는 PX4 판정·발행 순서 구분에 사용한다. 알 수 없는 값이나 기능 미지원에서는 통과·허가를 표시하지 않는다. 커스텀 메시지를 해석하지 못하는 기본 QGC에서는 기존 표준 기능이 계속 동작해야 한다.
- **dialect와 ID.** `papy.xml`(가칭)을 검토하고, 각 대상에서 기존 정의를 보존하도록 include 구성을 확인한다. 현재 SITL은 `development`, Kconfig의 보드 기본값은 `common`이다. 제품 PX4와 GCS는 같은 XML 리비전에서 MAVLink 2 코드를 생성한다. 배포할 dialect 전체와 겹치지 않는 ID를 확인한 뒤 할당한다. MAVLink 2 프레임은 24비트 ID를 지원하지만, 이 브랜치의 `MavlinkStream::get_id()`, 스트림 조회와 `REQUEST_MESSAGE` 경로는 `uint16_t`를 사용한다. 경로 변경 없이 도입할 경우 **256–65535 안에서 충돌 없는 ID**를 확보한다. 그 범위 밖을 사용해야 하면 먼저 조회·스트리밍 경로를 24비트 ID와 호환되게 고친다. [MAVLink ID 할당](https://mavlink.io/en/guide/define_xml_element.html) · [PX4 dialect 설정](https://docs.px4.io/v1.18/en/middleware/mavlink) · [스트림 인터페이스](src/modules/mavlink/mavlink_stream.h) · [스트림 등록·조회](src/modules/mavlink/mavlink_messages.cpp)

### 구현 순서와 통과 조건

1. **표준 경로부터 검증.** 양쪽 제품 빌드에서 `SYS_AUTOSTART`·보드/버전 조합에 따른 제품 아이콘과 부품 구성 표시를 1절 기준으로 시험한다. 메타데이터, 무장 검사 이벤트, 엘레본 시험 ACK, 파라미터 거부, 기존 IMU 보정 보고도 수집한다. 동일한 요구를 이미 만족하는 필드는 추가하지 않는다.
2. **IMU 메시지 2개 연동.** 동일 XML로 PX4·GCS 코드를 생성하고 PX4가 발행한 메시지를 GCS에서 디코딩한다. 조회·지원하지 않는 기능·타임아웃을 확인하고, SITL에서는 메시지 계약과 GCS 상태 전환을 검증한다. 실제 센서 보정·저장·재부팅 확인은 양쪽 제품의 대상 보드에서 수행한다.
3. **실패·재연결 검증.** 정상 기체는 한 번의 시작으로 보정 없이 IMU 점검을 통과해야 한다. 움직임, 데이터 지연, IMU 교체·누락, 저장 실패, 취소, 패킷 유실, 기체 변경과 재접속을 재현한다. 6자세 중 일부를 끝낸 상태에서 재연결해 완료 비트와 현재 단계를 다시 표시하고, 어느 경우에도 ACK 수락이나 이전 세션 값만으로 통과 처리하지 않는다.
4. **선택 기능 결정.** 1절 경로에서 충족하지 못하는 기능 탐색 요구가 있는지, 발사 단계의 실시간 표시가 납품 필수인지, 엘레본 작업자 판정을 PX4 무장 조건으로 강제할지 확정한 뒤 3절 후보를 선택한다.

## 5. IMU 점검·보정 UI와 작업 시나리오

**일상 점검과 보정을 분리한다.** 보정이 정상인 기체는 `IMU 점검 시작` 한 번으로 통과하고, 자세 변경이나 센서 메뉴 선택을 요구하지 않는다. 보정이 필요한 경우에만 대상 센서와 이유를 알려주고, 출고·정비에서 승인된 작업자가 준비 상태를 확인한 뒤 시작한다. 1차 제품 GCS는 비행 전 점검을 기본으로 제공하고, 대상 보드의 보정 명령·저장 및 잠금 정책을 검증하기 전에는 출고·재보정을 정비 절차로 연결한다. 제품마다 화면 흐름은 같고, 자세 그림과 받침대 안내만 동체 형상에 맞게 바꾼다. [PX4 쪽 출고·현장 점검 계획](Plan.md)

### 5.1 기본 QGroundControl과 두 가지 제품 GCS 방식

| 사용 환경 | 화면과 작업 순서 | 권장 용도와 범위 |
| --- | --- | --- |
| 기본 QGroundControl | `Vehicle Setup → Sensors`에서 비행제어기 장착 방향을 확인한다. `Gyroscope`는 기체를 정지시킨 상태로 실행한다. 완료 후 `Accelerometer`를 시작하고 안내에 따라 여섯 자세에서 기체를 정지시킨다. 선택한 QGC 버전의 `Calibrate`·`Start` 또는 `OK`를 사용한다. | 정비·출고 기준 절차, 제품 GCS의 비교 기준. 기본 화면이 필요한 센서를 자동 선택하거나 `PAPY_*`로 진행 상태를 복원한다고 가정하지 않는다. QGC의 완료 표시와 출고 저장·재부팅 검증은 별개다. |
| QGroundControl 커스텀 빌드 | 제품의 비행 준비 화면에 `IMU 점검`을 추가하고, 승인된 정비 작업에는 같은 화면의 보정 패널을 사용한다. 기본 `Sensors` 화면은 정비 도구로 유지한다. 제품 패널은 기체별 컨트롤러에서 `PAPY_*`와 명령 응답을 읽고 QML에는 화면 상태만 전달한다. | QGC의 기체·연결 관리와 표준 명령 기능을 재사용한다. 같은 기체에서 기본 `Sensors`와 제품 패널이 동시에 보정 시작 명령을 보내지 않게 한다. |
| 독립 커스텀 GCS | 비행 준비 체크리스트에서 `IMU 점검`을 연다. 기체별 보정 컨트롤러가 MAVLink 송수신, 세션 복원, 보정 화면 상태를 관리한다. 지도·기체 선택을 바꿔도 진행 중인 작업을 다른 기체로 옮기지 않는다. | QGC 없이 같은 PX4 명령과 판정 기준을 사용한다. `PAPY_*` 미지원 펌웨어에는 기존 보고를 이용하는 제한된 정비 모드를 선택하거나 기본 QGC 절차를 안내한다. |

기본 QGC의 메뉴와 버튼 이름은 버전에 따라 달라지므로 납품·정비에 사용할 버전을 지정한다. 컴파스와 수평 보정은 별도 정비 항목으로 두며, IMU 카드에서 자동으로 실행하지 않는다. 컴파스 6자세·3자세 비교 시험은 6절을 따른다. [QGC PX4 센서 화면](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/setup_view/sensors_px4.html) · [PX4 자이로 보정](https://docs.px4.io/v1.18/en/config/gyroscope) · [PX4 가속도계 보정](https://docs.px4.io/v1.18/en/config/accelerometer) · [QGC 커스텀 빌드 플러그인](https://docs.qgroundcontrol.com/master/en/qgc-dev-guide/custom_build/plugins.html)

### 5.2 제품 GCS 한 화면 구성과 동작

- **상단은 작업 대상.** 모델 아이콘·기체 이름과 연결 상태, 비무장 여부, `비행 전 점검` 또는 `정비 보정`을 표시한다. 어떤 기체에 명령을 보내는지 작업 중에도 보이게 한다.
- **중앙은 지금 할 일 하나.** `기체를 받침대에 올리고 움직이지 마세요`, `오른쪽 날개가 아래로 향하게 놓고 멈추세요`, `저장 확인 중 · 전원을 유지하세요`처럼 현재 행동을 먼저 표시한다. 자이로·가속도계 상태는 각각 표시하되 사용자가 기본 화면에서 센서를 직접 고르게 하지 않는다. 센서 ID·오류 코드·보고 시각은 `정비 상세`에서 확인한다.
- **하단은 현재 가능한 행동.** 기본 동작은 `IMU 점검 시작`, 조치가 필요한 경우 승인된 모드에서만 `필요한 보정 시작`, 취소 가능한 진행 단계에서 `취소`, 실패 후 `다시 점검` 또는 `실패한 작업 다시 시도`를 노출한다. 저장 확인이 안 됐거나 통신이 끊긴 동안에는 `완료`나 다음 단계로 넘어가는 버튼을 활성화하지 않는다.

| 화면 단계 | 표시와 전환 기준 |
| --- | --- |
| 준비·점검 | 기체가 정지해 있고 최신 `PAPY_IMU_CHECK_STATUS`가 도착할 때까지 `점검 중` 또는 `정지 상태 확인 중`을 표시한다. `PASS`면 `IMU 점검 통과`로 종료한다. 미인식·장착 이상·데이터 수신 지연은 원인별 조치를 안내하며 곧바로 보정으로 보내지 않는다. |
| 보정 준비 | 필요한 센서와 작업 순서를 표시한다. 비무장·발사 준비 아님을 확인하고, 작업자에게 프로펠러 분리와 받침대 고정을 안내한다. 캐터펄트형은 발사기에서 내린 상태로 준비한다. 기체가 준비됐다는 작업자의 확인 뒤에만 명령을 보낸다. |
| 자이로 정지 보정 | 움직이지 말라는 문구와 PX4가 보고한 진행도를 표시한다. 움직임으로 PX4가 내부 재시도 중이면 `기체를 멈춘 뒤 기다리세요`로 안내하고 GCS가 시작 명령을 다시 보내지 않는다. 가속도계도 필요하다면 자이로 작업과 저장 확인이 끝나고 기체가 다음 작업을 받을 수 있을 때 같은 화면에서 안내를 이어간다. |
| 가속도계 6자세 | 현재 권장 자세를 큰 기체 그림으로, 나머지 자세를 6개 목록으로 보여준다. 각 항목은 `미완료`·`측정 중`·`완료`를 글자와 아이콘으로 구분하고, 전체는 `3/6 자세 완료`처럼 표시한다. 색만으로 구분하지 않는다. 자세마다 확인 버튼을 누를 필요는 없다. |
| 저장·재점검 | 6자세 완료나 진행도 `100%`는 샘플 수집 진행을 뜻할 수 있다. `저장 확인 중`을 별도로 표시하고, 작업의 `SUCCEEDED`와 `SAVED` 및 새 `PAPY_IMU_CHECK_STATUS.PASS`를 확인한 뒤 `IMU 점검 통과`를 표시한다. 출고 절차에서는 재부팅 후 적용·저장 검증까지 완료해야 출고 기록을 통과 처리한다. |

6자세 그림은 기체 기준으로 `정상`, `뒤집힘`, `기수 아래`, `기수 위`, `왼쪽 날개 아래`, `오른쪽 날개 아래`를 사용한다. 기수를 화살표로 표시해 작업자가 화면을 보는 방향과 기체 기준을 혼동하지 않게 한다. 안내 순서는 안전하게 잡기 쉬운 미완료 자세를 추천하되 강제하지 않는다. PX4가 다른 미완료 자세를 감지하면 그 자세를 측정 중으로 표시하고 `completed_orientation_mask`에 반영된 뒤에만 완료 표시를 한다. 현재 자세가 이미 완료됐다면 미완료 자세로 이동하라고 안내한다. 제품별 받침대와 그림은 날개·제어면·피토관에 하중을 주지 않는 실제 작업 자세로 검증한다. [PX4 자세 판정](src/modules/commander/calibration_routines.cpp)

### 5.3 명령, 세션과 결과 판정

- **시작.** 점검 조회는 보정 명령을 보내지 않는다. 준비 완료를 확인하면 대상 autopilot에 `COMMAND_LONG`으로 `MAV_CMD_PREFLIGHT_CALIBRATION`을 한 번 보낸다. 자이로는 `param1=1`, 가속도계 6자세는 `param5=1`이며 나머지 인자는 `0`이다. 한 번에 한 작업만 보낸다. `COMMAND_ACK.ACCEPTED`는 시작 수락으로만 처리하고, 현재 기체·부팅·시작 주체·센서에 맞는 새 `PAPY_IMU_CAL_STATUS`로 실제 작업을 확인한다. ACK가 늦거나 누락되면 재전송하기 전에 스냅샷을 조회한다. [PX4 시작 명령 처리](src/modules/commander/Commander.cpp)
- **진행.** `PAPY_IMU_CHECK_STATUS`는 현재 기체의 점검 판정에, `PAPY_IMU_CAL_STATUS`는 해당 보정 세션의 센서·자세·저장 표시에 사용한다. `progress_pct=255`일 때는 퍼센트나 남은 시간을 추정하지 않는다. 진행 이벤트가 늦거나 순서가 바뀌면 같은 세션의 최신 스냅샷을 사용하고, 다른 기체나 이전 세션의 결과로 화면을 진행시키지 않는다.
- **취소.** GCS가 시작한 세션이 실제로 진행 중이고 연결이 유효할 때, 기존 PX4 방식대로 모든 인자가 `0`인 `MAV_CMD_PREFLIGHT_CALIBRATION`을 보낸다. `취소 요청 중`으로 표시하고 ACK 하나로 끝났다고 판정하지 않는다. 기본 QGC 구현은 Commander와 보정 작업의 ACK가 서로 다른 순서로 올 수 있음을 고려한다. 제품 화면은 실제 종료 스냅샷을 따른다. 저장이나 완료가 취소 요청과 엇갈리면 실제 PX4 결과를 표시하고 재점검한다. 연결이 끊기면 취소 완료로 표시하거나 재접속 시 취소를 자동 전송하지 않는다. [PX4 취소 경로](src/modules/commander/calibration_routines.cpp) · [QGC 취소·상태 처리](https://github.com/mavlink/qgroundcontrol/blob/master/src/AutoPilotPlugins/PX4/SensorsComponentController.cc)
- **저장.** 일반 파라미터 영구 저장은 이 브랜치에서 지연된 자동 저장으로 진행될 수 있다. `[cal] calibration done` 문구나 파라미터 읽기 일치만으로 영구 저장을 확정하지 않는다. 구조화 메시지는 대상 저장 경로의 성공이 확인될 때만 `SAVED`를 내보내고, 실패하면 `FAILED`와 원인을 보고한다. 저장 근거가 없는 빌드는 제품 GCS에서 `저장 미확인`으로 표시하고 검증된 정비 절차로 안내한다. 출고 저장 방식과 재부팅 확인은 [Plan.md](Plan.md) 8절을 따른다. [일반 파라미터 자동 저장](src/lib/parameters/autosave.cpp) · [PX4 출고 보정 저장](src/modules/commander/factory_calibration_storage.cpp)
- **표준·레거시 호환.** 기본 QGC용 `[cal]` `STATUSTEXT`는 PX4에서 계속 발행한다. 독립 GCS에서 제한된 정비 모드를 제공한다면 검증된 펌웨어 버전에 한해 해당 기체의 진행·자세·완료·실패 텍스트를 해석한다. 구조화 스냅샷이 없으므로 끊기기 전 자세나 저장 결과를 복원한 것처럼 표시하지 않는다. 둘 다 들어오면 제품 화면의 상태는 `PAPY_*`를 기준으로 하고 텍스트는 진단용으로만 표시한다. [PX4 보정 텍스트 정의](src/modules/commander/calibration_messages.h)

### 5.4 작업 시나리오와 검증

| 시나리오 | 기대 흐름과 통과 조건 |
| --- | --- |
| 일상 점검에서 정상 | `IMU 점검 시작` → 정지 상태 확인 → `IMU 점검 통과`. 보정 명령을 보내지 않고 자세 변경도 요구하지 않는다. 이 결과를 전체 비행 준비 통과로 표시하지 않는다. |
| 자이로만 재보정 필요 | `자이로 보정 필요`와 이유를 표시한다. 정비 모드에서 정지 보정 → 저장 확인 → 재점검한다. 유효한 가속도계에는 명령을 보내지 않는다. |
| 출고·IMU 교체로 두 센서 보정 | 장착 방향·센서 인식 확인 → 자이로 정지 보정 → 가속도계 6자세 → 각 작업의 저장과 현재 IMU 상태 확인. 출고는 대상 저장소와 재부팅 후 `CAL_GYRO*`·`CAL_ACC*` 및 장치 ID 일치를 확인한 후 완료한다. 장착 방향 변경은 방향부터 검증하고 영향받은 보정만 다시 수행한다. |
| 움직임·자세 오류·일부 작업 실패 | 잘못된 자세는 완료로 표시하지 않는다. 자이로는 PX4의 내부 재시도를 안내한다. 자이로가 이미 성공하고 가속도계 세션이 실패했다면 유효한 자이로 결과는 유지하되, 새 가속도계 세션은 `0/6`부터 다시 수행한다. 실패한 세션의 자세별 샘플을 재사용하지 않는다. |
| 연결 끊김 후 재연결 | 새 명령을 보내지 않고 `연결 끊김 · 기체에서 보정이 계속될 수 있음`을 표시한다. 같은 기체·부팅·세션이 확인되면 최신 자세와 완료 비트로 화면을 복원한다. 기체가 바뀌었거나 재부팅 또는 세션 동일성을 확인할 수 없으면 기존 작업 화면을 이어가지 않고 새 점검으로 돌아간다. |
| 취소·거부·저장 실패·다른 GCS가 작업 중 | 결과와 다음 행동을 구분한다. `취소 확인 중`, `기체가 보정을 거부함`, `저장 실패`, `다른 GCS에서 보정 중`을 별도로 안내한다. 무장 또는 발사 준비 상태에서는 보정 시작을 막고, 다른 GCS가 시작한 작업은 읽기 전용으로 표시한다. 어떠한 경우도 ACK만으로 통과시키거나 다음 작업을 자동 시작하지 않는다. |

1차 검증은 기본 QGC로 두 제품의 출고·정비 절차를 재현해 기준선을 확보한 뒤, QGC 커스텀 빌드 또는 독립 GCS에서 같은 시나리오를 비교한다. **버튼 입력 횟수, 불필요한 자세 변경 횟수, 완료 시간, 재시도율과 재접속 후 정확한 복원 여부**를 기록한다. 대상 보드에서 저장 실패와 보정값 잠금도 재현하고, SITL은 실제 센서 보정 성공이 아니라 메시지 유실·중복, 화면 전환과 명령 중복 방지 검증에 사용한다.

## 6. 컴파스 보정 — 6자세 기준과 3자세 비교 시험

기본 QGC의 `Vehicle Setup → Sensors → Compass`는 기존 절차를 그대로 제공한다. **QGC 커스텀 빌드와 독립 GCS의 정비 화면**에서는 `6자세 기준 보정`과 `3자세 비교 시험 · 저장 안 함`을 별도 선택지로 표시한다. 일반 비행 전 점검에서 3자세를 자동으로 시작하지 않는다. 첫 단계는 [Plan.md](Plan.md) 8절의 오차 비교를 위한 시험이며, 기존 출고 기준을 바꾸지 않는다. [QGC PX4 센서 화면](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/setup_view/sensors_px4.html)

### 6.1 MAVLink 시작 명령과 상태 보고

| 경로 | GCS가 보낼 요청 | PX4 및 GCS 처리 |
| --- | --- | --- |
| 6자세 기준 | 표준 `COMMAND_LONG`으로 `MAV_CMD_PREFLIGHT_CALIBRATION`, `param2=1` | 기존 보정 경로, `[cal]` 보고 및 저장 동작을 유지한다. 비교 시험의 6자세 설정은 `SENS_MAG_SIDES=63`이다. |
| 3자세 시험 | 표준 `COMMAND_LONG`으로 `MAV_CMD_PAPY_MAG_CAL_3POSE`(가칭) | 전용 명령을 받은 경우에만 실행한다. `SENS_MAG_SIDES`나 기존 `CAL_MAG*`를 변경하지 않고, 시험 후보와 품질 판정을 보고한다. 이 명령은 시작용이며 별도 요청 메시지 형식은 만들지 않는다. |

IMU에서 쓰는 상태 메시지와 컴파스 상태는 별개다. 3자세 시험 화면에 구조화된 진행과 재접속 복원이 필요하면 읽기 전용 `PAPY_MAG_CAL_STATUS`(가칭)를 추가한다. 최소 필드 후보는 부팅 후 판정 시각, 세션 ID, 시작 주체, 현재 자세, 완료 자세 비트, 작업 단계, 실패 이유, 적용·저장 상태다. 이 브랜치의 `MAG_CAL_REPORT`는 파라미터 갱신 시 현재 등록된 보정값을 보내고 `fitness`는 고정값이므로, 시험 후보의 세션 상태나 방위 오차 근거로 사용하지 않는다. 원시 샘플과 비교용 계수는 시험 로그에 남긴다. 커스텀 명령과 상태 메시지의 번호·XML은 구현 시 확정한다. [MAVLink 명령 프로토콜](https://mavlink.io/en/services/command.html) · [현재 `MAG_CAL_REPORT` 구현](src/modules/mavlink/streams/MAG_CAL_REPORT.hpp)

### 6.2 제품 GCS 시험 흐름과 결과 화면

1. **대상 기체와 방식 확인.** 모델·기체·센서와 보정 방식을 표시한다. 3자세가 지원되는 시험용 빌드에서만 선택지를 활성화한다. 미지원·거부·시간 초과 시 그 이유를 표시하고, 6자세를 자동 시작하지 않는다. `COMMAND_ACK` 수락은 시작 수락이며 완료나 저장을 뜻하지 않는다.
2. **세 자세를 한 단계씩 안내.** `정상 자세 → 기수 아래 → 왼쪽 날개 아래`를 제품별 기체 그림과 회전 화살표로 안내한다. 자세를 잡고 지면 기준 수직축으로 회전하도록 보여준다. `2/3 자세 완료`는 PX4의 데이터 수집 완료 보고에 따라 표시하며 GUI에서 회전 시간이나 버튼 입력만으로 완료를 추정하지 않는다.
3. **후보 계산과 적용 여부를 구분.** 세 자세 후 `데이터 품질 확인 중`을 표시한다. 품질이 부족하면 미완료·실패로 표시하고 재시도나 작업자가 선택하는 6자세 절차를 안내한다. 품질 판정을 통과해도 초기 시험 화면에는 `3자세 후보 계산 완료 · 기존 보정값 유지`라고 표시한다. 출고 절차의 `보정 적용·저장 완료`와 같은 성공 문구를 쓰지 않는다.
4. **연결·중복을 처리.** 연결이 끊겨도 성공·취소로 추정하거나 시작 명령을 자동으로 다시 보내지 않는다. 상태 조회를 지원하면 같은 기체·부팅·세션을 확인해 복원하고, 확인할 수 없으면 시험 상태 미확인으로 표시한다. 같은 기체에서 두 방식이나 다른 GCS의 보정이 동시에 시작되지 않는지 검증한다.

비교 기록에는 기체·센서·부품 구성, 펌웨어 버전, 6자세/3자세 방식, 세션, 완료 시간과 실패 이유를 남긴다. 시험 결과 화면에서 오차를 보여줄 경우, 보정에 쓰지 않은 검증 방위·롤·피치의 **독립 기준 방위 대비 오차**임을 표시한다. 최대 오차와 반복 편차를 두 방식에 나란히 제시하며, 외부 기준이 없으면 알고리즘의 적합도만으로 `동등`이나 `출고 통과`를 표시하지 않는다.
