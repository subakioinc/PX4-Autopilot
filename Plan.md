# Jebi 전용 PX4 펌웨어 개발 계획

## 브랜치 목표

`jb_1180`은 PX4 `v1.18.0`(기준 커밋 `935addf1d6`)을 바탕으로 **Jebi 쌍발 테일시터 VTOL 실기체에 특화된 펌웨어**를 개발하는 브랜치다. Pixhawk 4용 펌웨어에 Jebi 전용 airframe, 모터·엘러본 제어 할당과 출력 매핑, 센서 설정, 기체별 기본 파라미터를 통합한다. 직립 이륙과 호버, 고정익 순항으로의 전방 전환, 호버로의 후방 전환과 직립 착륙을 검증한다. Pixhawk 4의 초기 빌드 타깃은 `px4_fmu-v5_default`다. [Pixhawk 4 빌드 문서](docs/en/flight_controller/pixhawk4.md#building-firmware)

## Jebi 기체 사양

JebiSim `main`의 `ae35c48`을 기준으로 제작 사양과 시뮬레이션 입력을 정리했다. [제작 사양서](../JebiSim/Spec.md)

| 항목 | 제작 사양 및 확인 상태 |
| --- | --- |
| 기체 형식 | 전동 테일시터 VTOL. 좌우 대칭 모터 2개, 독립 엘러본·서보 각 2개 |
| 구조 및 접지 | 카본 프레임, 날개 끝 부근 지지대, 플라스틱/3D 프린트 고정 꼬리 2개. 직립 자세의 옆면에서 꼬리가 역 V자 형태를 이루며, 꼬리 끝은 날개 끝 지지대보다 40 mm 낮음 |
| 주익 | 날개폭 800 mm(요구사항의 ‘크기’를 날개폭으로 해석), 시위 244.873 mm, 종횡비 3.267, Eppler E168 익형. 끝단을 라운딩한 직사각형 평면형. 기준 날개 면적 0.1958984 m²(폭 × 시위) |
| 엘러본 | 요구사항의 38%를 시위 비율로 해석해 약 93.05 mm 적용. 작동각 최소 30° 확보 요구. 실제 양방향 가동 범위, 중립점, 기구적 끝점은 미정 |
| 추진계 | T-Motor MN4010 580 KV 2개(문서상 112 g/개), 날개 내부 ESC 2개. 프로펠러 후보는 1045 또는 1145(10~11인치), CAD는 11인치(279.4 mm) 적용. 최종 프로펠러, 회전 방향과 ESC 정격은 미정 |
| 전원 | 6S 배터리. 용량, 방전율, 질량과 장착 위치는 미정 |
| 비행 제어기 및 주변 장치 | Pixhawk 4, GPS, 텔레메트리, 외부 LiDAR 거리 센서, 외부 대기속도 센서. 대기속도 센서의 피토관은 기수 중앙이 배치 후보이며, 프로펠러 후류 영향은 확인 필요 |
| LiDAR 운용 | 수직 이착륙 단계에서만 사용한다. 특히 수직 착륙의 최종 하강에서 지면까지의 거리를 측정해 안전한 착륙을 지원한다. |
| 실기체 질량·무게중심·관성 | 완성 기체의 실측값은 미정 |

## 시뮬레이션 기준

- JebiSim 기본 환경은 PX4 `v1.18.0`, Gazebo Harmonic 8, `stock_controller` 프로파일이다. `4022_gz_jebi`는 모터 2개와 엘러본 2개를 연결하는 SITL airframe이다. [JebiSim 실행 문서](../JebiSim/README.md#빌드와-실행) · [SITL airframe](../JebiSim/px4/airframes/stock_controller/4022_gz_jebi)
- 시뮬레이션은 질량 약 1.44 kg, 무게중심은 주익 앞전 뒤 약 39.2 mm(평균공력시위의 16%)를 사용한다. 순항 자세의 CAD FLU 좌표에서 무게중심은 약 `(-39.2, 0, 0) mm`다. 제어 할당에 사용할 장착 좌표는 기준 원점과 PX4 테일시터 기체축을 확인해 변환한다. [공력·무게중심 해석](../JebiSim/analysis/aero/Report.md) · [시뮬레이션 입력](../JebiSim/config/vehicle.json) · [좌표계 기준](../JebiSim/Plan.md#41-cad-순항축과-px4-테일시터-호버축)
- 모터 중심 간격 520 mm는 CAD 가정이며, 엘러본 ±30°는 SITL 설정이다. 관성, 추력·반토크, 모터 응답과 프롭 후류 모델도 시뮬레이션 가정값으로 관리한다. [CAD 및 제작 사양](../JebiSim/Spec.md#6-생성-cad와-모델링-가정) · [시뮬레이션 입력](../JebiSim/config/vehicle.json)

## 추가 기능

| 기능 | 구현 방향 |
| --- | --- |
| 비행 전 점검 및 커스텀 GCS 연동 | PX4에서 배터리, 센서 상태·캘리브레이션, 선택한 모드에 필요한 위치 추정·GNSS, 조종 링크 상태를 점검한다. 커스텀 GCS는 MAVLink Events로 수신한 점검 결과와 조치 방법을 표시하고, 재점검 버튼에서 `MAV_CMD_RUN_PREARM_CHECKS`를 보낸다. 프로펠러 장착, 좌우 엘러본의 움직임과 간섭, 기체 직립 상태는 조종자가 GCS 체크리스트에서 확인한다. 최종 arming 가능 여부는 PX4가 판단한다. [PX4 사전 점검](docs/en/advanced_config/prearm_arm_disarm.md) · [Events 인터페이스](docs/en/concept/events_interface.md) |
| 외부 센서 비행 전 점검 | **대기속도 센서**는 FC 연결과 측정값 갱신, 바람을 차단한 상태에서 차압이 0에 가까운지 확인한다. 조종자는 비행 전 피토관 커버 제거, 포트 막힘 및 튜브 이탈 여부를 확인한다. **LiDAR**는 FC 연결과 거리값 갱신을 확인한다. 기체를 수직 이착륙 자세에 놓고 센서가 지면을 향하는지, 유효 측정 범위 내 기준 표적까지의 거리가 올바르게 표시되는지 점검한다. 커스텀 GCS에 센서별 결과와 데이터 미수신·측정 이상 사유를 표시한다. [대기속도 점검](src/modules/commander/HealthAndArmingChecks/checks/airspeedCheck.cpp) · [거리 센서 점검](src/modules/commander/HealthAndArmingChecks/checks/distanceSensorChecks.cpp) |
| Arming 상태에서 지상 엘러본 떨림 해결 | 프로펠러를 분리한 벤치에서 증상을 재현하고 서보 명령(`actuator_servos`), 실제 출력 채널 값(`actuator_outputs`), 자이로와 착륙 감지 로그를 비교한다. 출력이 안정적인데 엘러본이 떨리면 서보 전원·링키지·유격을 점검한다. 제어 명령이 진동 원인이면 지상 대기 중 엘러본 중립 유지를 검토하고, 이륙 명령이 들어오면 정상 제어로 복귀하도록 해 이륙과 착륙 동작을 검증한다. [테일시터 제어 코드](src/modules/vtol_att_control/tailsitter.cpp) |
| 센서 캘리브레이션 간소화 | 커스텀 GCS에서 초기 설정과 정비 후 재보정을 안내한다. Disarmed 상태에서 필요한 센서만 골라 `MAV_CMD_PREFLIGHT_CALIBRATION`으로 한 번에 하나씩 실행하고, 단계별 기체 자세와 진행률, 완료·실패를 표시한다. `COMMAND_ACK`는 명령 접수 확인에 사용하고 완료 여부는 PX4 캘리브레이션 메시지로 확인한다. [PX4 캘리브레이션 명령 처리](src/modules/commander/Commander.cpp) · [가속도계 보정](docs/en/config/accelerometer.md) |

## 개발 및 검증 순서

1. Pixhawk 4의 실제 배선과 장착을 확인한다. 모터·서보 채널, 센서 장착 방향과 인터페이스, 엘러본 중립점·가동 범위, 추력계 구성, 완성 기체의 질량·무게중심·관성을 기록한다.
2. 실기체 입력을 바탕으로 Jebi 전용 airframe, 제어 할당, 출력 매핑과 기본 파라미터를 구성한다. PX4 기본 테일시터 제어기를 출발점으로 삼고, 제어 로직 변경 후보는 JebiSim의 동일 조건 비교 결과로 판단한다.
3. JebiSim에서 연결, 이륙·호버, 전방 전환·순항, 후방 전환·착륙, 전환 중단과 복귀를 점검한다. 펌웨어 커밋과 파라미터, 로그를 함께 기록한다. [전환 정책](../JebiSim/TransitionPolicy.md) · [PX4 버전별 검증 기록](../JebiSim/docs/px4_v1.18.0_migration.md)
4. Pixhawk 4용 펌웨어를 빌드하고 벤치에서 출력 채널·방향·중립점, 센서 입력과 페일세이프를 확인한다. 벤치 확인을 마친 뒤 실기체 비행 검증을 진행한다.
