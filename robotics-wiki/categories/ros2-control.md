# ROS 2와 로봇 제어

## 학습 축

- ROS 2 개념과 배포판: node, topic, service, action, parameter, QoS, executor, launch, colcon, rosbag.
- 모델과 좌표계: URDF/Xacro, link/joint, inertial/collision/visual, TF tree, timestamp와 frame convention.
- 제어: ros2_control의 controller manager, hardware interface, controller lifecycle, mock/sim/real 하드웨어 전환.
- 하드웨어 통합: driver/plugin 경계, command/state interface, activate/deactivate/error lifecycle, 통신 지연과 watchdog 경로.
- 실시간성: 제어 주기와 jitter 측정, 느린 센서/장치의 비동기 분리, callback/executor와 제어 루프의 경계.
- 모바일 로봇: SLAM/AMCL, Nav2 costmap/planner/controller/behavior tree.
- 매니퓰레이션: MoveIt 2 planning scene, kinematics, collision checking, trajectory execution.

## 실무 확인

ROS 배포판·Ubuntu·시뮬레이터 조합을 먼저 고정한다. QoS, clock/use_sim_time, frame ID, 단위, 컨트롤 주기, joint limit은 통합 전에 확인한다. rosbag으로 센서/제어 동작을 재현하고 실제 로봇 연결 전에는 mock hardware 또는 시뮬레이션에서 안전한 속도/범위를 검증한다.

실제 드라이버는 하드웨어 lifecycle과 timeout/error 전이를 정의한다. 제어 루프 안의 blocking I/O, 동적 메모리 할당, 오래 걸리는 센서 읽기를 피하고, 비동기 실행을 택하면 데이터 최신성·동기화·missed-cycle 동작을 측정한다. ROS 2 실시간 스케줄링 설정만으로 end-to-end deadline이 보장된다고 가정하지 않는다.

## 기준 링크

- [ROS 2 문서](https://docs.ros.org/)
- [ros2_control 문서](https://control.ros.org/rolling/doc/ros2_control/doc/index.html)
- [Nav2 저장소·문서 링크](https://github.com/ros-navigation/navigation2)
- [MoveIt 2 저장소와 배포판 지원](https://github.com/moveit/moveit2)
- [Universal Robots ROS 2 description 예제](https://docs.universal-robots.com/Universal_Robots_ROS2_Documentation/doc/ur_description/doc/index.html)

설치 단계에서는 해당 시점의 지원 배포판과 binary availability를 공식 표에서 재확인한다.

### 설정 파싱·시뮬레이션 reset 회귀 확인 (2026-11-09)

upstream [#3719](https://github.com/ros-controls/ros2_control/pull/3719)에서 controller parameter YAML의 중첩 namespace 지원이 master에 병합됐고, Jazzy/Kilted backport도 병합됐다. 사용 중인 배포판 패키지에 수정이 포함됐는지 확인한 뒤 실제 중첩 YAML로 `load_controller`를 검증한다. shutdown race 수정 [#3721](https://github.com/ros-controls/ros2_control/pull/3721)과 backward clock jump 처리 [#3745](https://github.com/ros-controls/ros2_control/pull/3745)는 아직 열린 PR이므로 현재 동작으로 가정하지 않는다. 시뮬레이터 reset 후 controller/trajectory 상태 재초기화와 종료 회귀 시험을 통합 수준에서 유지한다.

### controller-manager clock 변경 (2026-11-10)

[ros2_control #3754](https://github.com/ros-controls/ros2_control/pull/3754)는 cycle 안에서 반복 조회하던 clock/time 객체를 한 번씩만 얻도록 바꾸며 master, [Jazzy #3773](https://github.com/ros-controls/ros2_control/pull/3773), [Kilted #3774](https://github.com/ros-controls/ros2_control/pull/3774)에 병합됐다. PR의 mock/no-op benchmark는 10·30 controller일 때 각각 약 20%·25% 감소를 보고했지만 production workload의 보장은 아니다. `libstatistics_collector` 제거 [#3772](https://github.com/ros-controls/ros2_control/pull/3772)는 Rolling/master 대상이므로 distro와 package dependency를 확인한다. #3745의 backward-clock fix와 #3721 shutdown fix는 별도 open PR로 남아 있다(2026-11-16 확인).

### multi-robot 동기화, interface mapping 및 Cartesian 제한 추적 (2026-11-23)

- `ros2_controllers` [#2756](https://github.com/ros-controls/ros2_controllers/pull/2756)은 master 대상 open PR로, 상위 chainable `JointTrajectoryController`가 한 trajectory timeline을 각 robot JTC의 reference interface에 제공하는 제안이다. 작성자의 mock-hardware 측정치는 실제 장비 보증이 아니다. merge와 배포판 backport 확인 전에는 production 기능으로 가정하지 않는다.
- Jazzy 대상 [#2755](https://github.com/ros-controls/ros2_controllers/pull/2755)는 `JointState`에 사용자 mapped interface를 싣되 `DynamicJointState`에는 원본 이름을 보존하는 미병합 제안이다. 리뷰에서 mapped target interface의 우선순위와 NaN 가능성이 지적됐다. 표준/사용자 interface 이름이 충돌하는 장비에서는 두 메시지와 원본 hardware state를 비교한다.
- [#2757](https://github.com/ros-controls/ros2_controllers/issues/2757)은 multi-waypoint Cartesian spline의 제한 초과/overshoot를 다루는 open issue다. 보고된 수치(최고 속도 약 30% 초과)는 해당 재현 사례이며 범용 worst-case 경계가 아니다. 외부 안전 정지·속도 감시, trajectory별 peak 속도 검증을 제어기 설정값과 별도로 유지한다.

### lifecycle rollback, 장애 상태 publish 및 입력 검증 (2026-11-30)

- [ros2_control #3821](https://github.com/ros-controls/ros2_control/pull/3821)은 read/write failure 뒤 `~/activity`의 오래된 상태를 갱신하는 전용 thread를 제안한다. realtime loop에서 controller lock을 얻지 않고 비동기 publish하는 방향이며 master 대상 open PR이다. 활동 상태 topic을 운영 감시에 쓴다면 hardware `on_error()` 직후 상태와 transient-local 구독 시 최신 snapshot을 확인한다.
- [ros2_control #3827](https://github.com/ros-controls/ros2_control/pull/3827)은 STRICT activation 실패 rollback 뒤 재시작된 chainable controller를 복구하는 master 대상 open PR이다. controller switching 실패 시 hardware interface claim과 chained/non-chained mode를 통합시험한다.
- [`ros2_controllers` #2776](https://github.com/ros-controls/ros2_controllers/pull/2776)은 inactive Admittance input 무시 및 activation 시 stale joint/wrench buffer 초기화를, [#2777](https://github.com/ros-controls/ros2_controllers/pull/2777)은 Range Sensor Broadcaster의 radiation type/FOV/variance/range limit metadata 검증을 제안하는 open PR이다. [#2782](https://github.com/ros-controls/ros2_controllers/pull/2782)는 action 종료 뒤 topic trajectory에 기본 constraint를 적용하도록 하는 open JTC PR이다. 미병합 변경은 현재 동작이나 배포 binary에 있다고 가정하지 말고 대상 distro에서 이슈 재현 후 backport/changelog를 확인한다.

### controller manager 메모리 안전성·realtime CPU·Cartesian trajectory 시점 (2026-12-07)

- [`ros2_control` #3879](https://github.com/ros-controls/ros2_control/pull/3879)은 failed controller load 뒤 statistics callback이 해제된 객체를 참조하는 use-after-free 경로를 수정하는 master 대상 open PR이다. 작성자는 회귀 시험과 ASan 비교를 보고했으며 전체 테스트 한 건은 재실행 결과와 구분해 해석해야 한다. controller manager 장애 복구에서는 failed load 뒤 반복 write/load/unload 경로를 검사한다.
- [`ros2_control` #3878](https://github.com/ros-controls/ros2_control/pull/3878)은 예약된 Linux realtime CPU core로 controller manager와 async thread를 배치하는 master 대상 open PR이다. 사용자 affinity가 예약 코어 밖이면 오류 또는 명시적 비실시간 코어 허용 경고를 제안한다. 조사일에 gated CI 및 일부 semi-binary CI 실패가 표시되었으므로 제안 상태와 CI를 추적하며, 실제 장비의 CPU affinity와 제어 loop jitter를 직접 측정한다.
- [`ros2_controllers` #2833](https://github.com/ros-controls/ros2_controllers/pull/2833)은 Cartesian trajectory의 미래 시작시각과 기존 trajectory의 handover를 처리하는 master 대상 open PR이다. [`#2834`](https://github.com/ros-controls/ros2_controllers/pull/2834)는 reference timeout에 traction 감속 제한을 적용하는 제안이지만 `steering-add-limiter` feature branch를 대상으로 한다. 두 PR은 target branch와 배포판 반영을 확인하기 전 production 기능으로 가정하지 않는다.

### 실패한 controller switch·trajectory tolerance·release 정정 (2026-12-14)

- [`ros2_control` #3904](https://github.com/ros-controls/ros2_control/pull/3904)은 controller switch가 deactivate 전에 실패할 때 async controller update trigger가 꺼진 채 남는 경로를 복구하려는 master 대상 open PR이다. hardware switch 거부, switch timeout, retry 이후 async update와 loaned interface 상태를 점검한다.
- [`ros2_control` #3906](https://github.com/ros-controls/ros2_control/pull/3906)은 `--unload-on-kill`을 쓰는 spawner가 configure 실패 controller도 unload하도록 하는 master 대상 open PR이다. 실패 후 controller inventory, 재시작, interface claim을 확인한다.
- [`ros2_controllers` #2849](https://github.com/ros-controls/ros2_controllers/pull/2849)은 position-only command와 velocity state 조합에서 JTC가 velocity tolerance를 건너뛰고 이동 중 action을 성공 처리할 수 있는 조건을 수정하는 open PR이다. merge 전에는 action result를 실제 velocity와 독립 비교한다. Range Sensor Broadcaster [#2855](https://github.com/ros-controls/ros2_controllers/pull/2855)는 configure 시 확정되는 parameter 6개를 read-only로 만들자는 open PR이며 parameter 변경에는 reload가 필요하다. 미병합 PR은 배포판 동작으로 가정하지 않는다.
- Nav2 [Lyrical 1.5.4](https://github.com/ros-navigation/navigation2/releases/tag/1.5.4)은 2026-12-12 공개됐다. 현재 목록상 Jazzy는 1.3.14, Humble은 1.1.20이다. 배포판별 binary/plugin 조합을 확인하고 version number를 다른 ROS distro에 교차 적용하지 않는다.
