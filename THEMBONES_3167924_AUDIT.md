# ThemBones 31.67924 — Static forensic audit (user-submitted notebook)

**Date:** 2026-11-20. **Input file:** `gift-from-thembones-vqcc-31-67924.ipynb` (user upload). **Notebook SHA256:** `52c90d69f47750ca397a70ae2244444034b75af7068a856583b1747e3fa81703`. **22 cells**; file size ~73 KiB. **Read-only audit; no Kaggle run and no fresh verifier execution.**

## Result and architecture

- User confirms **Public LB 31.67924 (E4)** from running and submitting an exact copy of the ThemBones notebook. This notebook is a **packager/manifest checker with stored verifier receipts**, not the generator/compiler implementation.
- Notebook `RUN_VERIFY=False`; it prints previously stored official verifier outputs and does **not** re-run verifiers by default. Do not misreport those receipts as a fresh local run.
- Sources: [milestone set](https://www.kaggle.com/datasets/danishlynxthembones/vqcc-thembones-milestone-set) for KMB/NPZ and manifest; [milestone generators](https://www.kaggle.com/datasets/danishlynxthembones/vqcc-thembones-milestone-generators) for generator code. Notebook says **DQI base kit tree is not in generator bundle yet**, and generator scripts depend on original folder layout. Thus full from-scratch reproduction is **not guaranteed** by notebook alone.
- `SCORING_LABEL='r46zd20Aa'`; three tickets `r46zd20Aa`, `r46zd20Af`, `r46zd20Ag` differ by one trailing **INFO_TAG** (`reroll:<label>`) on DQI; **no gate change**. They change circuit SHA and verifier seed, not physical resource count. No unverified reroll is a valid optimization claim.
- ZIP: `invsqrt.kmb`, `dqi.kmb`, 15 chemistry ANGLE KMB, `dfthcsos/submission.npz` = **18 members**. `submission.zip` is copied from `submission_r46zd20Aa.zip`.
- Notebook source is now known and inspected; **underlying milestone-set circuit bytes/ZIP not yet archived in repo**. Hashes below are **declared by notebook** and internally compared when it ran, not independently recomputed from original KMB here.

## Official outputs stored inside notebook — scoring ticket r46zd20Aa

| Task | Q | Toffoli count | Cost | Extra |
|---|---:|---:|---:|---|
| invsqrt | **39** | **1,379.375/shot** | **63,055.04** | T=3, rotations=33, equivalent 1,616.7960, worst error/tolerance **0.99955454** |
| DQI | **901** | **343,998/shot** | **≈332,669,000,000** | repetition factor ≈1.19126; 0 value / 0 phase errors over 102,400 shots, each of two local salts |
| dfthcsos | **405** | **13,436** | **255,384,620.97** | lambda_eff 46.932071; error_1 **19.9959 mHa**, error_2 **19.9992 mHa**; limit 20 mHa; E_gap 3.9149010 |

- Ratios against competition reference costs: invsqrt **32.93589**, DQI **73.46482**, chemistry **13.13940**. Geometric mean **31.67924**.
- **Chemistry factorization differs from HIST-150K:** `W.shape=(9,127,46)`, 7-bit angle words, batches of 5, 15 loaders; 10 wired loaders and 13 additional bit relations, loader forward Toffoli 3,468 across all 15. HIST-150K had `W.shape=(8,143,44)`, Q427, T14706, cost 294,642,169.51. Do not mix the NPZ/ANGLE sets.
- Invsqrt source describes 39-wire reversible phase computation: shift normalization, in-place root, two correction divisions, table-based higher-order stage, main divider, cyclic endpoint with 33 rotations, measurement uncompute and LP angle fitting; full 3,133,452 input check is **author-reported**, not repeated here.
- DQI source describes 70 syndrome words / GF(2^12), projective CRT finish, cached inverses, shared converter products, GF(8)-based dot-product kernels, measured quotient heads, wire reassignment; author-reported 12-salt differential testing and two-salt official verification, **not repeated here**.
- Chemistry errors are extremely close to the 20 mHa threshold; any table/rounding/angle optimization **must maintain both error gates**. Invsqrt worst error/tolerance ≈0.99955 is also close to its bound; avoid unconstrained approximation.

## Verified source-level hashes recorded in notebook (not independently rehashed from KMB here)

- Notebook SHA256: `52c90d69f47750ca397a70ae2244444034b75af7068a856583b1747e3fa81703`.
- `invsqrt.kmb`: `c639a045edc88aedbe87a7befb716ae89fa3e2ad3227e3b3568787d7b104745c`.
- `dqi_fileA.kmb`: `2c043a9afc55a640f5481660a085e9bb1fe2f3fcc975f5fd146879e13a5749e7`.
- Scoring `dqi.kmb` ticket r46zd20Aa: `859ff092df1a45fc48088b12eda6a36e0fe8d2be9b92c52aa6d4ee1033af6ebc`.
- Chemistry `submission.npz`: `e05fb18f808e410ff126d68b8415e6fd4b33712760f35f90412e96ba6a331f73`.
- Per-ANGLE hashes appear in notebook `CARRIED` dictionary; preserve original source.

## 32+ quantitative budget

Current S=31.67924; required cost product ratio for 32.00 is `(31.67924/32)^3 = 0.97022916955`: **2.9771% reduction** of the product of task costs. If one task alone changes, reduce its official cost by ≥2.9771%; if three improve equally, each needs ≥1.0024% cost reduction.

Illustrative **one-task** targets (not achieved):
- invsqrt cost ≤**61,177.84** (from 63,055.04), if DQI and chemistry unchanged.
- DQI cost ≤**322.766 billion** (from ≈332.669 billion).
- Chemistry cost ≤**247.782 million** (from 255.385 million).

## Priority decisions

**P0 source intake (read-only):** Archive exact submitted notebook and original milestone-set KMB/NPZ + generator dataset if accessible; verify actual hashes against `CARRIED`, licenses, source DAG. Notebook itself cannot reveal full gate-level opportunities. Do not re-run original submission.

**P1-A first low-cost screen:** inspect generator code for **invsqrt reversible resource reduction** with exact full-domain proof and strict error margin; a ≈3% official cost cut suffices for 32+. Invsqrt is relatively small and can be screened quickly, but near-saturated error budget makes phase/rotation changes high risk.

**P1-B parallel:** inspect chemistry **loader compiler** (3,468 Toffoli/pass; 15 loaders; 10 wired) for Toffoli savings that keep **the exact NPZ and angle word mapping**, thus retaining both 19.9959/19.9992 mHa margins. A ~3% overall chemistry cost improvement at constant Q and lambda requires T from 13,436 to ≤13,035 (≥401 Toffolis); if optimizing only loaders, forward loader Toffoli from 3,468 to ~3,267 (≈201 fewer, doubled in forward+reverse), assuming other costs fixed. This is a **screen target**, not an achieved result.
 
**P1-C:** DQI 901Q and 343,998 Toffolis with seed-sensitive stochastic repetition penalty. A ≥3% official cost reduction at constant Q/R requires ≥10,242 Toffolis/shot reduction. Investigate algebraic kernel sharing, wire lifetime and GF multiplication **only if full base-kit dependencies are available**. Changing tags alone does not optimize gates and carries score variance risk.

**P2:** Run official verifiers **only for modified candidate** after static proof/cost screen; preserve baseline 31.67924. Candidate results require task-level SHA, Q/T/cost, both salts and errors. Do not promote without user-submitted E4 >31.67924.

**Provenance:** Original ThemBones notebook and files declare Apache-2.0; retain notices, original authors, and competition rules. The uploaded notebook contains attribution to Syed Asad Ali, Atakan Aldemir et al., manwithacat, marculera, and other sources.
