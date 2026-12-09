# 견인식 전익형 고정익 드론 펌웨어 구현 계획

기준 브랜치는 `pd_1180`이며, 출발점은 PX4 `v1.18.0` 태그(`935addf1d6`)다. 이 계획에서 **견인식**은 기체 전방의 프로펠러가 추력을 만드는 배치(tractor propeller)를 뜻한다. 손발사형과 캐터펄트형은 크기와 형상이 다른 두 제품이며, 모두 단일 모터와 좌우 엘레본을 사용하는 전익형 고정익으로 가정한다. 각 제품에 대해 세 가지 부품 구성을 검토한다. 별도 러더 유무, 비행제어 보드, 회수 방식은 기체 사양 확정 시 결정한다.

## 목표와 구현 범위

| 기능 이름 | 내용 | 구현 난이도 |
| --- | --- | --- |
| 제품별 전용 에어프레임 | QGroundControl에서 손발사형·캐터펄트형을 선택할 수 있도록 하고, 제품 사양과 시험 결과에 맞춰 제어면 효과도, 출력 설정 지침, 비행 한계와 기본 튜닝값을 제공한다. | 낮음 — 기존 에어프레임 설정 확장 |
| GCS IMU 점검·보정 안내 | 두 제품 모두 GCS 한 화면에서 IMU 상태를 확인하고, 보정이 필요하면 시작 버튼 한 번으로 필요한 작업만 안내한다. | 중간 — 기존 보정 절차와 GCS 화면 연동 |
| [Crazy 비행모드](#crazy-비행모드) | 미리 지정한 웨이포인트 없이 PX4가 설정된 수평 구역과 고도 범위 안에서 다음 비행 구간을 생성한다. | 높음 — 신규 모드와 경로 검증 로직 필요 |

난이도는 시험·검증 공수를 제외한 상대적인 구현 난이도다.

- 동일한 기체에서 범용 설정과 기체 전용 설정을 비교한다. 엘레본의 롤·피치 동시 명령 여유, 스로틀 변화 시 자세 및 대기속도 응답, 자동비행 경로 추종을 평가한다.
- `Generic Flying Wing`으로 기준선을 만들고 기존 PX4 고정익 자세·각속도 제어, 제어 할당, TECS(고도·대기속도 제어), NPFG(수평 경로 유도)를 활용한다. 공통 코드 변경은 기체 설정과 기존 튜닝 기능을 적용한 뒤에도 재현되는 문제가 있을 때 검토한다.

## 1. 기체 사양과 시험 한계 확정

- [ ] 질량, 무게중심 허용 범위, 날개 치수, 추력선 위치와 방향, 프로펠러 회전 방향, 엘레본의 중립각·상하 가동 범위·서보 속도를 기록한다. 프로펠러의 지면 간극과 회수 시 접촉 가능성도 확인한다.
- **확정된 장착 센서**는 GPS(GNSS)와 대기속도 센서다. PX4는 GPS를 위치·지상속도 추정에 사용하고, 유효한 대기속도 측정을 고정익 속도 제어와 저속 여유 평가에 사용한다.
- [ ] 비행제어 보드, 펌웨어 빌드 타깃, ESC 프로토콜, 서보 출력 채널·전원, RC 구성과 GPS·대기속도 센서의 모델, 배선, 포트 및 드라이버를 확정한다.
- [ ] 야외에서 GPS의 3D fix, 보고된 위치 정확도, 위치 추정기의 GPS 융합 상태를 확인한다. 대기속도 센서는 QGroundControl에서 영점을 보정하고 입력 응답을 확인한다. 피토관 방식이면 동압·정압 연결과 전방 프로펠러 후류의 영향을 점검한다. [`PX4 대기속도 센서 보정`](https://docs.px4.io/v1.18/en/config/airspeed)
- [ ] 제품별 발사 절차와 회수 방식을 확정한다. 손발사 제품은 파지 위치와 프로펠러 간극, 캐터펄트 제품은 기체 고정·분리 방식과 레일 간극을 기록한다. 각 시험의 허용 풍속·돌풍, 질량·무게중심 범위, 자세·대기속도 한계, 중단 조건과 복구 모드를 미리 기록한다. 기체별 수치는 설계 한계·벤치 실측·초기 비행 자료를 근거로 채운다.

## 2. 제어 할당과 기체 설정

- [ ] [`3000_generic_wing`](ROMFS/px4fmu_common/init.d/airframes/3000_generic_wing)을 기준으로 실험용 파라미터 세트를 만든다. 이 스크립트는 `rc.fw_defaults`를 불러오며, 전진 추력 모터 1개와 좌우 엘레본 2개를 이미 구성한다.
- [ ] `CA_ROTOR_COUNT`, `CA_SV_CS_COUNT`, `CA_SV_CS*_TYPE`, `CA_SV_CS*_TRQ_R/P`를 실제 배치에 맞춰 확인한다. 제어면 효과도 부호와 물리 출력 반전은 각각 확인한다. 기계식 중립부터 맞춘 뒤 트림과 출력 한계를 정하고, 보드별 출력에 `Motor 1`과 좌우 서보 기능을 매핑한다. [`PX4 액추에이터 설정`](https://docs.px4.io/v1.18/en/config/actuators)
- [ ] 프로펠러를 분리한 벤치에서 QGroundControl 출력 시험과 조종·안정화 명령을 확인한다. 피치 명령에서 두 엘레본이 같은 방향으로, 롤 명령에서 서로 반대 방향으로 움직이는지 확인한다. Stabilized에서는 기체를 기울였을 때 엘레본이 원래 자세로 복귀시키는 방향으로 움직이는지 확인한다. 트림을 적용한 상태에서 롤·피치 조합 명령으로 링크 간섭, 양 끝단과 남은 제어면 여유를 측정한다.
- [ ] [`ActuatorEffectivenessFixedWing`](src/modules/control_allocator/VehicleActuatorEffectiveness/ActuatorEffectivenessFixedWing.cpp)의 전진 추력 모델을 기준으로 추진계 항목을 해석한다. 전방 위치(`CA_ROTOR0_PX`)는 추력축과 평행하므로 그 값만 바꿔서는 피치 모멘트가 생기지 않는다. 추력선의 수직 오프셋, 실제 장착각, 프로펠러 후류와 반작용 토크는 관측된 롤·피치 응답을 해석할 때 고려한다.

### 제품 모델과 부품 구성별 에어프레임

`SYS_AUTOSTART`는 PX4가 부팅할 때 적용할 에어프레임 설정을 고르는 번호다. 물리적인 동체 모델, 기체 일련번호, 실제 장착 부품을 감지한 값은 아니다. 두 제품 모두 MAVLink `HEARTBEAT.type`은 `MAV_TYPE_FIXED_WING`으로 유지한다. [PX4 에어프레임 목록](https://docs.px4.io/v1.18/en/airframes/airframe_reference) · [MAVLink HEARTBEAT 규격](https://mavlink.io/en/services/heartbeat.html)

- [ ] **부품 구성별로 별도 설정이 필요한지 판정한다.** 손발사형 A/B/C, 캐터펄트형 A/B/C의 승인 부품표에 서보·모터·ESC 모델, 적용 보드와 PX4 기본값 차이를 기록한다. 한 제품 내 세 조합의 기본값이 같으면 에어프레임 ID 하나를 공유한다. 출력 기능·한계 등 서로 다른 기본값이 필요한 조합은 별도 ID를 배정한다. 따라서 제품 2종에 총 2–6개의 에어프레임 ID를 사용한다.
- [ ] **검증된 설정을 등록한다.** 사용 중인 ID와 겹치지 않는 Flying Wing `SYS_AUTOSTART` ID(3000–3999)를 배정하고 [에어프레임 CMake 목록](ROMFS/px4fmu_common/init.d/airframes/CMakeLists.txt)에 등록한다. 제품 공통 기본값은 공유하고 다른 값만 구성별 스크립트에서 `param set-default`로 적용한다. `SYS_AUTOSTART`와 제품 모델·호환 보드/펌웨어·허용 부품 구성의 대응표를 배포 버전별로 관리한다. 이미 배포한 ID를 다른 모델에 재사용하지 않는다. 기체별 센서 보정과 배선에 따른 실측값은 기체 설치 절차에 기록한다.
- [ ] **독립적인 출고 식별은 필요할 때만 추가한다.** 설정 교체 후에도 등록된 동체 모델을 구별해야 하면 읽기 전용 `PAPY_MODEL_ID`(가칭)를 둔다. 같은 에어프레임을 쓰는 부품 조합을 GCS에서 구별하거나 등록된 조합과 선택된 설정을 대조해야 하면 `PAPY_HW_VARIANT`(가칭)를 별도로 둔다. 이 값들은 출고·정비에서 확인해 기록하는 정수 코드이며, `SYS_AUTOSTART`에서 자동으로 복사하거나 에어프레임 기본값으로 덮어쓰지 않는다. 등록되지 않은 값은 미확인으로 취급한다. 아이콘만 표시하고 에어프레임 ID로 제품 구분이 충분하면 두 식별 파라미터를 추가하지 않는다.
- [ ] **등록값과 실물을 대조한다.** 출고·정비에서 기체 일련번호에 연결된 동체 모델과 실제 장착 부품을 승인 부품표 및 `SYS_AUTOSTART`와 대조한다. 선택 파라미터를 도입했다면 일반 사용자의 쓰기를 7절에 따라 제한하고, 승인된 부품 교체·보드 교체 때 등록값을 갱신하거나 복구한다. 기체 설정 저장·재부팅, 잘못된 조합 선택, 적용 대상이 아닌 ID, 펌웨어 업데이트 후의 호환성을 검증한다.

제품별 아이콘을 위한 전용 MAVLink 메시지는 추가하지 않는다. `SYS_AUTOSTART`와 도입한 식별 파라미터는 기존 파라미터 프로토콜로 읽을 수 있게 한다. GCS의 조회·표시 동작은 [GCSPlan.md](GCSPlan.md) 1절에 정의한다. [MAVLink 파라미터 프로토콜](https://mavlink.io/en/services/parameter.html)

### 손발사형 A/B/C 파라미터 저장 위치와 전환

세 부품 구성의 PX4 기본값이 각각 다르면 손발사형 A/B/C에 고유한 `SYS_AUTOSTART` ID를 하나씩 배정한다. 아래 파일명은 예시이며, 실제 숫자 ID와 기본값은 부품표 및 시험 결과를 근거로 확정한다.

| 값의 범위 | 저장 위치 | 관리 기준 |
| --- | --- | --- |
| 손발사형 A/B/C 공통 기본값 | `ROMFS/px4fmu_common/init.d/rc.papy_hand_defaults`(가칭) | 기존 `rc.fw_defaults`를 먼저 불러온 뒤 손발사형 공통값만 `param set-default`로 지정한다. 전체 고정익 공통 스크립트에 제품 전용 값을 넣지 않는다. |
| A/B/C별로 달라지는 기본값 | `ROMFS/px4fmu_common/init.d/airframes/<ID_A>_papy_hand_a`, `<ID_B>_papy_hand_b`, `<ID_C>_papy_hand_c` | 각각 손발사형 공통 스크립트를 먼저 불러온 뒤 구성별 출력 매핑·한계, ESC 설정, 튜닝값 중 다른 항목만 `param set-default`로 지정한다. |
| 기체마다 설치·시험으로 정하는 값 | 해당 기체의 영구 파라미터 저장소 | 실측한 서보 트림과 기체별 센서 보정값을 공통 또는 타입별 에어프레임에 넣지 않는다. 지원 보드의 출고 센서 보정값은 8절의 출고 저장 절차를 따른다. |

- [ ] 타입별 에어프레임은 [에어프레임 CMake 목록](ROMFS/px4fmu_common/init.d/airframes/CMakeLists.txt), 손발사형 공통 스크립트는 [시작 스크립트 CMake 목록](ROMFS/px4fmu_common/init.d/CMakeLists.txt)에 등록해 펌웨어에 포함한다. 기본값의 관리 원본은 PX4 소스이며, GCS는 `SYS_AUTOSTART`로 타입을 표시하고 기본값을 별도로 저장하거나 일괄 전송하지 않는다. [PX4 에어프레임 추가 가이드](https://docs.px4.io/v1.18/en/dev_airframes/adding_a_new_frame)
- [ ] **타입 전환은 기본값 변경과 현재값 적용을 구분한다.** 예를 들어 A형을 B형으로 바꿀 때 `SYS_AUTOSTART`만 바꾸면 이전에 명시적으로 저장한 값이 남을 수 있다. 정비 절차에서 변경 대상 파라미터를 지정해 B형 값이 실제로 적용되도록 하고, 기체별 트림과 보정은 새 부품 구성에서도 유효한 항목만 보존한다. 영향을 받은 항목은 다시 측정하거나 보정한다. 각 타입의 최초 설치와 기존 저장값이 있는 기체의 타입 전환을 시험하고, 재부팅 후 `SYS_AUTOSTART`와 실제 적용값을 확인한다. [PX4 파라미터와 설정](https://docs.px4.io/v1.18/en/advanced/parameters_and_configurations) · [PX4 시작 스크립트](ROMFS/px4fmu_common/init.d/rcS)

## 3. 손발사와 캐터펄트 발사 설정

두 제품 모두 `3000_generic_wing`에서 시험을 시작하고, 고정익 Takeoff 모드에 `FW_LAUN_DETCN_ON=1`, `RWTO_TKOFF=0`을 적용한다. PX4는 추정 가속도 크기가 `FW_LAUN_AC_THLD`를 `FW_LAUN_AC_T`보다 오래 넘으면 발사를 감지한다. 제품별 차이는 발사 감지·모터 지연·엘레본 잠금·초기 상승 파라미터로 반영한다. [`PX4 고정익 이륙 모드`](https://docs.px4.io/v1.18/en/flight_modes_fw/takeoff#hand_launch)

| 항목 | 손발사 제품 | 캐터펄트 제품 |
| --- | --- | --- |
| 발사 감지 `FW_LAUN_AC_THLD`, `FW_LAUN_AC_T` | 기체를 들거나 자세를 맞출 때는 대기 상태를 유지하고, 허용 범위 내 손발사를 일관되게 감지하도록 정한다. | 장전·취급 충격과 실제 발사 가속을 구분하도록 정한다. 운용 범위 내 발사 설정에서 가장 짧은 가속 지속시간도 확인한다. |
| 모터 지연 `FW_LAUN_MOT_DEL` | 발사 감지부터 손이 프로펠러 회전 범위를 벗어날 때까지의 시간을 측정한다. 충분한 이격 시간과 초기 상승에 필요한 추진력을 함께 고려해 정한다. | 발사 감지부터 기체와 프로펠러가 레일·가이드에서 완전히 이탈할 때까지의 시간을 측정한다. 측정 편차와 이탈 후 대기속도 여유를 고려해 정한다. |
| 엘레본 잠금 `CA_CS_LAUN_LK`, `FW_LAUN_CS_LK_DY` | 잠금 없이 시작한다(`CA_CS_LAUN_LK=0`). | 발사기에 간섭하는 제어면만 잠금 대상으로 선택한다. 비무장 출력 위치에서 간섭이 없고 이탈 직후 충분한 제어 여유가 생기도록 잠금 해제 시점을 검증한다. |
| 초기 상승 `FW_TKO_AIRSPD`, `FW_TKO_PITCH_MIN` | 손에서 놓인 직후의 대기속도와 자세를 근거로 정한다. | 레일 이탈 시 대기속도와 자세를 근거로 정한다. |

- [ ] **발사 전 출력.** 두 제품에서 `FW_THR_IDLE=0`을 기준으로 설정한다. 프로펠러를 분리한 상태에서 무장 후 대기, 감지 후 지연, 미발사, 취소·비무장 시 모터 명령과 실제 ESC 출력을 확인한다. Takeoff 모드에서 사용할 발사 취소 수단을 지정하고 모터가 안전 상태로 돌아오는지 검증한다.
- [ ] **이탈 확인.** `FW_LAUN_MOT_DEL`은 가속도 감지 시점부터 시작하는 타이머다. 캐터펄트에서 가속도가 감지된 뒤 기체가 걸리거나 분리되지 않을 수 있으면, 이탈이 확인될 때까지 모터 구동을 차단하는 인터록을 제품 요구사항에 넣고 시험한다.
- [ ] **제품별 시험과 확정.** 프로펠러를 분리한 상태에서 준비 동작, 정상 발사, 미발사 및 취소를 반복한다. `vehicle_local_position`의 가속도 성분, `launch_detection_status`, 모터·서보 출력과 이탈 시점 기록을 대조한다. 준비·장전 중 오감지와 의도하지 않은 모터 활성화는 각각 0회여야 한다. 모든 정상 발사에서 감지가 이뤄지고 이탈 이후에만 모터가 활성화되어야 한다. 단계별 비행에서 이탈 후 대기속도·자세와 초기 상승을 확인한 뒤 실측으로 정한 수치를 제품별 기본값에 반영한다.

## 4. 비행 튜닝과 보호 동작

- [ ] **트림과 자세 제어.** Manual 제어 방향과 복구 전환을 먼저 확인한다. Stabilized에서 순항 트림을 확보한 뒤 롤·피치 각속도 및 자세 응답을 튜닝한다. 한 번에 한 계열의 값을 바꾸고 순항과 저속·고속 시험점에서 과도응답, 지속 진동, 조종면 포화와 복귀를 비교한다. [`고정익 트림`](https://docs.px4.io/v1.18/en/config_fw/trimming_guide_fixedwing) · [`각속도·자세 튜닝`](https://docs.px4.io/v1.18/en/config_fw/pid_tuning_guide_fixedwing)
- [ ] **전방 추진계 영향.** 비슷한 대기속도와 자세에서 스로틀 전후의 피치·롤 응답, 엘레본 명령과 대기속도 센서 응답을 비교한다. 스로틀에 연동되는 센서 편향은 피토관 설치 및 보정을 점검하고, 실제 자세 변화는 무게중심·추력선·기존 트림 및 `FW_ARSP_SCALE_EN`의 영향을 확인한다.
- [ ] **비행 한계와 자동 유도.** 기체 자료와 검증된 시험값으로 `FW_AIRSPD_STALL/MIN/TRIM/MAX`, 최대 뱅크각과 상승·침하 한계를 정한다. 직선과 선회에서 저속 여유를 확인하고, 자세 제어가 안정된 후 TECS로 대기속도·고도 응답을 맞춘다. 이후 NPFG를 조정하여 직선 구간과 선회 진입에서 경로 오차를 평가한다. 자동비행은 Position, Hold/Return, Mission 순으로 검증 범위를 넓힌다. [`고정익 고도·위치 튜닝`](https://docs.px4.io/v1.18/en/config_fw/position_tuning_guide_fixedwing)
- [ ] **이륙 이후 전환과 회수.** 제품별 발사 시험을 통과한 뒤 초기 상승과 이륙 고도 도달 후 모드 전환을 검증한다. 회수는 장착된 추진계의 지면 간극과 접근 중 대기속도 여유를 확인한 뒤 현장 절차에 반영한다. 자동 착륙은 별도 검증을 통과한 뒤 사용한다.
- [ ] **보호 동작.** 보드에서 arming/disarming과 비상 모터 정지 설정을 확인한다. SITL에서 GPS 신호 손실·정확도 저하와 대기속도 신호 손실·고정값·편향을 각각 재현한다. 위치 추정 유효 상태, 모드 전환, 대기속도 검사(`ASPD_DO_CHECKS`)와 대체 소스 선택(`ASPD_FALLBACK`)을 확인한다. RC·데이터 링크 손실, 저전압, 지오펜스 위반도 시험 모드별로 기대 동작과 복구 경로를 정한다. 단일 모터 정지 시 활공 회수 가능 범위를 평가하고 Return 고도·선회 공간·회수 절차에 반영한다. [`PX4 페일세이프 설정`](https://docs.px4.io/v1.18/en/config/safety) · [`대기속도 유효성 검사`](https://docs.px4.io/v1.18/en/advanced_config/airspeed_validation)

### Crazy 비행모드

**Crazy는 이륙 후 안정된 고정익이 지정된 구역 안에서 다음 비행 구간을 스스로 만드는 모드다.** 사용자는 GCS에서 수평 구역과 고도 범위를 지정한다. PX4는 미리 작성한 미션 없이 목적지와 목표 고도를 선택하되, 현재 비행 상태에서 이어갈 수 있고 종료 경로까지 확보된 구간만 채택한다. 목표 고도는 도달이 보장되는 값이 아니며, 수평·수직 운용 경계는 목표 선택과 별개로 검사한다. 자동 이륙·착륙, 실시간 장애물 회피, 비행 중 운용 구역 편집은 이 모드의 범위에 포함하지 않는다.

#### 4.1 운용 설정과 진입 조건

| 입력 | 관리 주체 | 적용 기준 |
| --- | --- | --- |
| 수평 운용 구역 | 제품 GCS에서 작성하고 PX4가 검증 | WGS84 좌표를 사용한다. 1차는 원 또는 단일 볼록 다각형을 지원하고, 오목 다각형·내부 금지구역은 별도 검증 후 추가한다. Crazy 구역은 기존 PX4 지오펜스를 수정하지 않는다. |
| 고도 하한·상한 | 제품 GCS에서 입력하고 PX4가 변환 | GCS 입력은 `Home 기준 고도(m)`다. PX4는 유효한 Home 고도에 상대값을 더해 AMSL 기준으로 변환한다. `position_setpoint_triplet`과 기존 지오펜스 검사에는 AMSL을 사용한다. Home 기준 고도는 지면 위 높이(AGL)가 아니다. |
| 대기 구역과 복귀 절차 | 운용 구역별 사전 검증 | 대기 원의 중심·반경·방향·고도뿐 아니라 그 원으로 들어가는 경로를 검증한다. Return은 적용할 설정에서 초기 상승·진입·복귀 경로가 확인된 경우에만 Crazy의 계획된 종료에 사용한다. |
| 기체 한계와 종료 기준 | 제품별 펌웨어 설정 및 시험 자료 | 순항·선회 대기속도, 선회 반경, 상승·하강 여유, 허용 풍황, 경계 여유, 운용 시간 및 복귀에 필요한 배터리 여유를 설정한다. GCS 설정으로 제품 한계나 PX4 페일세이프 한계를 완화하지 않는다. |

- [ ] **실제 허용 공간을 먼저 계산한다.** Crazy 수평 구역, Crazy 고도 범위, 기존 PX4 지오펜스의 교집합에서 수평·수직 여유를 뺀다. PX4 지오펜스는 준비 상태와 `geofence_id`를 확인하고 Home 기준 거리·상대고도 한계도 반영한다. 로딩, 검증 실패, 빈 교집합, 잘못된 좌표·고도, 지원하지 않는 경계 형식에서는 진입을 거부한다. 1차에 지원하지 않는 PX4 경계가 실제 허용 공간에 영향을 주는 경우 이를 무시하지 않는다. [PX4 지오펜스](https://docs.px4.io/v1.18/en/flying/geofence) · [지오펜스 검사](src/modules/navigator/geofence.cpp) · [지오펜스 로딩 상태](msg/GeofenceStatus.msg)
- [ ] **진입 판정은 PX4가 한다.** 지원하는 고정익 제품에서 무장·이륙 완료 및 안정 순항을 확인한다. Home과 전역·지역 위치, 고도·속도 추정, 센서 기반 대기속도와 현재 풍황이 제품 한계 안에 있고, 현재 상태에서 첫 구간과 대기 경로가 모두 유효해야 한다. 1차는 여유를 뺀 운용 구역 내부에서만 시작한다. 검사 결과에는 적용 설정 식별자와 계산 시각을 붙이고, 준비 후 위치·센서 상태가 바뀌었거나 결과가 오래됐으면 다시 검사한다. 지상·발사 중·착륙 중에는 진입하거나 Crazy 상태에서 무장할 수 없다.
- [ ] **활성 설정을 고정한다.** 비무장 상태에서 검증을 마친 설정만 다음 비행에 적용한다. 진입 시 Crazy 프로필·지오펜스·Home 기준을 기록하고 그 세션에 연결한다. 비행 중 지오펜스나 Home 변경, 추정 좌표계 리셋을 감지하면 기존 후보와 종료 경로를 재사용하지 않는다. 새 기준에서 안전 상태를 확인할 수 없는 경우 기존 PX4 보호 동작으로 제어를 넘긴다.

#### 4.2 모드 등록과 모듈 경계

| 모듈 | 구현 책임 |
| --- | --- |
| Commander / ModeUtil | 내부 상태 `NAVIGATION_STATE_AUTO_CRAZY`(가칭)를 추가하고 기존 예약 슬롯, `nav_state` 비트마스크, 이벤트·외부 소비자 호환성을 확인한 뒤 번호를 배정한다. 고정익 자동 위치 제어 플래그와 추정 요구사항을 매핑한다. 모드 변경 요청에는 Crazy 진입 준비 상태를 적용하고, 진입 후에는 지속 운용 조건을 별도로 감시한다. 기존 `canRun()`의 건강 검사를 유지하며, 비무장 시 일반 모드 변경에 허용 예외가 있으므로 Crazy 진입 거부와 무장 금지를 각각 검증한다. |
| Navigator | 새 `Crazy` 모드를 `NavigatorMode` 생명주기 및 모드 배열에 등록한다. 모드 구현은 계획기, 보호 상태, 목표점 발행을 조율한다. 경계 검사와 후보 평가를 uORB에 직접 의존하지 않는 코드로 분리해 단위 시험한다. 임시 목표를 `position_setpoint_triplet`으로 전달하되 미션 저장소와 미션 진행 상태는 변경하지 않는다. |
| FixedWingModeManager | `SETPOINT_TYPE_POSITION` 목표의 고도 오차 때문에 자동으로 `Loiter`로 바꾸는 분기만 Crazy 추종 중에 제외한다. 검증한 대기 경로의 명시적인 `SETPOINT_TYPE_LOITER`는 계속 처리한다. 기존 NPFG·TECS·대기속도 보호 및 Mission의 고도 도달 동작은 유지한다. |
| MAVLink / 제품 GCS | PX4 custom mode에 Crazy를 매핑하고 `MAV_CMD_DO_SET_MODE` 요청과 `HEARTBEAT`의 실제 모드 표시를 시험한다. `AVAILABLE_MODES` 지원은 대상 빌드에서 확인한다. 미지원 기체에 Crazy 선택을 노출하지 않으며, 모드 전환·조종권 회수의 최종 판정은 Commander가 맡는다. |

[모드 요구사항](src/modules/commander/ModeUtil/mode_requirements.cpp) · [제어 플래그](src/modules/commander/ModeUtil/control_mode.cpp) · [모드 변경 검사](src/modules/commander/UserModeIntention.cpp) · [Navigator 모드 전환](src/modules/navigator/navigator_main.cpp) · [고정익 목표점 처리](src/modules/fw_mode_manager/FixedWingModeManager.cpp) · [PX4 모드 매핑](src/modules/commander/px4_custom_mode.h) · [MAVLink 모드 탐색](https://mavlink.io/en/services/standard_modes.html)

#### 4.3 구간 생성과 추종

1. **계획 입력을 한 번에 읽는다.** 현재 위치·진행 방향·지상속도·대기속도·풍황과 추정 유효성, 운용 설정의 버전을 같은 계획 주기의 입력으로 묶는다. 수평 기하는 운용 구역 기준의 지역 좌표로 계산하고, PX4에 넘기는 위치 목표는 WGS84·AMSL로 변환한다. 모드 진입과 새 구간 준비 시 사용한 난수 시드와 순번을 기록한다. 단위 시험에서는 동일 시드와 입력으로 결과를 재현한다.
2. **후보를 뽑고 비행 가능한지 확인한다.** 여유를 뺀 공간에서 목적지를 뽑고 최소 구간 길이, 방향 변화, 예상 비행 시간과 고도 변화 가능 범위를 검사한다. 현재 진행 방향에서 첫 선회, 직선 추종, 구간 전환 선회 및 대기 구역 진입을 포함한 경로 여유를 확인한다. 여유에는 기체별 선회 특성, 바람, 위치 불확실성, 제어 지연과 추종 편차를 반영한다. 경계 교차를 기하적으로 검사하거나, 중간 침범이 누락되지 않도록 검사점 간격과 추가 여유를 함께 제한한다. 두 끝점의 통과 여부만으로 후보를 채택하지 않는다.
3. **계획과 실제 유도를 일치시킨다.** 현 브랜치의 위치 목표 추종은 `previous → current` 직선을 따르며, 끝점을 지나면 되돌아가는 분기가 있다. `next`를 채운 것만으로 계획한 선회가 실행된다고 가정하지 않는다. 실제 NPFG의 전환과 가능한 경로 편차를 포함해 보수적인 경로 폭을 검증하고, 기존 목표점 인터페이스로 표현할 수 없는 후보는 버린다. 실제 추종과 검증 경로가 맞지 않으면 경계를 넓혀 통과시키지 않고 지원 범위나 연동 방식을 다시 검토한다. [고정익 경로 추종](src/modules/fw_mode_manager/FixedWingModeManager.cpp) · [PX4 고도·경로 제어](https://docs.px4.io/v1.18/en/config_fw/position_tuning_guide_fixedwing)
4. **활성 구간과 준비 구간을 분리한다.** 활성 목표는 유지한 채 다음 구간을 미리 찾는다. 계획기는 주기당 실행 시간과 세션 내 후보 탐색 횟수에 한도를 두고, 다음 구간을 끝점 직전까지 기다리지 않는다. 전환 구간에 들어오면 수평 진행도와 경로 편차, 새 센서 상태 및 설정 버전을 확인한 후 검증된 목표를 한 번에 교체한다. 목표점을 놓쳐 되돌아가는 동작은 정상 전환으로 취급하지 않는다. 전환 마감까지 검증된 후속 구간이 없으면 남겨 둔 종료 경로를 사용한다.
5. **목표 고도는 도달 가능한 범위에서 선택한다.** 여유를 뺀 고도 범위와 남은 구간 시간, 제품의 검증된 상승·하강 능력을 함께 고려하고, 구간 전환 때 고도 명령이 급변하지 않도록 제한한다. 목표 고도에 도달하지 못했더라도 수평 기준을 만족하면 다음 구간으로 진행한다. 반면 실제 고도와 수직 속도로 경계 침범이 예상되면 무작위 고도 목표를 중단하고, 속도 보호를 유지하면서 검증한 내부 고도 및 종료 경로로 전환한다.

#### 4.4 상태 전이와 종료 우선순위

| 상태 | 동작과 전이 조건 |
| --- | --- |
| 대기 / 진입 거부 | 진입 조건과 첫 구간·종료 경로를 확인한다. 실패하면 현재 모드를 유지하고 구체적인 거부 이유를 보고한다. 성공하고 Commander가 실제 모드를 바꾼 뒤에만 Crazy 목표를 발행한다. |
| 구간 추종 | 활성 목표를 유지하면서 다음 구간과 종료 경로를 준비·재검증한다. 수평 전환 조건에서 다음 목표를 적용한다. 추정·바람·추종 오차 변화로 예상 여유가 줄면 후보 채택을 중단하고 종료 가능성을 즉시 확인한다. |
| 계획된 종료 | 후보 없음, 탐색 기한 초과, 경계 여유 부족, 설정된 운용 시간 또는 배터리 여유 도달 시 무작위 생성을 중단한다. 유효한 대기 접근 경로와 선회 원이 있으면 그 경로로 이동한 뒤 해당 대기 목표를 Hold에 인계한다. 인계 과정에서 `Navigator`가 목표점을 초기화하거나 새 원을 만드는지 확인한다. 검증된 Return 절차를 사용하는 경우에만 Return으로 전환을 요청한다. |
| 조종자 전환 / PX4 페일세이프 | 조종자의 모드 변경과 기존 PX4 페일세이프가 계획된 종료보다 우선한다. 위치·대기속도·링크 손실 및 심각한 저전압에서 Crazy가 기존 보호 동작을 재정의하거나 지연하지 않는다. 모드를 벗어나면 Crazy의 후보와 발행 권한을 해제한다. 상태가 회복돼도 이전 모드 의도만으로 자동 재진입하지 않도록 확인한다. |

**구간마다 종료할 수 있어야 한다.** 현재 구간을 끝까지 가야만 검증된 대기·복귀 경로에 접근할 수 있는 것은 충분하지 않다. 추종 중 유효한 종료 경로를 확보할 수 없는 후보는 채택하지 않고, 남은 경로가 무효화되기 전에 종료를 결정한다. 고장으로 위치를 신뢰할 수 없으면 Crazy가 경계 준수나 복귀 성공을 주장하지 않고 기존 PX4 페일세이프에 인계한다. 현재 위치에서 `Hold` 또는 `Return`을 요청했다는 사실만으로 구역 내 비행을 보장하지 않는다. [PX4 페일세이프 구현](src/modules/commander/failsafe/failsafe.cpp) · [고정익 Hold](https://docs.px4.io/v1.18/en/flight_modes_fw/hold) · [고정익 Return](https://docs.px4.io/v1.18/en/flight_modes_fw/return)

#### 4.5 GCS와 진단 로그

- [ ] **설정 전송과 적용을 구분한다.** 첫 SITL은 버전이 지정된 설정 파일을 시험 입력으로 사용한다. 제품 GCS는 지도에서 구역·대기 원과 Home 기준 고도 범위를 보여준다. 전송에는 기존 MAVLink FTP를 우선 검토하고, 전송 파일은 비무장 상태에서만 펌웨어가 읽어 별도 후보로 검증한다. 부분 전송·잘못된 형식·다른 기체용 설정은 적용하지 않는다. 펌웨어가 확인한 적용 버전과 실제 범위를 GCS가 읽어 확인하는 절차를 둔다. 파일 전송 ACK나 GCS 내 지도 검사만으로 적용 완료를 표시하지 않는다. [MAVLink FTP](https://mavlink.io/en/services/ftp.html) · [제품 GCS 메시지 원칙](GCSPlan.md#4-전송과-구현-검증)
- [ ] **요청과 실행을 구분한다.** 모드 요청 수락은 `COMMAND_ACK`, 실제 모드 전환은 `HEARTBEAT`로 확인한다. `EVENT`로 설정 오류, 안전한 진입·종료 경로 없음, 센서 상태 불충족, 시간·배터리 종료 및 모드 이탈 원인을 보고한다. 연결 복원 시 현재 기체·설정 버전·실제 모드를 다시 확인하고 시작 요청을 자동 재전송하지 않는다. 표준 경로로 재접속 시 필요한 현재 상태를 확인할 수 없을 때만 전용 상태 조회를 추가한다.
- [ ] **판정을 재현할 수 있게 기록한다.** ULog에는 기체 구성·설정 버전·지오펜스 ID, 시드·후보 순번, 후보 선택 및 거부 사유, 계획 계산 시간, 활성 구간·전환 위치, 목표/실제 고도·대기속도, 실제 최소 수평·수직 여유, 종료 원인과 실제 모드 전환 시각을 남긴다. 정상 운용은 구간 및 상태 변경 중심으로 기록하고, 후보별 상세 로그는 SITL과 개발 시험에서 사용한다.

#### 4.6 구현 순서와 통과 기준

| 단계 | 산출물 | 다음 단계로 넘어가는 기준 |
| --- | --- | --- |
| 1. 계획기 단위 시험 | 고정 시드, 일정 고도, 단순 볼록 구역의 계획기·경계 검사기 | 동일 입력·시드에서 동일한 선택과 거부 사유가 나온다. 경계에 닿는 선회, 양 끝점이 내부지만 중간이 외부인 경로, 좁은 공간이나 유효한 종료 경로가 없는 후보는 거부한다. 설정 오류나 시간 초과 시 미검증 목표를 발행하지 않는다. |
| 2. 기본 고정익 SITL | `gz_advanced_plane`에서 Commander·Navigator·고정익 제어 연동, 일정 고도 및 제한된 구역 | 진입 조건 실패 시 기존 모드를 유지한다. 정상 구간 전환과 대기 목표 인계가 이뤄지고, 조종자·페일세이프에 제어가 넘어간 뒤 Crazy 목표가 다시 발행되지 않는다. 기존 Mission·Hold·Return 동작과 비교해 회귀가 없다. |
| 3. 고도 범위와 제품 모델 SITL | 무작위 목표 고도, 두 제품의 선회·추종 특성, 이상 상태 주입 | 고도 미도달만으로 구간 전환이 멈추거나 Loiter가 생기지 않는다. 정상 시험의 실제 경계 위반은 0회다. 바람·추정 리셋·후보 소진·센서·링크 손실·저전압에서 예상한 종료·페일세이프가 동작한다. 오목 구역, 내부 금지구역은 이 단계의 별도 지원 항목으로 검증한다. |
| 4. 보드·GCS 벤치 | 대상 보드 빌드 및 제품 GCS 설정·모드 연동 | 불완전한 업로드, 재부팅, 재연결, 기체 변경을 오적용하지 않는다. 양 제품 설정에서 무장/진입 거부와 이벤트 표시, 계획기의 최악 처리 시간 및 RAM 사용량이 대상 보드 예산을 충족한다. |
| 5. 제한된 비행 검증 | 검증된 구역에서 한 구간씩 시작해 연속 구간과 계획된 종료로 확대 | 두 제품 각각에서 실제 수평·수직 최소 여유, 선회 대기속도, 모드 인계 시간 및 수동 전환을 로그로 입증한다. 제품별 허용 풍황·추종 오차·복귀 여유와 시험 반복 횟수는 비행 전 판정표에 확정한다. 미검증 제품·구성에는 모드를 활성화하지 않는다. |

단계별 결과는 9절의 통합 검증에 연결한다. 우선 확정할 값은 **두 제품의 순항·선회 한계와 대기 원 진입 여유, 경계 여유 산정에 사용할 추종 오차, 경로 계산과 모드 인계의 시간 예산**이다. 기체별 수치는 시험 자료로 채우고, SITL의 가정값을 출고 기본값으로 승격하지 않는다.

## 5. 무장 거부 조건과 MAVLink 진단

### 명령 응답과 원인 확인

| MAVLink 메시지 | 판정 방법 |
| --- | --- |
| `COMMAND_ACK` (77) | 일반 무장은 `MAV_CMD_COMPONENT_ARM_DISARM`(400), `param1=1`, `param2=0`으로 요청한다. Commander가 무장을 거부하면 `command=400`, `result=MAV_RESULT_TEMPORARILY_REJECTED`(1)를 반환한다. 이 ACK의 `result_param2`는 0이며, 개별 실패 원인은 `EVENT`와 `STATUSTEXT`에서 확인한다. 성공 응답은 `MAV_RESULT_ACCEPTED`(0)다. |
| `EVENT` (410) | PX4가 실패 원인을 이벤트 ID와 인자로 전송한다. 아래의 `check_…`와 `commander_…`는 펌웨어 메타데이터의 이벤트 이름이다. QGroundControl의 **Fly View → Arming Check Report**에서 상세 원인과 해당 모드를 확인한다. 건강·무장 검사 보고는 상태 변화 등에 따라 전송되므로 ACK 시각에 같은 원인 이벤트가 다시 도착한다고 가정하지 않는다. 보고를 갱신할 때는 `MAV_CMD_RUN_PREARM_CHECKS`를 사용한다. |
| `STATUSTEXT` (253) | 코드에서 텍스트를 발행하는 조건은 아래 표의 문구를 전송할 수 있다. 표의 `—`는 해당 원인 전용 `STATUSTEXT`가 없음을 뜻한다. 이 경우에도 Commander가 무장을 거부하면 공통 `Arming denied: Resolve system health failures first` 메시지가 나올 수 있다. |
| `SYS_STATUS` (1), `HEARTBEAT` (0) | `SYS_STATUS.onboard_control_sensors_health`의 `MAV_SYS_STATUS_PREARM_CHECK` 비트로 현재 모드의 검사 통과 여부를 확인한다. 실제 무장 상태는 `HEARTBEAT.base_mode`의 `MAV_MODE_FLAG_SAFETY_ARMED`로 확인한다. RC 스위치·스틱 무장 시도에는 대응하는 MAVLink 무장 명령 ACK가 없다. |

근거는 이 브랜치의 [Commander](src/modules/commander/Commander.cpp), [HealthAndArmingChecks](src/modules/commander/HealthAndArmingChecks/HealthAndArmingChecks.cpp), [MAVLink ACK 송신](src/modules/mavlink/mavlink_main.cpp)과 [MAVLink Events 규격](https://mavlink.io/en/services/events.html)이다. [PX4 무장 설정 및 QGroundControl 진단](https://docs.px4.io/v1.18/en/advanced_config/prearm_arm_disarm)

### 두 제품에서 확인할 거부 조건

| 무장 거부 조건 | MAVLink `EVENT` 이름 | 원인별 `STATUSTEXT` 예시 | 해결 방법 |
| --- | --- | --- | --- |
| 센서·RC·ESC 보정 진행 중 | `commander_arm_denied_calibrating` | `Arming denied: calibrating` | 진행 중인 보정을 완료하거나 정상 종료한다. 보정 상태가 해제된 후 무장을 다시 요청한다. |
| 수동 입력이 활성화된 모드에서 스로틀이 안전 범위 밖 | `commander_arm_denied_throttle_unsafe` | `Arming denied: throttle not in safe position` | 스로틀을 최저로 내리고 QGroundControl에서 입력 방향, 트림, 최저점 및 채널 매핑을 확인한다. |
| 물리 또는 가상 안전 스위치가 잠겨 있음 | `check_system_safety_button` | `Preflight Fail: Press safety button first` | 기체와 전방 프로펠러 주변이 비었는지 확인한 뒤 제품의 안전 스위치 해제 절차를 수행한다. 스위치 상태가 바뀌지 않으면 배선과 설정을 점검한다. |
| RTL·Kill 스위치가 켜져 있거나 랜딩기어 스위치가 UP에 있음 | `check_man_control_rtl_engaged`, `check_man_control_kill_engaged`, `check_man_control_landing_gear_up` | `Preflight Fail: RTL switch engaged`, `Preflight Fail: Kill switch engaged`, `Preflight Fail: Landing gear switch set in UP position` | 발사 준비 위치로 스위치를 돌리고 QGroundControl에서 채널 매핑과 실제 상태를 확인한다. Kill을 사용한 경우 발사 중단 원인부터 확인한다. |
| 비행 종료 또는 Kill 상태 활성, 혹은 제품이 무장 금지 설정 상태 | `check_system_flight_term_active`, `check_armable_configuration` | `Preflight Fail: Flight termination active`, `Preflight Fail: Vehicle is in safety configuration` | 종료·Kill 원인을 제거하고 지상 복구 절차를 수행한다. `COM_ARMABLE`이 제품의 운용 상태 설정과 일치하는지 확인한다. |
| 현 비행 모드에서 무장 금지(예: Return, Land) | `check_modes_cannot_takeoff` | — | 승인된 지상 준비 모드로 전환한다. 목표 모드가 계속 거부되면 그 모드의 검사 목록을 확인한다. |
| Manual·Stabilized 등 수동 입력이 필요한 모드에서 유효 입력 없음, 또는 RC 보정 오류 | `check_modes_manual_control`, `check_rc_min_too_small`, `check_rc_max_too_high`, `check_rc_trim_too_small`, `check_rc_trim_too_high` | `Preflight Fail: RC ERROR: …`(보정 오류) | 송신기·수신기·입력 링크와 `COM_RC_IN_MODE`를 확인한다. 채널 범위가 잘못됐으면 RC를 다시 보정한다. |
| GCS 연결 없음(`NAV_DLL_ACT>0`일 때) | `check_rc_dl_no_dllink` | `Preflight Fail: No connection to the GCS` | 텔레메트리 링크를 복구하고 PX4가 GCS의 `HEARTBEAT`를 수신하는지 확인한다. |
| 대기속도 데이터 없음 또는 센서에서 얻은 보정 대기속도가 무효(`SYS_HAS_NUM_ASPD>0`) | `check_airspeed_no_data`, `check_airspeed_invalid` | `Preflight Fail: Airspeed selector module down`, `Preflight Fail: Airspeed invalid` | 센서 전원·포트·드라이버와 `airspeed_selector` 동작을 확인한다. QGroundControl에서 영점을 보정하고 `airspeed_validated`에서 실제 센서 소스와 유효한 값을 확인한다. 피토관 방식이면 압력 포트, 누설 및 막힘을 점검한다. |
| GPS 품질 검사 실패(`COM_ARM_WO_GPS=0`에서 차단) 또는 필요한 GPS 수신기 수 미달(`SYS_HAS_NUM_GNSS` 미달 및 `COM_GNSSLOSS_ACT>0`) | `check_estimator_gps_fix_too_low`, `check_estimator_gps_num_sats_too_low`, `check_estimator_gps_pdop_too_high` 등, `check_gnss_receiver_offline`, `check_gnss_receiver_no_fix` | `Preflight Fail: GPS fix too low`, `Preflight Fail: not enough GPS Satellites`, `Preflight Fail: GPS PDOP too high` 등. 수신기 수 검사는 `EVENT`로 보고한다. | 개방된 장소에서 GPS 고정과 위치 정확도가 안정될 때까지 기다린다. 안테나 배치·간섭·배선·포트를 확인하고 `vehicle_gps_position`과 `estimator_status.gps_check_fail_flags`를 점검한다. |
| 선택 모드에 필요한 위치·고도·Home이 무효, 또는 `COM_ARM_WO_GPS=0`에서 전역 위치·Home이 무효 | `check_modes_local_pos`, `check_modes_global_pos`, `check_modes_local_alt`, `check_modes_home_position`, `check_system_no_global_pos`, `check_system_no_home_pos` | `Preflight Fail: Global position estimate required`, `Preflight Fail: Home position required`(시스템 검사) | 정지 상태에서 위치 추정이 안정될 때까지 기다린다. GPS 수신·융합, 기압계와 Home 설정을 확인한다. 제품 시험에서는 모드 변경 후에도 목표 Takeoff 또는 Mission의 요구 조건을 다시 확인한다. |
| 각속도·자세 추정 무효 또는 EKF 초기화·안정성·센서 바이어스 검사 실패 | `check_modes_angular_velocity`, `check_modes_attitude`, `check_estimator_missing_data`, `check_estimator_hgt_not_stable`, `check_estimator_high_accel_bias`, `check_estimator_high_gyro_bias` 등 | `Preflight Fail: ekf2 missing data`, `Preflight Fail: height estimate not stable`, `Preflight Fail: High Gyro Bias` 등 | 기체를 움직이지 않은 상태에서 초기화를 기다린다. 계속 실패하면 센서 상태·장착 방향·전원·보정을 확인하고 EKF 상태와 로그를 분석한다. |
| 필수 가속도계·자이로·기압계·나침반 데이터 누락, 미보정 또는 센서 간 불일치 | `check_accel_missing`, `check_gyro_not_calibrated`, `check_baro_no_data`, `check_mag_not_calibrated`, `check_imu_accel_inconsistent`, `check_imu_gyro_inconsistent` 등 | `Preflight Fail: Accel Sensor <n> missing`, `Preflight Fail: Gyro <n> uncalibrated`, `Preflight Fail: No valid data from Baro <n>` 등 | 오류가 난 센서 인스턴스를 식별한다. 연결과 설정을 확인하고 보정을 다시 수행한다. 불일치·간섭이 지속되면 장착과 배선을 점검하고 고장 센서를 수리하거나 교체한다. |
| 필수 배터리 누락·고장·데이터 불량 또는 무장 잔량 기준 미달 | `check_battery_missing`, `check_battery_fault`, `check_battery_unhealthy`, `check_battery_low`, `check_battery_critical`, `check_battery_emergency` | `Battery <n> missing`, `Preflight Fail: Battery unhealthy`, `Low battery`, `Critical battery`, `Emergency battery level` 등 | 정상 배터리를 연결하고 충전 상태, 셀 수, 전압·전류 보정, 커넥터를 확인한다. `COM_ARM_BAT_MIN`을 설정한 경우 잔량 기준을 적용하고, 미설정 시 PX4의 critical 이상 상태가 차단 조건이다. |
| 비행제어 보드 전원 입력·전압·중복 조건 이상 또는 5V 과전류 | `check_avionics_power_missing`, `check_avionics_power_low`, `check_avionics_power_high`, `check_avionics_power_redundancy`, `check_power_oc_hipower`, `check_power_oc_periph`, `check_missing_system_power` | `Preflight Fail: Power module not connected`, `Preflight Fail: Avionics Power low: …`, `Preflight Fail: Power redundancy not met: …` 등. 5V 과전류 검사에는 원인 전용 텍스트가 없다. | 전원 모듈, 입력과 5V 레일을 점검하고 과부하·단락을 제거한다. 필요한 전원 입력이 인식된 후 보드의 전원 상태를 다시 확인한다. |
| USB 연결 금지 검사가 적용된 보드에 USB 연결 | `check_system_usb_connected` | `Preflight Fail: Flying with USB is not safe` | USB를 분리하고 기체 전원으로 재부팅한 뒤 텔레메트리로 연결한다. |
| ESC 상태 검사가 활성화된 구성에서 필요한 텔레메트리 없음, ESC 오프라인 또는 고장 | `check_escs_telem_missing`, `check_escs_offline`, `check_failure_detector_arm_esc` | `Preflight Fail: ESC telemetry missing`, `ESC<n> offline.`, `ESC<n>: …` | ESC 전원·프로토콜·텔레메트리 배선과 `Motor 1` 매핑을 확인한다. 프로펠러를 분리한 상태에서 ESC가 안정적으로 연결되는지 시험한다. |
| 유효한 미션이 없거나 미션·지오펜스 검사 실패 | `check_modes_mission`, `check_mission_failure`, `check_navigator_failure_hagl`, `check_gf_violation_max_hor_dist`, `check_gf_violation_max_alt`, `check_gf_violation_custom_gf`, `check_gf_no_home` | `Mission cannot be completed`, `Geofence: approaching or outside geofence`, `Preflight Fail: Geofence RTL requires valid home` 등 | 미션이 필요한 모드 또는 `COM_ARM_MIS_REQ` 적용 시 유효한 미션을 업로드한다. 웨이포인트 높이·발사 위치·Home·허용 지오펜스와 미션의 일치 여부를 점검한다. |
| 실패 감지기가 과도한 롤·피치, 고도 이상, 외부 실패 신호 또는 프로펠러 불균형을 보고 | `check_failure_detector_roll`, `check_failure_detector_pitch`, `check_failure_detector_alt`, `check_failure_detector_ext`, `check_failure_detector_imbalanced_prop` | `Preflight Fail: Attitude failure (roll)`, `Preflight Fail: Attitude failure (pitch)`, `Preflight Fail: Altitude failure`, `Preflight Fail: triggered by external system`, `Preflight Fail: Imbalanced propeller detected` | 손발사 준비 자세나 캐터펄트 장전 각도에서 자세·장착 방향을 확인한다. 고도 센서, 외부 신호, 추진계는 해당 진단에 따라 검사하고 원인을 제거한다. |

### 옵션 또는 보드 구성에 따라 추가되는 거부 조건

| 무장 거부 조건 | MAVLink `EVENT` 이름 | 원인별 `STATUSTEXT` 예시 | 해결 방법 |
| --- | --- | --- | --- |
| `COM_ARM_AUTH_REQ` 적용 중 승인 대기·실패 | `check_system_arm_auth_failed` | `Arm auth: Requesting authorization...`, `Arm auth: No response`, `Arm auth: Temporarily rejected`, `Arm auth: Denied` 등 | `MAV_CMD_ARM_AUTHORIZATION_REQUEST`에 대한 승인 시스템의 연결과 응답을 확인하고 정상 승인 절차를 완료한다. |
| 강풍 제한 초과(`COM_WIND_MAX_ACT>1`) 또는 설정된 최대 비행시간 초과 상태 | `check_wind_too_high`, `check_flight_time_limit` | `Maximum flight time reached`(비행시간) | 발사를 중단한다. 풍황이 운용 범위로 돌아왔는지 확인하거나 비행 종료 후 기체·배터리 상태를 점검하고 새 비행 절차를 시작한다. |
| 필수 거리 센서 또는 광류 센서 누락·무효 | `check_distance_sensor_missing`, `check_distance_sensor_invalid`, `check_optical_sensor_missing`, `check_optical_flow_sensor_invalid` | `Preflight Fail: Distance Sensor <n> missing` 등. 광류 검사는 `EVENT`로 보고한다. | 승인된 제품 사양의 필수 센서 수와 실제 장착 상태를 비교한다. 필요한 센서의 전원·배선·드라이버와 측정 품질을 복구한다. |
| 무장 차단으로 설정한 Remote ID·낙하산·교통 회피 장비가 없거나 준비되지 않음 | `check_open_drone_id_missing`, `check_open_drone_id_unhealthy`, `check_parachute_missing`, `check_parachute_unhealthy`, `check_traffic_avoidance_missing` | `Preflight Fail: Open Drone ID system missing`, `Preflight Fail: Parachute system not ready`, `Preflight Fail: Traffic avoidance system missing` 등 | 제품 구성에 필요한 장비의 전원·연결·설정과 상태 보고를 확인한다. |
| Offboard 입력·추정치 부족 또는 외부 모드 미등록·무응답 | `check_modes_offboard_signal_lost`, `check_modes_offboard_no_local_position`, `check_modes_offboard_no_local_velocity`, `check_modes_offboard_no_attitude`, `check_external_modes_unavailable`, `check_external_modes_unresponsive` | — | 해당 모드를 사용하는 제품은 외부 제어 입력과 필요한 위치·속도·자세 추정을 복구한다. 외부 모드 앱의 등록 및 응답을 확인한다. |
| UAVCAN 펌웨어 업데이트 중, CPU·RAM 자원 검사 실패, 또는 검사 활성화 상태에서 이전 크래시·워치독 덤프 발견 | `check_system_uavcan_fw_update_pending`, `check_missing_cpuload`, `check_cpuload_too_high`, `check_ram_usage_too_high`, `check_hardfault_present`, `check_task_watchdog_present` | `Preflight Fail: UAVCAN firmware update in progress`, `Preflight Fail: CPU load too high: …`, `Preflight Fail: Crash dumps present on SD` 등 | 업데이트 완료와 노드 상태를 확인한다. 자원 과부하 또는 크래시가 발생한 경우 로그·덤프를 보존하고 원인 분석과 조치를 마친 후 다시 검사한다. |

검사 구현은 [Commander 검사 디렉터리](src/modules/commander/HealthAndArmingChecks/checks) 및 [비행 모드 요구 조건](src/modules/commander/ModeUtil/mode_requirements.cpp)을 기준으로 한다. 고정익 Takeoff 모드 자체는 각속도·자세·고도 추정을 요구한다. GPS와 Home으로 인한 무장 거부 여부는 별도의 시스템 검사 설정과 선택 모드의 요구 조건까지 확인한다.

`Airspeed too high`(`check_airspeed_too_high`), `GPS jamming detected`(`check_estimator_gps_jamming_critical`), SD 카드 미삽입(`check_missing_fmu_sdcard`)은 이 브랜치에서 해당 이벤트만으로는 무장을 차단하지 않는다. 경고가 표시되면 발사 조건을 점검하고 실제 거부 원인은 Arming Check Report에서 확인한다.

| 함께 구별해야 할 상황 | MAVLink에서 확인할 내용 | 해결 방법 |
| --- | --- | --- |
| `MAV_CMD_COMPONENT_ARM_DISARM`의 `param1`이 지원 범위 밖 | `EVENT` `commander_unsupported_arm_disarm_param`, `STATUSTEXT` `Unsupported ARM_DISARM param: …`. 이 분기에서는 현재 Commander가 ACK를 발행하지 않는다. | 무장 요청에 `param1=1`, `param2=0`을 사용한다. ACK가 없으면 대상 시스템·컴포넌트 ID와 양방향 링크도 확인한다. |
| Takeoff 모드 전환 자체가 거부됨 | `MAV_CMD_NAV_TAKEOFF`를 썼다면 해당 명령에 대한 `COMMAND_ACK`의 `MAV_RESULT_TEMPORARILY_REJECTED`. `EVENT` `commander_modeswitch_not_avail`, `STATUSTEXT` `Switching to … is currently not available`가 나올 수 있다. | Takeoff 모드에 필요한 각속도·자세·고도 추정을 확인한다. `COMMAND_ACK.command`로 모드 전환과 무장 결과를 식별한다. |
| `MAV_CMD_MISSION_START`가 거부됨 | 미션이 없으면 해당 명령의 `COMMAND_ACK`는 `MAV_RESULT_DENIED`(2), `EVENT`는 `commander_mission_start_denied_no_mission`, `STATUSTEXT`는 `Mission start denied! No valid mission`이다. 미션 시작 인덱스가 범위를 벗어나도 `DENIED`다. 미션 모드 전환이나 무장 단계가 거부되면 `TEMPORARILY_REJECTED`다. | 미션과 시작 인덱스를 확인한다. 모드·무장 거부 시 Arming Check Report에서 상세 원인을 확인한다. |
| 무장은 성공했으나 손발사·캐터펄트 발사가 아직 감지되지 않음 | 무장 `COMMAND_ACK`는 `ACCEPTED`, `HEARTBEAT`는 무장 상태다. 발사 감지기가 대기 중이라는 `EVENT`(`launch_detection_running_info`)가 나올 수 있다. | 제품별 에어프레임 선택, Takeoff 모드, 발사 감지 조건과 `launch_detection_status`를 3절에 따라 확인한다. |

- [ ] 두 제품에서 적용되는 거부 조건을 한 번에 하나씩 SITL 또는 프로펠러를 분리한 벤치에서 검증한다. 요청·ACK의 `command`와 `result`, 원인 이벤트, 가능한 `STATUSTEXT`, `HEARTBEAT`와 모터 출력을 기록한다. 실패 조건에서 비무장·모터 정지가 유지되고, 원인 제거 후 동일 요청이 정상 수락되어야 한다. 보드나 옵션에 따라 적용되지 않는 항목은 시험표에 근거를 기록한다.

## 6. GCS 엘레본·서보 비행 전 점검

두 제품에 GCS의 **엘레본 점검** 화면을 제공한다. GCS는 짧은 MAVLink 시험 명령으로 제어면을 움직이고, 작업자는 기체를 직접 보며 움직인 제어면, 방향, 중립 복귀와 간섭 여부를 판정한다. 화면에는 기체 기준 좌·우와 후연의 예상 움직임을 표시한다. 명령 수락과 작업자 판정은 각각 기록한다.

### 작업자 시나리오

| 단계 | GCS 동작 | 작업자 확인 및 판정 |
| --- | --- | --- |
| 1. 시험 준비 | 연결된 기체와 제품 프로필을 표시하고, 최신 상태에서 지상·비무장 및 기존 액추에이터 시험 허용 조건을 확인한다. 실제 출력 매핑에서 좌·우 엘레본의 서보 기능을 확인한 후 시작 버튼을 활성화한다. | 기체를 안정적으로 고정하고 프로펠러를 분리한다. 캐터펄트 제품은 발사기에서 내린 상태로 시험한다. 제어면과 링크 주변을 비우고 작업자가 시험 시작을 선택한다. |
| 2. 왼쪽·오른쪽 개별 확인 | 왼쪽부터 각 서보에 중립 기준의 제한된 상·하 움직임을 한 단계씩 요청한다. 방향별로 예상 그림과 **정상 / 이상 / 다시 보기**를 표시한다. | 지정된 쪽의 엘레본이 예상 방향으로만 움직이는지 확인한다. 좌우 뒤바뀜, 역방향, 무응답, 걸림, 떨림 또는 과도한 움직임이 있으면 이상으로 기록한다. |
| 3. 피치·롤 조합 확인 | 개별 시험이 끝난 뒤 조합 확인으로 넘어간다. 초기 버전은 비무장 상태에서 서보 출력이 허용되는 사전 무장 구성을 확인한 뒤 작업자에게 정상 제어 경로의 조종 입력을 안내한다. GCS 명령으로 두 제어면을 함께 움직이는 기능은 제어 할당을 거치는 그룹 시험을 검증한 뒤 연결한다. | 기수 올림 피치 명령에서 두 엘레본 후연이 올라가고, 우측 롤 명령에서 오른쪽 후연이 올라가고 왼쪽 후연이 내려가는지 확인한다. 반대 입력도 확인한다. 기대 방향은 제품 시험에서 확정한다. |
| 4. 해제와 결과 기록 | 시험 출력을 해제하고, 양쪽 제어면이 제품에서 정의한 비무장 위치로 돌아오는지 확인하도록 안내한다. 모든 필수 단계에 작업자가 정상 판정을 입력하면 해당 기체의 점검을 통과 처리한다. | 양쪽 복귀와 모터 정지를 확인한다. 이상 발생 시 배선·출력 기능 매핑, 출력 반전, 트림 또는 링크를 점검하고 수정 후 재시험한다. |

### MAVLink 연동과 중단 동작

- [ ] **개별 출력 시험.** `COMMAND_LONG`으로 `MAV_CMD_ACTUATOR_TEST`(310)를 사용한다. `param1`에는 제품에서 검증한 정규화된 시험 위치, `param2`에는 짧은 유지 시간(초), `param5`에는 매핑에서 확인한 MAVLink `Servo` 출력 기능을 넣는다. `param1=0`과 양의 유지 시간으로 트림이 적용된 시험 중립을 확인한다. `param2=0`으로 시험을 해제한 뒤에는 비무장 위치로 돌아오는지 확인한다. PX4가 최대 3초로 제한하는 시간 안에서 한 번에 한 서보만 요청하고, GCS에서는 좌우 엘레본 기능만 선택할 수 있게 한다. 물리 채널 번호와 MAVLink 출력 기능 번호를 구별한다. [MAVLink 액추에이터 시험 명령](https://mavlink.io/en/messages/common.html#MAV_CMD_ACTUATOR_TEST) · [PX4 액추에이터 설정](https://docs.px4.io/v1.18/en/config/actuators)
- [ ] **응답과 판정.** 현재 브랜치의 Commander는 요청을 발행하면 `COMMAND_ACK`의 `ACCEPTED`, 무장 상태 또는 잠긴 안전 스위치에서는 `DENIED`, 지원하지 않는 표준 출력 기능 번호에는 `UNSUPPORTED`를 반환한다. `ACCEPTED`는 명령 수락을 뜻한다. 관찰한 방향과 가동 상태는 작업자가 별도로 판정한다. 거부 또는 ACK 시간 초과가 발생하면 다음 동작으로 넘어가지 않는다. ACK를 기다릴 때는 한 번에 하나의 동작만 처리하고, 시간 초과 후에는 출력이 해제된 상태에서 작업자가 다시 시험을 시작한다. [Commander의 시험 명령 처리](src/modules/commander/Commander.cpp)
- [ ] **중단과 출력 복귀.** 사용자 중단, 기체 상태 변경, 연결 끊김, 화면 닫기 또는 응답 시간 초과 시 GCS의 다음 명령을 중지한다. 링크가 살아 있으면 시험 출력을 해제하고, 링크가 끊겨도 기체 측의 짧은 타임아웃이 출력을 복귀시키도록 한다. 전체 시험 동안 모터 출력은 정지 상태여야 한다. 무장 상태에서 시험 요청 거부, 진행 중 외부 무장 요청, Kill, 지상 상태 상실, GCS 재접속 및 지연된 ACK를 시험한다. 무장 요청과 동시에 시험이 유지될 수 있는 경로는 제품 펌웨어에서 차단한다. [PX4 출력 시험 타임아웃](src/lib/mixer_module/actuator_test.cpp)
- [ ] **조합 시험 확장.** 현재 브랜치의 `VEHICLE_CMD_ACTUATOR_GROUP_TEST`(309)를 피치·롤 확인의 재사용 후보로 검증한다. 이 구현은 지상에서 사전 무장 또는 무장 상태의 토크 그룹을 허용하고 제어 할당을 거쳐 움직인다. 제품의 GCS 흐름에 연결하기 전에 지원 MAVLink 정의와 대상 보드를 확인하고, 제품 시험은 비무장·사전 무장 상태에서 피치·롤만 요청하며 추진계 정지를 보장하도록 제한한다. [PX4 그룹 시험 구현](src/modules/control_allocator/ActuatorGroupPreflightCheck.cpp)
- [ ] **결과 유효 범위.** 초기 버전은 GCS의 발사 준비 체크리스트에 기체·제품 프로필·시험 시각·단계별 작업자 판정을 기록한다. 재부팅, 출력 매핑·반전·트림 변경 또는 제어면 정비 후에는 다시 확인한다. RC와 다른 GCS에서도 점검 통과를 무장 조건으로 강제할 필요가 확정되면, 기체가 작업자 확인을 수신하고 현재 설정에 대한 결과를 검증하는 경로를 설계한다.

## 7. 제품 GCS의 파라미터 표시와 수정 권한

손발사 제품과 캐터펄트 제품의 일반 사용자 화면에는 해당 제품에서 사용자가 수정할 수 있는 설정만 표시한다. 제품 GCS가 표시를 제어하고, PX4가 실제 수정 권한을 적용한다. 전체 파라미터 화면과 파일 가져오기·일괄 초기화는 일반 사용자 화면에서 숨긴다.

| 설정 항목 | 일반 사용자 GCS | 펌웨어와 정비 절차 |
| --- | --- | --- |
| 제품 모델·부품 구성 식별값 | 조회만 허용한다. 연결한 제품의 모델과 선택된 설정을 구분해서 표시한다. | `SYS_AUTOSTART`와 도입한 `PAPY_MODEL_ID`·`PAPY_HW_VARIANT`는 일반 사용자의 쓰기 허용 목록에서 제외한다. 출고·정비 절차는 2절을 따른다. |
| 엘레본 점검의 시험 편향량·유지 시간 | 제품에서 검증한 범위 안에서 설정한다. 전용 화면에 단위와 범위를 표시한다. | 처음에는 GCS가 설정을 보관하고 시험마다 `MAV_CMD_ACTUATOR_TEST`의 인자로 전달한다. 여러 GCS에서 같은 기체의 설정을 공유해야 할 때 PX4 파라미터로 등록한다. 시험 입력과 중단 조건은 기체 측에서 검증한다. |
| 발사 감지 임계값·지속시간·모터 지연, 엘레본 잠금 | 일반 사용자 화면에서 숨긴다. | 검증된 제품별 기본값을 에어프레임에 적용한다. 검증된 정비 절차에서 변경하고 변경 후 해당 제품의 발사 시험을 다시 수행한다. |
| 서보 매핑·반전·트림, 센서 보정 | 일반 사용자 화면에는 점검 결과와 조치 안내를 표시한다. | 제품 설치·정비 절차에서 설정하고, 매핑·반전·트림을 바꾼 뒤 엘레본의 실제 움직임을 다시 확인한다. |
| 나머지 PX4 파라미터 | 기본적으로 표시 대상에서 제외한다. | 제품 기능 또는 보정·설치 과정에서 쓰기가 필요한 항목을 확인해 허용 목록을 확정한다. |

### 구현 순서

1. **제품별 목록 확정.** 각 설정에 대해 이름, 대상 `SYS_AUTOSTART`와 보드 빌드, 단위·범위·기본값, 일반 사용자 표시 여부, 펌웨어 쓰기 필요 여부를 기록한다. GCS 표시 목록과 펌웨어 허용 목록의 관계를 빌드 또는 검증 단계에서 검사한다. GCS에 편집 가능으로 표시하는 기체 파라미터는 해당 빌드의 쓰기 허용 목록과 실제 읽기 전용 메타데이터를 대조한다.
2. **PX4 수정 제한.** 제품 빌드의 `boards/<vendor>/<board>/readonly_params.yaml`에 `mode: allow`를 사용한다. 에어프레임의 `param set-default`로 제품별 기본값을 적용하고, 부팅 후 `param lock`이 활성화된 상태에서 허용 목록 밖의 `PARAM_SET`이 `MAV_PARAM_ERROR_READ_ONLY`로 거부되는지 확인한다. 목록 적용 전에 센서·RC 보정, 모듈의 실행 중 파라미터 갱신, 기체 설정 복원에 필요한 쓰기 경로를 점검한다. 보드 잠금은 내부 파라미터 쓰기에도 적용되므로, 내부 갱신은 필요하고 사용자 수정은 금지해야 하는 값마다 별도 저장 또는 정비 경로를 검토한다. 두 제품이 같은 보드 빌드를 쓰면 펌웨어 허용 목록도 공통으로 적용된다. 제품별 쓰기 권한이 달라야 한다면 제품 빌드를 분리한다. 정비자가 잠긴 값을 변경해야 하는 경우에는 승인된 정비용 펌웨어 또는 별도 정비 절차를 설계한다. [PX4 읽기 전용 파라미터](https://docs.px4.io/v1.18/en/advanced/parameters_and_configurations#read-only-parameters) · [PX4 시작 스크립트](ROMFS/px4fmu_common/init.d/rcS)
3. **GCS 표시와 저장.** [GCSPlan.md](GCSPlan.md) 1절의 제품·설정 식별 결과와 펌웨어 호환성을 확인한 뒤 승인된 설정만 표시한다. PX4가 배포하는 `readOnly` 메타데이터를 확인하고, 설정과 등록된 모델이 일치하지 않거나 메타데이터·현재 값을 확인할 수 없는 항목은 편집을 비활성화한다. 기체 파라미터는 `PARAM_SET` 후 응답으로 읽은 값이 요청과 일치할 때만 저장 완료로 표시한다. GCS 시험 설정은 제품별 허용 범위 안에서 저장하고 시험 시작 때 적용한다. 기본 QGroundControl의 **Hide read-only**는 지원 버전에서 표시 필터를 검증하는 데 사용한다. [QGroundControl 파라미터 화면](https://github.com/mavlink/qgroundcontrol/blob/master/src/QmlControls/ParameterEditor.qml) · [MAVLink 파라미터 프로토콜](https://mavlink.io/en/services/parameter.html)
4. **조회 제한 요구 확인.** 1차 납품 범위는 제품 GCS의 표시 제한과 PX4의 쓰기 제한이다. 일반 MAVLink 클라이언트의 값 조회까지 제한해야 하는 경우에는 펌웨어에서 `PARAM_REQUEST_LIST`, 이름·인덱스별 `PARAM_REQUEST_READ`와 변경값 전송에 같은 조회 정책을 적용한다. 필터링된 목록의 개수·인덱스·캐시가 일관적인지 확인하고 메타데이터·파일 내보내기의 공개 범위도 함께 정한다. [현재 브랜치의 MAVLink 파라미터 처리](src/modules/mavlink/mavlink_parameters.cpp)

### 검증 기준

- [ ] 두 제품 각각에서 일반 사용자에게 허용된 항목만 보이고 수정 가능한지 확인한다. 기체를 바꾸거나 재연결했을 때 이전 기체의 항목과 저장값이 적용되지 않아야 한다.
- [ ] 직접 MAVLink 쓰기로 허용 항목과 잠긴 항목을 각각 시험한다. 허용 항목은 응답값과 재부팅 후 값이 저장 의도와 일치하고, 잠긴 항목은 요청이 거부되고 기존 값이 유지되어야 한다. 허용 범위를 벗어난 엘레본 시험 요청이 실제 출력으로 이어지지 않는지 확인한다.
- [ ] 초기 설치, 보정, 재부팅 및 기존 설정을 보존하는 업데이트를 시험한다. 업그레이드 전에 저장된 잠금 대상 값이 검증된 제품 설정과 일치하는지 확인하고, 차이가 있으면 기체별 보정값을 보존하는 이행 절차를 검증한다. 기본 QGroundControl과 제품 GCS에서 연결과 필수 점검 절차가 정상 동작해야 한다.

## 8. IMU 출고 보정과 현장 점검

손발사형과 캐터펄트형에 동일한 GCS **IMU 점검** 화면을 제공한다. DJI 드론과 같은 상용 제품 수준의 사용성을 목표로 한다. 기체를 받침대에 한 번 올려놓으면 화면이 센서 상태를 확인하고, 사용자의 동작이 필요한 순간에만 다음 자세나 조치를 안내한다. 자이로·가속도계는 기체별로 관리한다. GPS 수신과 대기속도 영점은 1절의 별도 센서 점검 절차를 적용한다.

| 작업 | 실행 조건 | 작업자 동작과 완료 조건 |
| --- | --- | --- |
| 출고 IMU 정식 보정 | 최종 조립과 비행제어기 장착 방향 설정 후 | 기체를 고정해 자이로 정지 보정을 하고, 같은 받침대에서 가속도계 6자세 보정으로 이어간다. 각 센서의 결과를 기체별로 저장하고 재부팅 후 확인한다. |
| 출고 후 IMU 재보정 | 자이로 바이어스 오류가 반복되거나 IMU를 교체하거나 보드 장착 방향을 변경한 경우 | 먼저 정지 상태, 배선·장착과 센서 인식을 확인한다. 자이로에만 보정이 필요하면 정지 보정만 실행한다. IMU 교체 시 새 장치의 자이로와 가속도계를 보정한다. 장착 방향 변경 시 방향 설정과 가속도계 6자세 보정을 다시 검증한다. |
| 매 비행 전 IMU 점검 | 기체 전원 인가 후 발사 준비 전 | 기체를 정지시킨 상태에서 보정값과 장치 ID 일치, 필수 IMU 데이터의 최신성, 센서 간 일치, 각속도·자세 추정 상태를 확인한다. 통과 시 별도 보정 작업 없이 발사 준비로 진행한다. 캐터펄트형은 레일에 장전하기 전에 점검한다. |

### 출고 절차와 보정값 저장

1. **준비.** 비행제어기 장착 방향(`SENS_BOARD_ROT`)과 센서 인식을 확인한다. 프로펠러를 분리하고, 날개와 엘레본에 하중이나 간섭이 생기지 않는 받침대에서 비무장 상태로 작업한다. [PX4 비행제어기 장착 방향](https://docs.px4.io/v1.18/en/config/flight_controller_orientation)
2. **자이로 및 가속도계.** 기체를 움직이지 않고 자이로 영점을 보정한다. 이어서 정상, 뒤집힘, 기수 아래, 기수 위, 왼쪽 날개 아래, 오른쪽 날개 아래의 여섯 자세에서 기체를 정지시키고 가속도계 오프셋과 축별 스케일을 구한다. GCS는 아직 샘플이 필요한 자세와 현재 자세의 완료 여부를 표시한다. PX4는 각 작업에서 여러 센서 인스턴스를 함께 측정한다. [PX4 자이로 보정](https://docs.px4.io/v1.18/en/config/gyroscope) · [PX4 가속도계 보정](https://docs.px4.io/v1.18/en/config/accelerometer)
3. **기체별 저장.** 대상 보드가 출고 저장소(`/fs/mtd_caldata`)를 지원하면 IMU 출고 작업 전에 `SYS_FAC_CAL_MODE=2`로 설정한다. 이 브랜치는 성공한 보정 결과를 작업 중 출고 저장소에 기록한다. 두 작업 완료 후 출고 모드를 `0`으로 복귀시키고 재부팅해 `CAL_GYRO*`, `CAL_ACC*`가 해당 센서 장치 ID에 맞게 적용됐는지 확인한다. 출고 저장소가 없는 보드는 기체별 보정값을 일반 영구 파라미터에 저장하고, 초기화·보드 교체 시 복구할 수 있게 기체별 백업을 검증한다. 에어프레임에는 공통 장착 방향과 기본 설정을 넣는다. [PX4 출고 보정](https://docs.px4.io/v1.18/en/advanced_config/imu_factory_calibration) · [출고 보정 저장 구현](src/modules/commander/factory_calibration_storage.cpp)
4. **출고 판정.** 재부팅 후 정지 자이로 값, 자세 표시, IMU 일치 여부와 EKF의 관련 무장 검사 결과를 확인한다. 기체 일련번호, 보드·센서 장치 ID, 펌웨어 버전, 보정 결과와 저장 확인을 출고 기록에 남긴다. 수평 기준 보정이 필요한 기체는 검증된 수평 비행 기준 자세로 받침대에 두고 별도로 수행한다. [PX4 수평 보정](https://docs.px4.io/v1.18/en/config/level_horizon_calibration)

### GCS 동작과 구현 범위

- [ ] **한 화면에서 점검.** 5절의 PX4 무장 검사 보고를 재사용해 IMU 관련 상태를 표시하고, 제품에 필요한 장치 ID와 보정값 일치 여부를 함께 확인한다. 상태를 `준비 중`, `정상`, `조치 필요`, `보정 중`으로 표시한다. 데이터가 늦거나 기체가 움직이면 기다려야 할 이유를 설명한다. 센서 미인식·장착 이상은 점검 방법을 표시하고, 보정으로 해결할 수 있는 경우에만 해당 보정 시작 버튼을 표시한다.
- [ ] **필요한 기존 절차 실행.** GCS는 `MAV_CMD_PREFLIGHT_CALIBRATION`으로 자이로(`param1=1`) 또는 가속도계(`param5=1`)를 한 작업씩 실행한다. 한 화면에서 자이로 완료 후 다음 작업으로 이어간다. `COMMAND_ACK`의 `ACCEPTED`는 시작 수락으로 처리하고, 기존 보정 진행·완료 보고와 저장 결과를 확인한 뒤 통과를 표시한다. 여러 자세를 완료한 순서와 실패 원인을 표시하고, 재시도할 때는 성공한 다른 센서 작업을 반복하지 않는다. 한 자세 가속도계 간이 보정은 오프셋 점검·보정을 위한 정비 후보로 남기고 출고에는 6자세 절차를 사용한다. [Commander 보정 명령 처리](src/modules/commander/Commander.cpp) · [가속도계 보정 구현](src/modules/commander/accelerometer_calibration.cpp)
- [ ] **중단·재연결과 저장 확인.** 무장·발사 준비 중 보정 요청을 거부한다. 보정 중 기체 이동, 취소, 응답 시간 초과, 연결 끊김, 기체 변경, 저장 실패 시 통과 판정을 보류한다. 재연결하면 현재 보정 상태와 저장값을 다시 확인하고, 기존 작업이 끝난 뒤 안전한 상태에서 필요한 단계만 재시작한다.
- [ ] **제품 잠금과 연동.** 7절의 잠금 정책에서 `CAL_ACC*`와 `CAL_GYRO*`의 무결성을 보호한다. 1차 출고·재보정은 검증된 정비 절차로 수행한다. 일반 제품 GCS에 재보정 기능을 제공할 때는 승인된 보정 작업의 저장과 일반 `PARAM_SET` 제한이 함께 동작하는지 대상 보드에서 확인한다.

### 통과 기준

- [ ] 보정이 유효한 기체는 GCS 점검 시작 한 번으로 진행하고, 사용자에게 센서별 메뉴 선택이나 자세 변경을 요구하지 않는다. 재보정이 필요한 경우 해당 센서의 절차와 현재 단계가 한 화면에 표시된다.
- [ ] 두 제품에서 정지 상태 점검, 움직임 중 거부·재시도, IMU 교체, 보드 방향 변경, 센서 누락, 저장 실패와 연결 끊김을 시험한다. 출고·재보정 후 재부팅 및 펌웨어 업데이트에서도 올바른 기체의 보정값과 센서 ID가 유지돼야 한다.
- [ ] 기존 QGroundControl 절차와 비교해 작업자 입력 횟수, 기체 자세 변경 횟수, 완료 시간과 재시도율을 기록한다. 센서 보정과 무장 검사 결과도 함께 비교해 출고 품질이 유지되는지 확인한다.

### 컴파스 보정 — 기존 6자세 유지 및 기체 전용 3자세 검증

**기존 6자세를 출고·정비 기준으로 유지하고, 3자세 정식 보정을 별도 구현해 비교한다.** 이는 자이로·가속도계 IMU 보정과 별개다. 3자세의 목표는 기존 오프셋 갱신 방식과 달리 **오프셋·축별 감도·축 간 왜곡**을 새로 추정하면서, 두 제품에서 작업자가 기체를 놓는 횟수를 줄이는 것이다. [PX4 컴파스 보정](https://docs.px4.io/v1.18/en/config/compass) · [NXP 자력계 보정 기술자료](https://www.nxp.com/docs/en/application-note/AN4246.pdf#page=10)

- [ ] **기존 명령과 새 명령을 분리한다.** 기본 QGC의 `MAV_CMD_PREFLIGHT_CALIBRATION`(`param2=1`)은 기존 컴파스 보정 경로와 진행 보고를 그대로 사용한다. 제품의 6자세 기준 설정은 `SENS_MAG_SIDES=63`이며, 3자세를 실행하기 위해 이 전역 파라미터를 바꾸지 않는다. 신규 3자세 정식 보정은 전용 `MAV_CMD_PAPY_MAG_CAL_3POSE`(가칭)를 수락한 경우에만 실행한다. `SENS_MAG_SIDES=38`의 기존 3자세 오프셋 갱신과 구분한다. 기존 비무장·작업 중 검사와 보정 동시 실행 제한을 새 경로에도 적용한다. [기존 명령 처리](src/modules/commander/Commander.cpp) · [보정 자세 파라미터](src/modules/sensors/sensor_params_mag.yaml) · [기존 컴파스 보정 구현](src/modules/commander/mag_calibration.cpp)
- [ ] **세 회전의 원시 샘플로 기체별 후보를 계산한다.** 정상, 기수 아래, 왼쪽 날개 아래 순서를 첫 시험안으로 두고, 각 자세에서 지면 기준 수직축으로 회전하며 자력계 X·Y·Z를 연속 수집한다. 두 동체 형상에 맞는 비자성 받침대로 자세를 반복해 잡는다. 회전 완료와 샘플 확보를 구분하고, 샘플 방향이 편중되거나 타원체 추정이 불안정하면 적용하지 않는다. 받침대와 절차는 제품별로 공통화하되 보정값은 장착된 센서별로 계산한다.
- [ ] **비교 시험에서는 현재 보정값을 보호한다.** 3자세 후보 계수·원시 샘플·품질 판정을 로그에 남기고, 실행 중 쓰는 보정값과 `CAL_MAG*`·출고 저장소는 변경하지 않는다. 타임아웃·취소·데이터 부족·추정 실패 시 이유를 보고하고, 6자세를 자동 시작하지 않는다. 제품 적용이 결정된 뒤에만 성공 후보의 적용·영구 저장을 연동하고, 저장 실패 또는 재부팅 후 복구도 검증한다.
- [ ] **같은 기체에서 두 방식을 독립 기준과 비교한다.** 동일 센서·장착·배선·부품 구성에서 6자세와 3자세를 각각 수행한다. 후보와 기준 계수를 별도로 보관하고, 1차에는 두 계수를 같은 검증 로그에 오프라인으로 적용한다. 검증에는 보정에 사용하지 않은 방위와 기울기를 쓰고, 두 결과를 같은 외부 기준 방위에 대조한다. 운용 롤·피치 범위에서 방위 오차의 최대값·분포와 반복 편차를 비교하고, 실패율과 작업 시간도 기록한다. 두 제품과 승인 부품 구성에서 시험을 반복한다. 기준 허용 오차는 비교 전에 정하며, 기준을 만족하지 않거나 구성 간 재현되지 않으면 6자세를 출고 절차로 유지한다. 출고 채택 전에는 대상 보드에서 실제 적용·저장·재부팅 후 방위도 검증한다.

명령·상태 보고와 비교 시험 화면은 [GCSPlan.md](GCSPlan.md) 6절에 정의한다.

## 9. 검증 순서와 통과 기준

| 단계 | 확인 항목 | 통과 기준 |
| --- | --- | --- |
| SITL 기준 시험 | 이 브랜치의 `gz_advanced_plane`에서 고정익 모드 전환, 자동비행, 페일세이프 회귀 시나리오 실행 | 각 시나리오에서 예상한 모드와 출력 상태가 로그에 기록된다. 범용 모델의 결과는 PX4 동작 검증에 사용한다. |
| 전익형 SITL | Gazebo 모델에 실제 질량·관성·무게중심·추진계와 엘레본을 반영한다. 바람, 센서 이상, 저속 선회, 스로틀 변화와 결합 명령을 재현한다. | 후보 설정이 정해진 포화·추종 한계를 만족한다. 실측 자료가 부족한 모델 항목은 가정을 기록하고 벤치·비행 결과로 확인한다. |
| 보드·벤치 | 타깃 빌드 및 부팅, 에어프레임 선택과 재부팅 후 적용, GPS·대기속도 센서 점검, 출력 매핑·가동 범위, 모터 안전 상태 확인 | GPS 수신 및 융합, 대기속도 영점 보정 및 입력 응답을 확인한다. 출력 매핑·방향·엔드포인트가 기체 사양과 일치하고, 비무장·이륙 대기·취소 등 시험별 출력이 기대 상태와 일치한다. |
| 제품별 무장 거부 | 두 제품의 설정에서 적용되는 5절 조건과 원인 제거 후 재요청을 시험한다. | 예상 ACK·원인 이벤트·무장 상태를 확인하고 거부 중 모터 출력이 안전 상태를 유지한다. |
| GCS 엘레본 점검 | 두 제품에서 좌우 매핑·방향·중립을 확인하고 역방향·무응답, 명령 거부, 사용자 중단 및 링크 끊김을 재현한다. | 작업자의 정상 판정이 있어야 통과한다. 중단·끊김 시 정해진 시간 내 시험 출력이 해제되고 모터는 정지 상태를 유지한다. |
| GCS 파라미터 권한 | 제품별 화면, 직접 MAVLink 쓰기, 기체 전환과 저장·복구를 시험한다. | 일반 사용자 화면에는 승인된 설정이 표시되고, 펌웨어는 잠긴 항목의 쓰기를 거부한다. 설치·보정·업데이트 절차는 7절에 따라 검증된다. |
| IMU 출고·현장 점검 | 두 제품에서 8절의 출고 보정, 기체별 저장과 재부팅, 정상 점검 및 필요한 센서만 재보정하는 흐름을 시험한다. | 보정값과 장치 ID가 일치하며, 정상 기체는 한 화면에서 추가 보정 없이 통과한다. 실패·중단 후 잘못된 통과 판정이 발생하지 않는다. |
| 컴파스 6자세·3자세 비교 | 같은 기체의 두 결과를 독립 기준 방위에 대조하고, 기본 QGC의 6자세 경로 회귀와 시험용 3자세의 미적용·미저장을 확인한다. | 3자세 출고 채택은 8절의 방위 오차·반복성 기준을 충족한 구성으로 제한한다. 미검증·데이터 부족·실패 시 6자세 기준과 기존 보정값을 유지한다. |
| 제품별 발사 | 손발사와 캐터펄트 발사의 준비·정상 발사·미발사·취소 및 캐터펄트 이탈 확인 | 제품별로 발사 감지, 모터 활성화 및 엘레본 잠금 해제 시점이 3절의 기준을 만족한다. |
| [Crazy 비행모드](#crazy-비행모드) | 다양한 시드와 운용 구역에서 무작위 목적지·고도 선택, 실제 추종 경로, 고도 미도달, 후보 없음과 모드 중단을 확인한다. | 수평·수직 제한을 만족하는 경로만 선택하고, 정상 추종 시험에서 실제 비행 궤적도 제한 내에 머문다. 고도 미도달만으로 구간 전환이 멈추거나 선회 대기하지 않는다. 후보 생성 실패 시에는 검증된 종료 경로를 사용하고, 페일세이프 발생 시에는 기존 PX4 보호 동작이 우선한다. 기존 Mission 동작은 유지한다. |
| 단계별 비행 | 수동 복구와 안정화 비행, 순항·선회, 위치 모드, 자동 모드 순으로 확대 | 각 단계의 자세 오차·대기속도 여유·포화 한계를 충족한 로그가 있고 복구 모드 전환이 확인된다. 단계별 승인 후 다음 시험을 진행한다. |
| 배포 전 회귀 | 완전 초기화와 기존 파라미터 보존 업데이트 경로, 범용 Flying Wing 동작, 빌드 및 복구용 설정 확인 | 신규 기체의 기본값과 유지해야 할 기존 설정이 각 경로에서 의도대로 적용된다. 동일 커밋과 설정으로 결과를 재현할 수 있다. |

비행 전 판정표에 수치와 단위를 기록한다. 기체 사양에서 자세·속도·출력 한계를 정하고, 기준 설정의 반복 시험으로 허용 오차와 비교 방식을 확정한다. 시험에 쓰는 질량·무게중심, 풍황, 배터리 상태와 시험 구간을 함께 기록한다.

| 지표 | 판정에 사용할 값 및 근거 |
| --- | --- |
| 롤·피치 추종과 스로틀 간섭 | 각속도 또는 자세 지령 대비 최대 오차와 정착 시간, 스로틀 변화 후 최대 피치 편차. 안정화·순항 시험 구간에서 기준 설정과 비교한다. |
| 엘레본 제어 여유 | 롤·피치 동시 명령에서 최소 가동 여유, 최대 연속 포화 시간, 축별 미할당 토크. 기계식 가동 한계와 제어 할당 로그로 판정한다. |
| 대기속도·고도·경로 | 직선·선회 최소 대기속도, 순항 대기속도 및 고도 오차, 목표 지상 경로에 대한 횡방향 오차. 기체 비행 한계와 정해진 시험 구간으로 판정한다. |
| 안전 상태 전이 | 검출부터 모드 전환 또는 모터 상태 변경까지의 시간, 의도하지 않은 모터 활성화 횟수(허용 0회). 시나리오별 기대 상태를 시험 전에 기록한다. |

ULog에서 `vehicle_attitude`, `vehicle_rates_setpoint`, `vehicle_angular_velocity`, `actuator_motors`, `actuator_servos`, `control_allocator_status`, `vehicle_gps_position`, `estimator_status_flags`, `airspeed_validated`, `tecs_status`, `fixed_wing_lateral_guidance_status`, `failsafe_flags`의 기록 여부를 확인한다. 발사 감지 시험에는 `launch_detection_status`를 추가한다. 포화는 `actuator_saturation`과 롤·피치 `unallocated_torque`를 함께 본다. 경로 오차는 `signed_track_error`를 사용한다. 로그와 함께 펌웨어 커밋, 에어프레임 ID, 파라미터 스냅샷, 기체 구성, 시험 결과를 보관한다.

## 10. 상용 제품 개발 및 출시 검토표

손발사형과 캐터펄트형 각각에 대해 아래 항목의 담당자, 목표값, 검증 결과와 증빙 위치를 기록한다. 목표 시장, 최대이륙중량, 탑재물 및 운용 방식이 확정되면 인증 범위와 시험 조건을 구체화한다.

| 검토 영역 | 설계·운영에서 결정할 사항 | 출시 전 확인 자료 및 완료 기준 |
| --- | --- | --- |
| 제품 사양과 운용 범위 | 고객 용도, 기본 구성품, 탑재물·배터리 선택, 최대이륙중량·무게중심, 비행시간·항속·대기속도, 운용 온도·풍속, 발사·회수에 필요한 공간을 정한다. | 제품별 제원표와 허용 구성 목록을 확정한다. 성능 수치는 질량·배터리·풍황 등 시험 조건을 명시하고 실측으로 확인한다. |
| 구조·조종면·추진계 | 날개 체결부, 엘레본 링크와 서보, 모터 마운트, 프로펠러 고정, 이륙·착륙 하중 및 전방 프로펠러 간극을 검토한다. | 발사·회수 반복 후 균열·풀림·유격이 허용 범위 안에 있다. 조종 방향, 가동 범위, 부품 점검·교환 기준을 기록한다. |
| 전원·배터리·충전 | 모터·ESC 최대 부하, 서보 동시 구동, 전압 강하, 발열, 저전압 여유, 배터리 고정과 충전·보관 방법을 정한다. | 예정된 최대 부하와 배터리 상태 범위에서 보드 재부팅이나 서보 전원 저하가 없고, 저전압 경고·복귀·회수 동작을 확인한다. 승인 배터리와 충전기 목록을 갖춘다. |
| 센서·무선·환경 내구 | 프로펠러 후류와 진동이 대기속도·IMU에 주는 영향, 전원·모터 전류에 따른 GPS·나침반·무선 간섭을 검토한다. 온도, 습기·먼지, 운반 충격과 지원할 통신 거리를 정한다. | 완성 기체에서 센서와 무선 링크를 확인하고, 환경·진동·전자파 시험 결과가 제품의 사용 한계와 사용 설명서에 반영된다. |
| 발사·회수 및 고장 대응 | 제품별 발사 절차, 오검출·미검출·취소·발사기 미이탈 대응을 정의한다. 모터·서보·GPS·대기속도·조종 링크 이상 시 기대 동작, 수동 복구, 활공 회수와 지오펜스·복귀 조건을 정한다. | 고장 형태와 영향 분석표에 검출·완화·시험을 연결한다. 3–5절과 9절의 적용 시나리오를 두 제품에서 검증하고, 보호 동작과 운용 한계를 문서화한다. |
| GCS와 사용자 경험 | 최초 연결, 기체 식별, 한 화면 IMU 점검, 작업자 엘레본 확인, 사용자 설정 권한, 비행 준비·거부 안내, 현장 통신이 없는 환경의 주요 절차를 설계한다. | 처음 사용하는 작업자가 안내만으로 준비·취소·결과 확인을 수행할 수 있다. 입력 횟수, 완료 시간, 오류 후 복구 시간을 측정하고 6–8절의 조건을 통과한다. |
| 업데이트·통신 보안·로그 | 제품과 보드별 호환 버전, 펌웨어 무결성 검증, 업데이트 중 전원·통신 단절, 이전 버전 복구, 보정값 이행을 정의한다. 무선 명령 접근, 진단 로그의 접근 권한·보관·공유 정책도 정한다. | 기체·펌웨어·GCS 호환표와 배포 이력을 갖춘다. 잘못된 대상 파일과 손상 파일을 거부하고, 중단 후 복구 및 보정값 보존을 검증한다. 로그에 포함되는 위치·기체 식별 정보의 취급 기준을 문서화한다. |
| 검증과 변경 관리 | 개발 검증, 초도 생산분, 정식 출시의 통과 조건과 담당자를 정한다. 보드·센서·ESC·서보·프로펠러·배터리·발사기 변경 시 다시 시험할 범위를 정한다. | 제품 요구사항마다 대응 시험과 합격 기준이 있고, 출시 후보의 펌웨어·GCS 버전, 부품표, 설정, 시험 결과를 재현할 수 있다. 변경된 부품 조합은 영향 분석과 필요한 재검증을 마친다. |
| 양산 품질과 추적 | 조립 작업표, 체결·배선 검사, 보드 설정, 기체별 IMU 보정, GPS·대기속도 센서 점검, 서보 방향과 모터 정지 확인을 출고 검사에 넣는다. | 기체 일련번호별로 주요 부품 로트·센서 ID·펌웨어·보정값·출고 판정을 조회할 수 있다. 불합격품 분리와 재작업 후 재검사 절차를 검증한다. |
| 시장별 인증과 운용 요건 | 판매·운용 국가, 기체 중량과 운용 방식에 따른 신고·등록, 안전성 인증, 비행 승인, 조종자 자격·보험 및 무선·전자파 적합성의 적용 여부를 확인한다. | 시장·제품·운용 방식별 적용 요건과 담당자, 시험·제출·승인 자료를 기록한다. 한국을 대상 시장으로 확정할 경우 공식 절차를 확인한다. [드론원스톱 민원 유형별 안내](https://drone.onestop.go.kr/introduce/systemintro2) · [국립전파연구원 적합성평가 안내](https://www.rra.go.kr/ko/license/A_a_about.do) |
| 포장·운송·납품 | 날개·엘레본·피토관 보호, 발사기 포장, 조립 도구와 예비 부품, 리튬 배터리 분리·동봉 및 운송 방식별 서류를 검토한다. | 배송 후 조립과 점검에 문제가 없다. 선택한 운송 방식에 필요한 배터리 시험 요약서·표시·포장 자료를 확보한다. [IATA 위험물 및 배터리 운송 안내](https://www.iata.org/dangerous-goods) |
| 원가·공급망·라이선스 | 기체·발사기·배터리·GCS의 구성별 원가, 조립·검사 공수, 대체 부품, 납기, 수리 비용을 산정한다. 배포할 PX4·GCS·라이브러리의 실제 버전과 라이선스를 검토한다. | 원가표와 공급처·대체 부품 승인 목록, 소프트웨어 구성 목록과 필요한 고지 자료를 갖춘다. [PX4 저장소 라이선스](LICENSE) · [QGroundControl 소스·라이선스 안내](https://docs.qgroundcontrol.com/master/en/qgc-dev-guide/getting_started/index.html) |
| 매뉴얼·교육·정비·고객 지원 | 빠른 시작 안내, 제품별 발사·회수·비상 절차, 소모품 교환과 재보정, 보증·수리, 사고 접수와 출고 이력 조회 절차를 마련한다. | 사용 설명서와 정비 체크리스트, 예비 부품 목록, 로그 수집 절차를 갖춘다. 현장 문제를 기체·부품 로트·펌웨어 버전으로 추적하고 안전 공지나 회수 절차를 실행할 수 있다. |

### 발사 방식별 제품화 확인

| 확인 항목 | 손발사형 | 캐터펄트형 |
| --- | --- | --- |
| 현장 준비 | 기체를 잡는 위치와 파지 자세, 프로펠러 간극, 필요한 인원, 발사 전 확인 절차를 정의한다. | 승인된 발사기·가이드 조합, 설치 공간, 기체 체결·간극, 장전과 취소 절차를 정의한다. |
| 시험 변동 조건 | 여러 작업자의 발사 편차와 허용 풍속·질량 범위에서 감지와 이탈 후 모터 활성화를 검증한다. | 허용 질량과 발사기 설정 범위에서 감지·이탈·엘레본 잠금 해제를 검증한다. 미발사와 미이탈 시나리오를 포함한다. |
| 출고·정비 구성 | 파지 위치 표시, 발사 요령, 링크·프로펠러 점검 항목을 제공한다. | 호환 발사기 모델·설정, 래치·레일의 점검과 교환 기준, 필요한 경우 이탈 인터록의 기능 시험 절차를 제공한다. |

## 11. 공통 코드 변경 판단과 완료 조건

- [ ] 설정과 설치를 검증한 뒤 결합 명령에서 장시간 포화가 반복되면, `control_allocator`의 할당 방식과 `fw_rate_control`의 포화 피드백이 실제 출력과 맞는지 확인한다. 스로틀에 따른 잔여 모멘트가 반복되면 동일 조건에서 방향과 크기를 검증한다. 원인별 재현 로그와 시험을 확보한 뒤 해당 기체에 한정할 수 있는 최소 변경을 검토하고, 범용 고정익 회귀 시험으로 확인한다.
- [ ] 두 제품의 전용 에어프레임, 대상 보드 펌웨어, 검증된 파라미터 세트, 출력·IMU 출고 보정·현장 점검 및 발사 절차, 시험 결과와 이전 버전 복구 절차를 갖춘다. 제품별 발사 설정과 기체 한계값에는 근거 또는 로그를 연결하고, 배포에 포함되는 비행 모드별로 검증을 마친다.
