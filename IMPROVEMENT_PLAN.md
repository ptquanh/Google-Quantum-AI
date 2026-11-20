# Kế hoạch kỹ thuật v6 — Google Quantum AI QCC: 31.67924 → cao hơn

**Cập nhật:** 20/11/2026 · **Trạng thái:** ACTIVE PLAN · **Mục tiêu 30+ đã đạt theo Public Leaderboard do người dùng xác nhận**. **Mục tiêu hiện hành bắt buộc: Public LB ≥32.00**; bảo toàn 31.67924 làm fallback.
**Đọc cùng:** [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md), [EXPERIMENT_REGISTRY.md](EXPERIMENT_REGISTRY.md), [AGENTS.md](AGENTS.md), [README.md](README.md).

> **Quyết định v6:** Người dùng xác nhận đã **sao chép nguyên notebook công khai của ThemBones, chạy và nộp Kaggle, nhận Public LB 31.67924**. Đây là **E4 — submitted-public, user-confirmed**, không còn là E0 headline/slug. **KHÔNG chạy lại notebook gốc, không chạy lại official verifier trên đúng submission chỉ để xác nhận điểm.** Chuyển từ donor-reproduction sang **source-guided optimization of the 31.67924 portfolio**. Hiện **mã notebook, ZIP đã nộp, manifest, SHA và per-task receipts chưa nằm trong repo**, nên chưa được khẳng định đã audit được thuật toán hoặc có cost breakdown.

**Lịch sử:** Kế hoạch v5 (khi 31.67924 chưa được người dùng xác nhận) lưu tại [commit 6ffe9fe](https://github.com/ptquanh/Google-Quantum-AI/commit/6ffe9fe68326874a0c1cd246e6c4b667c32ec9a3). Các screen P0/P1 và kết quả thất bại cũ còn nguyên trong Git history và [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md); **chỉ v6 là thứ tự triển khai hiện hành**.

## 0. Trạng thái và provenance — không đánh đồng các loại bằng chứng

| Mốc | Public score | Bằng chứng | Vai trò |
|---|---:|---|---|
| **CURRENT BEST / THEM-3167924** | **31.67924** | **E4**, người dùng xác nhận đã copy nguyên notebook, chạy và nộp, nhận đúng score | **Baseline Public LB mới** cho mọi cải thiện tiếp theo |
| HIST-150K | 28.24094 | E4, có notebook trong repo, ZIP SHA256 `63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215` và verifier receipts | **Fallback tái lập lịch sử**, không phải current best |
| Evgeny | 28.24396 | Điểm notebook tác giả khác do người dùng báo; chưa được đội nộp | **DEFER**; không ưu tiên hơn 31.67924 |
| Maoxin | 28.24377 | Public donor khác; candidate upstream, chưa được đội nộp | **DEFER**; không ưu tiên hơn 31.67924 |

**Nguồn gốc current best:** [ThemBones — Gift from ThemBones VQCC 31.67924](https://www.kaggle.com/code/danishlynxthembones/gift-from-thembones-vqcc-31-67924). Bản 31.67924 là **kết quả nộp của người dùng từ bản sao notebook công khai**, **không phải thuật toán mới do đội tự thiết kế**. Phải giữ attribution, license/NOTICE và kiểm tra Competition Rules nếu dùng trong hồ sơ giải thưởng.

**ĐÃ NHẬN VÀ AUDIT TĨNH NOTEBOOK NGƯỜI DÙNG:** `gift-from-thembones-vqcc-31-67924.ipynb` SHA256 `52c90d69f47750ca397a70ae2244444034b75af7068a856583b1747e3fa81703`, 22 cells. [Báo cáo audit chi tiết](THEMBONES_3167924_AUDIT.md). Notebook là **packer/manifest verifier, không chạy generator**; `RUN_VERIFY=False` in **stored receipts**, không phải fresh verifier. Nó khai báo KMB/NPZ SHA, 15 ANGLE loaders, Q/T/costs và 3 DQI tickets. **Chưa có trong repo:** raw user-submitted `.ipynb` dưới `notebooks/best/`, raw KMB/NPZ/ZIP, Kaggle scriptVersionId, fresh local verifier. Không nhầm hashes khai báo với bytes đã rehash độc lập. Điểm E4 của người dùng **không tự biến thành E3 fresh local verifier receipt**.

**Quy tắc giữ bản:** Exact user-uploaded `.ipynb` **đã có trong phiên chat**, nhưng **chưa commit vào repo**; `notebooks/best/31.67924.ipynb` vẫn pending archive. Xem [best provenance marker](notebooks/best/31.67924-SOURCE-PENDING.md) và [audit](THEMBONES_3167924_AUDIT.md). Không thay thế `notebooks/best/28.24094.ipynb` vì đây là fallback có thể audit.

## 1. Định lượng mục tiêu mới

Đã tăng **+3.43830** điểm so với 28.24094, vượt mốc 30. Nếu dùng cùng công thức score trung bình nhân và coi 31.67924 là điểm tham chiếu:

\[
S_{new} = \frac{31.67924}{(r_{inv}r_{dqi}r_{chem})^{1/3}},\quad r_t=\frac{cost_{new,t}}{cost_{31.67924,t}}
\]

| Mốc khảo sát | Tích `r_inv*r_dqi*r_chem` cần ≤ | Mức giảm tích cost cần ≥ | Nếu chỉ cải thiện một task |
|---|---:|---:|---:|
| 32.00 | 0.97022917 | 2.9771% | Task đó giảm ≥2.9771% |
| 33.00 | 0.88467233 | 11.5328% | Task đó giảm ≥11.5328% |
| 34.00 | 0.80888636 | 19.1114% | Task đó giảm ≥19.1114% |

**Lưu ý:** Đây là *ngưỡng mục tiêu*, không phải kết quả đã đạt. Phải lấy cost thực tế của từng task từ notebook/receipt 31.67924 trước khi dự báo ROI. DQI có penalty `R(epsilon_+)`, không suy cost chỉ từ Toffoli count.

## 1.1. Audit notebook đã nhận — quyết định cụ thể để đạt 32+

**Nguồn thực tế:** notebook do người dùng upload, SHA256 `52c90d69f47750ca397a70ae2244444034b75af7068a856583b1747e3fa81703`; [full audit](THEMBONES_3167924_AUDIT.md). **Đây là code đóng gói**: lấy mạch đã biên dịch từ [milestone set](https://www.kaggle.com/datasets/danishlynxthembones/vqcc-thembones-milestone-set), còn generator nằm trong [milestone generators](https://www.kaggle.com/datasets/danishlynxthembones/vqcc-thembones-milestone-generators). README của generator dataset theo notebook cảnh báo **thiếu base-kit DQI**, scripts phụ thuộc layout gốc. Không giả định notebook upload có thể tự synthesize mạch.

| Task | Baseline 31.67924 | Gain cần nếu chỉ thay task này | Rủi ro/điểm cần xem |
|---|---|---|---|
| invsqrt | Q39, cost **63,055.04**, 1,379.375 Toffoli/shot | cost ≤**61,177.84** (≈−2.9771%) | 33 rotations, worst error/tolerance **0.99955454**; gần ngưỡng |
| DQI | Q901, T≈343,998/shot, cost **≈3.326690e11** | cost ≤**≈3.227652e11** (≈−2.9771%) | stochastic repetition; 0 errors trên 102,400 shots mỗi local salt; không thay tag để giả tối ưu |
| chemistry | Q405, T13,436, cost **255,384,620.97** | cost ≤**247,781,608.72** (≈−2.9771%) | `W=(9,127,46)`, 15 loaders; errors **19.9959/19.9992 mHa** gần 20mHa |

**Ưu tiên triển khai sau khi lấy generator/KMB bytes:**
1. **P1-INV static cost screen:** tối ưu Toffoli/qubit của mạch 39Q mà không thay error phase; phải chứng minh đúng toàn domain và cleanup; nếu 39Q cố định, khoảng **≥49 Toffoli-equivalent/shot** cần tiết kiệm (2.9771% × 1,616.796). Đây là target, không phải candidate.
2. **P1-CHEM loader screen:** giữ nguyên NPZ và angle mapping, tìm ≥**401 Toffoli tổng** (T13,436 → ≤13,035) nếu Q405 và lambda không đổi. Vì loader forward+reverse, tương đương **≥201 Toffoli mỗi pass** trên 15 loaders (từ 3,468 → ≤3,267) nếu chỉ cải thiện loader. Đây là target, không phải kết quả. Không thử đổi fit bừa vì margin chemistry gần 0.
3. **P1-DQI dependency gate:** nếu có đủ decoder base-kit, kiểm converter GF(2^12), quotient, projective finish và wire reuse; nếu không, chỉ static audit / binary-level peephole có proof. Nếu Q/R cố định, cần ≥**10,242 Toffoli/shot** giảm để qua 32. Seed-dependent reroll tag **không thay đổi gate count**.

**Ba DQI tickets** `r46zd20Aa` (được nộp), `r46zd20Af`, `r46zd20Ag` chỉ khác `INFO_TAG reroll` và SHA, không khác gates. Chúng đều có stored score ~31.67924–31.67925, không phải hướng tối ưu 32+. Không rerun original.

## 2. P0 — Bảo toàn source/artifacts của đúng submission, KHÔNG rerun

**Đầu vào notebook đã có trong chat và đã audit tĩnh** (22 cells; SHA trong mục 1.1). Bước P0 còn thiếu là **archive raw `.ipynb` vào repo** và lấy **milestone set KMB/NPZ + generator source** để đi sâu. **Không yêu cầu chạy lại**.

**P0-1 — Snapshot và provenance:**
1. Archive exact submitted `.ipynb` thành `notebooks/best/31.67924.ipynb` từ file user-upload đã nhận. Kiểm nội dung, metadata, Kaggle script version nếu có, các `/kaggle/input/` dependencies, public origin, giấy phép, SHA256.
2. Nếu có `submission.zip` cũ, **chỉ đọc**: archive manifest, SHA mỗi member, `invsqrt`, `dqi`, `dfthcsos/submission.npz` và toàn bộ ANGLE loaders; không ép count 15 từ baseline cũ.
3. Nếu chỉ có notebook, đọc cells và stdout/embedded reports để trích task-cost breakdown. Nếu không có receipts thì đánh dấu **UNKNOWN**, không bịa Q/T/cost hoặc mặc định giống 28.24094.
4. Tạo `thembones_3167924_source_audit.md` và `thembones_3167924_manifest.csv` (chỉ khi có bytes). Đánh dấu `source_received`, `artifact_received`, `static_audit_done` độc lập với E4 public.

**Gate:** notebook packaging **đã được hiểu**; cần KMB/NPZ và generator source mới làm được tối ưu có cơ sở. **Không bắt buộc verifier lại để giữ score 31.67924**.

## 3. P1 — Reverse-engineer *đúng phần sinh gain*, không tối ưu mù

**P1-0 — Pipeline and cost attribution (phần lớn đã xác định từ stored receipts; xem audit):**
- Phân loại cells: input/dependency restore, invsqrt generator, DQI generator, chemistry factorization+ANGLE synthesis, ZIP assembler, verifier/receipt, output.
- Xác định các task nào **thực sự được tính lại** và task nào chỉ import compiled artifacts. Ghi dependency DAG, data lineage và fingerprint.
- Trích official cost của `invsqrt` (Q, CCX/CCZ/T), `dqi` (Q, T, errors, `R(epsilon_+)`), `dfthcsos` (Q, T, `E_gap`, `lambda_eff`, shape, ANGLE Toffoli/width).
- So với HIST-150K **chỉ để giải thích gain lịch sử**; không dùng HIST-150K làm baseline cho candidate mới.
- Xếp hạng opportunity theo `predicted log-score gain / expected runtime`, điều kiện correctness và dependency availability; ưu tiên một task nếu có gain đủ để qua 32+.

**P1-INV — ưu tiên screen số 1 khi có generator:** phân tích phase polynomial, reversible arithmetic, qubit/T tradeoff và cleanup trên circuit 31.67924; không tái chạy 43Q affine/quadratic NO-GO cũ khi chưa chứng minh khác biệt kiến trúc. Chỉ mở compiler nếu static cost model có lợi trên source mới.

**P1-DQI — sau dependency gate:** xác định exact decoder, GF arithmetic, quotient/trace, conversion, phase/uncompute, bottleneck `Q^2*T*R(epsilon_+)`. DQI stochastic risk cần được đo **cho candidate thay đổi**, không rerun portfolio 31.67924 chỉ để thu thập bằng chứng trùng lặp.

**P1-CHEM — ưu tiên screen song song khi có loader compiler:** đọc **shape từ NPZ 31.67924**; không áp `R=8,B=143,C=44,N=76` của 28.24094 lên donor. Kiểm tensor approximation, Givens, QROM/ANGLE cost, qubit cap ≤128, quantization/error margin. Nếu đổi NPZ phải rebuild tất cả ANGLE loaders tương ứng; không trộn với baseline cũ.

**Các nhánh cũ A0d/A0c, P0a và P1-CHEM/DQI/INV v5:** giữ làm reference/alternative ideas, nhưng **không phải blockers** cho việc giữ current best 31.67924. P0a R/B vẫn cần sửa nếu nghiên cứu lại chemistry **HIST-150K**.

## 4. P2 — Chỉ verify các candidate mới, không verify lại bản sao nguyên gốc

**Quy trình tối thiểu cho mỗi thay đổi:**
1. Clone source 31.67924 thành notebook experiment mới; pin exact input artifact/dependency. Không chỉnh file best gốc.
2. Thay **một task hoặc một thành phần đã cô lập**; ghi source diff, SHA candidate, compiler settings, expected savings.
3. Kiểm equivalence/phase/cleanup đúng scope, chạy official verifier trên **candidate mới** và baseline nếu thật sự cần so sánh task-level under identical salts. Baseline original đã nộp không cần chạy lại chỉ để xác nhận score.
4. Với chemistry, thay **nguyên nhóm** NPZ + ANGLE khi thay factorization; với DQI kiểm value/phase errors và default/secondary/stress salts cho candidate. Chỉ giữ candidate khi legal, robust và giảm **official-style total cost**.
5. Lắp portfolio mới từ 31.67924 + task thắng, xuất đúng `/kaggle/working/submission.zip`. Tính projected GM từ official receipts, không gọi đó là public score.
6. Chỉ khi người dùng thực sự nộp và báo score mới mới tăng mốc E4. Nếu không thắng, quay về **31.67924**, không quay về 28.24094.

**Quy tắc no-regression:** một tối ưu trên artifact cũ có thể làm score thấp hơn 31.67924 dù tốt hơn 28.24094; tuyệt đối không dùng 28.24 làm thước đo GO/NO-GO cho candidate mới.

## 5. Lịch triển khai ngắn

| Bước | Notebook / artifact | Hành động | Gate |
|---|---|---|---|
| P0 | `notebooks/best/31.67924.ipynb` | Nhận bản sao **đã nộp**, chỉ lưu và audit tĩnh | Có source chính xác; không rerun |
| P1-0 | `notebooks/experiments/qcc-3167924-static-audit.ipynb` | Parse cells, dependency DAG, manifest, task costs nếu sẵn | Biết gain nằm ở đâu; unknowns rõ |
| P1-X | `notebooks/experiments/qcc-3167924-{task}-screen.ipynb` | Cost-model + thử tối ưu nhánh có ROI tốt nhất | GO nếu cost model có lợi, đúng contract |
| P2 | `notebooks/experiments/qcc-3167924-{task}-candidate.ipynb` | Generate & **verify candidate mới** | Official PASS + cost < 31.67924 equivalent |
| P3 | `notebooks/experiments/qcc-3167924-portfolio.ipynb` | Assemble, receipt, user submits | E4 >31.67924 mới đổi best |

## 6. Quy tắc cho agent tiếp theo

- **31.67924 là best Public LB được người dùng xác nhận đã nộp; 30+ đã đạt.**
- **Không chạy lại notebook ThemBones gốc** hoặc yêu cầu người dùng nộp lại để chứng minh score. Không tạo ZIP hoặc hash giả.
- Không đánh đồng *Public score E4* với *official local verifier receipt E3*; chưa có artifact trong repo.
- **Phải giữ attribution**: bản best là copy nguyên notebook công khai ThemBones. Kiểm Competition Rules trước khi nhận claim originality hoặc prize eligibility.
- **28.24094 là historical reproducible fallback, không còn current best**. Chỉ dùng để hiểu lịch sử và so sánh.
- Khi có exact source, lưu `notebooks/best/31.67924.ipynb` rồi phân tích **tĩnh** trước; sau đó chỉ chạy candidate mới có hypothesis.
- Cập nhật `EXPERIMENT_LOG.md` và `EXPERIMENT_REGISTRY.md` khi nhận source, có cost breakdown, có verifier receipt mới, hoặc user xác nhận submission mới.
