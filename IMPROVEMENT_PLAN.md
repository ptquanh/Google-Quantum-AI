# Kế hoạch kỹ thuật v5 — Google Quantum AI QCC: 28.24094 → 30+

**Ngày cập nhật:** 20/11/2026 · **Trạng thái:** ACTIVE PLAN · **Mục tiêu:** Public LB ≥30.00, đồng thời kiểm soát rủi ro private salt.  
**Nguồn trạng thái bắt buộc:** [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md) · **Registry:** [EXPERIMENT_REGISTRY.md](EXPERIMENT_REGISTRY.md) · **Quy tắc agent:** [AGENTS.md](AGENTS.md) · **Notebook best:** [28.24094.ipynb](notebooks/best/28.24094.ipynb).  
**Phạm vi:** Đây là kế hoạch, KHÔNG phải bằng chứng rằng các hướng v5 đã chạy. v4 được lưu trong Git history tại commit [53ea921](https://github.com/ptquanh/Google-Quantum-AI/commit/53ea92164dc77d211f7ea3f5745c97ff9242c2f9); v3 tại [f581ca4](https://github.com/ptquanh/Google-Quantum-AI/commit/f581ca4be74610b352a2b8c8686a23ced1e40c8b); v2 và các phần cũ bên dưới chỉ để truy vết. **Chỉ v5 là chỉ dẫn triển khai hiện hành**.

> **Quyết định v5:** Chuyển sang **frontier-donor-first**: ưu tiên P0-L/A0e kiểm tra notebook công khai của đội ThemBones (slug ghi 31.67924), song song P0a khóa contract chemistry R/B. Mục tiêu trước tiên là xác định *task nào, bytes nào và phương pháp nào* có thể tái lập để vượt 30+, không phải sao chép một ZIP chưa xác minh. A0d Evgeny 28.24396 và A0c Maoxin 28.24377 xuống hàng fallback; P1-CHEM/DQI/INV vẫn chạy khi A0e thiếu artifact. Best E4 của đội vẫn là 28.24094; không đổi theo tên notebook, leaderboard của người khác hay local projection.

## 0. Bản đồ bằng chứng và thay đổi hiện hành

| Nội dung | Trạng thái tại 20/11/2026 | Quyết định |
|---|---|---|
| Portfolio 28.24094 | **Public score được người dùng xác nhận**; local GM 28.2409631759 | Giữ làm baseline và fallback bất biến |
| Chemistry A0 structural | **PASS** 16/16 member, 15/15 loader parse | Không lặp lại structural audit |
| Chemistry A0b full-family replay | **PASS** 2 salt, 78,080 shots/salt, 1,220×75 words và 15 slices khớp | Giữ bằng chứng replay; **sửa diễn giải axes** trước khi dùng cost model |
| A0b trục R/B trong report/plan v2 | **Sai nhãn**: U/W được gọi (B,R,*) thay vì (R,B,*) | Sửa notebook/report, thêm official-resource assertion |
| ThemBones 31.67924 | **31.67924 nằm trong slug notebook do người dùng cung cấp**, chưa có exact-version source/ZIP/receipt; snapshot leaderboard 19/11 ghi đội này #2 với **31.64282** | **P0-L/A0e — lead ưu tiên số 1**; pin version, hash, tách 3 task, verify hybrid và học kỹ thuật thực sự |
| Evgeny 28.24396 | **Điểm do người dùng báo**; exact version/source ZIP/receipt chưa có trong repo; không phải best của đội | A0d forensic audit, ưu tiên thấp hơn A0e; không adopt trước khi có member hashes và official receipts |
| Maoxin 28.24377 | **Public của tác giả khác**, local upstream 28.2437834; chưa là best của đội | A0c kiểm chứng hybrid theo từng task |
| Invsqrt 43Q affine/quadratic | 2,932 gaps, relaxed MILP ≥107 CCX > budget 20; không có 43Q candidate | **NO-GO** với representation cũ |
| DQI tensor v60 | Smoke 32/400 families trên SHA v60 khác baseline hiện tại | Không suy rộng; chỉ tái dùng nếu fingerprint khớp |
| Chemistry refit C43/C42 cũ | Thiếu receipt định lượng đầy đủ trên baseline hiện tại | Hạ ưu tiên, không coi là thất bại tổng quát |
| Public chemistry shape/decoder research | **Community hypothesis**, chưa xác minh độc lập trên artifacts của đội | Screen ngắn, có ngưỡng GO/NO-GO |
| Điểm 30+ | **Mục tiêu**, chưa có submission của đội đạt | Không ghi projected GM là verified/public |

### 0.1. Phân cấp độ tin cậy

- **E0 – ý tưởng:** discussion, notebook bên ngoài, claim của tác giả, mô hình lý thuyết chưa tái lập.
- **E1 – static-screen:** kiểm shape, width, lower bound, cost model, synthesis nhỏ; chưa có equivalence.
- **E2 – equivalence:** exact truth table/word/phase/cleanup hoặc official full-family replay trên đúng bytes.
- **E3 – official-verified:** official verifier PASS trên candidate cuối, cost và SHA đầy đủ; ít nhất salt mặc định và salt kiểm chứng đã chọn.
- **E4 – submitted-public:** người dùng thực sự nộp và xác nhận điểm public.

**Không được nâng E0/E1 lên E3 hoặc E4.** Mọi bảng ước tính cần ghi rõ cost model, giả định, salt và mức bằng chứng. Không khẳng định đã đọc toàn bộ Kaggle public notebooks nếu chỉ có nguồn tóm tắt/lineage.

## 1. Baseline bất biến và mục tiêu định lượng

| Task | Artifact | Q | Official default-salt cost | Secondary-salt cost |
|---|---|---:|---:|---:|
| invsqrt | manwithacat-150k · SHA256 `acc7b9c86b4f65c0204194779a85d2c6b6631538316ffab2091c416a178f60a0` | 44 | 74,361.66973599327 | Chưa có trong portfolio report |
| dqi | manwithacat-150k · SHA256 `f6b555a64f5924254bb8478c7f95179f49aa1383434c2e8e9b692cde1c44c76b` | 890 | 345,118,737,157.6359 | 346,703,820,210.0891 |
| dfthcsos | team-v60 · 15 ANGLE + NPZ | 427 | 294,642,169.5116752 | 294,642,169.5116752 |

- Baseline local GM: **28.240963175903506**; public của đội: **28.24094**.
- ZIP đã nộp: SHA256 `63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215`; **18 member**.
- NPZ chemistry: SHA256 `6ef06081cb9c5752ee7235c86d480ddfc5db027f01e5d5d66a544dbda85d1958`.
- Chemistry baseline: **T=14,706**, ANGLE **4,022 Toffoli/pass** (tổng 15 loaders, không phải từng loader), ANGLE forward+reverse **8,044**, non-ANGLE **6,662**, lambda_eff **46.921562629...**, Q=427.
- DQI baseline secondary salt có **1 value error / 0 phase error**, mặc định **0/0**; candidate phải so trên cùng salt và shots.

Điểm là trung bình nhân các improvement ratios, nên với cost ratios mới/cũ `r_inv, r_dqi, r_chem`:

\[
GM_{new}=\frac{28.240963175903506}{(r_{inv}r_{dqi}r_{chem})^{1/3}}
\]

Để đạt 30, phải có `r_inv × r_dqi × r_chem ≤ 0.8342087664448359`.

- Chỉ cải thiện **một** task: giảm cost ≥**16.5791%**.
- Cải thiện **đều ba** task: giảm cost ≥**5.8635% mỗi task**.
- Không cộng trực tiếp các % cải thiện GM.

| Kịch bản giả định (không phải kết quả) | r_inv | r_dqi | r_chem | GM dự phóng |
|---|---:|---:|---:|---:|
| Chỉ DQI −16.58% | 1.000 | 0.8342 | 1.000 | ≈30.00 |
| Invsqrt −2.1%, chemistry −14.9% | 0.979 | 1.000 | 0.851 | ≈30.013 |
| Invsqrt −3%, DQI −8%, chemistry −7% | 0.970 | 0.920 | 0.930 | ≈30.051 |
| Invsqrt −3%, DQI −5%, chemistry −10% | 0.970 | 0.950 | 0.900 | ≈30.058 |
| Mỗi task −5% | 0.950 | 0.950 | 0.950 | ≈29.727 |

Các kịch bản là **target budgeting**, không phải xác suất thành công. Với bất kỳ receipt mới nào, tính lại bằng cost thật, kể cả penalty DQI `R(epsilon_+)`.

## 2. P0 — Sửa contract, bảo vệ baseline, kiểm chứng artifact donor

### P0-L / A0e — ThemBones frontier 31.67924 (TOP PRIORITY)

**URL nguồn:** [Gift from ThemBones VQCC 31.67924](https://www.kaggle.com/code/danishlynxthembones/gift-from-thembones-vqcc-31-67924). **Phân loại bằng chứng:** E0 cho *notebook version/algorithm/artifact*, không phải E3/E4 của đội. Số **31.67924 chỉ được suy ra từ slug**; hiện chưa có exact notebook snapshot, `scriptVersionId`, ZIP, receipt hoặc task-cost breakdown. Bằng chứng độc lập về năng lực đội: [public leaderboard snapshot 19/11/2026](https://github.com/Acceleratorer/quantum-circuit-compilation-clean/blob/d3512fa4b3f381f6cb60c241723d0797370f10c3/kaggle/snapshots/2026-11-19/google-verifiable-quantum-circuit-compilation-publicleaderboard-2026-11-19T10-32-23.csv) ghi ThemBones **rank #2, 31.64282**, **không** xác nhận 31.67924 của version được liên kết.

**Định lượng (chỉ là kịch bản nếu 31.67924 được xác minh với cùng metric):** `31.67924 - 28.24094 = 3.43830`; `(28.240963175903506/31.67924)^3 ≈ 0.7084582`. Tức donor frontier có thể tương ứng với tích cost ratios giảm ≈**29.154%**, so với yêu cầu giảm **16.579%** để đội đạt 30+. **Không suy ra task nào thắng từ tổng score; có thể một task chi phối, có task xấu đi, hoặc phiên bản score không trùng ZIP.**

**A0e-0 — Intake/version pin (ưu tiên tức thì, ngân sách 30–60 phút):**
1. Dùng Kaggle `Download Code` / `kaggle kernels pull danishlynxthembones/gift-from-thembones-vqcc-31-67924 -p <dir> -m` để lấy notebook và metadata; lấy `scriptVersionId`, ngày version, visibility, public score chính xác (nếu có).
2. Lấy outputs qua `kaggle kernels output danishlynxthembones/gift-from-thembones-vqcc-31-67924 -p <dir>` hoặc giao diện Output của đúng version; lưu `submission.zip`, receipts, task reports, input dataset versions. **Không giả định output ZIP tồn tại**. Nếu notebook chỉ tham chiếu artifact từ notebook/dataset khác, pin toàn bộ dependency DAG và SHA.
3. Lưu `source_sha256`, `zip_sha256`, `scriptVersionId`, artifact list, LICENSE/NOTICE và trạng thái quyền tái sử dụng. Nếu code/output không truy xuất được, ghi `blocked_source_missing`, không gán cho tác giả một kỹ thuật chưa đọc.

**A0e-1 — Forensic diff và attribution (không chạy verifier nặng):**
1. Tách các cell theo `EDA/docs`, `generator/compiler`, `portfolio assembler`, `verifier`, `report/receipt`. Xác định notebook có *thực sự tạo circuit mới* hay chỉ ghép/copy các nguồn khác.
2. Kiểm ZIP structure (đúng 18 members cho **baseline hiện tại**, donor có thể khác số ANGLE tùy shape); kiểm schema của `invsqrt`, `dqi`, `dfthcsos` và `submission.npz`. Không ép donor có 15 ANGLE khi factorization/shape khác; số lượng ANGLE của donor phải phù hợp contract.
3. So **task-level hashes**, không chỉ ZIP SHA: invsqrt 1 circuit, DQI 1 circuit, chemistry **nguyên nhóm** `submission.npz + tất cả ANGLE` (baseline là 16 members). Ghi thay đổi về Q/T, `R(epsilon_+)`, `E_gap`, `lambda_eff`, `R,B,C,N`, `brot`, `J,K`, state-prep và loader Toffoli.
4. Đọc nguồn gốc từng task (ThemBones tự sinh hay donor public khác); ghi license, attribution, reproducibility, input-data provenance và các ràng buộc competition rules trước khi đưa vào submission.

**A0e-2 — Three single-task hybrids, nếu artifact đủ và hợp lệ:**
- `H_INV`: ThemBones invsqrt + baseline DQI + baseline chemistry.
- `H_DQI`: baseline invsqrt + ThemBones DQI + baseline chemistry.
- `H_CHEM`: baseline invsqrt + baseline DQI + **toàn bộ** chemistry donor (NPZ + tất cả loaders). Không ghép NPZ donor với loaders baseline khi shape/angles khác.
- **Ablation 2-task và 3-task** chỉ sau khi từng hybrid PASS. Chỉ tính local GM từ official verifier receipts **trên cùng version, salt và artifacts**; nếu donor task làm giảm cost nhưng không hợp lệ hoặc không tái lập thì NO-GO.
- Gate invsqrt: exact full-domain/phase/cleanup + official verifier; DQI: default + `notebook-verification` + stress salts, ghi riêng value/phase errors và penalty; chemistry: exact axis contract từ donor NPZ, legal ANGLE width ≤128, family replay + outer official verifier. Không dùng lại assertion `R=8,B=143` của **baseline** nếu donor đổi shape; phải đọc shape thực từ NPZ và official loader.
- Sau khi PASS, so cost ratios `r_inv,r_dqi,r_chem` và kiểm `r_inv*r_dqi*r_chem <= 0.8342087664` cho mục tiêu 30+, cộng biên an toàn cho private-salt. Không coi projected 30+ là public 30+.

**A0e-3 — Học thuật toán thay vì chỉ mượn artifact:** nếu donor có cải thiện đáng kể, trích pseudocode, compiler stages, synthesis strategy, arithmetic/quotient/shape optimization, các giới hạn qubit và cost. Thiết lập independent reconstruction / minimal generator, kiểm bytes hoặc equivalence và official costs; so sánh với các nhánh P1 hiện tại. Chỉ mở P2 mới sau khi có cơ chế cụ thể và measurable gain.

**Decision matrix:**
| Tài nguyên có được | Quyết định |
|---|---|
| Exact source + ZIP + receipts | **GO audit** ngay; ưu tiên hybrid và reproduce |
| Source + generator nhưng không có ZIP | **GO reproduce**, chạy notebook có pin dependencies và đo receipt mới |
| ZIP + receipt nhưng không có generator | **GO artifact-only audit** nếu rules/license cho phép; **HOLD** kết luận tái lập thuật toán |
| Chỉ URL/score, không có source/output | **BLOCKED source**; tiếp tục P0a/P1 độc lập, không đoán kỹ thuật |
| Official verifier fail / vi phạm rules / private-salt regression | **NO-GO** với candidate tương ứng, giữ best |

**Artifacts dự kiến:** `thembones_3167924_intake.json`, `thembones_3167924_lineage.md`, `thembones_3167924_task_manifest.csv`, `thembones_3167924_ablation.json`, official receipts, candidate ZIP SHA. Chỉ commit text/report/notebook nhỏ; không commit ZIP lớn. Cập nhật `EXPERIMENT_LOG.md` và `EXPERIMENT_REGISTRY.md` ngay sau mỗi gate.

**Timebox:** tối đa một vòng intake nếu không có quyền truy cập source/output; chuyển `BLOCKED` và thực hiện P1-DQI/P1-INV song song. P0a vẫn là blocker của chemistry shape screen **baseline**, không ngăn audit chemistry donor nếu đã xác minh contract độc lập.

### P0a / A0b-fix — Chemistry axis contract (BLOCKER)

**Notebook cần sửa:** [qcc-150k-chemistry-semantic-mapping.ipynb](notebooks/experiments/qcc-150k-chemistry-semantic-mapping.ipynb); sửa cả JSON/report nếu đã xuất. **Không sửa 15 KMB/NPZ.**

**Official source contract** (kiểm bằng `SubmissionInputs.num_vectors`, `load_inputs`, `SpinFreeData_V1` và `heuristic_costs` trong verifier):
- `U.shape = (8,143,76) = (R,B,N)`.
- `W.shape = (8,143,44) = (R,B,C)`.
- `H2_I.shape = (8,44) = (R,C)`.
- **R=8, B=143, C=44, N=76**; `N+R*B=1,220`; `N−1=75=15×5`; `J=5, K=15, brot=8`.
- A0b cũ ghi **B=8, R=143**: do tích `R×B` giao hoán, 1,220 address và replay words vẫn khớp, **nhưng official state-preparation cost và shape sweep sẽ sai nếu dùng nhãn đảo**.
- Official cost sanity: `T=14,706`, `Q=427`; state-prep/Givens T=6,662; ANGLE forward+reverse=8,044. Cấu hình đảo R/B không được phép dùng để dự báo.

**Checklist bắt buộc:**
1. Đọc NPZ và assert exact shapes/axis order theo official verifier, không chỉ kiểm tích `R×B`.
2. Dùng trực tiếp official `load_inputs` và `heuristic_costs` hoặc `SpinFreeData_V1` trên đúng `R,B,C,N,brot`; assert resource tuple với receipt.
3. Giữ 2-salt official family replay 1,220×75, 15/15 slices, 78,080 shots/salt đã PASS; chỉ rerun nếu thay source/report logic cần xác nhận.
4. Cập nhật status thành `semantic_replay_pass_axis_corrected`; ghi rõ outer `verify.verify` **chưa chạy mới**.
5. Thêm regression test fail khi cố truyền `(R,B)=(143,8)` hoặc khi resource không khớp.
6. Ghi notebook commit/blob SHA, run_id và report hash vào EXPERIMENT_LOG sau khi **chạy lại**; trước đó giữ trạng thái `pending_fix`.

**Gate:** không cho phép chemistry shape screen/loader cost model sử dụng report A0b cũ làm ground truth về R/B.

### P0b / A0d — Forensic audit notebook Evgeny Dvorkin 28.24396

**Nguồn:** [Google Quantum AI | Deep EDA with Analogies](https://www.kaggle.com/code/evgendvorkin/google-quantum-ai-deep-eda-with-analogies). **Điểm 28.24396 do người dùng báo; chưa xác nhận độc lập bằng exact-version output/receipt.** Baseline của đội vẫn là 28.24094.

**Trạng thái ban đầu: E0 / source-pending.** URL Kaggle xác định đúng notebook, nhưng phần source/output của phiên bản hiện tại không được trích xuất trong lần audit này. Một bản mirror lịch sử [V24 trên GitHub](https://github.com/tobiasoberrauch/quantum/blob/main/docs/learn/00_foundation/notebooks/google-quantum-ai-deep-eda-with-analogies.ipynb) ghi source checkpoint 25.14772; đó **không phải** bằng chứng cho artifact 28.24396 và không được dùng thay cho phiên bản hiện tại. Các analogy Factory/City/Kitchen và EDA có giá trị giải thích, nhưng không tự chứng minh circuit-cost reduction.

**Khoảng cách score:** 28.24396 − 28.24094 = **0.00302** (khoảng **0.01069%** so với best đội). So với Maoxin 28.24377 chỉ hơn **0.00019**. Chênh lệch nhỏ này khiến việc tìm đúng artifact/task-level cost quan trọng hơn việc sao chép toàn bộ notebook.

**Audit bắt buộc — không chạy lại notebook mù trước khi đọc source:**
1. Pin đúng Kaggle scriptVersionId, version number, timestamp, và phân biệt rõ Public Score, Best Score, local GM hay projected GM.
2. Lấy source .ipynb của đúng version cùng output ZIP/receipt. Ghi input notebook/dataset versions, output path, ZIP SHA256 và mọi license/NOTICE.
3. Parse notebook thành các nhóm: EDA/visualization, portfolio assembly, artifact generation, verifier execution, và result reporting. Tách insight/analogy khỏi thay đổi circuit thực sự.
4. Unpack ZIP và lập manifest đủ **18 members**. So SHA từng member với baseline 28.24094; xác định chính xác task nào thay đổi, nguồn gốc và contributor của từng artifact.
5. Đọc task-level costs, Q/T, DQI value/phase errors, chemistry E_gap/lambda_eff, invsqrt phase margin. Không suy ngược cost từng task từ public GM nếu thiếu receipt.
6. Chỉ với task có bytes khác baseline: chạy one-task A/B trên đúng portfolio 28.24094. Invsqrt dùng full-domain official verifier; DQI chạy default + notebook-verification và tối thiểu 3 stress salts bổ sung (ghi rõ là stress-test); chemistry kiểm 16-member manifest, axis contract R=8,B=143,C=44,N=76, full-family replay và outer verifier.
7. Giữ nguyên 17/18 members còn lại trong từng ablation; tính lại official-style GM từ receipt. So sánh với A0c Maoxin theo cùng verifier version, salts và baseline.
8. Kiểm tra attribution/license và khả năng tái lập generator. Nếu chỉ có compiled bytes, vẫn có thể làm A/B artifact audit nhưng không được tuyên bố đã tái lập thuật toán/generator.

**Output:** evgeny_2824396_audit.json, evgeny_2824396_member_manifest.csv, evgeny_2824396_lineage.md, và one-task verifier receipts nếu có.

**GO:** có exact-version source + output ZIP/receipt; ít nhất một task khác baseline; task-level cost giảm thật; official verifier PASS trên đúng bytes và salt gates; không regression ở các task còn lại.  
**HOLD:** có public score nhưng thiếu exact version, ZIP, receipt hoặc provenance.  
**NO-GO:** 28.24396 là score cũ/không trùng version, chỉ là projected score, hoặc candidate không thắng khi A/B trên baseline hiện tại.

**Không chặn P1:** nếu sau một vòng yêu cầu vẫn không có exact source/output, ghi blocked_source_missing, không đoán circuit và tiếp tục P1-DQI/P1-INV; P1-CHEM chỉ chờ P0a axis contract.

### P0c / A0c — Comparative audit Maoxin 28.24377

**Nguồn:** [Maoxin QCC 28.24 chemistry loaders](https://www.kaggle.com/code/maoxin123/qcc-28-24-4-022-toffoli-chemistry-loaders). **Không thay baseline theo tên notebook hoặc public score của tác giả.**

- Invsqrt candidate SHA `d0a9a694fe04e17c50339dca2352ea45066fb11a09f05d606ae645780d5449db`, upstream cost 74,339.709162.
- DQI candidate SHA `edcf0e622ae130ca7f2faa88d816a380c400c1dc688fba119e485db734b8c425`, upstream cost 345,116,150,327.713.
- Chemistry candidate cost **294,643,137.733571 > 294,642,169.5116752**, T/Q không đổi; **không dùng chemistry refit của Maoxin** trong hybrid đầu.
- 14/15 ANGLE KMB giống v60; loader `angle_k_2` khác đúng 1 hash; không lẫn manifest.

**Chạy lần lượt:** Maoxin invsqrt + baseline 17 member; Maoxin DQI + baseline 17 member; hybrid Maoxin invsqrt + DQI + **v60 chemistry**. Mỗi bước ghi hashes, official verifier, default/secondary salt, error counts, cost, GM và ZIP SHA. Invsqrt phải kiểm exact full domain/official shots, không chấp nhận markdown claim. Chỉ đổi best khi đội thực sự nộp public score mới.

**Gate:** nếu không cải thiện official cost/robustness thì giữ 28.24094; không trì hoãn P1 chỉ vì A0c chưa có candidate.

## 3. P1 — Discovery sớm, ưu tiên thay đổi kiến trúc

Chạy **ba screen độc lập**, có thể song song khi P0a đã sửa; không triển khai full KMB trước khi vượt ngưỡng sàng lọc. Thời gian dưới đây là **ngân sách thử nghiệm**, không phải ước lượng chắc chắn của Kaggle.

### P1-CHEM / C0 — Shape feasibility + banked-QROM cost screen (ưu tiên cao)

**Notebook mới:** `notebooks/experiments/qcc-v3-chem-shape-screen.ipynb`.  
**Giả thuyết E0:** thay shape `(R,B,C)` có thể giảm address domain và state-prep cost, trong khi giữ khả năng xấp xỉ. Nghiên cứu community về `(3,129,118)` và ceiling ≈1.32× chỉ là **giả thuyết/upper-bound theo mô hình**, chưa phải candidate đã PASS.

**Cơ sở:** rank hữu hiệu có thể bị chặn bởi `R×min(B,C)`. Baseline `(8,143,44)` cho rank bound 352, address `76+8×143=1,220`. Shape `(3,129,118)` có rank bound 354, address **463**; đây là **screen đại số**, không chứng minh sai số <20 mHa. Community báo cáo spectral floor gần 19.86 mHa cho một ngưỡng rank, **rất sát giới hạn 20 mHa**, nên rủi ro không đủ margin sau lượng tử hóa là cao.

**Grid phải thử, không chỉ một shape:**

| R | B | C | Rank upper bound | Address N+RB |
|---:|---:|---:|---:|---:|
| 8 | 143 | 44 | 352 | 1,220 (baseline) |
| 8 | 129 | 44 | 352 | 1,108 |
| 7 | 129 | 52 | 364 | 979 |
| 6 | 129 | 60 | 360 | 850 |
| 5 | 129 | 72 | 360 | 721 |
| 4 | 129 | 90 | 360 | 592 |
| 3 | 129 | 118 | 354 | 463 |

B=129 là điểm khảo sát, **không mặc định tối ưu**; nếu official state-prep cost có bước nhảy theo B, mở grid hẹp quanh 128/129/143 và quanh các power-of-two boundaries. Kiểm lại điều kiện B/C/rank trong official verifier trước khi khởi chạy optimizer.

**Quy trình screen:**
1. P0a PASS, load đúng baseline NPZ và official FeMoCo data. Tính `SpinFreeData_V1` cho từng shape, chi tiết outer/inner state-prep T/Q và Givens T.
2. Đánh giá lower bound xấp xỉ (SVD/rank bound), sau đó quick continuous refit warm-start; **không** gọi shape là feasible chỉ vì rank bound đủ.
3. Kiểm `error_1`, `error_2` theo official code, `E_gap`, lambda_eff, float32/quantization sensitivity; giữ margin an toàn dưới 20 mHa, không tối ưu đúng sát 20.
4. Đo address width `ceil(log2(N+RB))`, word width brot, register contract và giới hạn **128 qubit/ANGLE loader**.
5. Xét J=5, J=8, J=10 **nếu** interface cho phép; với R3/B129 có selection ≥9 qubit và brot=8, **J=15 cần ít nhất 9+120=129 qubit chỉ cho selection+word, bất khả thi trước cả ancilla**. Không đưa J=15 vào compiler ở brot=8. J=10 còn tối đa 39 qubit cho phần khác, chỉ là screen.
6. Ước lượng loader T **bằng circuit compiler/cost model có kiểm chứng**, không thay bằng textbook QROM rồi tuyên bố lợi ích. Đếm forward+reverse, Q của whole block và lambda_eff.
7. Tính `C_new/C_baseline`; xếp hạng **sau** khi có margin và loader width feasibility. Chọn tối đa 2 shapes để chuyển P2.

**GO:** có ít nhất 1 shape với quantized accuracy đủ margin, legal ANGLE width, projected official-style cost **≥3% thấp hơn chemistry baseline** và có lộ trình loader synthesis rõ ràng.  
**HOLD:** chỉ có lợi ích lý thuyết nhưng chưa có quantized accuracy/loader proof.  
**NO-GO:** lower bound đã vượt tolerance, hoặc cost model không thể thắng dù loader tối ưu hợp lý.

**Output:** `chem_v3_shape_screen.json`, `shape_grid.csv`, resource breakdown, accuracy margins, risk/assumptions, 2 finalists tối đa. Không tạo submission ZIP ở bước này.

### P1-DQI / B13 — Convert-free quotient-phase feasibility

**Notebook mới:** `notebooks/experiments/qcc-v3-dqi-quotient-screen.ipynb`.  
**Giả thuyết E0:** thay một phần conversion/finish/uncompute bằng tính pha Boolean `Tr(a/b)` trực tiếp trên `GF(2^12)` có thể giảm T mà không tăng Q hoặc lỗi. Số lượng block và mục tiêu ≈15 AND/Toffoli từ community **phải được kiểm lại trên DQI SHA hiện tại**, không phải số đo đã xác minh của đội.

1. Trích fingerprint và opcode/stage census từ **DQI baseline SHA f6b555...**; so với v60 trước khi dùng bất kỳ template nào.
2. Viết classical reference quotient/trace trên GF(2^n), n=3,4,5,6; chứng minh đúng cho b=0/ngoại lệ và các miền đầu vào thực sự có thể xuất hiện.
3. Search exact/near-exact multiplicative complexity; ghi AND, XOR, ancilla, inverse/cleanup cost, phase conventions. Kết quả n≤6 **không** là bằng chứng có construction tương tự n=12.
4. Cost model cho n=12 phải bao gồm reversible scheduling, uncompute, Q² và `R(epsilon_+)`, không chỉ số AND của hàm.
5. Prototype một occurrence KMB nếu screen có lợi; kiểm exact function/phase/inverse; mới mở rộng sau khi xác minh số occurrences thực sự khớp.

**GO:** có construction có chứng minh hoặc cost model đủ chặt dự báo **≥5% DQI cost reduction** trên SHA hiện tại, hoặc tìm được đường khả thi tới mục tiêu ≈15 nonlinear operations/quotient với workspace hợp lệ.  
**HOLD:** giảm AND ở n nhỏ nhưng không có scalable construction n=12.  
**NO-GO:** estimated total Q²×T×R không giảm hoặc overhead cleanup lớn hơn saving.

**Output:** `dqi_v3_quotient_screen.json`, exact small-field tests, stage census, proof notes, GO/NO-GO. Không ghi "16.6% DQI achieved" trước official receipt.

### P1-INV / I0 — Parity-divider / alternative arithmetic screen

**Notebook mới:** `notebooks/experiments/qcc-v3-invsqrt-parity-screen.ipynb`.  
**Giả thuyết E0:** parity-based quotient schedule hoặc representation số học khác có thể giảm cleanup/uncompute hay qubit, thay vì lặp 43Q affine/quadratic.

1. Audit đúng invsqrt SHA `acc7b9c86...`, 44Q; lấy error margin và official gate pricing của chính artifact này.
2. Xây classical exact parity-divider hoặc alternative arithmetic; test trên toàn miền x=1..3,133,452 bằng fixed-point/integer proof, giữ đúng phase tolerance `2^-24/sqrt(x)` turns.
3. Profile tail rows, history bits, liveness, Toffoli-equivalent, rotations, ancilla và forward+inverse.
4. Không dùng peak-live Q thay cho declared Q; nếu không thể giải phóng declared wire thì không có Q saving.
5. So cost `Q×(Toffoli+T/4)` với 74,361.66973599327; kiểm worst-case x, margin, phase và measurement branches.

**GO:** có circuit-level schedule với projected ≥2% cost reduction và exact arithmetic correctness; **NO-GO:** chỉ có arithmetic proof nhưng reversible cleanup tăng cost hoặc không thể giảm Q/T.  
**Output:** `inv_v3_parity_screen.json`, arithmetic proof, stage resource table; chưa sinh submission.

## 4. P2 — Compiler chỉ cho những screen vượt gate

### P2-CHEM-A — Banked QROM + J/width-aware loader compiler

**Notebook:** `notebooks/experiments/qcc-v3-chem-banked-qrom.ipynb`. Chỉ mở khi P1-CHEM GO.

- Giữ đúng NPZ/word table của finalist; tạo output word theo official register layout, tree_edges và bit precision.
- So ít nhất: textbook QROAM baseline, banked high/low address decomposition, shared-product/Gray-delta, XOR-difference, ancilla-aware scheduling.
- Đo toàn bộ **K loaders**; forward+reverse; phase/HMR, scratch, selection restore, official T/Q. Không nhận CNOT-only saving nếu cost không đổi.
- Kiểm width từng loader ≤128; test mọi address và cả 2 salt. Nếu đổi NPZ, không ghép loader cũ từ shape khác.
- Tối ưu tổng cost sau factorization, không chỉ CCX/loader. Candidate không đạt quantized accuracy phải bị loại trước full verifier.

### P2-CHEM-B — Multi-output XAG synthesis (nhánh độc lập)

**Notebook:** `notebooks/experiments/qcc-v3-chem-xag.ipynb`. Mở bằng một **small-function benchmark** trước full compiler.

- Exact/near-exact multi-output synthesis trên n=5–7, m=2–3; đo AND/Toffoli và cleanup, không chỉ XOR.
- So với bilinear/ANF/ESOP trên cùng truth tables; tìm common nonlinear intermediates, 3-level cache và recompute-vs-store schedule.
- Mốc community "268→195 AND" chỉ là **upside hypothesis**, không phải saving đã có.
- **GO:** ≥5% Toffoli reduction trên benchmark đại diện với reversible cleanup hợp lệ, hoặc ≥15% saving trên small benchmark để biện minh full research. Nếu chỉ giảm CNOT, NO-GO cho mục tiêu score.
- Triển khai 1–2 loader tốn nhất trước, rồi 15 loaders/shape finalist; official verifier mới quyết định.

### P2-DQI — Quotient phase / algorithmic decoder

Chỉ mở khi P1-DQI GO. Prototype KMB trên 1 block, chứng minh exact GF(2^12), branch/measurement/phase, uncompute và syndrome restoration. Mở rộng theo fingerprint occurrence. Nếu không đạt, nghiên cứu divsteps/half-GCD với classical reversible cost model; **không** chạy lại tensor v60 32/400 hoặc phép đổi cơ sở tuyến tính đã loại trừ mà không có hypothesis mới.

### P2-INV — Parity compiler

Chỉ mở khi P1-INV GO. Sinh KMB từ exact arithmetic proof, full-domain regression, HMR phase, scratch restoration, official invsqrt verifier 200,540,928 shots. Nếu 44Q vẫn thắng cost, chấp nhận; không ép 43Q.

### P2-SECONDARY — Warm-start C44→C42/C40 và minor rewrites

Chỉ sau các P1/P2 ưu tiên cao, hoặc khi chúng NO-GO. Giữ đúng axis (R,B,C), chạy warm-start, quantized accuracy và loader-compatible cost; dừng nếu không có margin. Không dành nhiều giờ cho W-only lambda refit, R7 không có accuracy evidence, CNOT-only DQI rewrites hoặc 43Q affine/quadratic cũ.

## 5. P3 — Official verifier, portfolio và private-salt robustness

**Mọi candidate đều đi qua các gate:**

1. **Manifest:** load đúng baseline ZIP 18 members, SHA từng member; chỉ thay **một task** trong một notebook. Chemistry là 16 member (15 ANGLE + NPZ).
2. **Legality:** KMB/NPZ schema hợp lệ, ANGLE ≤128 qubit, selection/output/phase/feedback/cleanup/ancilla contract đúng.
3. **Exactness:** full-domain tests nơi có thể, GF/Boolean proof, forward+reverse, measurement branches, hash candidate bytes.
4. **Verifier:** dùng official runtime đã pin, không sửa source/shot count/salt; chemistry 78,080 shots/salt, DQI 102,400 shots/salt, invsqrt 200,540,928 shots theo contract hiện tại.
5. **Salt:** mặc định `""` và `"notebook-verification"`, so cùng baseline trên từng salt; DQI kiểm **value errors và phase errors riêng**, không chọn candidate overfit default. Có thể thêm salts stress-test, ghi rõ đó là bổ sung chứ không thay official.
6. **Cost:** đọc trực tiếp cost verifier, T/Q/penalty, lambda_eff, error margin; tính lại local GM và so alt GM. **Không** dùng static CCX, CNOT, projected GM làm verified gain.
7. **ZIP:** đúng `/kaggle/working/submission.zip`, đủ 18 members, manifest và ZIP SHA256. Nếu không PASS, fallback là **original 28.24094 bytes**.
8. **Submission:** chỉ người dùng nộp Kaggle mới xác nhận public; cập nhật `notebooks/best/<score>.ipynb` và log sau xác nhận.
9. **Licensing:** giữ LICENSE/NOTICE/attribution của nguồn public, pin upstream version/SHA, không nhập artifact trái rules.

**Mức bằng chứng:** screen ≠ equivalent ≠ official_verified ≠ submitted_public. Không tự nâng status.

## 6. Thứ tự triển khai cụ thể và ngân sách

| Thứ tự | ID / notebook | Phụ thuộc | Ngân sách screen (đề xuất) | Điều kiện chuyển bước |
|---:|---|---|---|---|
| 0 | **P0-L / A0e** ThemBones 31.67924 source+output intake | exact-version source, ZIP/receipt nếu có | 30–60 phút intake | pin version, lineage, task manifest; nếu thiếu source → BLOCKED |
| 0b | **P0a** A0b-fix notebook/report (**song song**) | baseline + official source | 30–90 phút | R/B đúng, cost assertions khớp |
| 1 | **A0e-1/2** ThemBones task diff + hybrid verifier | A0e intake có artifact hợp lệ | theo verifier runtime | H_INV/H_DQI/H_CHEM PASS, cost product ≤0.83421 |
| 1b | **P0b** A0d Evgeny 28.24396 audit (**fallback**) | exact-version notebook + output ZIP/receipt | 1 vòng source audit | nếu thiếu source thì BLOCKED, không adopt |
| 2 | **P0c** A0c Maoxin 28.24377 hybrid (**fallback**) | baseline + donor bytes | theo verifier runtime | Candidate 2-salt PASS mới xét thay |
| 3 | **P1-CHEM** shape feasibility | P0a | 2–4 giờ | quantized margin + resource/loader model GO |
| 4 | **P1-DQI** quotient screen | baseline DQI | 2–4 giờ | scalable construction/cost model GO |
| 5 | **P1-INV** parity screen | baseline invsqrt | 2–4 giờ | exact arithmetic + ≥2% projected gain |
| 6 | **P2-CHEM-A/B** banked QROM/XAG | P1-CHEM GO | theo pilot | full loader proof + cost reduction |
| 7 | **P2-DQI / P2-INV** | P1-DQI / P1-INV GO | theo pilot | exact KMB + official receipt |
| 8 | **P3** verified portfolio assembly | ít nhất 1 P2 PASS | verifier budget | GM mới > best và salt robust |

**Lưu ý v5:** A0e donor audit là đường nhanh nhất có thể dẫn tới 30+, nhưng **chưa có source/output/receipt** nên không được coi là cải thiện đã có. P0a chạy song song; A0d/A0c xuống fallback. Nếu A0e BLOCKED, tiếp tục P1-DQI/P1-INV, còn P1-CHEM phụ thuộc P0a. Sau 1–2 screen không có GO, cập nhật hypothesis thay vì tăng random seed/budget mù quáng.

### 6.1. Milestones đo bằng official receipts

- **M1 ≥28.30:** có ít nhất một task giảm cost và full official receipt.
- **M2 ≥28.50:** cải thiện có thể tái lập, không dựa vào default-salt noise.
- **M3 ≥29.00:** ít nhất một thay đổi kiến trúc/shape/decoder thực sự thắng.
- **M4 ≥30.00:** portfolio E3 đủ cả ba task, không regression; sau đó E4 public submission của đội.
- **M5 private robustness:** kiểm nhiều salt, giữ fallback best trước deadline.

Milestone không phải cam kết đạt được; chỉ cập nhật trạng thái khi có bằng chứng.

## 7. Report schema, experiment registry và bàn giao agent

**Bắt buộc với mỗi notebook mới:**
- Markdown mở đầu: hypothesis, baseline SHA, source, E-level, screen GO/NO-GO, budget, acceptance.
- Preflight: official verifier/kickmix/runtime hashes, data inputs, baseline 18-member manifest.
- Deterministic seeds và run_id; log time, exceptions, search counts; không silently fallback.
- Report JSON trong `/kaggle/working/`: `schema_version, run_id, task, notebook, source_license, baseline_manifest, candidate_sha, config, static_metrics, exactness, official_receipts_by_salt, errors_by_salt, gm_default, gm_alternate, decision, fallback_reason, output_zip_sha256`. Trường chưa chạy ghi `null` hoặc `not_run`.
- Final Markdown: điều đã chứng minh, điều chưa chứng minh, reproduction steps, GO/NO-GO.

**Registry cần tạo khi triển khai notebook tiếp theo:** `EXPERIMENT_REGISTRY.md` (hoặc CSV/JSON tương đương) với ID, hypothesis, baseline hash, candidate hash, source, status E0–E4, measured gain, GO/NO-GO, link report. Registry là index; [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md) vẫn là nguồn lịch sử chuẩn.

**Mọi agent mới:** đọc [AGENTS.md](AGENTS.md) → toàn bộ [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md) → **phần v3 đang có hiệu lực** của file này → notebook/report liên quan. Không thực thi các phần "Lịch sử kế hoạch" như instructions hiện hành. Sau **thử nghiệm thực tế** cập nhật log/registry cùng notebook; sau **chỉ sửa plan** không được ghi thêm một kết quả thử nghiệm chưa chạy.

## 8. Research references và mức độ xác minh

- [Competition overview](https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation) và [Competition rules](https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation/rules): chuẩn cuối cùng.
- [Official-style verifier source mirror](https://github.com/Inzainos/quantum-circuit-compilation/tree/main/verifiers/dfthcsos): dùng để **đối chiếu source contract**, nhưng runtime đã pin trên Kaggle mới là authoritative khi có khác biệt.
- [Maoxin 28.24 donor notebook](https://www.kaggle.com/code/maoxin123/qcc-28-24-4-022-toffoli-chemistry-loaders): nguồn candidate, không phải score của đội.
- [Public frontier others, 19/11](https://github.com/maxoubvd/google-quantum-ai/blob/main/Analysis/research/public_frontier_others_2026-11-19.md): tổng hợp claim, negative results và salt caveats của community; **không phải official verifier của đội**.
- [Chemistry families](https://github.com/maxoubvd/google-quantum-ai/blob/main/Analysis/research/chemistry_families_2026-11-19.md), [DQI families](https://github.com/maxoubvd/google-quantum-ai/blob/main/Analysis/research/dqi_families_2026-11-19.md), [Invsqrt families](https://github.com/maxoubvd/google-quantum-ai/blob/main/Analysis/research/invsqrt_families_2026-11-19.md): nguồn để thiết kế screens, không được lấy projection làm kết quả.
- [nasir26/vqcc-kaggle](https://github.com/nasir26/vqcc-kaggle): lineage, cost/salt robustness; đối chiếu SHA và licence trước khi reuse.

## 9. Những hướng tạm đóng / không lặp lại

| Family | Trạng thái | Điều kiện duy nhất để mở lại |
|---|---|---|
| Invsqrt 43Q affine/quadratic với budget 20 CCX | **NO-GO** | Representation mới, chứng minh lower bound thay đổi |
| Chemistry W-only lambda refit | **DEPRIORITIZED** | Cost/accuracy model mới cho lợi ích định lượng |
| Chemistry J-sweep thuần túy, không resource model | **NO-GO** | Có width/cost model official và bảng góc hợp lệ |
| DQI CNOT-only compression | **NO SCORE GAIN** | Chứng minh Q/T/R giảm |
| DQI tensor 32/400 v60 | **INCOMPLETE** | Re-profile current SHA và family khác thực sự |
| Chemistry R7, C43/C42 cũ | **UNRESOLVED** | Fresh receipt trên đúng baseline, axis đúng |
| Community "1.32× chemistry" và "15 Toffoli quotient" | **E0 HYPOTHESIS** | E1→E2→E3 chứng minh qua candidate của đội |

---

# Lịch sử kế hoạch v2 và cũ — chỉ dùng để truy vết

> Toàn bộ nội dung bên dưới được giữ từ kế hoạch trước, bao gồm một số giả định **đã bị v3 sửa** (đặc biệt B=8/R=143 trong A0b). **Không dùng các phần lịch sử làm instruction chạy notebook mới.**


# Kế hoạch kỹ thuật v2 (ARCHIVED) — từ 28.24094 lên 30+

Cập nhật: **20/11/2026**  
Repository: [ptquanh/Google-Quantum-AI](https://github.com/ptquanh/Google-Quantum-AI)  
Nguồn trạng thái thực nghiệm: [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md)  
Quy tắc chuyển giao agent: [AGENTS.md](AGENTS.md)

> **Mục đích:** đặc tả triển khai cho các notebook tiếp theo. Đây là kế hoạch nghiên cứu và kỹ thuật, không phải tuyên bố rằng các hướng bên dưới đã chạy hoặc đã cải thiện điểm. Mọi số liệu phải được phân loại: đã xác minh / suy ra từ số liệu / chưa kiểm chứng.

## 0. Quyết định điều hành

1. **Baseline duy nhất cho thử nghiệm mới là portfolio public 28.24094**, không quay lại 28.09486 hoặc 28.23498.
2. **Ưu tiên đầu tiên: audit cấu trúc chemistry hiện tại, sau đó mới thiết kế lại ANGLE/QROM loader.** Không bắt đầu bằng J-sweep cố định trước khi đọc được interface thực tế của 15 KMB loader và NPZ.
3. **DQI là nhánh nghiên cứu thuật toán song song**, nhưng phải audit đúng DQI của portfolio 28.24094. Không mặc định kết quả tensor trên DQI v60 cũ áp dụng được.
4. **Invsqrt 43Q affine/quadratic pilot hiện tại đã đóng.** Chỉ mở lại Invsqrt khi có cách biểu diễn hoặc thuật toán số học khác; không tăng số gap hoặc lặp lại cùng phép fit.
5. Mỗi notebook chỉ được thay đổi **một task**. Giữ nguyên các task khác theo manifest 28.24094. Candidate chỉ được chấp nhận sau official verifier trên đúng bytes cuối.
6. Không dùng projected GM, số CCX tĩnh, local replay hoặc upstream receipt thay cho cost verifier của candidate. Những số này chỉ là screening evidence.

### 0.1. Các giả định bị loại khỏi kế hoạch cũ

- Không dùng bảng dự phóng J=6–10 và GM 30.24 trong câu trả lời trước. Bảng đó **chưa được suy ra từ KMB/NPZ của portfolio hiện tại** và không phải kết quả compiler hoặc verifier.
- Không coi P1B là thí nghiệm trên baseline hiện tại: notebook P1B ghi rõ nó bắt đầu từ portfolio 28.09486. Kết quả no_rewrites_found chỉ đóng family rewrite cục bộ đã thử trên artifact đó.
- Không coi P3A là bằng chứng định lượng cho C43/C42 trên baseline hiện tại: người dùng báo điểm không đổi, nhưng repo chưa có p3a_experiment.json hoặc verifier receipts để xác định nguyên nhân.
- DQI tensor smoke test 32/400 họ là thử nghiệm trên DQI v60 có SHA khác DQI 150k hiện tại. Đây chưa phải search hoàn tất và không được coi là kết luận về DQI hiện tại.
- Không lấy anatomy của một public factorization/ANGLE compiler khác rồi gán J, K, temporary qubit hoặc cost của họ cho chemistry v60 của đội.

---

## 1. Baseline khóa và mục tiêu điểm

### 1.1. Portfolio 28.24094

Người dùng xác nhận đã nộp portfolio **28.24094 public** ngày 20/11/2026. Notebook đã lưu: [notebooks/best/28.24094.ipynb](notebooks/best/28.24094.ipynb). Notebook kiểm chứng: [qcc-150k-portfolio-check.ipynb](notebooks/experiments/qcc-150k-portfolio-check.ipynb).

| Task | Artifact đang dùng | Q | Cost salt rỗng | Cost salt phụ |
|---|---|---:|---:|---:|
| Invsqrt | manwithacat-150k, SHA acc7b9c86b4f65c0204194779a85d2c6b6631538316ffab2091c416a178f60a0 | 44 | 74,361.66973599327 | Chưa có trong report portfolio |
| DQI | manwithacat-150k, SHA f6b555a64f5924254bb8478c7f95179f49aa1383434c2e8e9b692cde1c44c76b | 890 | 345,118,737,157.6359 | 346,703,820,210.0891 |
| Chemistry | team-v60, NPZ + 15 ANGLE loaders | 427 | 294,642,169.5116752 | 294,642,169.5116752 |

DQI errors:
- Salt rỗng: 0 value errors, 0 phase errors.
- notebook-verification: 1 value error, 0 phase errors.
- Baseline đối chứng ở salt phụ cũng có 1 value error / 0 phase error; candidate được chọn vì cost thấp hơn và lỗi không tệ hơn baseline.

GM:
- Default / salt rỗng: **28.240963175903506**.
- Alternate DQI salt: **28.19785946409149**.
- Public score do người dùng xác nhận: **28.24094**.
- ZIP của portfolio: SHA256 **63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215**.
- Submission có đúng **18 member**.

Nguồn manifest chuẩn là report portfolio_150k_check.json của run portfolio-150k-fbb2ff9f44 và cấu hình/hash được ghim trong notebook best. Nếu report JSON không có trong repo, phải khôi phục manifest bằng notebook best và đối chiếu với ZIP có SHA trên; không tự dựng lại hash từ tên file.

**Lưu ý chemistry:** report portfolio 150k giữ nguyên chemistry team-v60 do receipt upstream cho cùng cost; report không chạy verifier chemistry mới. Cost/resource chemistry được kế thừa từ lượt v60 đã xác minh. Khi tạo candidate chemistry, phải chạy verifier mới trên candidate. Nếu cần tái lập baseline chemistry, chỉ tái sử dụng receipt cũ khi toàn bộ 16 member chemistry và phiên bản verifier khớp SHA; nếu không, chạy baseline verifier lại.

### 1.2. Resource chemistry hiện có

Các giá trị dưới đây được ghi trong log verifier v60 và được dùng lại trong portfolio 28.24094 vì chemistry không thay đổi:

| Đại lượng | Baseline |
|---|---:|
| ANGLE loaders | 15 |
| Q toàn block | 427 |
| Toffoli toàn block | 14,706 |
| Toffoli mỗi pass ANGLE, tổng trên các loader | 4,022 |
| ANGLE forward + reverse | 8,044 |
| Toffoli còn lại ngoài ANGLE | 6,662 |
| Số shot chemistry | 78,080 |
| Cost | 294,642,169.5116752 |
| Lambda effective suy ra từ cost / (T × Q) | 46.92156262935823 |

**Không được hiểu nhầm 4,022 là Toffoli của từng loader.** Đây là số Toffoli mỗi pass ANGLE được ghi cho hệ loader; tổng block có 14,706 Toffoli. Mỗi ANGLE circuit chịu giới hạn 128 qubit. Log cũ đã kiểm tra 15 loader trên 1,220 địa chỉ và theo dõi interface, HMR phase, selection và cleanup. Notebook audit mới phải tái lập kiểm tra này trên đúng artifact 28.24094 trước khi thay đổi.

NPZ chemistry v60 có SHA256 được ghi trong manifest best là **6ef06081cb9c5752ee7235c86d480ddfc5db027f01e5d5d66a544dbda85d1958**. Không ghép loader từ factorization/bảng góc khác chỉ vì số CCX thấp hơn; các loader prvsiyan đã từng trượt interface khi ghép vào bảng góc v60.

### 1.3. Mục tiêu định lượng 30+

Công thức điểm:

\[
GM=\left(\prod_{t\in\{inv,dqi,chem\}}\frac{C_t^{ref}}{C_t}\right)^{1/3}
\]

Từ GM hiện tại 28.240963175903506 đến 30, tích ba tỷ lệ cost mới/cũ phải không vượt:

\[
\left(\frac{28.240963175903506}{30}\right)^3
=0.8342087664448359
\]

Hệ quả:
- Nếu chỉ một task cải thiện, task đó cần giảm cost ít nhất **16.5791%**.
- Nếu cả ba task giảm cùng tỷ lệ, mỗi task cần giảm cost khoảng **5.8635%**.
- Mọi kịch bản phối hợp phải tính từ cost verifier thực tế, không cộng phần trăm GM tuyến tính.

| Kịch bản chỉ thay một task | Cost hiện tại | Cost tối đa để GM đạt 30 |
|---|---:|---:|
| Invsqrt | 74,361.66973599327 | **62,033.15678124123** |
| DQI | 345,118,737,157.6359 | **287,901,076,001.271** |
| Chemistry | 294,642,169.5116752 | **245,793,080.77096468** |

Các con số trên là ngưỡng toán học nếu hai task còn lại giữ nguyên. Đây không phải dự báo rằng từng task có thể đạt ngưỡng đó.

---

## 2. Quy chuẩn bắt buộc cho mọi notebook mới

### 2.1. Baseline và manifest

Mỗi notebook phải:
1. Nạp đúng portfolio 28.24094 từ Kaggle Notebook Output hoặc private dataset/ZIP.
2. Xác nhận SHA256 ZIP nếu dùng đúng ZIP đã lưu.
3. Kiểm tra đủ 18 member và SHA256 từng member trước khi chạy.
4. Ghi rõ SHA256 artifact được thay; không lấy file chỉ vì tên trùng.
5. Khóa manifest của các task không được nghiên cứu.
6. Nếu task chemistry thay đổi, theo dõi đủ 16 member: 15 ANGLE KMB + submission.npz.
7. Không lấy baseline 28.09486, v60 28.23498 hoặc upstream public khác làm baseline mặc định.

Baseline task hashes:
- Invsqrt: **acc7b9c86b4f65c0204194779a85d2c6b6631538316ffab2091c416a178f60a0**.
- DQI: **f6b555a64f5924254bb8478c7f95179f49aa1383434c2e8e9b692cde1c44c76b**.
- Chemistry: 16 member từ manifest v60 được ghim trong notebook best / report portfolio. Không thay bằng manifest v60 lịch sử nếu SHA không khớp.

### 2.2. Tách bốn mức bằng chứng

Mọi report phải phân biệt:
1. **screened:** mô hình hoặc phân tích tĩnh cho thấy có tiềm năng.
2. **equivalence_pass:** candidate khớp logic/phase/interface trong kiểm tra độc lập.
3. **official_verified:** official verifier chạy trên đúng bytes candidate và PASS đủ shots/salt.
4. **submitted_public:** người dùng đã nộp và có public score xác nhận.

Không đặt trạng thái verified_improvement chỉ dựa vào projected GM hoặc local model. Không ghi public score nếu chưa có xác nhận/bằng chứng leaderboard.

### 2.3. Cổng chấp nhận candidate

Candidate chỉ được nhận khi đồng thời:
- Không đổi member ngoài task đang thử.
- Kích thước/format KMB và NPZ hợp lệ.
- Tất cả kiểm tra logic, phase, uncompute, register restoration và scratch cleanliness PASS.
- Official verifier PASS trên đúng bytes cuối.
- Cost task thấp hơn baseline ở salt mặc định.
- Với salt phụ, không có cost/error regression so với baseline tương ứng. Đối với DQI, lỗi value/phase phải không tệ hơn baseline ở từng salt; ưu tiên 0/0.
- Tính lại GM bằng cost verifier, không dùng ước lượng.
- ZIP có đúng 18 member, tên chính xác /kaggle/working/submission.zip, hash từng member khớp report.
- Giữ attribution, license và NOTICE của mọi nguồn kế thừa.

Nếu candidate không qua cổng, giữ nguyên baseline và ghi lý do cụ thể; không đóng gói candidate chưa xác minh thành submission cải thiện.

### 2.4. Report JSON chuẩn

Mỗi notebook xuất report JSON trong /kaggle/working/ với tối thiểu:
- schema_version, run_id, notebook_name, notebook_version, created_at.
- baseline_public_score, baseline_run_id, baseline_zip_sha256, baseline_manifest.
- task, baseline_task_sha256, candidate_task_sha256.
- input_sources, input_versions, source_licenses, source_notice_paths.
- search_config, random_seed, search_seconds, candidate_count.
- screen_status, equivalence_status, official_verifier_status.
- cost_by_salt, qubits_by_salt, toffoli_by_salt, errors_by_salt, verified_shots_by_salt.
- baseline_cost_by_salt, cost_reduction_by_salt.
- gm_default, gm_alternate, decision, fallback_reason.
- submission_zip_sha256, member_manifest, timings, warnings.

Nếu chưa có trường, ghi null hoặc not_run; không điền giá trị dự phóng vào trường kết quả thực.

### 2.5. Cấu trúc cell khuyến nghị

Notebook triển khai nên giữ thứ tự ổn định:
1. Markdown: mục tiêu, baseline, giả thuyết, điều kiện dừng.
2. Config: input paths, SHA pins, seed, search budget, verifier timeout.
3. Runtime/preflight: Python, kickmix, verifier versions và official hashes.
4. Load baseline: unpack, validate 18 member.
5. Audit/anatomy: parse KMB, NPZ, interface và resource.
6. Candidate generation: deterministic, log từng candidate.
7. Correctness: equivalence, phase, measurement, cleanup.
8. Static resource screen: loại candidate không thể cải thiện.
9. Official verifier: chỉ chạy candidate đủ điều kiện.
10. Portfolio assembly: giữ nguyên member ngoài task.
11. Final validation: 18 member, ZIP SHA, manifest, report.
12. Markdown kết luận: điều đã chứng minh, chưa chứng minh, bước kế tiếp.

Không để notebook im lặng khi search hết thời gian, exception hoặc fallback. Report phải thể hiện rõ lý do.

---

## 3. Track A — Chemistry ANGLE/QROM loader

**Ưu tiên triển khai đầu tiên.** Chemistry là task duy nhất trong portfolio 28.24094 được giữ nguyên từ v60; vì vậy đây là nơi còn khoảng trống nghiên cứu rõ ràng. Tuy nhiên, các phép rewrite cục bộ đã thử không có CCX reduction. Hướng mới phải thay đổi cách tổng hợp lookup, chia sẻ biểu thức hoặc cấu trúc QROM, không lặp lại cùng phép affine rewrite.

### A0. Notebook audit — qcc-150k-chemistry-structure-audit.ipynb (structural audit PASS; semantic mapping pending)

**Implementation/execution status (20/11/2026):** notebook 10 cells / 9 code cells đã chạy trên Kaggle; người dùng upload executed notebook `google-quantum-ai-competition.ipynb`. Run ID `chem-a0-38c2066793`. Kết quả thực tế: chemistry members 16/16 SHA PASS; full portfolio ZIP có đúng 18-member manifest (nếu không, loader ZIP sẽ reject); 15/15 ANGLE KMB parse PASS; NPZ keys đầy đủ; `tree_edges` shape (75,2), 75 edges / 76 nodes, một connected component, forest; mọi loader có 128 qubit; tổng static CCX 4,022; official runtime hashes `hash_match`; historical receipt eligible. Parser self-test HMR/HMR_IF cũng PASS.

Lượt chạy đầu cho `audit_partial` chỉ vì false negative trong cell 6: lexical sort đặt `angle_k_10.kmb` trước `angle_k_2.kmb`. Đã sửa bằng exact set + count comparison và diagnostics trong commit `a5eaf7771b8f51958950000e0af1da58584ccd14`. Người dùng đã rerun thành công ở run `chem-a0-75c6602ac4`; status thực tế hiện là `audit_structural_complete_mapping_pending`, xác nhận structural audit PASS.

Notebook A0 mặc định không chạy fresh outer `verify.verify` (`RUN_OFFICIAL_VERIFIER=False`); historical receipt chỉ được tái sử dụng có điều kiện vì 16 chemistry SHA và official runtime hashes khớp. A0b đã chạy thành công ở run `chem-a0b-2acb0ae6ba`: official `evaluate_circuits` full-family replay PASS trên cả hai salt, full table 1,220×75 exact match, 15/15 loader slices PASS và official word metrics khớp. Vì vậy R/B/C axes và loader-to-tree-edge mapping đã VERIFIED; outer `verify.verify` vẫn chưa chạy và chưa có fresh cost/score. ZIP archive SHA khác ZIP gốc nhưng exact 18-member manifest và member hashes khớp, nên đây chỉ là container-byte difference.

**Mục tiêu:** hiểu chính xác 15 ANGLE KMB và NPZ của baseline hiện tại trước khi thiết kế compiler.

**Input bắt buộc:**
- Portfolio 28.24094 đúng manifest.
- Official competition data và verifier.
- 16 chemistry members đúng SHA.

**Các bước phải triển khai:**

1. Đọc NPZ an toàn; ghi shape, dtype, byte order và checksum của U, W, H2_I, H1_I, Hsym_lower, tree_edges.
2. Suy ra chính xác factorization dimensions (R/B/C), precision word width, số angle và cấu trúc cây từ artifact. Không hardcode C44/C43 hoặc dimensions từ notebook cũ.
3. Parse từng KMB loader:
   - header, qubit count, classical bit count, operation count;
   - histogram X/CX/CCX/CCZ/CSWAP/HMR/ROT/Z_POW và các instruction được phép;
   - conditional depth, PUSH/POP balance, bit feedback;
   - selection register và word output registers;
   - qubit/bit ID lớn nhất, peak declared width;
   - vị trí HMR, phase repayment, cleanup và scratch restoration.
4. Tạo bảng 15 loader: SHA, qubit, op count, từng loại cổng đắt, số địa chỉ, output words, số CCX.
5. Xác định mapping giữa loader, batch angle, word table và Givens tree. Chỉ ghi J và K sau khi chứng minh từ interface và NPZ.
6. Kiểm tra loader trên toàn bộ miền địa chỉ hợp lệ; dùng 1,220 địa chỉ như mốc đối chiếu từ kiểm tra v60 trước đây, nhưng official interface/verifier là chuẩn nếu domain thực tế khác.
7. Với mỗi địa chỉ, kiểm tra cả forward và reverse; kiểm tra word đầu vào, output word, phase do HMR, classical feedback và trạng thái ancilla sau uncompute.
8. Chạy hoặc đối chiếu official chemistry verifier và resource report. Xác nhận T=14,706, Q=427, cost=294,642,169.5116752 trên đúng manifest. Nếu baseline receipt cũ có đủ SHA và version, có thể dùng để đối chiếu; nếu không, chạy lại baseline.
9. Lưu chemistry_audit.json, các bảng CSV/JSON per-loader và fingerprint từng KMB.

**Điều kiện hoàn tất A0:**
- 16/16 member đúng SHA.
- 15/15 loader parse thành công.
- Interface và mapping angle/word được xác định.
- Tái lập resource baseline hoặc chỉ rõ khác biệt với receipt cũ.
- Có ranking loader theo static CCX/CCZ/CSWAP và qubit; không gán static gate count thành official T.
- Có mapping angle-loader/tree-edge và trục R/B/C được xác nhận bằng official source hoặc được đánh dấu unresolved kèm bước A0b cụ thể.
- Có historical replay/receipt cùng artifact SHA hoặc official verifier mới PASS; không coi cấu trúc parse thành công là bằng chứng semantic equivalence.

**Không được:** sửa loader trong A0; không suy ra J từ 75/15 rồi dùng ngay làm cấu hình compiler.

### A0b. Chemistry semantic & loader-to-tree-edge mapping — qcc-150k-chemistry-semantic-mapping.ipynb

**Input artifacts received 20/11/2026:**
- `chemistry_audit.json`, SHA256 `bdec944aed81ac638c3b5863a7a3343af57d57e18ee10e68fc8f95012afdd656`.
- `chemistry_loader_profile.csv`, SHA256 `6ca7ffe90de79a91524db64b64f269d260879caabc979bfdc7b11f5c7952db49`.
- Source A0 run: `chem-a0-75c6602ac4`; chemistry NPZ SHA256 `6ef06081cb9c5752ee7235c86d480ddfc5db027f01e5d5d66a544dbda85d1958`.

**Static facts from the uploaded CSV (not a fresh verifier run):**
- 15/15 loader parse PASS; all loaders have 128 qubits and selection width 11.
- Every loader has 5 output registers `word_0..word_4`, each 8 bits: therefore interface `J=5`, `brot=8`.
- Sum static CCX=4,022; HMR=1,129; reset-R=1,129; CX=214,814; total operations=224,256.
- Every loader has 0 embedded Z_POW angle payload and 0 INFO_TAG. This does **not** mean no angle outputs: outputs are carried by the word registers. Static CCX remains distinct from official Toffoli-equivalent cost.

**Official-source contract extracted from the hash-matched A0 report:**
- `circuits.py` defines selection addresses over `a < N + R*B`, and `word_0..word_{J-1}` registers with `brot` qubits each.
- Official verifier uses `theta/pi = word / 2**(brot - 1)` and decodes those words against the ordered `tree_edges`.
- Official APIs are available for `register_layout`, `recover_words_from_circuits`, `load_inputs`, `evaluate_words`, and `reconstruct_u_vectors`.
- The pinned official source/runtime files in A0 report all match the historical v60 runtime.

**Dimension derivation from the current NPZ:**

| Array | Shape | Axis interpretation |
|---|---:|---|
| U | (8, 143, 76) | (B, R, N) |
| W | (8, 143, 44) | (B, R, C) |
| H2_I | (8, 44) | (B, C) |
| Hsym_lower | (2,926,) | lower triangle for N=76 |
| tree_edges | (75, 2) | N−1 ordered Givens edges |
| angle_words | (1,220, 75) | address domain × edge/angle index |

The official address-domain relation is consistent:
`N + R*B = 76 + 143*8 = 1,220`.
The angle/edge relation is also consistent:
`N - 1 = 75 = K*J = 15*5`.

**Mapping hypothesis — not yet marked PASS:** loader `k` produces the five columns `angle_words[:, 5*k:5*(k+1)]`; those columns correspond in order to `tree_edges[5*k:5*(k+1)]`. This is strongly supported by the register contract and shape arithmetic, but it must be proven by replaying each loader independently with official `recover_words_from_circuits` and exact array equality.

**First A0b execution received:** run `chem-a0b-dbfa3f1676`, status `semantic_mapping_partial`. It confirms 16/16 chemistry member hashes, 13/13 official source/runtime hashes, all factorization shape checks and official R/B/C axis contracts. It establishes `B=8, R=143, C=44, N=76`, `num_vectors=1,220`, `K=15`, `J=5`, `brot=8`, selection width 11 and 75 tree edges.

**Important correction to the first replay:** the first A0b implementation replayed each KMB separately using `num_angles=J=5` and arbitrary `seed=42`. It returned 1/15 exact slices and mismatched metrics. This is **not valid evidence that 14 loaders have incorrect mappings**: the hash-matched official `verify.evaluate_circuits` contract fingerprints the complete ordered family, derives a salt-specific seed, and recovers `num_orbitals-1=75` angles from all 15 circuits together. Treat the first isolated replay as superseded diagnostic only.

**Corrected notebook:** [qcc-150k-chemistry-semantic-mapping.ipynb](notebooks/experiments/qcc-150k-chemistry-semantic-mapping.ipynb), latest commit `49ee0de456b5804fca7a66a7626a4098e0896772`, blob SHA `fc97b771a8f8e2b69d131f87a56bf451a37eeb49`. It now calls official `verify_api.evaluate_circuits` with all 15 circuits together, 64 shots/address and both official salts (`""`, `"notebook-verification"`); then compares the full 1,220×75 table, per-loader five-column slices and official metrics with NPZ reference words. It retains the original output artifacts and never writes `submission.zip`.

**A0b execution result received 20/11/2026:** run `chem-a0b-2acb0ae6ba`, status `semantic_mapping_verified`. The corrected official complete-family replay passed for both salts (`""` and `notebook-verification`), 78,080 shots each. The recovered 1,220×75 table exactly matches the NPZ reference; all 15 loader slices (5 columns each) pass on both salts; official word metrics match reference words on both salts. R/B/C axes and loader-to-tree-edge mapping are now **VERIFIED**. The output records no warnings/errors; 16/16 chemistry members and 13/13 pinned official runtime/source hashes match. The official family replay reports the historical resource tuple T=14,706 and Q=427, but outer `verify.verify` was not invoked; this is not a fresh verifier receipt or score improvement. No submission ZIP was created or modified.

**Gate decision:** A1 QROM synthesis is technically unblocked by A0b. However, execute the planned A0c comparative audit of the Maoxin123 28.24377 candidate first, because it is a separate potentially higher-leverage artifact-adoption check. Then proceed to A1 using the now-verified mapping and pinned 28.24094 chemistry baseline.

### A0c. Comparative audit — Maoxin123 QCC 28.24377

**Nguồn:** [qcc-28-24-4-022-toffoli-chemistry-loaders](https://www.kaggle.com/code/maoxin123/qcc-28-24-4-022-toffoli-chemistry-loaders), notebook người dùng tải lên ngày 20/11/2026 (Kaggle kernel version 371632571). Đây là portfolio tham khảo, không thay thế baseline A0 và chưa phải best public của đội.

**Kết luận đã rút ra khi đọc source + execution outputs:**
- Notebook gồm 12 cells, dùng ba nguồn: invsqrt nhúng trong notebook; DQI `edcf0e62…`; Chemistry 15 KMB nhúng + W/H2_I refit.
- Local GM trong output là **28.2437834045**; người dùng báo public score notebook là **28.24377**. Không nhập mốc này vào best public của đội cho tới khi người dùng tự nộp.
- Invsqrt: SHA256 `d0a9a694fe04e17c50339dca2352ea45066fb11a09f05d606ae645780d5449db`, cost **74,339.709162**, 44 qubit, worst error/tolerance **0.9994556**.
- DQI: SHA256 `edcf0e622ae130ca7f2faa88d816a380c400c1dc688fba119e485db734b8c425`, cost **345,116,150,327.713**, 890 qubit, default-salt errors 0/0.
- Chemistry: cost **294,643,137.733571**, `lambda_eff=46.921716818`, T=14,706, Q=427, errors 0.019999999735 / 0.019999999735, E_gap=3.914898000265.
- Chemistry baseline v60: cost **294,642,169.5116752**, `lambda_eff=46.921562629`, T=14,706, Q=427. Candidate chemistry therefore **worse by 968.221896 cost (+0.0003286%)**, with no T or Q reduction. Do not replace v60 chemistry weights with this refit.
- Candidate KMBs: **14/15 loader hashes exactly match v60**. Only `angle_k_2.kmb` differs: v60 = `e620e957…99303f`; Maoxin = `e620e957…99303e`. A0's initial manifest had copied the candidate's `…03e` by mistake; corrected to v60 `…03f` in commit `c40dba1be27207a3f2ce771df3ef14e6e31a5eff`. Preserve the Maoxin `…03e` as a separate candidate hash, not baseline.
- The notebook's headline 4,022 Toffoli/pass is **not a new Toffoli improvement over v60**: v60 already has 4,022/pass, 14,706 total and 427 qubits. The claimed ~64% CNOT-layer compression is interesting for circuit size/runtime but does not directly reduce the official chemistry `lambda_eff × T × Q` score.
- Replacing components one at a time against our 28.24094 local baseline gives approximate GM effects: invsqrt **+0.00278060**, DQI **+0.00007056**, chemistry **−0.00003093**. Thus almost all of the 0.00282023 total local-GM uplift comes from invsqrt; DQI adds a small amount; chemistry slightly hurts.

**Source limitations that must be fixed before adopting the candidate:**
1. The uploaded notebook invokes each official CLI verifier once with default arguments. It does not run DQI or chemistry at `notebook-verification`; the markdown's Invsqrt `s1` statement is not reproduced by the verifier cell. Treat all alternate-salt performance as unknown.
2. It embeds final invsqrt/KMB/weight blobs, but does not include the generator for XOR-difference loaders or the corank-2 reduced-gradient weight-refit implementation. It is an artifact donor, not a reproducible synthesis pipeline.
3. It prints only a 12-character prefix of the rebuilt NPZ SHA, does not record the final submission ZIP SHA256, and does not assert the exact 18-member package manifest.
4. It does not pin/fingerprint official verifier/runtime files in the notebook.

**Next implementation: `A0c` portfolio comparison, not replacement of A0.**
- Keep A0 as the immutable read-only audit of the team's 28.24094 baseline, with corrected v60 manifest.
- Build a separate candidate audit for the Maoxin notebook artifacts and verify default + `notebook-verification` salts using the official Python verifier APIs, full shot counts and pinned runtime hashes.
- First test a hybrid of **Maoxin invsqrt + Maoxin DQI + our v60 chemistry**. This is the likely high-value portfolio; do not include Maoxin chemistry weights by default.
- Verify the new DQI at both salts and compare value/phase errors against v60 (current v60 alternate salt has 1 value error, 0 phase errors). Verify Invsqrt's claimed `s1` result explicitly.
- Separately test the Maoxin `angle_k_2` candidate with v60 NPZ weights only if the official verifier and resource report show a reason; do not combine it with the worse W/H2_I refit in the first hybrid.
- Package only after all task receipts pass, ZIP contains exactly 18 members, every member SHA is recorded, and full ZIP SHA256 is emitted.
- Only after A0c produces a verified candidate may the best public marker change; user submission is still required to confirm public LB.

### A1. Notebook synthesis — qcc-150k-chemistry-qrom-synthesis.ipynb

**Mục tiêu:** tìm compiler QROM/lookup tốt hơn trên đúng bảng góc và interface của A0.

**Nguyên tắc:** bắt đầu từ một hoặc hai loader có cost lớn nhất theo report A0, không mặc định loader 0/1 là nơi tốt nhất. Giữ NPZ, factorization và các loader còn lại không đổi trong pilot đầu tiên.

**Các họ phương pháp cần triển khai độc lập:**

1. **Multi-output Boolean synthesis**
   - Biểu diễn từng output bit theo address bằng ANF/ESOP hoặc truth table.
   - Tìm common monomial/product dùng chung giữa nhiều output bit.
   - Tối ưu số phép AND/CCX thực thi, không chỉ số literal hoặc CNOT.
   - Giữ đúng linear terms và constant terms.

2. **Address decomposition**
   - Shannon decomposition theo các nhóm bit selection.
   - Phân hoạch address thành high/low bits.
   - Chia bảng thành subtable có common structure.
   - Đo chi phí mux/controlled update và số ancilla cần thiết.

3. **Decision diagram / Gray-code ordering**
   - Sắp xếp address theo Gray code hoặc cấu trúc tương đương.
   - Tìm output word delta có thể update bằng XOR/linear network.
   - Chỉ nhận nếu tổng CCX-equivalent giảm sau cả forward/reverse và cleanup.

4. **Shared-product / common-subexpression compiler**
   - Tìm AND terms có thể tái sử dụng giữa nhiều output.
   - Lập lịch lifetime để tránh tăng Q quá mức.
   - Không giả định một product dùng chung luôn rẻ hơn recompute.

5. **Ancilla-aware synthesis**
   - Thử clean ancilla, dirty ancilla và measurement-based uncomputation.
   - Với dirty ancilla, chứng minh borrowed wire được phục hồi đúng.
   - Với HMR, phải theo dõi measurement branch và phase correction; không chỉ kiểm tra basis output.

6. **Batch-size / J sweep có điều kiện**
   - Audit A0 phải xác định J thực tế, số word mỗi loader, selection width và persistent qubits.
   - Nếu verifier cho phép thay đổi grouping, sinh các J khả thi theo interface thực và giới hạn 128 qubit.
   - Nếu mỗi loader mang J word độ rộng brot, tính persistent word qubits từ J × brot; temporary qubits phải đo từ circuit thực.
   - Chỉ dùng K = ceil(75/J) khi chứng minh mỗi loader thực sự chứa J trong tổng 75 Givens angles và format/verifier cho phép grouping đó.
   - Không dùng trước bảng GM dự phóng J=6–10; phải xây lại T/Q từ compiler và official resource model.

**Candidate screening:**
- Tương đương chính xác trên mọi address hợp lệ.
- Forward + reverse đúng; word registers giữ đúng contract.
- HMR/phase và conditional stack khớp.
- Mỗi ANGLE circuit không quá 128 qubit.
- Tính cả số Toffoli của tất cả 15 loader, cả hai chiều, state preparation và Givens rotations.
- Tính Q toàn block theo official verifier; không cộng nhầm qubit của 15 loader hoặc dùng peak-live thay cho định nghĩa Q chính thức.
- Không coi CNOT reduction là cải thiện nếu T/Q/cost không đổi.

**Official verification:**
- Chemistry có 78,080 shots mỗi lượt.
- Chạy salt rỗng và notebook-verification theo quy trình baseline.
- Candidate phải giảm cost ở salt rỗng và không regression ở salt phụ.
- Chỉ khi verifier PASS mới ghép vào portfolio 28.24094.

**Ngưỡng mục tiêu:**
- Chemistry-only để GM chạm 30: cost ≤245,793,080.77096468.
- Mọi mục tiêu nhỏ hơn phải tính GM theo cost thực; cải thiện 2–5% chemistry vẫn có ích nhưng chưa đủ một mình để đạt 30.
- Candidate có thể được giữ nếu giảm cost có ý nghĩa dù chưa đạt 16.58%, miễn không tăng rủi ro và có đường ghép với task khác.

**Điều kiện dừng A1:**
- Dừng một họ synthesis nếu chỉ giảm CNOT, không giảm CCX-equivalent, Q hoặc official cost sau hai cấu hình độc lập.
- Dừng candidate nếu equivalence/phase fail.
- Không chạy full verifier cho candidate có resource screen tệ hơn baseline.
- Nếu không có candidate sau search budget đã cấu hình, lưu best near-miss và lý do; không xuất ZIP cải thiện.

### A2. Notebook refit có điều kiện — qcc-150k-chemistry-factorization-refit.ipynb

Chỉ triển khai khi A0/A1 đã hoàn thành và cho thấy giới hạn nằm ở factorization/quantization chứ không chỉ ở loader compiler.

**Mục tiêu:** đồng tối ưu factorization, quantization và cost toàn block. Không lặp lại:
- P2A refit W/H2_I trên baseline 28.09486 chỉ tăng GM local khoảng 2.13×10⁻⁸.
- Gauge rotations 3,315 phép thử không cải thiện Lambda có ý nghĩa.
- P3A C44→C43/C42 chưa có report tái lập và người dùng báo điểm không đổi.

**Thiết kế:**
1. Load NPZ baseline đúng SHA; suy ra R/B/C từ arrays.
2. Dùng official math functions để tính error_1, error_2, Lambda, E_gap và lambda effective.
3. Xây objective có quantization-aware forward pass. Không tối ưu Lambda độc lập nếu T/Q tăng hoặc error sau rounding vượt ngưỡng.
4. Tạo multi-seed refit trên W/H2_I và factorization components; mỗi seed ghi đầy đủ objective, constraint và checkpoint.
5. Thử rank/shape reduction chỉ khi tính được trade-off của ANGLE lookup, QROM batch count, persistent qubits và shared temporary workspace.
6. Mỗi checkpoint phải được quantize theo đúng word width, tái tạo angle words, sinh lại tất cả loader phù hợp và kiểm tra pairing loader–word table.
7. Kiểm tra official thresholds: error_1 ≤20 mHa, error_2 ≤20 mHa, Lambda >49.0, E_gap >3.914898; mỗi ANGLE circuit ≤128 qubit. Dùng strict inequality đúng theo verifier.
8. Tính T_total/Q_total/lambda_eff bằng official functions rồi mới chọn candidate.

**Không được:** thay NPZ nhưng giữ loader từ factorization cũ; giảm brot bằng shift/naive rounding rồi giả định error còn hợp lệ; lấy projected Lambda thay official cost.

---

## 4. Track B — DQI decoder

DQI có trọng số qubit bình phương:

\[
Cost_{DQI}=R(\epsilon_+)Q^2T
\]

Đây là lý do cần đồng thời quan tâm Q, T và failure rate. DQI hiện tại là artifact manwithacat-150k SHA f6b555..., 890Q, không phải DQI v60 SHA 4471....

### B0. Notebook audit — qcc-150k-dqi-anatomy.ipynb

**Mục tiêu:** phân tích đúng DQI của portfolio 28.24094.

Các bước:
1. Nạp đúng baseline ZIP/manifest và kiểm SHA DQI.
2. Parse KMB: Q, classical bits, op count, CCX/CCZ/CSWAP, HMR, controlled regions, measurement feedback, maximum IDs.
3. Xác định 840 syndrome qubit bắt buộc và workspace thực tế; không giả định mọi 50 qubit còn lại có thể xóa.
4. Tạo opcode/stage profile. Nếu không có generator/source tương ứng, dùng subtractive attribution hoặc fingerprint subcircuit, ghi rõ giới hạn phương pháp.
5. So sánh fingerprint kernel với DQI v60 và artifact public đã nghiên cứu. Chỉ tái sử dụng chứng minh cũ nếu bytes/subcircuit mapping thực sự trùng.
6. Kiểm tra tính thuận/nghịch, syndrome restoration, scratch cleanliness và phase.
7. Tái lập baseline cost: 345,118,737,157.6359 ở salt rỗng và 346,703,820,210.0891 ở notebook-verification; 102,400 shots mỗi salt.
8. Ghi value/phase errors tương ứng 0/0 và 1/0.

**Output:** dqi_150k_anatomy.json, dqi_150k_profile.csv, subcircuit fingerprints và baseline receipts.

### B1. Hoàn tất tensor/kernel search — qcc-150k-dqi-tensor-search.ipynb

Notebook v60 hiện có qcc-v60-dqi-tensor-night.ipynb smoke test 32/400 họ trong khoảng 40 giây, chưa tìm thấy template giảm CCX. Input của nó là DQI v60, không phải current 150k. Do đó:

1. So SHA/fingerprint kernel trong dqi_kernel.json với current DQI.
2. Nếu không khớp, tái trích kernel từ current DQI; không splice template v60 vào current DQI.
3. Nếu khớp chính xác và phép chứng minh còn hợp lệ, tiếp tục full 400/400 family search; log progress, seed, best rank và số candidate đã loại.
4. Với từng candidate, chứng minh đủ tất cả output Boolean, linear terms, constants, phase và inverse splice.
5. Chỉ nhận candidate giảm CCX hoặc Q/cost. Giảm CNOT đơn thuần được lưu như compiler improvement, không phải score improvement.
6. Benchmark trên một occurrence trước, sau đó đếm số occurrence thực sự khớp và ước lượng saving toàn decoder.
7. Không lặp lại phép đổi cơ sở tuyến tính trên hai đầu vào/đầu ra nếu rank invariant đã loại họ 40/41 CCX cũ. Muốn mở lại phải có decomposition family khác, không chỉ permutation/relabel.

**Điều kiện chuyển hướng:** nếu full search không tìm được candidate có saving toàn decoder đủ lớn, đóng nhánh tensor hiện tại và chuyển sang B2.

### B2. Nghiên cứu decoder algorithm — qcc-150k-dqi-divsteps-prototype.ipynb

Đây là nhánh có khả năng tạo khác biệt kiến trúc, nhưng phải qua classical prototype trước khi sinh KMB.

**Giả thuyết nghiên cứu:**
- Thay synchronized Extended Euclidean Algorithm bằng fixed-step polynomial divsteps/Bernstein–Yang-style update để tránh thực hiện mọi sub-step không hoạt động.
- Nghiên cứu polynomial half-GCD/divide-and-conquer nếu số phép nhân đa thức tổng thể giảm sau khi tính chi phí reversible.
- Tối ưu cách lưu lịch sử branch/degree/discrepancy để phép tính đảo ngược không làm Q tăng quá nhiều.
- Tối ưu GF(2^12) multiplication/inversion chỉ khi tìm được rank hoặc circuit construction tốt hơn artifact hiện tại; không mặc định tower-field implementation mới sẽ thắng.

**Các pha triển khai:**
1. Classical reference: xây decoder cổ điển độc lập, kiểm tra RS(4095,4025), tối đa 35 symbol errors và edge cases.
2. Fixed schedule: chứng minh số bước và invariant của divsteps; xác định state cần giữ để mỗi bước khả nghịch.
3. Reversibility proof: chỉ rõ branch bits, degree, discrepancy, quotient và thông tin cần uncompute.
4. Cost model: ước lượng số phép nhân GF, controlled multiply, inverse, swap, workspace và lịch sử.
5. Circuit prototype: biên dịch một bước hoặc một block nhỏ sang KMB; test forward/inverse.
6. Full decoder: chỉ xây khi cost model dự báo tốt hơn current DQI.
7. Official verification: 102,400 shots mỗi salt; lỗi value/phase không tệ hơn baseline ở từng salt.

**Mốc toán học để phân bổ công sức:**
- Q hiện tại 890, trong đó 840 syndrome qubit là input bắt buộc; workspace danh nghĩa là 50 qubit.
- Nếu chỉ giảm Q từ 890 về 840, cost Q² giảm tối đa khoảng 10.92%, vẫn không đủ mức 16.58% cần nếu chỉ DQI đưa GM lên 30.
- Nếu đạt Q=840 và R không đổi, T vẫn cần giảm thêm khoảng 6.35% để DQI một mình đủ đưa GM lên 30.
- Đây là lower-bound planning estimate; verifier mới quyết định Q/T/R thật.

### B3. Acceptance cho DQI

- Chạy đúng 102,400 shots trên salt rỗng và notebook-verification.
- Candidate errors không vượt baseline theo từng loại; không đánh đổi phase error để giảm value error.
- Cost giảm ở salt rỗng và không tăng ở salt phụ.
- Ghi Q, static/mean Toffoli, R, value errors, phase errors, seed/salt và circuit SHA.
- Chỉ thay DQI member trong portfolio; không thay Invsqrt/chemistry trong cùng notebook.
- Nếu candidate có lợi ích chỉ ở một salt hoặc failure rate tăng, không tự chọn bằng GM default; giữ baseline và phân tích thêm.

---

## 5. Track C — Invsqrt

Current artifact: SHA **acc7b9c86b4f65c0204194779a85d2c6b6631538316ffab2091c416a178f60a0**, 44Q, cost 74,361.66973599327.

### C0. Đóng nhánh 43Q cũ

Notebook [qcc-150k-invsqrt43-frontier.ipynb](notebooks/experiments/qcc-150k-invsqrt43-frontier.ipynb) đã kiểm:
- 2,932/2,932 gaps.
- 335 full-domain cut fits chồng lấn vùng focus.
- Relaxed MILP lower bound ít nhất 107 CCX so với ngân sách 20.
- Greedy/partial allocation không tạo candidate 43Q; partial circuit vẫn 44Q.
- Full-domain replay PASS chỉ cho partial 44Q, không phải 43Q candidate.
- Không có official candidate verifier receipt; ZIP đầu ra là baseline fallback.

**Quyết định:** không tăng MAX_GAPS và không lặp lại cùng affine/quadratic pebbling search. Kết quả này chỉ đóng family search/budget đã thử, không chứng minh mọi cách đạt 43Q là bất khả thi.

### C1. Notebook phân tích hiện tại — qcc-150k-invsqrt-anatomy.ipynb

1. Nạp đúng SHA hiện tại; parse KMB và xác nhận 44Q.
2. Lấy official verifier receipt để ghi worst error/tolerance, phase margin, rotation count, Toffoli-equivalent và số shots.
3. Không dùng worst-error 0.9994556025 của Invsqrt v60 cũ làm số liệu của artifact manwithacat-150k nếu chưa đo lại.
4. Profile arithmetic stages, multiplication widths, truncation points, table lookup, normalize/denormalize, phase and uncompute.
5. Lập bảng cost contribution từng stage; tách CCX, CCZ, CSWAP, T/rotation cost.

### C2. Classical approximation research — qcc-150k-invsqrt-minimax-design.ipynb

**Mục tiêu:** tìm representation khác, không phải surgery trên cùng circuit.

Các hướng:
- Piecewise minimax approximation với partition không đều.
- Joint optimization số interval, polynomial degree, coefficient precision và truncation.
- Fixed-point arithmetic với bit-width khác nhau theo từng intermediate.
- Exact integer rounding/interval arithmetic để chứng minh phase error.
- So sánh polynomial, rational approximation hoặc range-reduction nếu có reversible implementation khả thi.

**Bắt buộc:**
- Miền x = 1..3,133,452.
- Tolerance phase đúng theo verifier: 2^-24 / sqrt(x) turns.
- Kiểm toàn miền bằng exact/high-precision integer model; không chỉ random sample.
- Ghi worst-case x, signed error, normalized error/tolerance và margin.
- Tính cost mô hình cho Q × C, với C theo đúng Toffoli/T/rotation pricing.

### C3. Circuit compiler — qcc-150k-invsqrt-compiler.ipynb

Chỉ triển khai nếu C2 tìm được approximation có lợi ích dự kiến đủ lớn.

- Sinh KMB từ model đã chọn.
- Bảo đảm input x được phục hồi, scratch về 0 và phase đúng.
- Kiểm tra mọi input trên classical exact model trước official verifier.
- Đo Q theo số qubit declared của circuit, không dùng peak-live thay thế.
- Official verifier: 200,540,928 shots theo contract.
- Candidate phải có cost <74,361.66973599327 và không gây regression khi ghép portfolio.

**Mốc nếu Invsqrt là task duy nhất đưa GM lên 30:** cost ≤62,033.15678124123. Nếu giữ 44Q, C phải giảm từ khoảng 1,690.038 xuống ≤1,409.844 Toffoli-equivalent/shot. Nếu đạt 43Q, C tối đa khoảng 1,442.632. Đây là ngưỡng planning, không phải lời hứa khả thi.

---

## 6. Track D — Portfolio integration và final verification

Notebook tích hợp dự kiến: qcc-150k-portfolio-integration.ipynb.

**Input:**
- Baseline ZIP/manifest 28.24094.
- Một hoặc nhiều candidate đã có official task receipt.
- Report của từng branch.

**Quy trình:**
1. Xác minh baseline 18 member.
2. Với từng candidate, xác minh parent baseline SHA, task member SHA và report source.
3. Chỉ nhận candidate có official_verified=true.
4. Ghép từng task vào baseline. Chemistry thay đúng 16 member chemistry; DQI thay dqi.kmb; Invsqrt thay invsqrt.kmb.
5. Kiểm tra mọi member ngoài task không đổi SHA.
6. Tạo ZIP đúng 18 member và đúng path /kaggle/working/submission.zip.
7. Chạy official verifier trên portfolio cuối cho cả ba task theo shot counts:
   - Invsqrt: 200,540,928.
   - DQI: 102,400 cho mỗi salt đã chọn.
   - Chemistry: 78,080 cho mỗi salt đã chọn.
8. Tính GM từ cost thực của cùng portfolio; tính default và alternate riêng.
9. Kiểm tra license/NOTICE/provenance.
10. Ghi ZIP SHA256, manifest, report và kết luận. Không tự cập nhật best public nếu chưa có xác nhận nộp.

Nếu hai candidate được phát triển độc lập, không ghép ngay dựa trên GM riêng. Ghép lần lượt, chạy lại portfolio verification sau mỗi lần ghép để phát hiện tương tác, mismatch hoặc regression.

---

## 7. Thứ tự triển khai và phụ thuộc notebook

| Thứ tự | Notebook | Phụ thuộc | Kết quả bắt buộc |
|---|---|---|---|
| 1 | qcc-150k-chemistry-structure-audit.ipynb | Baseline 28.24094 + competition data | chemistry_audit.json, 15-loader profile, structural checks |
| 2 | qcc-150k-chemistry-semantic-mapping.ipynb | A0 structural PASS + exact 16-member chemistry manifest + official runtime | R/B/C axis report, 15 independent loader replays, exact loader-to-edge mapping |
| 3 | qcc-150k-chemistry-qrom-synthesis.ipynb | A0b semantic mapping PASS | Candidate loader/QROM + equivalence report + official chemistry receipts |
| 4 | qcc-150k-maoxin-portfolio-comparison.ipynb (A0c) | A0 baseline + Maoxin artifacts | Dual-salt candidate receipts and exact 18-member hybrid package |
| 5 | qcc-150k-dqi-anatomy.ipynb | Baseline 28.24094 | Current DQI profile/fingerprints and baseline receipts |
| 6 | qcc-150k-dqi-tensor-search.ipynb | B0; only reuse exact kernel proofs | Full search progress and candidate or explicit no-candidate |
| 7 | qcc-150k-dqi-divsteps-prototype.ipynb | B0; can run independently of B1 | Classical correctness + reversible cost model + small KMB prototype |
| 8 | qcc-150k-invsqrt-anatomy.ipynb | Baseline 28.24094 | Current artifact profile and official error margins |
| 9 | qcc-150k-invsqrt-minimax-design.ipynb | C1 | Exact full-domain approximation and cost screen |
| 10 | qcc-150k-invsqrt-compiler.ipynb | C2 passes cost gate | KMB candidate + official invsqrt receipt |
| 11 | qcc-150k-chemistry-factorization-refit.ipynb | A0/A0b/A1 results show factorization bottleneck | Quantization-aware NPZ/loaders + official chemistry receipt |
| 12 | qcc-150k-portfolio-integration.ipynb | At least one verified candidate | Full portfolio ZIP, all receipts, GM and manifest |

**Ưu tiên thực thi:** chạy A0b semantic mapping ngay sau A0; A1 chỉ bắt đầu khi A0b PASS. A0c là nhánh so sánh portfolio độc lập, không thay thế baseline và không chặn A1 nếu A0b đã chứng minh mapping. B0/C1 có thể chạy song song trên baseline 28.24094. B1 chỉ bắt đầu sau khi chứng minh tensor/kernel mapping đúng current DQI. C2 chỉ bắt đầu sau C1.

---

## 8. Decision gates — quyết định tiếp tục hay dừng

### Chemistry
- A0 không parse được: dừng synthesis, sửa audit trước.
- A0b chưa PASS 15/15 loader replay hoặc axis/mapping check: dừng A1; không suy ra mapping từ shape arithmetic đơn thuần.
- Candidate chỉ giảm CNOT: không chạy full verifier.
- Candidate giảm loader CCX nhưng tăng Q_total hoặc không giảm official T/Q: loại.
- Candidate không tái tạo đúng word/phase: loại.
- Candidate PASS cả salts và cost giảm: lưu làm chemistry candidate.
- A1 không có candidate: chuyển A2 chỉ khi có giả thuyết factorization mới; không lặp gauge/P2A cũ.

### DQI
- Kernel fingerprint khác current: không dùng template v60.
- Tensor search 400/400 không giảm cost-relevant gates: đóng family này.
- Divsteps classical prototype sai: dừng trước KMB.
- Reversible history làm Q tăng đến mức cost xấu: đổi thuật toán/schedule trước khi build full decoder.
- Candidate phải có errors no worse ở từng salt.

### Invsqrt
- Không có approximation giảm error/cost trong full domain: không build KMB.
- Cost model không thể tiếp cận mục tiêu theo phân bổ GM hiện tại: chuyển công sức sang DQI/chemistry.
- Không lặp lại 43Q affine/quadratic pilot với cùng representation.

### Portfolio
- Chỉ official_verified mới được đưa vào integration.
- Chỉ full portfolio verifier PASS mới được tạo bản nộp cuối.
- Chỉ người dùng xác nhận public score mới cập nhật best public.

---

## 9. Yêu cầu cập nhật nhật ký và bàn giao agent

Sau mỗi notebook run, cập nhật [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md) trong cùng thay đổi:
- ngày, notebook path, Git blob/version, Kaggle run ID;
- baseline run và baseline ZIP SHA;
- input datasets/versions và SHA;
- task, candidate SHA, parent SHA;
- seed/search budget, số candidate đã screen;
- equivalence result và phản ví dụ;
- official verifier status, shots, salt, cost, Q/T/errors;
- default/alternate GM, ZIP SHA và manifest;
- public score chỉ khi đã nộp và có xác nhận;
- kết luận: accepted / rejected / no candidate / verifier failed / fallback.

Mọi agent mới phải đọc toàn bộ EXPERIMENT_LOG.md, sau đó đọc kế hoạch này và notebook best trước khi sửa code. Nếu plan khác với log mới, log và bằng chứng verifier thắng; cập nhật plan trước khi triển khai tiếp.

---

## 10. Trạng thái hiện tại và bước làm ngay

- Best public: **28.24094**.
- Best local receipt GM default: **28.240963175903506**.
- Target: **30+**.
- Invsqrt 43Q affine/quadratic: **đã đóng family search**, không có candidate.
- DQI tensor v60: **chỉ smoke 32/400**, không áp dụng mặc định cho DQI 150k.
- P1B/P3A: **baseline cũ hoặc thiếu report**, không dùng làm kết quả trên baseline mới.
- A0 structural audit: **PASS** trên run `chem-a0-75c6602ac4`; 16/16 chemistry hashes và 15/15 KMB loaders.
- A0b semantic mapping: **notebook đã tạo, chưa chạy trên Kaggle**; mapping hypothesis K=15, J=5, brot=8 cần replay chính xác.
- Chemistry QROM synthesis: **chưa triển khai trên current 28.24094**.
- DQI current anatomy/divsteps: **chưa triển khai trên current 28.24094**.
- Invsqrt minimax redesign: **chưa triển khai trên current 28.24094**.

**Bước đầu tiên duy nhất cần làm:** chạy [qcc-150k-chemistry-semantic-mapping.ipynb](notebooks/experiments/qcc-150k-chemistry-semantic-mapping.ipynb) trên Kaggle với đúng baseline 28.24094 và official competition data. Chưa tạo QROM J-sweep hoặc candidate compiler cho tới khi 15 loader replay khớp chính xác angle_words/tree_edges và R/B/C axes được xác nhận.


---

# Lịch sử kế hoạch cũ — chỉ dùng để truy vết

Các giả thuyết và ngưỡng trong phần này thuộc các baseline trước 28.24094. Không dùng chúng làm chỉ dẫn triển khai hiện tại nếu chưa tái xác minh trên manifest 28.24094.

## Ngân sách và thử nghiệm tại mốc 28.23498 · 19/11/2026

Đội đã nộp notebook v60 và đạt **28.23498 public** theo xác nhận ngày 19/11/2026, tăng **0.03471** từ 28.20027. Mốc gần **28.30** còn cách **0.06502** điểm. Ngân sách cost bên dưới dùng kết quả verifier Kaggle của lượt `v60-fc105917b4`. Cả ba cost salt rỗng khớp receipt upstream và cho GM **28.234975742976097**. [Kết quả verifier, hash ZIP và manifest](EXPERIMENT_LOG.md#verifier-trên-kaggle-của-đội--v60-fc105917b4).

[Notebook đạt 28.23498](notebooks/best/28.23498.ipynb) · [Notebook đạt 28.20027](notebooks/best/28.20027.ipynb) · [Receipt v60](https://www.kaggle.com/api/v1/kernels/output/download/koushikrudra/qcc-v60-frontier-verified/receipt.json)

### Hai lượt Kaggle có thể chạy cùng buổi tối

| Ưu tiên | Notebook | Cấu hình và dấu hiệu kiểm tra |
|---|---|---|
| 1 | [DQI tensor](notebooks/experiments/qcc-v60-dqi-tensor-night.ipynb) | 45 phút tìm kiếm mặc định. Kiểm đa thức Boolean trên mọi dây và hash sau khi đảo ghép. Đọc `dqi_tensor_night.json`. |
| 2 | [Chemistry gauge](notebooks/experiments/qcc-v60-chem-gauge-night.ipynb) | 45 phút tìm kiếm mặc định. Phép quay nhóm 3–6 cột có kiểm Gram và giữ tất cả word angles. Đọc `chem_gauge_night.json`. |

Khi quay lại các nhánh này, chạy ở hai phiên Kaggle CPU. Mỗi phiên gắn competition và output 28.23498 của đội hoặc ZIP v60 đã lưu. Cả hai dùng cùng đối chứng `v60-fc105917b4`. Khi có ứng viên, notebook tự chạy verifier ở salt rỗng và `notebook-verification`. Chỉ trạng thái `verified_improvement` mới có ZIP từ lượt mới. So GM salt rỗng ở cùng độ chính xác hiển thị với 28.23498 trước khi dùng lượt nộp. Nếu cả hai nhánh giảm cost, ghép hai member đã xác minh và kiểm SHA từng thành phần trước khi tạo một bộ nộp chung.

Nếu cả hai báo `no_screened_candidate` hoặc `no_verified_cost_improvement`, bước tiếp theo là thử tạo lịch dùng chung tích giữa các khối DQI có cùng đầu vào, đồng thời tái tổng hợp chuyển tiếp của hai loader chemistry theo bảng góc v60. Ưu tiên đo mức giảm trên toàn task. Đối với invsqrt, mở lại 43Q khi có bản biểu diễn chuẩn hóa khác giải quyết khoảng sống 1.671–2.554.

### Ngân sách cost từ v60

GM mới bằng GM v60 chia cho căn bậc ba của tích ba tỷ lệ cost mới/cũ. Các cột cost ở mỗi hàng là **ba phương án độc lập**, mỗi lần chỉ một task thay đổi.

| Mốc GM | Cần giảm nếu chỉ một task | Cost invsqrt tối đa | Cost DQI tối đa | Cost chemistry tối đa |
|---|---:|---:|---:|---:|
| 28.30 | 0.688% | 73,872.15 | 342.862 tỷ | 292.616 triệu |
| 28.50 | 2.764% | 72,327.83 | 335.694 tỷ | 286.499 triệu |
| 29.00 | 7.707% | 68,650.87 | 318.628 tỷ | 271.934 triệu |
| 30.00 | 16.632% | 62,012.07 | 287.816 tỷ | 245.637 triệu |

Với salt `notebook-verification`, DQI có một lỗi giá trị trên 102,400 shots và GM đối chứng là **28.19188560**. Nếu chỉ giảm cost DQI, mức giảm cần để đạt 28.30 ở cấu hình này là **1.142%** so với **0.688%** ở cấu hình salt rỗng. Khi đánh giá ứng viên DQI, so số lỗi giá trị/pha và cost với đúng lượt đối chứng ở từng salt.

### Thứ tự chạy và quyết định

| Ưu tiên | Thí nghiệm | Tiêu chí quyết định |
|---|---|---|
| 1 · Nộp v60 **(đã đạt 28.23498)** | Lưu notebook đã nộp làm đối chứng cho các pilot. | Run `v60-fc105917b4` đã chọn v60 cho cả ba task, khớp cả 18 hash và có 5 lượt verifier PASS. |
| 2 · Invsqrt, pilot 43Q **(đã chạy)** | [Notebook pilot](notebooks/experiments/qcc-v60-invsqrt43-pilot.ipynb) thử giải tính rồi tính lại dây tạm trong các khoảng nghỉ của v60. | Chưa có ứng viên 43Q. Chỉ riêng đoạn 1,671–2,554 cần ít nhất **41 CCX thêm vào** trong tập biểu thức đã tìm được, so với **19** cho mục tiêu 28.30 ở salt kiểm tra. Mở lại hướng 43Q khi có thay đổi biểu diễn chuẩn hóa hoặc tái tổng hợp khối số học. |
| 3 · DQI, một buổi pilot 90 phút | Dùng 42 bộ ba dạng tuyến tính và 36 đa thức đầu ra từ `dqi_kernel.json`. Thử phân rã song tuyến ít tích hơn hoặc dùng lại tích giữa hai khối kề nhau. So ánh xạ cả 36 đầu ra cho mọi đầu vào bằng hệ số đa thức nhị phân, kể cả phần tuyến tính. Kết quả kiểm hạng đã loại phương án chuyển hai khối 40/41 CCX sang họ 42 CCX chỉ bằng đổi cơ sở khả nghịch trên từng không gian. Tìm phân rã mới hoặc tích dùng chung qua nhiều khối. | Một bản ≤41 CCX đạt tương đương là điều kiện thử nhân rộng. Tính số vị trí thực sự khớp và cost cả decoder. Nếu chỉ tiết kiệm 1 CCX × 239 lần, mức lý tưởng là 28.24113. Để một họ này tự lên 28.30 cần khoảng 11 CCX/lần với giả thiết mọi vị trí thực thi, Q và R giữ nguyên. Nếu sau pilot chỉ giảm CNOT, giữ kết quả phân tích và chuyển sang họ kernel khác hoặc chemistry. |
| 4 · Chemistry, thử bộ sinh loader mới trong 60–90 phút | Giữ NPZ v60, chọn hai batch 0 và 1 làm pilot. Thử phân hoạch bit địa chỉ và tái tổng hợp nhiều đầu ra cùng lúc. Đo cả hai chiều chuyển tiếp giữa batch cũ/mới trên 1,220 địa chỉ, cộng phase HMR và cleanup. Mở rộng sang 15 loader khi có bằng chứng. | Định lượng theo toàn block encoding. Với T=14,706, Q=427 và lambda giữ nguyên, mục tiêu chemistry −4% cần tiết kiệm ít nhất **295 Toffoli/pass**. Dừng nhánh nếu lợi ích chỉ đến từ dùng loader của bảng góc khác hoặc tăng Q làm mất lợi ích T. |

Các thời lượng là ngân sách tìm kiếm đề xuất. Thời gian chạy verifier tính riêng. Ở pilot DQI, 239 khối chỉ chứa 10,038 CCX tĩnh. Mục tiêu DQI −6% cần khoảng 21,952 Toffoli thực thi/shot nếu R và Q cố định. Muốn lấy đủ phần DQI phải tìm thêm các biến thể của kernel, tối ưu nhiều họ, hoặc giảm cả width. Benchmark của khối 42 CCX cho phép kiểm tra bộ biên dịch trước khi chi thời gian cho toàn decoder.

Để thử một phân rã mới, gắn JSON tên `dqi_template_candidate.json` với `source_family` bằng hash 64 ký tự và `ops` là danh sách cặp [opcode, danh sách wire ID]. ID dây theo thứ tự xuất hiện trong kernel. Notebook chỉ ghép khi phép tính trùng trên 36 đầu ra và số CCX giảm. Nó đảo phép ghép để kiểm SHA gốc rồi chạy verifier DQI cả hai salt cho ứng viên.

**Kịch bản phối hợp cho 30+.** Invsqrt giảm 8%, DQI giảm 6% và chemistry giảm 4% thì GM khoảng **30.04174**. Nếu chia đều, mỗi task cần giảm **5.8834%** để đạt 30.00. Mỗi lần có receipt mới, thay cả ba cost thực vào công thức. Các mốc này là tiêu chí phân bổ công sức. Kết quả trình bày trong nhật ký mới xác định tiến độ đã đạt.

**Các phép thử đã đóng ngày 19/11.** Bỏ từng rotation trong bốn góc nhỏ nhất đều khiến biên sai số âm trên toàn miền đã screen. Thêm 1–3 parity vào invsqrt làm chi phí tổng hợp tăng. Nén CNOT trên kernel DQI thành công về kích thước mạch nhưng giữ 42 CCX. Bộ nạp của prvsiyan có vài batch ít CCX hơn nhưng không tái tạo được bảng v60 khi thử hai chiều. Chỉ mở lại những hướng này khi có giả thuyết mới thay đổi thành phần cost được chấm.

## Lịch sử kế hoạch đến 18/11/2026

Phần dưới lưu giả thuyết, ngân sách và phép tính tại từng mốc cũ.

## Quyết định ngày 18/11/2026

Best public của đội là **28.15096**. Dùng invsqrt mới của Maoxin123 trong notebook Asterios Panoras làm điểm xuất phát cho thử nghiệm tiếp theo. Nhập từng thành phần vào quy trình kiểm chứng hybrid, sau đó tự viết bộ sinh lịch tính. Điểm **28.20041** do người dùng thấy trên Kaggle. Liên kết hiện dẫn tới notebook v23 có tiêu đề **28.20043**. Từ ba cost thực trong receipt upstream, GM là **28.2004255183**. Chưa có lượt nộp của đội cho bộ này. Mốc top 50 phụ thuộc thời điểm.

### Vì sao chỉ cần nhập invsqrt trước

| Task | Hybrid, cost tham chiếu | Receipt Asterios | GM khi thay lần lượt |
|---|---:|---:|---:|
| invsqrt | 74797.365357 | 74405.672384 | 28.200271 |
| DQI | 346409762292.72 | 346404203610.11 | 28.200421 |
| dfthcsos | 294642299.76 | 294642170.57 | 28.200426 |

Hai task chưa thay ở mỗi hàng giữ cost từ bộ trước. Cột cuối là phép tính trên receipts upstream. Cột DQI dùng score quan sát được (0 value và 0 phase error trong 102400 shots), kể cả khi công thức hiển thị trong notebook quy đổi về 0 lỗi. Invsqrt đem lại khoảng 99.69% phần tăng GM này. Từ v23, `INV_B64` giải nén thành 178411 byte, SHA256 `d0227f3c548ae7f1a409159a143cf4a401de56a2414a5230a3efc4b38e0a8160`. Mạch DQI có hash `5f901c55…`, NPZ có hash `4d63be3d…`; receipt ghi đủ 18 hash. Nguồn v23 có SHA256 `54094304fb55cc6cab244893ec82e64f652bb0de12fc40988fe240fc90de149c` (chuỗi source UTF-8 của API). SHA256 của receipt đã đọc là `f58621bbb05fc85c7bc956e8a98b4abf4be20211c5ba18ee15ebfd0c2a70ae59`.

[Notebook v23, run 371053062](https://www.kaggle.com/code/asteriospanoras/qcc-28-20043-lb-what-works-what-fails-and-why?scriptVersionId=371053062) · [Receipt của tác giả](https://www.kaggle.com/api/v1/kernels/output/download/asteriospanoras/qcc-28-20041-lb-what-works-what-fails-and-why/receipt.json) · [Nhật ký của đội](EXPERIMENT_LOG.md)

### Lượt 1 — Tái lập tối thiểu

1. Dùng ZIP hybrid đã nộp làm đối chứng khi có. Đọc manifest 18 member và receipt đúng hash. Nếu cần dựng lại, dùng các nguồn đã ghim của hybrid, ghi rõ đây là bản tái lập. Tài liệu lịch sử có cost upstream nên ngưỡng cuối cần hiệu chỉnh theo số đo thực tế.
2. Chỉ thay `invsqrt.kmb` bằng bytes giải nén từ v23. Kiểm full SHA, so 17 member còn lại theo hash, chạy verifier chính thức invsqrt 200540928 shots. Kiểm toàn portfolio theo quy trình hybrid. Ghi chi phí thật, các salt, hash ZIP. Dự phóng riêng cho lượt này là 28.20027. Nếu đầu vào khác hash hoặc không PASS, giữ bộ đối chứng và ghi lý do.
3. Nếu muốn đối chiếu nguyên bộ v23, lấy DQI và bộ chemistry từ `junmiaotiao/qcc-frontier-20261118w`. Thử từng task khi có đủ hash, ghép NPZ với 15 loader đã xác minh và so hash sau ghi NPZ. Chỉ đổi DQI khi có PASS, chi phí thực và số lỗi trên các salt đã ấn định. Bước này chỉ thêm khoảng 0.000155 GM so với lượt chỉ thay invsqrt; có thể làm sau pilot 43Q. Nếu dùng trực tiếp v23, đặt `WRITE_SUBMISSION=True` để xuất ZIP vào working; mặc định notebook viết vào `/tmp`. Khi dùng quy trình của đội, xuất đúng `/kaggle/working/submission.zip`.

### Lượt 2 — Bộ sinh lịch tính invsqrt của đội

Mục tiêu trên đủ bộ v23 là cost invsqrt khoảng **73623.0** nếu hai task kia đứng yên. Ở 44Q, cần giảm khoảng **17.8 Toffoli-equivalent/shot**. Ở 43Q, tổng chi phí cổng được tăng tối đa khoảng **21.1 đơn vị/shot** (1.249%) so với 1691.038 hiện tại. Tính lại hai ngưỡng từ receipt của portfolio được chọn ở lượt 1. Ví dụ, 43Q với +1% chi phí cổng cho GM khoảng 28.32326 trên đủ bộ v23.

- **Đo trên đúng mạch.** Bộ đọc KMB của P2B giải mã và mã hóa lại `d0227f3c…` khớp từng byte. Mạch có 44 qubit, 22 qubit thanh ghi x, 20526 lệnh, 1517 CCX, 32 CCZ và 48 lệnh rotation tĩnh. Receipt cho 33 fine rotations/shot và trường hợp sát ngưỡng nhất là x=231. Phân tích tĩnh bảo thủ đã làm trên file này thấy 448 đoạn chưa chứng minh được qubit tạm nào sạch (7988 vị trí sau lệnh, đoạn dài nhất 884). Cách đếm: bắt đầu với 22 dây tạm bằng 0, giữ 22 dây x dành riêng, lan truyền trạng thái chắc chắn bằng 0 qua các cổng, công nhận reset/HMR vô điều kiện ở ngoài khối PUSH, gộp các vị trí liên tiếp có đủ 44 dây chưa giải phóng. Đây là cận bảo thủ, số đoạn có thể giảm khi phân tích nhánh và quan hệ XOR.
- **Pilot đề xuất.** Dành 20 phút dựng graph phụ thuộc giá trị, pha, bit đo và khoảng sống theo nhánh, gộp các đoạn lặp theo cấu trúc. Trong 40 phút kế, chọn 2–3 họ đoạn chiếm phần lớn đỉnh để thử giải phóng sớm và tính lại hoặc dời phép tính qua các lệnh độc lập. Sinh biến thể bằng script có seed, version và danh sách phép đổi. Phải xử lý đủ mọi đỉnh để thực sự xuất mạch 43Q. Đếm lại width trên mạch đã ghi và ước lượng cả Toffoli lẫn rotation synthesis theo tần suất thực thi. Các thời lượng là ngân sách sàng lọc, không gồm full verifier.
- **Chọn ứng viên.** Screen trên toàn miền 3133452 giá trị x và các luồng đo cố định, kiểm pha, thanh ghi x và ancilla cleanup. Ghi phản ví dụ, gồm x=231 khi tái hiện đối chứng. Full verifier trên bytes cuối cho ứng viên tốt nhất; dùng receipt với số shots và SHA khớp. Nếu còn 44Q mà giảm cost, vẫn giữ ứng viên. Nếu hết pilot mà width hoặc cost chưa cải thiện, lưu danh sách đỉnh chặn và chuyển sang nhánh chemistry. Những kết quả âm về LP hoặc bỏ rotation trong §8 của Asterios áp dụng cho các hash cũ họ đã quét.
- **Đo đóng góp riêng.** Chạy cùng runtime theo thứ tự hybrid → chỉ đổi invsqrt upstream → chỉ thêm lịch tính tự sinh → ghép chemistry nếu thắng. Với mỗi dòng ghi hash cha/con, source + seed/phiên bản trình sinh, Q, chi phí cổng/shot, cost, margin, GM theo receipt, điểm public khi nộp. Phần cải thiện của đội bắt đầu từ phép so với invsqrt upstream trên cùng portfolio.

### Lượt 3 — Ghép hai cải thiện nhỏ nếu 43Q chưa đủ

Từ 28.20041 lên 28.30 cần giảm khoảng **1.052% cost một task**, hoặc khoảng **0.5274% trên mỗi task trong hai task**. Ví dụ invsqrt −0.6% và chemistry −0.5% cho GM khoảng 28.3043. Chỉ dùng dự phóng này khi giữ DQI cố định.

Thử bộ sinh loader của đội cho 1–2 loader tốn nhất. Giữ nguyên bảng góc trước, tìm cách chia sẻ tích Boolean giữa các bit đầu ra, tính cả cổng tạo và dọn ancilla. Kiểm đủ 2048 địa chỉ và pha/cleanup, sau đó đếm hai lượt ANGLE và Q toàn task bằng runtime. Với T=14706, nếu Q và lambda_eff giữ nguyên, cần tiết kiệm khoảng **37 Toffoli/pass** để giảm 0.5% cost chemistry; nếu muốn đạt mục tiêu chỉ bằng chemistry thì khoảng **78/pass** trên tổng 15 loader. Pilot 60 phút; chỉ mở rộng khi công thức mới thực sự giảm cost trên loader đã biên dịch. Nếu phải sửa angle words, refit riêng với các góc đã lượng tử hóa và chạy verifier cả bộ. Dừng quét lại các cặp DQI đã khai thác và refit dài trên cùng bảng góc khi chưa có giả thuyết mới.

### Kiểm soát phụ thuộc nguồn ngoài

Giữ dữ liệu chính thức và runtime gắn với verifier. Với mỗi artifact cộng đồng, ghi owner, version, license/NOTICE, hash bytes và task dùng nó. Ưu tiên tối thiểu hóa dependency ở đường chạy dựng ZIP: lượt 1 chỉ cần baseline đã xác minh, invsqrt nhúng và runtime; các dataset vẽ biểu đồ/lịch sử chỉ phục vụ phân tích của upstream. Nếu nguồn mất hoặc đổi, báo theo từng task và dùng thành phần đối chứng đúng hash. Lưu bản vá hoặc trình sinh và kiểm tra tái tạo hash khi có thể. Một portfolio trùng 18 member với đối thủ có cùng đầu vào cho bộ chấm; giá trị của nguồn ngoài là mốc kỹ thuật, còn cách bứt điểm là giảm cost hoặc lỗi trên artifact đội thực sự nộp.

## Kế hoạch lịch sử từ baseline 28.09486

Bản kế hoạch lập ngày 17/11/2026 sau P2B. **P3A đã được triển khai sau khi lập kế hoạch, nhưng người dùng báo điểm public vẫn không đổi.** Trạng thái mới nhất, best đã xác nhận và bằng chứng của từng nhánh nằm ở [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md); đọc tài liệu đó trước khi áp dụng các bước dự kiến ở đây.

Các mục P3B/P3C bên dưới là giả thuyết và ngân sách thử nghiệm, chưa phải kết quả đã xác minh.

## 1. Mục tiêu và nguyên tắc

- Giữ baseline đã nộp thành công **28.09486**; không dựng lại một milestone P0.
- Ưu tiên thay đổi có cơ sở giảm cost toàn task. Mục tiêu đầu tiên là khoảng **1% cost của một task**, chưa phải cam kết kết quả.
- Phân biệt rõ: cải thiện mô hình ước lượng, cải thiện được verifier xác nhận, và điểm public thực tế.
- Không tiếp tục tăng iterations trên cấu trúc cũ chỉ vì optimizer vẫn chạy. Mỗi nhánh phải có giả thuyết mới, phép đo, ngân sách và điều kiện dừng.
- Những cải thiện nhỏ nhưng ổn định vẫn được lưu. Ngưỡng ưu tiên ngân sách không phải ngưỡng loại bỏ mọi cải thiện nhỏ.
- Tái sử dụng notebook, runtime, verifier và đóng gói hiện có. Không tách việc thử nghiệm thành một dự án xây framework.

## 2. Baseline và bằng chứng hiện tại

Nguồn gốc: [boristown — QCC: Gap-3 Residue Repair and C43 Native Compiler](https://www.kaggle.com/code/boristown/qcc-gap-3-residue-repair-and-c43-native-compiler). Dùng bản notebook đã được người dùng chạy, không tự chuyển sang phiên bản upstream mới.

- Notebook baseline đã nộp: [notebooks/best/28.09486.ipynb](notebooks/best/28.09486.ipynb).
- Public score: **28.09486**.
- Local GM đối chiếu: **28.094875356507906**.

| Task | Cost trong lượt salt rỗng | Tài nguyên bản hiện tại |
|---|---:|---|
| invsqrt | 75006.37653863191 | 44 qubit |
| dqi | 347375470571.73334 | 890 qubit |
| dfthcsos | 294762632.0817748 | T = 14712; Q = 427; lambda_eff = 46.92160235009843 |

| Thành phần baseline | SHA-256 |
|---|---|
| invsqrt.kmb | `f2cdab0b7afc2e76aca12451113ef618e6f7e575a35a29f58264602dafb48726` |
| dqi.kmb | `ccc2ab84ed713901c5642c58890fc664a16a4842c1ebdc80edb56b11c96d6c8d` |
| dfthcsos/submission.npz | `bdae290f5d6ba5282d3c91c9d4c96479c6dce8c161a8dbf92332a38723dd935b` |

Giữ manifest đủ 18 thành phần từ notebook; ba hash trên không thay thế manifest đầy đủ. Giữ attribution, LICENSE và NOTICE của các nguồn kế thừa.

### Kết quả P1–P2 và phạm vi kết luận

| Nhánh | Quan sát | Quyết định |
|---|---|---|
| P1A — DQI compiler | Các phép rewrite đã thử không sinh candidate giảm cost | Tạm dừng cùng bộ mẫu; chưa kết luận DQI hết dư địa |
| P1B — ANGLE loader | Các phép tối ưu đã thử không giảm chi phí | Không tiếp tục quét lại cùng mẫu trên cùng artifact |
| P2A — refit W/H2_I | Chemistry cost 294762631.41066974; local GM 28.09487537782971; tăng khoảng 2.13e-8; public vẫn 28.09486 | Dừng refit dài trên cấu trúc và cách khởi tạo hiện tại |
| P2B — invsqrt | Kết thúc `no_screened_improvement`; không có candidate chạy verifier chính thức | Chuyển sang thay cấu trúc; không coi screen là bằng chứng bất khả thi |

[P2A notebook](notebooks/experiments/qcc-p2a-chemistry-refit.ipynb) có ngân sách refit 30 phút; lần chạy đã nhận mất khoảng 40 phút 30 giây cho toàn notebook. [P2B notebook](notebooks/experiments/qcc-p2b-invsqrt-optimization.ipynb) đã chạy khoảng 93 giây. Đây là thời gian quan sát của hai lần chạy, không phải dự báo thời gian P3.

Chi tiết P2B cần giữ khi chọn hướng mới:

- Tái sử dụng dây affine không tìm được cách xuống 43Q; đây không phải chứng minh mọi lịch tính 43Q đều bất khả thi.
- Gộp Toffoli theo phép biến đổi đã triển khai: không giảm cổng.
- Refit các góc hiện có không giảm cost ước lượng.
- Bỏ góc nhỏ nhất không khả thi trong miền refit đã thử; không suy rộng sang mọi biểu diễn.
- Thêm một góc làm margin tốt hơn nhưng tăng số fine rotations từ 33 lên 34; cost ước lượng tăng từ 75006.42554 lên 75121.00655.
- Screen bao phủ mọi x hợp lệ trên hai luồng measurement xác định; không bao phủ mọi nhánh measurement và không thay verifier chính thức.

### Bài học bắt buộc đưa vào P3

1. Công thức dự phóng P2A cũ đã thiếu một lượt ANGLE: phải tính cả forward/reverse. Baseline là **4025 Toffoli/pass, 8050 cho hai lượt, 14712 toàn block encoding**.
2. Q, T và cách làm tròn phải lấy từ runtime chính thức đang gắn với notebook. Không trộn công thức của paper, bản runtime khác hoặc archive lịch sử vào số liệu hiện tại.
3. Không coi tên upstream có “C43” là bằng chứng factorization đang dùng C43. Mảng được đọc trong P2A có `W.shape = (8, 143, 44)`, `H2_I.shape = (8, 44)`.
4. Không báo `verified_improvement` chỉ vì chênh lệch float cực nhỏ. Phải ghi cả độ lớn cải thiện, biên số học và độ ổn định.
5. “Không có candidate mới” là kết quả hợp lệ. Notebook cần nói rõ kết luận và vẫn cung cấp bản submission dự phòng theo mục 7.

## 3. Thứ tự thử nghiệm mới

| Thứ tự | Nhánh | Giả thuyết | Điều kiện chuyển tiếp |
|---|---|---|---|
| 1 | P3A — giảm chiều C | Chi phí tài nguyên giảm đủ bù phần tăng lambda_eff sau refit | Có khả năng tiết kiệm và candidate đạt sai số |
| 2 | P3B — góc và loader cùng tối ưu | Bảng góc khác có thể vừa đạt sai số vừa rẻ hơn khi biên dịch | Đánh giá được cost loader thực tế |
| 3 | P3C — đổi lịch tính invsqrt | Tính lại một số trung gian có thể giảm Q với mức tăng cổng chấp nhận được | Có lịch hợp lệ và tích cost giảm |
| Theo bằng chứng mới | DQI | Tối ưu khối decoder hoặc vòng đời ancilla ngoài các mẫu đã thử | Có khối đích và mức tiết kiệm định lượng |

Không chạy tất cả nhánh một cách máy móc. Mỗi lượt chỉ mở một nhánh; chọn candidate tốt nhất đã kiểm chứng trước khi ghép các cải tiến.

## 4. P3A — giảm chiều factorization chemistry

### 4.1. Sàng lọc tài nguyên trước khi tối ưu

Đọc kích thước từ NPZ thực tế. Giữ R, B, bảng góc và cây Givens trong thí nghiệm đầu; xem xét C = 43 và C = 42 so với C = 44.

Dùng hàm resource chính thức để lập bảng cho từng cấu hình:

- Chi phí ANGLE forward/reverse.
- Chi phí Inner/Outer preparation và các phần còn lại.
- Q toàn task, bao gồm phần đang quyết định giá trị Q.
- T toàn task và tích tài nguyên T × Q.

Các shape thử ở bước này chỉ là phép tính tài nguyên, không phải factorization hợp lệ. Nếu resource phụ thuộc hệ số hay cách compile, ghi rõ giả định và tính lại sau khi có candidate.

Với cấu hình mới có T_new và Q_new, mức lambda_eff hòa vốn là:

```text
lambda_break_even = baseline_cost / (T_new * Q_new)
lambda_for_1pct   = 0.99 * baseline_cost / (T_new * Q_new)
```

Nếu giữ nguyên lambda_eff mà cost không giảm, nhánh đó không còn lý do ưu tiên theo giả thuyết “giảm tài nguyên”. Đây không phải chứng minh cấu hình đó không thể có lambda_eff tốt hơn. Ghi lại và chỉ tiếp tục khi có bằng chứng độc lập cho lợi ích đó.

Nếu C43 không thay đổi resource do ngưỡng rời rạc nhưng C42 có thay đổi, vẫn thử pilot C42. Không bắt buộc mọi cấu hình trung gian đều phải thắng.

### 4.2. Sinh điểm khởi đầu có ý nghĩa

Không chỉ xóa cột nhỏ nhất của W. Khởi đầu bằng tối đa ba cách:

1. Loại thành phần theo tác động dự kiến lên tensor tái dựng, tính cả offset liên quan.
2. Tìm thành phần gần phụ thuộc và nén trên các ma trận thành phần đã tái dựng; dùng phân tích hạng làm khởi tạo, không coi sai số SVD là sai số cuối của verifier.
3. Một khởi tạo khác từ phép gộp/phân phối lại hệ số hoặc nhiễu có seed xác định quanh phương án tốt nhất.

Nếu đổi cơ sở trong chiều C, biến đổi đồng bộ hệ số và offset. Kiểm tra tensor và các đại lượng bất biến trước bước cắt chiều; sau khi cắt, đo lại toàn bộ sai số. Việc đổi cơ sở không bảo đảm lambda_eff giảm.

Giữ `angle_words` và `tree_edges` trong nhánh đầu chỉ khi representation và giao diện vẫn hợp lệ. Đặc biệt, phần một electron phải còn biểu diễn được với các vector đang cố định. Không giữ hash loader bằng mọi giá nếu thay đổi đòi hỏi góc mới; trường hợp đó chuyển sang P3B.

### 4.3. Refit theo hai giai đoạn

- **Khôi phục tính khả thi:** ưu tiên sai số một electron, hai electron, miền E_gap và các điều kiện runtime.
- **Giảm cost:** chỉ sau khi đạt tính khả thi mới tối ưu lambda_eff, đánh giá cùng T × Q của cấu hình mới.

Tái sử dụng các phép co tensor và optimizer P2A khi phù hợp, nhưng bỏ giả định cứng C = 44. Kiểm tra đạo hàm ở kích thước mới bằng vài hướng sai phân hữu hạn; kiểm tra phép chiếu, shape, offset và công thức cost. Không viết lại toàn bộ optimizer nếu không cần.

Điều kiện sai số, E_gap và miền hợp lệ được đọc từ runtime hiện tại. Giới hạn nội bộ phục vụ optimizer phải được phân biệt với yêu cầu chính thức. Không tùy tiện nới điều kiện verifier để đạt candidate.

Lưu best feasible riêng với best infeasible. Không để một bước lambda_eff thấp nhưng sai số vượt ngưỡng ghi đè checkpoint hợp lệ.

### 4.4. Ngân sách pilot và điều kiện dừng

Ngân sách **tìm kiếm ban đầu tối đa 60 phút**, không bao gồm thời gian setup và verifier cuối:

| Phần | Trần ngân sách | Kết quả cần có |
|---|---:|---|
| Resource và khởi tạo | 10 phút | Cấu hình đáng thử, ngưỡng hòa vốn, điểm khởi đầu |
| Thử khả thi | 40 phút tổng | Tối đa 4 pilot, mỗi pilot tối đa 10 phút |
| Tinh chỉnh | 10 phút | Chỉ dành cho best feasible có cost hứa hẹn |

Ưu tiên ba pilot C43 khác khởi tạo và một pilot C42 nếu resource cho thấy có ích. Phân bổ lại khi một cấu hình không có lợi ích tài nguyên; không vượt tổng deadline.

Đây là giới hạn ngân sách thiết kế, không phải cam kết chạy xong trong 60 phút. Ghi riêng thời gian setup, search, verifier và đóng gói; mọi subprocess dài phải có timeout để trần ngân sách có hiệu lực.

Dừng một pilot khi:

- Hết deadline hoặc xuất hiện NaN/Inf, mất tính khả thi nghiêm trọng không phục hồi.
- 20 lần đề xuất liên tiếp không chấp nhận bước nào và không cải thiện vi phạm ràng buộc tốt nhất; chỉ cho tối đa một lần đổi trust/reset trong pilot.
- Candidate khả thi nhưng không có cải thiện cost có ý nghĩa so với độ phân giải số học qua các checkpoint; không lặp RECOVERY đến hết ngân sách chỉ để hoàn thành số vòng.
- Không có xu hướng giảm vi phạm hoặc cost: lưu báo cáo và chuyển sang khởi tạo kế tiếp.

Các ngưỡng dừng là heuristic quản lý ngân sách, không phải chứng minh tối ưu. Ghi rõ lý do dừng.

Chỉ mở đợt tìm kiếm dài hơn nếu pilot cho candidate khả thi giảm khoảng **0.1% cost task trở lên**, hoặc có tiến triển rõ ràng chưa đủ thời gian hội tụ. Không tự kéo dài lần chạy đang diễn ra; ghi đề xuất ngân sách tiếp theo trong báo cáo.

## 5. P3B — tối ưu góc và loader cùng nhau

Mở nhánh khi P3A hết ngân sách mà không có kết quả đáng kể, hoặc bị giới hạn bởi các vector/góc đang cố định.

Thứ tự thử để dễ xác định nguyên nhân:

1. Giữ tree và kích thước factorization; thử sửa một số angle words được chọn theo độ nhạy và khả năng đơn giản hóa loader.
2. Refit hệ số sau mỗi thay đổi góc; kiểm tra sai số trên chính góc đã lượng tử hóa và lưu xuống NPZ.
3. Biên dịch lại loader bị ảnh hưởng, tính cả producer, consumer, cleanup và hai lượt forward/reverse.
4. Khi đã có kết quả, mới mở cách chia batch, thứ tự/tree Givens hoặc kích thước khác. Không thay tất cả cùng lúc.

Không xếp hạng bằng tensor error hoặc số góc khác nhau đơn thuần. Phải đo **lambda_eff × T × Q** theo runtime. Hàm phạt độ phức tạp chỉ giúp chọn ứng viên sơ bộ, không thay cost mạch thực.

Pilot tối đa 60 phút tìm kiếm; không quá 8 sửa đổi bảng góc nhỏ trong vòng đầu. Bắt buộc có compiler tạo loader mới và kiểm tra giao diện trước khi dành thời gian refit dài. Nếu sau 8 sửa đổi không có candidate khả thi giảm cost, dừng họ phép biến đổi đó và ghi chẩn đoán.

Nếu thay góc làm loader đắt hơn, candidate vẫn phải bị loại dù lambda_eff tốt hơn, trừ khi tích cost toàn task thực sự giảm.

## 6. Các hướng dự phòng

### P3C — invsqrt với lịch tính mới

P2B chưa triển khai tìm kiếm đầy đủ các lịch tính lại. Bước mới phải:

- Xác định trung gian gây đỉnh 44Q và các dependency thực, thay vì chỉ đổi tên hoặc nén affine.
- Thử xóa sớm rồi tính lại một số trung gian, theo dõi cả pha và measurement record.
- Đánh giá Q × chi phí cổng hiệu dụng, gồm synthesis của fine rotations.
- Với 44 → 43Q, chi phí cổng hiệu dụng chỉ được tăng dưới 44/43 - 1, tức khoảng **2.326%**, để còn lợi ích khi mọi yếu tố khác giữ nguyên.
- Screen toàn miền x như P2B rồi chạy verifier chính thức cho ứng viên cuối; không coi hai luồng measurement là chứng minh tổng quát.

Đổi cách chia miền hoặc cấu trúc xấp xỉ là một nhánh sâu hơn, cần generator mới; không gộp vào một bản vá nhỏ và không hứa trước thời gian.

### DQI — mở lại khi có khối đích cụ thể

Không tiếp tục quét lại HW-27/cmerge đã thất bại. Chỉ mở khi xác định được cơ hội mới trong số học trường hữu hạn, chia sẻ phép tính hoặc vòng đời ancilla.

Tiêu chí là R(epsilon_plus) × Q² × T. Có ít cổng hơn nhưng tỷ lệ lỗi cao hơn chưa chắc tốt hơn. Giữ ngân hàng phản ví dụ nếu có dữ liệu tái hiện; kiểm tra các seed cố định trước, tập xác nhận riêng sau. Không chọn salt thuận lợi để báo tăng điểm.

## 7. Kiểm chứng và đầu ra notebook

### Cổng chọn candidate

1. **Khôi phục đúng nguồn:** đối chiếu manifest đã có. Không chạy lại baseline đầy đủ như điều kiện bắt đầu tìm kiếm.
2. **Kiểm tra nhanh:** shape, hữu hạn, sai số, phase/cleanup khi liên quan; loại candidate hỏng.
3. **Đọc lại artifact:** mọi số liệu quyết định phải được tính trên file đã ghi và đọc lại.
4. **Đánh giá tài nguyên thực:** tính đúng các lượt loader và các thành phần heuristic; so với baseline cùng runtime.
5. **Verifier chính thức:** candidate có triển vọng phải được chạy verifier không sửa đổi với cấu hình đầy đủ. Không đổi ngưỡng, số shots hoặc seed để tạo kết quả tốt hơn.
6. **Ghép portfolio:** dùng receipt của đúng artifact; chạy luồng kiểm chứng cuối hiện có trước khi công bố portfolio mới.

Cấu hình đã dùng: invsqrt 200540928 shots, DQI 102400 shots, chemistry 78080 verified shots. Đây là cấu hình notebook hiện tại; nếu đổi giao diện/batching, phải đọc cấu hình kiểm chứng chính thức tương ứng, không ép con số cũ lên cấu trúc mới.

Các task không đổi có thể dùng receipt đã có để screen GM, với nhãn `reused_baseline_receipt`. Nếu runtime/input/hash không khớp, receipt cũ không còn đủ.

DQI baseline đã có một lượt salt khác cost 348971057306.39703 với 1 value error, tương ứng GM khoảng 28.05199 khi giữ hai task còn lại. Không diễn giải dao động đó thành cải thiện/hồi quy của chemistry. So sánh chemistry bằng cost của chính chemistry; nếu sửa DQI phải xem độ ổn định của DQI. Cùng salt chưa chắc cùng mẫu khi seed phụ thuộc hash mạch.

### Luôn có đầu ra rõ ràng, tên nộp bài cố định

Notebook triển khai theo plan mới phải kết thúc bình thường với **`/kaggle/working/submission.zip`**, gồm candidate được chấp nhận hoặc baseline dự phòng đúng hash.

- Không thêm P3, timestamp hay run_id vào tên ZIP nộp bài.
- Lưu best candidate riêng; chỉ tạo ZIP cuối từ portfolio đã chọn.
- Không xóa nguồn baseline dự phòng khi bắt đầu thí nghiệm. ZIP từ session trước không phải nguồn tin cậy.
- Dùng file tạm để đóng gói, đọc lại danh sách 18 member và checksum, rồi thay `submission.zip` sau khi kiểm tra thành công.
- Nếu không có candidate tốt hơn, tái đóng gói baseline đúng manifest; báo rõ `baseline_fallback`, không quảng bá là submission cải thiện.
- Nếu thiếu baseline hoặc không thể xác minh đầu vào, báo lỗi cụ thể và không tạo ZIP có vẻ hợp lệ. “Luôn có ZIP” áp dụng cho lượt chạy kết thúc bình thường có baseline đã xác minh, không che lỗi môi trường.

Quy tắc này là thay đổi cần triển khai ở notebook tiếp theo; cập nhật plan chưa sửa hành vi hiện tại của P2B.

### Báo cáo tối thiểu

Ghi `p3a_experiment.json` hoặc tên tương ứng, cùng bảng kết quả hiển thị:

- run_id, cấu hình, seed, hash nguồn/candidate và runtime/input identity.
- Trạng thái tìm kiếm riêng với trạng thái đóng gói.
- R/B/C, error_1, error_2, Lambda, E_gap, lambda_eff và biên hợp lệ.
- T forward/reverse/total, Q, task cost, phần trăm thay đổi.
- GM dự phóng và GM từ receipt; task nào dùng receipt cũ.
- Thời gian từng phần, accepted steps, số lần recovery, lý do dừng.
- Candidate được chọn hay baseline; đường dẫn `submission.zip`.

Trạng thái ví dụ: `no_resource_advantage`, `no_feasible_candidate`, `no_cost_improvement`, `verified_small_improvement`, `verified_improvement`; trạng thái đóng gói là `candidate_packaged` hoặc `baseline_fallback`.

Log phải có tiến độ và thời gian còn lại ít nhất khoảng mỗi 60 giây khi search hoạt động. Khi cost đứng yên, báo stagnation và dừng theo điều kiện đã đặt.

## 8. Mục tiêu định lượng và tiêu chí hoàn thành

Với hai task khác giữ nguyên:

```text
GM_new = GM_baseline * (cost_baseline / cost_new) ** (1/3)
```

| Giảm cost một task | GM dự phóng từ baseline |
|---:|---:|
| 0.1% | 28.10425 |
| 1% | 28.18915 |
| 3% | 28.38158 |
| 5% | 28.57936 |
| 10% | 29.09910 |

Đây là kịch bản có điều kiện, không phải dự báo kết quả P3. Mốc 29 cần giảm khoảng 9.07% cost một task nếu hai task khác giữ nguyên.

Một nhánh hoàn thành khi:

- Chạy trong ngân sách có hiệu lực và có lý do dừng rõ ràng.
- Cung cấp kết quả âm có phạm vi cụ thể hoặc candidate được verifier xác nhận.
- Không nhầm cải thiện ở sai số float với tăng điểm có ý nghĩa.
- ZIP đúng tên, đúng member/hash và khớp portfolio đã chọn.
- Người dùng đọc ngay được “candidate mới” hay “baseline dự phòng”.
- Chỉ ghi public score mới sau khi người dùng nộp và cung cấp kết quả.

## 9. Tài liệu và phạm vi cập nhật

- [Competition](https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation).
- [Paper mô tả benchmark](https://arxiv.org/html/2610.23832v1), đặc biệt phần III.3 về factorization, ANGLE và cost. Dùng để định hướng; runtime hiện tại là nguồn quyết định đối với kiểm chứng và tính điểm.
- Notebook baseline, P2A, P2B và output người dùng đã chạy là bằng chứng thực nghiệm cho các số liệu ở trên.

Tài liệu này ghi kế hoạch sau P2B. P3A đã có notebook và người dùng báo điểm không đổi; xem [nhật ký](EXPERIMENT_LOG.md) để biết trạng thái thực tế. Các nhánh P3B/P3C chưa có kết quả trong tài liệu hiện có.

