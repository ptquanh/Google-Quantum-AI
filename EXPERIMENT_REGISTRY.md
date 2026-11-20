# Experiment Registry — Google Quantum AI QCC

Cập nhật: **20/11/2026**. Registry này là bản đồ nhanh của các nhánh và gate; mọi số liệu, hash, run_id và lịch sử chi tiết phải được ghi trong [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md). Chỉ [IMPROVEMENT_PLAN.md](IMPROVEMENT_PLAN.md) v5 là kế hoạch triển khai hiện hành.

## Evidence levels

- **E0:** hypothesis / public claim / user-reported score; chưa tái lập.
- **E1:** static screen, hashes hoặc cost model; chưa chứng minh tương đương.
- **E2:** exact equivalence / official family replay đúng artifact.
- **E3:** official verifier PASS trên bytes cuối, salts và cost receipt.
- **E4:** người dùng đã nộp và xác nhận public score.

## Active portfolio and experiments

| ID | Task / scope | Baseline or source | Status | Next gate |
|---|---|---|---|---|
| BEST-150K | Full 3-task portfolio | Team public **28.24094**; ZIP SHA256 63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215; 18 members | **E4 — best public** | Immutable fallback; only replace after E3 + user submission |
| A0 | Chemistry structural audit | 28.24094 chemistry, 16 members | **E2 — structural PASS** | No need to repeat structural audit unless hashes change |
| A0b | Chemistry full-family semantic replay | 15 ANGLE loaders, 1,220×75 recovered words, two salts | **E2 — replay PASS; axis-contract reporting still needs explicit regression assertion** | Assert R=8,B=143,C=44,N=76, then verify official resources T=14,706,Q=427 before cost/shape modeling |
| A0e / P0-L | ThemBones frontier lead | [Kaggle Gift from ThemBones 31.67924](https://www.kaggle.com/code/danishlynxthembones/gift-from-thembones-vqcc-31-67924); 31.67924 chỉ trong slug; snapshot leaderboard 19/11 xác nhận team 31.64282 | **E0 — TOP PRIORITY / source-pending**; exact version, source, ZIP, receipts, task costs chưa có | Pin version+source+outputs; diff task hashes; H_INV/H_DQI/H_CHEM official verifier; nếu không lấy được → BLOCKED và tiếp tục P1 |
| A0d | Evgeny Dvorkin Deep EDA & Analogies | User-reported public score **28.24396**; [Kaggle notebook](https://www.kaggle.com/code/evgendvorkin/google-quantum-ai-deep-eda-with-analogies) | **E0 — source-pending**; exact current version, scriptVersionId, source notebook, output ZIP and task receipts absent | Obtain exact-version .ipynb + ZIP/receipt; hash 18 members; classify per-task deltas; one-task verifier A/B |
| A0c | Maoxin 28.24377 portfolio donor | Invsqrt/DQI candidate hashes and upstream costs recorded in v4 plan | **E1 — donor evidence only**; no team official candidate receipt | Verify one task at a time on immutable 28.24094 baseline |
| P1-CHEM | Shape feasibility + banked-QROM screen | Corrected chemistry axis contract required | **PLANNED** | P0a PASS; quantized accuracy margin + legal width + ≥3% cost screen |
| P1-DQI | Convert-free quotient-phase screen | Current DQI SHA in v4 plan | **PLANNED** | Exact small-field tests + scalable n=12 cost model |
| P1-INV | Parity-divider / alternative arithmetic | Current invsqrt SHA in v4 plan | **PLANNED** | Exact full-domain arithmetic proof + ≥2% projected cost screen |
| P2 | Task-specific compiler pilots | Only branches that pass P1 GO | **BLOCKED BY GO GATES** | Exact KMB, cleanup/phase proof, official verifier |
| P3 | Verified portfolio assembly | At least one E3 candidate | **PLANNED** | 18-member manifest, default/secondary salts, ZIP SHA, GM |

## Non-negotiable rules

1. External public score does not change team best. Only E4 changes notebooks/best/.
2. Never adopt an external ZIP wholesale. Compare task-level hashes and isolate each task against BEST-150K; chemistry must be replaced as an entire NPZ+loaders group (donor ANGLE count may differ).
3. A local GM, projected score, static Toffoli count or public notebook title is not an official receipt.
4. Keep default salt empty and notebook-verification; DQI value and phase errors are separate. Add stress salts when testing robustness and record them.
5. Keep license, NOTICE and contributor attribution for every reused artifact.
6. After each notebook run, update this registry and EXPERIMENT_LOG.md in the same change.
