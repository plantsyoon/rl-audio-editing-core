# HANDOUT_CHECKLIST — 과제 안내문 대조표

- 대조 기준: 수업에서 배포한 프로젝트 안내문 PDF(저장소에는 넣지 않음) p.3(팀 구성), p.5(제출 방법), p.6(보고서 내용), p.7(평가 기준), p.8(주의사항).
- 대상 덱: `presentation/Reinforcement_Learning_Project_Final.pptx`(43장 = 본문 25 + 부록 18)와 같은 내용의 PDF. 63장판 덱(원본 저장소 [plantsyoon/rl-audio-editing](https://github.com/plantsyoon/rl-audio-editing))을 핵심 인사이트 중심으로 줄인 판이며, 슬라이드 대응은 `presentation/SLIDE_MAP.md`에 있습니다.
- 점검일: 2026-12-08. 슬라이드 번호 = 43장판 번호. 경로 = 저장소 루트 기준.
- 상태: 완료 / 부분 / 미완료.

## 1. 보고서 내용 (안내문 p.6)

| 요구 항목 | 상태 | 슬라이드 | 근거 (코드 · 결과 파일) |
|---|---|---|---|
| 프로젝트 주제·목표 | 완료 | 1, 2, 3 (RQ1–4 → 슬라이드 대응), 4 (세 가지 발견 요약), 24 | `README.md` 첫 부분, `docs/REPRODUCTION.md` §1 |
| 환경·데이터셋 설명 | 완료 | 5, 7, 8, 37(A11 순차 편집·통제 환경) | `aecrl/rl/env.py`, `aecrl/build/build_table.py`, `phase2/seqenv/seqenv.py`, `phase3/active/scripts/active_env.py` · `aecrl/data/build_report.md` |
| 데이터 전처리 | 완료 | 6 (분할·그룹·fold별 적합, nested CV 아님, 비용 상수 적합 범위 명시), 10, 27(A1), 36(A10 비용 모형) | `aecrl/build/make_splits.py`, `aecrl/rl/featurize.py`, `aecrl/build/unit_costs.py` · `aecrl/data/splits.json`, `splits_report.md`, `mu_star.json` |
| State·Action·Reward 설계 | 완료 | 9, 10, 11, 12, 27(A1) | `aecrl/rl/env.py`(관측·마스크·보상), `MDP_FORMULATION.md` |
| 알고리즘·하이퍼파라미터 | 완료 | 13, 14, 15, 16, 17, 28–31(A2–A5), 32(A6 격자), 40(A13 강의 예제 대응) | `aecrl/algos/ddqn/ddqn.py`, `aecrl/algos/reinforce/reinforce.py`, `aecrl/algos/ppo/ppo.py`, `aecrl/algos/linucb_lints/linbandit.py`, `aecrl/algos/X6_offline/x6lib.py`, `aecrl/rl/dp_plugin.py` · `presentation/HYPERPARAMS.md`, `aecrl/algos/reinforce/sel.json` |
| 실험 셋업 (실험 환경) | 완료 | 6, 17, 39(A13 구현 흐름), 41(A13 CPU·버전·seed 규칙) | `aecrl/rl/evaluate.py`, `README.md` §1, `docs/REPRODUCTION.md` §5, §7.1 |
| 평가 지표 | 완료 | 2, 12 (IF·CR·EM, J, Jμ, μ*), 38(A12 통계 방법) | `aecrl/rl/evaluate.py`, `aecrl/rl/stats.py` |
| 결과 시각화 (그래프·테이블) | 완료 | 17–23, 33(A7 전체 표), 34(A8), 35(A9), 36(A10), 43(A15) | `presentation/figures/`, `presentation/figure_data/*.json`, `presentation/scripts/generate_figures.py` |
| 여러 알고리즘 비교 | 완료 | 13, 20, 21, 33(A7: DDQN·REINFORCE·PPO·CQL·BC·비RL 전체, 아래 상자에 LinUCB/LinTS 밴딧) | `aecrl/algos/*/results*.json`, `summary.json`, `aecrl/runs/baselines/oof_baselines.json`, `phase2/sequential/results/c1_main.md` |
| hyperparameter별 결과 비교 | 완료 | 17, 32(A6 전체 격자), 34(A8 보상 변형), 35(A9 상태 표현) | `presentation/figure_data/hp_grid.json`, `aecrl/algos/reinforce/RESULT_TABLES.md`, `aecrl/algos/ddqn/tables.md`, `phase2/reward/results/A1_own.json`, `phase2/state/results/state_summary.json` |
| seed 변경 실험·신뢰구간 | 완료 | 17(5 seeds), 18(±1 sd, 25 run), 19, 20, 33(seed t-CI + paired bootstrap 95%), 43(test, seed 5개 평균) | `aecrl/rl/stats.py` · `presentation/figure_data/server_copies/reinforce_results/main.json`, `aecrl/algos/ppo/results_summary.json`, `aecrl/runs/final/test_results.json` |
| 토의: 결과에 대한 생각 | 완료 | 4, 22 (사전 정지 오판), 23 (순차성), 24 (세 가지 발견) | `docs/background/COURSE_PROJECT_FINAL_RESULTS.md` §4.2 |
| 토의: 보완·개선 사항 | 완료 | 24 (한계와 향후 연구, 노트에 한계 전체), 38(A12 한계) | `README.md` "한계", `docs/REPRODUCTION.md` §11 |

## 2. 제출 방법 (안내문 p.5, p.3)

| 요구 항목 | 상태 | 근거 / 남은 일 |
|---|---|---|
| 팀원 1명의 GitHub에 코드 게시 | 완료 | `https://github.com/plantsyoon/rl-audio-editing-core` (public, 2026-12-08). 전체 실험 기록 원본은 `https://github.com/plantsyoon/rl-audio-editing`. |
| README에 설치·실행 방법 | 완료 | `README.md` §1(설치·데이터·명령·예상 출력, 2026-12-07 새 가상환경에서 실행 확인), 알고리즘별 명령은 `docs/REPRODUCTION.md` §6. 학습용 표 `aecrl/data/table.npz`가 저장소에 있어 테스트·학습·재평가를 저장소만으로 실행할 수 있다. |
| 학습 모델 다운로드 링크 (README) | 완료 | 이 저장소 Release v1.0(https://github.com/plantsyoon/rl-audio-editing-core/releases/tag/v1.0, 원본 저장소와 같은 파일): `model_bundle.tar.gz`(OOF checkpoint 285개, 55,949,870 B), `final_test_models.tar.gz`(RL-test 최종 모델 20개, 1,752,491 B). sha256은 README §4. |
| 보고서 PPT를 GitHub에서 볼 수 있게 | 완료 | pptx·pdf가 `presentation/`에 있고 README 첫 표에 링크. |
| Cyber Campus 제출 | 미완료 | 사용자가 직접 제출(기한 2026-12-09). |
| 첫 슬라이드에 학번·이름·GitHub 링크 | 완료 | 슬라이드 1: 이름 윤경주, 학번 320260094, GitHub URL(`rl-audio-editing-core`), 제출일 2026-12-09. `README.md` 3행에도 같은 정보. |
| 다인 팀 기여도 기재 | 해당 없음 | 1인 프로젝트(`README.md` 3행). |
| AI 코딩 사용·검증 (p.8) | 완료 | `docs/REPRODUCTION.md` 끝부분, `presentation/MATH_AND_IMPLEMENTATION.md`(수식–코드 줄 단위 대조), 덱 40(A13), `docs/CODE_PROVENANCE.md`. |

## 3. 평가 기준 (안내문 p.7)

| 항목 (배점) | 상태 | 코드 | 결과 파일 | 슬라이드 |
|---|---|---|---|---|
| 문제 정의·환경 구현 (25) | 완료 | `aecrl/rl/env.py`, `featurize.py`, `data.py`, `aecrl/build/*.py`, `aecrl/tests/test_env.py` | `aecrl/data/splits.json`, `mu_star.json`, `build_report.md` | 2–12, 27, 36–37 |
| 알고리즘 구현·실험 설계 (30) | 완료 | `aecrl/algos/{ddqn,reinforce,ppo,linucb_lints,X6_offline}/`, `aecrl/rl/{dp_plugin,stats,evaluate,buffers,nets}.py`, `phase2/sequential/direct.py` | `presentation/HYPERPARAMS.md`, `presentation/figure_data/hp_grid.json`, `aecrl/FREEZE.json` | 13–17, 28–32, 38, 40–41 |
| 결과 분석·해석 (30) | 완료 | `aecrl/algos/*/aggregate.py`·`analyze.py`, `phase2/*/`, `phase3/active/scripts/analyze_final.py` | `aecrl/algos/reinforce/RESULT_TABLES.md`, `aecrl/algos/ppo/results_summary.json`, `aecrl/algos/ddqn/results.json`, `phase2/sequential/results/*.json`, `phase2/seqenv/results_gates_final.json`, `phase3/active/results/FINAL_ANALYSIS.json`, `aecrl/runs/final/FINAL_TEST.md`, `presentation/SLIDE_EVIDENCE_MAP_43.md`(43장판 번호), `presentation/VERIFIED_NUMBERS.md` | 4, 18–24, 33–37, 43 |
| 보고서·코드 완성도, README (15) | 부분 | `README.md`, `requirements.txt`, `.gitignore`, `docs/` | `presentation/Reinforcement_Learning_Project_Final.pptx`/`.pdf` | 1, 4, 24, 25(참고문헌), 41 |

평가 항목 4의 남은 일: Cyber Campus 제출(본인).

## 4. 평가 표본 구분 (혼동 금지)

| 환경 | 표본 | 지표·비용 | 덱 |
|---|---|---|---|
| CascadeEnv | RL-dev 바깥 5-fold OOF, n = 1,347, seed 5 | J, Jμ (×100, 공식 다수결); 비용 = NNLS 추정 도구 시간 | 2–23, 27–36, 38 |
| SeqEditEnv | RL-dev 120 clip 파일럿 (2단계 60) | V, U (J점); 비용 = 실측 라우터 시간 × 같은 μ | 37(A11) |
| Active Editing | 통제 환경 test 240 (과목 RL-test 300과 별개) | 정답 대비 dB (IF·CR·EMR 아님) | 37(A11) |
| RL-test 300 | FREEZE.json 커밋 후 2026-12-07 1회 평가, n = 300 | J, Jμ (CascadeEnv와 같음), `aecrl/runs/final/FINAL_TEST.md` | 4, 6, 20, 24, 43(A15) |
