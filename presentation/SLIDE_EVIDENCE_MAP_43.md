# SLIDE_EVIDENCE_MAP_43 — 43장판 슬라이드별 핵심 수치와 근거

- 대상: `presentation/Reinforcement_Learning_Project_Final.pptx`(43장). **슬라이드 번호는 이 덱 그대로**입니다.
- 근거 열은 각 슬라이드 발표자 노트의 "근거:" 줄을 그대로 옮긴 것입니다(경로는 저장소 루트 또는 `aecrl/` 기준). "서버 …"로 표시한 경로는 읽기 전용으로 뽑은 사본이 `presentation/figure_data/`에 있습니다.
- 수치 조건: 별도 표시가 없으면 RL-dev 바깥 5-fold OOF n = 1,347, seed 5개, B = 3, μ = 0.5μ\*, 공식 다수결 ×100. RL-test 300은 43장(A15)에만 있습니다.
- 수치별 상세 검증 상태(raw / doc-CI 등)는 `VERIFIED_NUMBERS.md`, 주장별 상세 대응은 `SLIDE_EVIDENCE_MAP.md`에 있습니다(둘 다 이전 덱 번호; 번호 대응은 `SLIDE_MAP.md`).

| 장 | 제목 | 핵심 수치 | 근거 |
|---:|---|---|---|
| 1 | Reinforcement Learning for Audio Editing Agents | — | — |
| 2 | 연구 배경 | E15 IF 41.64 · CR 83.63; identity IF 26.35 · CR 93.83 | aecrl/runs/baselines/oof_baselines.json (B3_mu0.50: E15, identity) |
| 3 | 연구 목적 및 연구 질문 | — | — |
| 4 | 핵심 결과 한눈에: 세 가지 발견 | 세 가지 발견 요약: Jμ − E15 +1.33(OOF) / +2.26(test); 비용 −48%, 사전 정지 41% 중 47.2% 오판; 두 번째 CALL B=3 0.1–0.3% | phase2/sequential/results/c1_main.md, c2_horizon.md; phase2/reward/results/a4_identity.json; aecrl/runs/final/FINAL_TEST.md |
| 5 | 데이터셋 | eval 1,686 clip, 실행 설정 8개 + 원본, judge 3회 채점 | aecrl/data/table.npz(texts, meta_*), splits.json; 지시문 예는 table 행 1(id 69e897fbf1844435bec75ece) |
| 6 | 데이터 전처리 및 분할 | 겹침 39 제외 → RL-dev 1,347 / RL-test 300; wav 공유 그룹 137(370 clip); 5 outer fold, inner 80/20; 비용 단가·μ*는 RL-dev 전체 적합 | aecrl/data/splits.json, splits_report.md; rl/evaluate.py L75–82(build_fold, fit_split="outer_train"); aecrl/algos/reinforce/run_job.py L77 |
| 7 | 기존 Audio Editing Agent | E15 · E12 · E13† 추정 비용 0.250 / 0.336 / 0.298분 | aecrl/runs/baselines/oof_baselines.json(B3_mu0.00: E12 60.48, E13† 60.65; E15, identity); data/mu_star.json(mean_min_dev) |
| 8 | Cascade Environment | 세 arm은 원본에서 각각 실행된 기록(서로 이어 편집하지 않음) | aecrl/rl/env.py L59–75(tab.phi[i, col], C[i, col] 조회) |
| 9 | MDP Formulation | B=3, 최대 4단계, γ=1; B=1은 문맥 밴딧 | rl/env.py docstring·step, rl/evaluate.py L36–37, MATH_AND_IMPLEMENTATION.md §1 |
| 10 | State Representation | 관측 149차원 = 54 + 3 + 30×3 + 2 | rl/featurize.py L13–24, L28–71; table_meta.json |
| 11 | Action Space and Masking | 행동 7개(CALL 3 · SUBMIT 3 · 원본 1), 마스크 | rl/env.py L4–7, L51–57; rl/nets.py L8, L24–37; ddqn.py L53–71; ppo.py L149; x6lib.py L177 |
| 12 | Reward Function | J = ½IF + ½CR(clip 분해); μ* = 0.10186/분, 주 설정 μ = 0.5μ* | rl/data.py L58–73; build/unit_costs.py L31–49; data/mu_star.json; rl/evaluate.py L64–65 |
| 13 | 강화학습 알고리즘 구성 | DDQN · REINFORCE · PPO · LinUCB/LinTS · offline DQN/CQL · BC · 비RL | aecrl/algos/{ddqn,reinforce,ppo,linucb_lints,X6_offline}, rl/dp_plugin.py, HYPERPARAMS.md |
| 14 | Double DQN | — | algos/ddqn/ddqn.py L35, L47–85; train.py L98–140; rl/buffers.py |
| 15 | REINFORCE | — | reinforce.py L82–149; run_job.py L57, L112–124; sel.json |
| 16 | PPO | — | ppo.py L32–45, L114–171; buffers.py L56–68; nets.py L48–52; train_job.py L87–107 |
| 17 | 실험 설정 및 비교군 | 5-fold × seed 5, B=3; fold별 inner_val HP 선택 | HYPERPARAMS.md; figure_data/hp_grid.json ← aecrl/algos/ppo/results_summary.json(per_setting.P1.hp), aecrl/algos/ddqn/results.json(hp_table), aecrl/algos/reinforce/RESULT_TABLES.md |
| 18 | 학습 곡선 | 검증 점수 정체 → best checkpoint | figure_data/fig05_curves.json(평균), figure_data/curves_raw.json(run별 곡선 → ±1 sd) ← 서버 runs/*/curves.json.gz 읽기 전용 추출; aecrl/algos/ppo/results_summary.json(diag_200k) |
| 19 | 실제 정책 학습 검증 | REINFORCE 학습 전 대비 +3.68 [+3.06, +4.31], 셔플 대비 +2.09 [+1.58, +2.61]; PPO +3.06 / +1.73; DDQN 셔플 대비 +1.04 [0.58, 1.50](seed Welch) | figure_data/server_copies/reinforce_results/main.json(init_greedy), aecrl/algos/reinforce/RESULT_TABLES.md, aecrl/algos/ppo/results_summary.json(comp, shuffle), aecrl/algos/ddqn/results.json |
| 20 | 알고리즘별 성능 비교 | Jμ: REINFORCE 62.69, PPO 62.29, E15 61.36; REINFORCE − E15 +1.33 [0.70, 1.99] Holm .0014; − rule +0.88, − prestop +0.95, − DP +1.13; P1·P2 미통과 | figure_data/fig04_algorithms.json; aecrl/runs/baselines/oof_baselines.json, oof_baselines_B1.json(B1_mu0.50 dp_plugin: J 63.50, Jμ 62.61, 비용 0.176); phase2/sequential/results/c1_main.md; aecrl/algos/ppo/results_summary.json(summary.P1/P2); phase2/sequential/results/a5_cost.json |
| 21 | 비용–품질 관계 | 비용 0.250 → 0.130(−48%, PPO −58%); 품질 J 63.36 vs 62.64(검정하지 않음); 실측+고정비 +0.41 [−0.22, 1.08] | figure_data/fig08_pareto.json; aecrl/runs/baselines/oof_baselines_B1.json; aecrl/algos/reinforce/RESULT_TABLES.md(B = 1 표); aecrl/algos/reinforce/RESULT_TABLES.md(Pareto 표); data/mu_star.json; phase2/sequential/results/a5_cost.json |
| 22 | 잘못된 사전 정지 | 사전 정지 41.0%, 그중 오판 47.2%(전체의 19.4%) | phase2/reward/results/a4_identity.json(rates, attrib), phase2/reward/a4_identity.py; 사례: figure_data/prestop_example.json ← presentation/scripts/extract_prestop_example.py, 서버 reinforce runs/sel/*/f0_s0/result.json(test_best) 읽기 전용 사본, aecrl/data/table.npz 행 1(id 69e897fbf1844435bec75ece) |
| 23 | RQ4: 결정을 여러 단계로 늘리면 나아지는가 | 두 번째 CALL B=3 0.1–0.3%(REINFORCE B=2 0.0%); 관측 유지 − 차단 +0.01 [−0.15, +0.18]; B3 − B1 +0.15 [−0.05, +0.35]; − MLP REINFORCE +0.39 [+0.10, +0.69] / PPO −0.01; DP B3 − B1 −1.04 | phase2/sequential/results/c2_horizon.json, c1_main.json, c3_diversity.json; figure_data/fig15_budget.json |
| 24 | 결론: 세 가지 발견과 한계 | 4·19–23장과 같은 수치; test +2.26 [+0.68, +3.98] Holm .009 | 슬라이드 18–23과 부록 A8·A10·A11·A15의 근거 파일; phase2/sequential/results/c1_main.md; aecrl/runs/final/FINAL_TEST.md |
| 25 | References | — | — |
| 26 | Appendix | — | — |
| 27 | A1 전체 상태 표현 | 상태 구성 세부(54+3+90+2), 누설 열 assert | rl/featurize.py L13–24, L28–71; aecrl/data/table_meta.json |
| 28 | A2 DQN·DDQN 세부 | DDQN Jμ 60.57, E15 대비 −0.79 | aecrl/algos/ddqn/results.json, tables.md; INTEGRATED_RESULTS.md §3, §5; algos/ddqn/train.py L98–101 |
| 29 | A3 REINFORCE 기울기 유도 | — | aecrl/algos/reinforce/reinforce.py L108–149 |
| 30 | A4 RLOO 기준선 | — | aecrl/algos/reinforce/reinforce.py docstring L15–17, L129–133 |
| 31 | A5 PPO·GAE | — | aecrl/algos/ppo/ppo.py L32–45, L114–171; rl/buffers.py L56–68; INTEGRATED_RESULTS.md §5 |
| 32 | A6 하이퍼파라미터 비교 (전체 격자) | HP 격자 전체(REINFORCE lr×M, PPO ε×c2, DDQN) | figure_data/hp_grid.json ← aecrl/algos/ppo/results_summary.json(per_setting.P1.hp), aecrl/algos/ddqn/results.json(hp_table), aecrl/algos/reinforce/RESULT_TABLES.md |
| 33 | A7 전체 실험 결과 (μ = 0.5μ*) | 전체 정책 표 + 밴딧 LinUCB 62.08 · LinTS 62.40 · full-info 62.69 vs E15 62.64(μ=0, J) | figure_data/fig04_algorithms.json; phase2/sequential/results/c1_main.md; aecrl/runs/baselines/oof_baselines.json; aecrl/algos/X6_offline/summary.json(오프라인 행, 문서 값) |
| 34 | A8 IF·CR·EMR 비교와 보상 변형 | IF·CR·EMR 비교, 보상 변형(IF 가중·EM·CMDP) | figure_data/fig09_if_cr_emr.json; phase2/reward/results/{A1_own,A2_own,A3}.json; phase2/reward/REWARD_EXPERIMENTS.md |
| 35 | A9 상태 표현 비교 | 상태 표현 비교·Ablation | phase2/state/results/state_summary.json, prestop_state.json; phase2/state/STATE_EXPERIMENTS.md |
| 36 | A10 비용 모형 검증 | NNLS R² 0.40, 실측 wall 대비 0.28; 고정비 절편 13.56초 | data/mu_star.json(NNLS, n_fit 3,815/4,016); phase2/sequential/results/a5_cost.json(r2_all, Kendall τ, OLS 절편 13.56 s); build/unit_costs.py L31–49 |
| 37 | A11 실제 순차 편집과 통제 환경 | SeqEditEnv G1–G5 미달(G1 +2.23, Holm .09); Active Editing Case A(RL − 최강 비RL +0.49 [−0.10, +1.09]) | phase2/seqenv/GATE_FINAL_RESULTS.md, PREREG_GATES.md; phase3/active/results/FINAL_ANALYSIS.json |
| 38 | A12 통계 방법과 비교의 성격 | 층화 paired bootstrap 10,000회, Holm, 탐색적/사전 지정 구분 | INTEGRATED_RESULTS.md §7; MDP_FORMULATION.md §6–7; aecrl/algos/ppo/results_summary.json(summary.P1/P2); phase2/sequential/results/c1_main.md; PREREG_GATES.md; rl/stats.py |
| 39 | A13 구현 흐름 (Workflow) | — | aecrl/rl/{data,featurize,env,nets,buffers,evaluate,stats}.py, presentation/MATH_AND_IMPLEMENTATION.md |
| 40 | A13 강의 예제 ↔ 구현 대응 | — | MATH_AND_IMPLEMENTATION.md |
| 41 | A13 재현성·실행 환경 | — | HYPERPARAMS.md §9; aecrl/FREEZE.json; aecrl/test_once.json; aecrl/README.md; docs/HANDOUT_CHECKLIST.md; algos/*/RESULT.md; REWARD_EXPERIMENTS.md |
| 42 | A14 약어 목록 | — | REFERENCES_VERIFIED.md; MATH_AND_IMPLEMENTATION.md |
| 43 | A15 RL-test 300 1회 평가 | test 300: REINFORCE − E15 +2.26 [+0.68, +3.98] Holm .009, − rule +1.86; 분류기·DP 대비와 P1·P2 미확인 | aecrl/FREEZE.json; aecrl/runs/final/FINAL_TEST.md, test_results.json, selection.json; aecrl/test_once.json; aecrl/scripts/final_train.py, final_test.py |
