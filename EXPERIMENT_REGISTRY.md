# Experiment Registry — Google Quantum AI QCC

Cập nhật: **20/11/2026**. Registry này là bản đồ nhanh của các nhánh và gate; mọi số liệu, hash, run_id và lịch sử chi tiết phải được ghi trong [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md). Chỉ [IMPROVEMENT_PLAN.md](IMPROVEMENT_PLAN.md) v6 là kế hoạch triển khai hiện hành.

## Evidence levels

- **E0:** hypothesis / public claim / user-reported score; chưa tái lập.
- **E1:** static screen, hashes hoặc cost model; chưa chứng minh tương đương.
- **E2:** exact equivalence / official family replay đúng artifact.
- **E3:** official verifier PASS trên bytes cuối, salts và cost receipt.
- **E4:** người dùng đã nộp và xác nhận public score.

## Active portfolio and experiments

| ID | Task / scope | Baseline or source | Status | Next gate |
|---|---|---|---|---|
| BEST-3167924 | Full portfolio — **copied ThemBones notebook** | [Source](https://www.kaggle.com/code/danishlynxthembones/gift-from-thembones-vqcc-31-67924), **31.67924** Public LB confirmed; user-uploaded notebook SHA256 52c90d69f47750ca397a70ae2244444034b75af7068a856583b1747e3fa81703 | **E4 — CURRENT BEST; notebook audited, raw KMB/NPZ/ZIP not archived** | **KHÔNG rerun original**; archive uploaded notebook, obtain source artifacts; target **32+** |
| HIST-150K | Full 3-task portfolio | Public **28.24094**; ZIP SHA256 63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215; 18 members | **E4 — historical reproducible fallback**, không phải current best | Giữ notebook và receipts để truy vết; không dùng làm baseline GO/NO-GO mới |
| A0 | Chemistry structural audit | 28.24094 chemistry, 16 members | **E2 — structural PASS** | No need to repeat structural audit unless hashes change |
| A0b | Chemistry full-family semantic replay | 15 ANGLE loaders, 1,220×75 recovered words, two salts | **E2 — replay PASS; axis-contract reporting still needs explicit regression assertion** | Assert R=8,B=143,C=44,N=76, then verify official resources T=14,706,Q=427 before cost/shape modeling |
| A0e / P0-L | ThemBones donor verification (v5 historical) | Public score **31.67924 được người dùng xác nhận từ bản copy đã nộp** | **E4 score achieved; source/ZIP/receipts not archived**; v5 reverify plan superseded | Không rerun. Chuyển sang P0-source-intake và P1-static-analysis của v6 |
| A0d | Evgeny Dvorkin Deep EDA & Analogies | User-reported public score **28.24396**; [Kaggle notebook](https://www.kaggle.com/code/evgendvorkin/google-quantum-ai-deep-eda-with-analogies) | **E0 — source-pending**; exact current version, scriptVersionId, source notebook, output ZIP and task receipts absent | Obtain exact-version .ipynb + ZIP/receipt; hash 18 members; classify per-task deltas; one-task verifier A/B |
| A0c | Maoxin 28.24377 portfolio donor | Invsqrt/DQI candidate hashes and upstream costs recorded in v4 plan | **E1 — donor evidence only**; no team official candidate receipt | Verify one task at a time on immutable 28.24094 baseline |
| P1-3167924 | Static source/cost audit + targeted optimization | **User-uploaded notebook inspected**, SHA256 52c90d69f47750ca397a70ae2244444034b75af7068a856583b1747e3fa81703; [audit](THEMBONES_3167924_AUDIT.md) | **E1 — notebook source/receipts audited; raw KMB/NPZ/generators pending** | Archive notebook; obtain milestone set + generators; exact INV/CHEM screen; candidate-only verifier; **target ≥32.00** |
| P1-CHEM | Shape feasibility + banked-QROM screen (old HIST-150K) | Corrected historical chemistry axis contract required | **DEFERRED** | Chỉ chạy khi tìm thấy cơ hội áp dụng vào 31.67924 hoặc cần nghiên cứu lịch sử |
| P1-DQI | Convert-free quotient-phase screen (old HIST-150K) | DQI SHA trong plan v5 là của 28.24094, không chắc trùng 31.67924 | **DEFERRED** | Chỉ áp dụng sau khi đọc DQI của 31.67924 |
| P1-INV | Parity-divider / alternative arithmetic (old HIST-150K) | Invsqrt SHA trong plan v5 là của 28.24094 | **DEFERRED** | Chỉ áp dụng sau khi đọc invsqrt của 31.67924 |
| P2 | Task-specific compiler pilots | Only branches that pass 31.67924 source/cost screen | **BLOCKED BY SOURCE + GO GATES** | Verify **new candidate only**, exact KMB/cleanup/phase proof |
| P3 | Verified portfolio assembly | 31.67924 original + ≥1 new E3 candidate | **PLANNED** | Official verifier on new portfolio, manifest and SHA, user-submitted score >31.67924 |

## Non-negotiable rules

1. **31.67924 là current best E4 do người dùng đã nộp và xác nhận**; 28.24094 là historical fallback. Không tạo `31.67924.ipynb` giả khi chưa có exact source. Chỉ E4 mới thay best score.
2. Current best **đã sử dụng nguyên notebook ThemBones** theo lời người dùng. Phải giữ attribution và xem Competition Rules; với **candidate mới** so với BEST-3167924 theo từng task, chemistry phải thay nguyên NPZ+loaders (số ANGLE có thể khác).
3. **Không rerun bản 31.67924 chỉ để xác nhận score**. Public E4 không tự chứng minh đã có E3 local receipts. Local GM/projected score/static Toffoli count/title không thay E4.
4. Keep default salt empty and notebook-verification; DQI value and phase errors are separate. Add stress salts when testing robustness and record them.
5. Keep license, NOTICE and contributor attribution for every reused artifact.
6. After each notebook run, update this registry and EXPERIMENT_LOG.md in the same change.
