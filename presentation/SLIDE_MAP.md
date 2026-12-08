# 슬라이드 번호 대응표 (63장판 → 43장판)

이 저장소의 덱(`presentation/Reinforcement_Learning_Project_Final.pptx`, 43장 = 본문 25 + 부록 18)은 원본 저장소 [plantsyoon/rl-audio-editing](https://github.com/plantsyoon/rl-audio-editing)의 63장판 덱을 핵심 인사이트 중심으로 줄인 판입니다. 수치·근거는 같고, 슬라이드를 옮기거나 뺐습니다.

- 43장판 슬라이드별 핵심 수치와 근거 파일은 [`SLIDE_EVIDENCE_MAP_43.md`](SLIDE_EVIDENCE_MAP_43.md)에 43장판 번호로 있습니다.
- `SLIDE_EVIDENCE_MAP.md`, `VERIFIED_NUMBERS.md`, `docs/REPRODUCTION.md`의 슬라이드 번호와 "부록 A?" 표기는 이전 덱 기준입니다. 아래 표로 43장판 번호를 찾습니다.
- "43장판에 없음"인 슬라이드는 원본 저장소의 63장판 덱에 그대로 있습니다.
- 43장판에서 새로 만든 슬라이드: 4장(핵심 결과 한눈에: 세 가지 발견). 63장판 26장(결과 해석 및 한계)과 27장(결론)은 43장판 24장(결론: 세 가지 발견과 한계)으로 합쳤습니다.

| 63장판 | 제목 (63장판) | 43장판 | 제목 (43장판) |
|---:|---|---:|---|
| 1 | Reinforcement Learning for Audio Editing Agents | 1 | Reinforcement Learning for Audio Editing Agents |
| 2 | 연구 배경 | 2 | 연구 배경 |
| 3 | 연구 목적 및 연구 질문 | 3 | 연구 목적 및 연구 질문 |
| 4 | 데이터셋 | 5 | 데이터셋 |
| 5 | 데이터 전처리 및 분할 | 6 | 데이터 전처리 및 분할 |
| 6 | 기존 Audio Editing Agent | 7 | 기존 Audio Editing Agent |
| 7 | Cascade Environment | 8 | Cascade Environment |
| 8 | Reinforcement Learning Workflow | 39 | A13 구현 흐름 (Workflow) |
| 9 | MDP Formulation | 9 | MDP Formulation |
| 10 | State Representation | 10 | State Representation |
| 11 | Action Space and Masking | 11 | Action Space and Masking |
| 12 | Reward Function | 12 | Reward Function |
| 13 | 강화학습 알고리즘 구성 | 13 | 강화학습 알고리즘 구성 |
| 14 | Double DQN | 14 | Double DQN |
| 15 | REINFORCE | 15 | REINFORCE |
| 16 | PPO | 16 | PPO |
| 17 | 실험 설정 및 비교군 | 17 | 실험 설정 및 비교군 |
| 18 | 학습 곡선 | 18 | 학습 곡선 |
| 19 | 실제 정책 학습 검증 | 19 | 실제 정책 학습 검증 |
| 20 | 알고리즘별 성능 비교 | 20 | 알고리즘별 성능 비교 |
| 21 | 비용–품질 관계 | 21 | 비용–품질 관계 |
| 22 | IF·CR·EMR 비교와 보상 변형 | 34 | A8 IF·CR·EMR 비교와 보상 변형 |
| 23 | 잘못된 사전 정지 | 22 | 잘못된 사전 정지 |
| 24 | RQ4: 결정을 여러 단계로 늘리면 나아지는가 | 23 | RQ4: 결정을 여러 단계로 늘리면 나아지는가 |
| 25 | 추가 검증: 실제 순차 편집과 통제 환경 | 37 | A11 실제 순차 편집과 통제 환경 |
| 26 | 결과 해석 및 한계 | 24 | 결론: 세 가지 발견과 한계 |
| 27 | 결론 및 향후 연구 | 24 | 결론: 세 가지 발견과 한계 |
| 28 | References | 25 | References |
| 29 | Appendix | 26 | Appendix |
| 30 | A1 데이터 통계 | — | 43장판에 없음 (원본 덱) |
| 31 | A2 전체 상태 표현 | 27 | A1 전체 상태 표현 |
| 32 | A3 DQN·DDQN 세부 | 28 | A2 DQN·DDQN 세부 |
| 33 | A4 REINFORCE 기울기 유도 | 29 | A3 REINFORCE 기울기 유도 |
| 34 | A5 RLOO 기준선 | 30 | A4 RLOO 기준선 |
| 35 | A6 PPO·GAE | 31 | A5 PPO·GAE |
| 36 | A7 문맥 밴딧 (LinUCB, LinTS) | — | 43장판에 없음 (원본 덱) |
| 37 | A8 오프라인 RL·CQL | — | 43장판에 없음 (원본 덱) |
| 38 | A8 오프라인 RL: DQN과 CQL | — | 43장판에 없음 (원본 덱) |
| 39 | A9 전체 하이퍼파라미터 | — | 43장판에 없음 (원본 덱) |
| 40 | A9 하이퍼파라미터 비교 (전체 격자) | 32 | A6 하이퍼파라미터 비교 (전체 격자) |
| 41 | A10 전체 실험 결과 (μ = 0.5μ*) | 33 | A7 전체 실험 결과 (μ = 0.5μ*) |
| 42 | A11 보상 가중·EM·CMDP (IF–CR) | — | 43장판에 없음 (원본 덱) |
| 43 | A11 보상 가중·EM·CMDP 전체 표 | — | 43장판에 없음 (원본 덱) |
| 44 | A12 상태 표현 비교 | 35 | A9 상태 표현 비교 |
| 45 | A12 상태 Ablation 전체 (1/2) | — | 43장판에 없음 (원본 덱) |
| 46 | A12 상태 Ablation 전체 (2/2) | — | 43장판에 없음 (원본 덱) |
| 47 | A13 데이터 크기와 개선 가능성의 상한 | — | 43장판에 없음 (원본 덱) |
| 48 | A13 평가·실행의 변동성 | — | 43장판에 없음 (원본 덱) |
| 49 | A14 비용 모형 검증 | 36 | A10 비용 모형 검증 |
| 50 | A15 실제 순차 편집 환경 (SeqEditEnv) | — | 43장판에 없음 (원본 덱) |
| 51 | A15 분기 데이터 수집 | — | 43장판에 없음 (원본 덱) |
| 52 | A15 순차 환경 평가 (사전 등록 게이트) | — | 43장판에 없음 (원본 덱) |
| 53 | A15 기존 로그의 궤적 감사 | — | 43장판에 없음 (원본 덱) |
| 54 | A15 순차 환경: A·B·C 분해와 변동성 | — | 43장판에 없음 (원본 덱) |
| 55 | A15 순차 환경: 고정 정책·행동 효과·경로 비용 | — | 43장판에 없음 (원본 덱) |
| 56 | A16 통계 방법과 비교의 성격 | 38 | A12 통계 방법과 비교의 성격 |
| 57 | A17 도구 단위 행동 조사 (종료) | — | 43장판에 없음 (원본 덱) |
| 58 | A17 통제 환경 실험: Active Editing | — | 43장판에 없음 (원본 덱) |
| 59 | A17 Active Editing 세부: 모방학습·Ablation·사전 등록 변경 | — | 43장판에 없음 (원본 덱) |
| 60 | A18 강의 예제 ↔ 구현 대응 | 40 | A13 강의 예제 ↔ 구현 대응 |
| 61 | A18 재현성·실행 환경 | 41 | A13 재현성·실행 환경 |
| 62 | A19 약어 목록 | 42 | A14 약어 목록 |
| 63 | A20 RL-test 300 1회 평가 | 43 | A15 RL-test 300 1회 평가 |
