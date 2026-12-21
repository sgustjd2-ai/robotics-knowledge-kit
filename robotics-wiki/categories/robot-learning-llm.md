# 로봇 학습과 LLM

## 학습 축

- Hugging Face Hub에서 robotics 모델·데이터셋·Space·논문을 탐색한다.
- LeRobot으로 시연 수집, teleoperation, 데이터 정리, 정책 학습/평가, 로봇별 인터페이스를 살핀다.
- Imitation learning, RL, VLM/VLA, world model은 과제·데이터·하드웨어 요구사항과 평가 지표를 함께 기록한다.
- LLM은 자연어를 제한된 작업 스키마로 바꾸고, 검증된 Task Manager가 Nav2/MoveIt 등 기존 제어 계층을 호출하는 구조로 사용한다.

## 실무 확인

데이터셋/모델 카드, 라이선스, 하드웨어 요구사항, 논문/코드 연결, 재현 절차와 평가 조건을 확인한다. 모델 생성 출력을 로봇에 바로 전달하지 말고 schema validation, workspace/safety constraints, timeout, 승인 가능한 action set, 비상 정지 경로를 둔다.

## 기준 링크

- [6축 로봇팔 데이터셋 사전](../datasets/6dof-arm-dataset-dictionary.md): 실기 6축·시뮬레이션·전이·파지 데이터 분류 및 호환성 점검

- [LeRobot 문서](https://huggingface.co/docs/lerobot)
- [LeRobot GitHub](https://github.com/huggingface/lerobot)
- [Hugging Face LeRobot 조직·최근 활동](https://huggingface.co/lerobot)
- [Hugging Face robotics task 검색](https://huggingface.co/tasks/robotics)
- [Microduck + Isaac Lab 3.0 sim-to-real 예제](https://huggingface.co/blog/nvidia/microduck-isaac-lab-sim-to-real): 2026-10-21 공개된 소형 biped 보행 정책 학습→평가→ONNX export→실기 배포 사례. 사용 대상 기종/모델 형식과 license는 예제의 실제 코드·모델 카드에서 확인한다. 보행용 biped의 성공이 6축 팔이나 FAIRINO FR3 제어 호환성을 뜻하지 않는다.

## LeRobot v0.7.1 업데이트 (2026-12-10)

[v0.7.1 release](https://github.com/huggingface/lerobot/releases/tag/v0.7.1)은 Trackio 기본 활성화, custom code 명시적 신뢰 동의, EnvHub environment를 Hub Spaces에서 로드, `LEROBOT_SIM`을 `sim_settings()`로 대체하는 변경을 포함한다. Reachy2 hardware/teleoperator/camera 및 `lerobot[reachy2]` extra를 제거했으므로 Reachy2 시스템은 v0.7.0에 고정한다. 사내 로그가 Hub에 동기화되지 않도록 `--trackio.push_to_hub=false` 또는 `--trackio.enable=false`를 설정하고, custom policy/environment 코드는 검토 후 실행한다. 저장소 code license는 Apache-2.0이며 data/model license는 개별 카드에서 확인한다.

### 이전 주요 변경: LeRobot v0.7.0 (2026-11-05)

[upstream release](https://github.com/huggingface/lerobot/releases/tag/v0.7.0)은 데이터 스트리밍, 원격 추론과 학습/하드웨어 계층을 갱신했지만 v0.6.1에서 설치·학습·추론 API가 크게 바뀌었다. Linux 기본 PyTorch wheel이 CUDA 13이며 NVIDIA driver 580.65 이상을 요구하고, FSDP1→FSDP2/HSDP·W&B→Trackio 등 migration 항목이 있다. 코드는 Apache-2.0(저장소 LICENSE 확인); 각 모델·데이터셋은 개별 카드의 라이선스를 따로 확인한다. FR3 연동은 지원으로 간주하지 말고 해당 driver, 제어 인터페이스와 안전 경계를 별도로 검증한다.

### 최근 공개 데이터 예시: NVIDIA GRAIL

[GRAIL dataset card](https://huggingface.co/datasets/nvidia/PhysicalAI-Robotics-Locomanipulation-GRAIL)는 Unitree G1용 simulation locomotion/manipulation trajectory를 제공하며, 2026-11-10 `stair_p3`/`stair_p4` 계단 모션 추가를 기록한다. 카드 라이선스는 CC BY-NC 4.0이므로 비상업 연구 참고로만 다루고 상업 목적 사용에는 권하지 않는다. 6축 팔 실기 trajectory가 아니며 [6축 데이터셋 사전](../datasets/6dof-arm-dataset-dictionary.md)의 대체 항목이 아니다.

### 조작 robustness 데이터: RoboPRO (2026-11-30)

[RoboPRO](https://arxiv.org/abs/2611.26971)와 [Hugging Face dataset](https://huggingface.co/datasets/RoboPRO/RoboPRO_data)은 단일 Aloha-Agilex 양팔 장비에서 얻은 80 task, 15,999 teleoperation episode(약 3.73M frames, 50 Hz, 3 RGB cameras)와 시각/언어/물체 perturbation benchmark를 제공한다. Action/state는 팔당 7 DoF를 합친 14차원이며 LeRobot v2.1 형식, dataset license CC BY 4.0이다. 코드 MIT, 수정된 simulation runtime MIT, OpenPI submodule Apache-2.0이고 assets/CuRobo의 이용 조건은 별도다. cluttered scene robustness와 비표적 접촉 평가 후보로 검토한다. 단일 고정 실험실·short-horizon tabletop 자료라 navigation/contact-rich insertion을 평가하지 않으며, Franka/FR3 6축 action으로 직접 재생할 수 없다.

### 시뮬레이션 영상 기반 sim-to-real: RobotDLSS (2026-12-20)

[RobotDLSS](https://arxiv.org/abs/2612.14021)은 2026-12-08 제출, 12-10 v2 수정된 arXiv preprint다. 시뮬레이션 영상과 목표 장면/물체의 소수 실제 reference image로 pixel-aligned video를 생성하는 one-step diffusion renderer를 제안한다. 저자들은 H100에서 14.5 FPS, simulated-only policy training 후 실제 조작 전이 및 SIMPLER 평가 개선을 보고한다. 공개 [MolmoSpaces dataset card](https://huggingface.co/datasets/allenai/RobotDLSS-MolmoSpaces)는 simulator에서 생성된 Franka/Robotiq 작업 521,555 episode, 1.27 TB를 설명한다. 이는 DROID의 실제 기록이 아니며 카드 license는 ODC-BY다. 저자들은 실제 Franka FR3에서 30 paired trials 결과 19/30 대 14/30을 보고했으나 p=0.18로 통계적으로 유의한 차이가 아니라고 명시한다. 이는 저자 평가이지 독립 재현이 아니며, 렌더 사실성이 관절·접촉·충돌의 물리 정확성이나 safety validation을 대신하지 않는다. 프로젝트 code/model terms도 dataset과 따로 확인한다. 6축 실제 시연 dataset이 아니므로 핵심 6DoF 실기 사전에는 추가하지 않는다.

### 촉각 동작 조각과 coding agent 구성: Dataset as Policy (2026-12-14)

[DaP 논문](https://arxiv.org/abs/2612.14378)은 공개 SharpaDex demonstration을 접촉 전환점으로 나눠 snippet graph를 구성하고, coding agent가 필요한 snippet을 연결해 새 task program을 만드는 연구다. [프로젝트 평가](https://jingliangli.com/DaP/)는 Sharpa North 및 22-DoF hands에서 50 real-robot trials 중 80% 성공을 보고하며 같은 task들의 RAX coding agent 비교군은 18%, π0.5 fine-tuned VLA는 0%라고 보고한다. 표본이 작고 특정 embodiment·실험 조건에 한정된 저자 결과다. 내부 설계에서는 tactile/contact-conditioned skill library와 program-level task planner 간 interface를 참고하되, 생성 code/motion을 검증된 workspace/contact/force/velocity limit, collision checking, watchdog, 독립 E-stop 아래에서 실행한다. 이 방식은 6-axis FR3에서 검증되거나 실시간 servo controller를 대체하지 않는다.

[SharpaDex v1.0](https://huggingface.co/datasets/Sharpa-Robotics/SharpaDex-v1.0)은 2×7-DoF arms, 2×22-DoF dexterous hands와 fingertip tactile sensing을 갖는 실기 양팔 자료로, 28,993 episode/59 tasks/약 300시간을 LeRobot v3.0 및 v2.1로 제공한다(두 export는 같은 시연이므로 중복 집계하지 않음). 7.69 TB로 표시된 대용량이며 task/season별 directory 구조다. dataset license CC BY-NC 4.0으로 상업 사용은 금지된다. 촉각·양손 연구 참고 후보지만 FR3 6축 실기 action으로 직접 재생할 수 없다.

### Agentic Real-to-Sim 환경: RoboUniverse-10K (2026-11-30)

[arXiv preprint](https://arxiv.org/abs/2611.31002)와 [프로젝트 자료](https://lab.einsia.ai/robo-universe/)는 real video 기반 10,807 Isaac Sim 5.1 환경(Franka 4,132, AgileX dual-arm 6,675)과 500개 held-out 평가를 설명한다. [평가 코드](https://github.com/Einsia/RoboUniverse-10K)는 Apache-2.0이고 [모델 카드](https://huggingface.co/Einsia/RoboUniverse-35B-A3B)는 Apache-2.0을 표시하지만 base model terms를 확인한다. dataset card에는 license가 표시되지 않았고 NVIDIA Isaac Sim EULA도 적용되므로 회사 이용 전 데이터와 asset 권리를 확인한다. 저자 benchmark 숫자는 독립 검증 결과가 아니다. 이 프로젝트는 tool-using coding agent가 Python controller를 작성·실행하고 verifier가 시뮬레이션 결과를 확인하는 구조 연구에 참고한다. 직접 action 출력 제어나 FR3 실기 검증 자료는 아니다.

### Humanoid instruction-following 데이터: HuGEM (2026-12-07)

[HuGEM 논문](https://arxiv.org/abs/2612.05026)은 2026-12-03 제출된 preprint로, real-world humanoid manipulation 33,365 demonstrations, 4 task families 및 각 behavior의 goal-level/execution-level 지시 쌍을 소개한다. 연구 질문은 지시의 구체성 변경에 따른 전이와 hand choice/handover 같은 실행 세부의 준수 여부를 task success와 분리해 평가하는 것이다. arXiv 초록은 dataset 공개 예정이라고 하지만 조사일에 실제 download revision과 dataset license를 확인하지 못했다. 공개·사용권 확인 전에는 데이터 사전에 검증된 dataset으로 등록하지 않는다.

학습·평가 파이프라인에서는 task completion과 instruction constraint compliance를 별도 지표로 두는 아이디어에 참고한다. 프롬프트 조건에 hand choice, handover, 단계 순서 등 작업 실행 제약을 두고 결과를 독립 채점한다. 해당 결과는 저자 보고이며 FR3 또는 6축 단일 팔 호환성 근거가 아니다.
