# Kế hoạch kỹ thuật v7 — Google Quantum AI QCC: 31.67924 → 32+ (overnight experiments)

**Cập nhật:** 21/11/2026 · **Trạng thái:** ACTIVE PLAN / OVERNIGHT EXPERIMENTS READY (not end-to-end validated) · **Mục tiêu 30+ đã đạt theo Public Leaderboard do người dùng xác nhận**. **Mục tiêu hiện hành bắt buộc: Public LB ≥32.00**; bảo toàn 31.67924 làm fallback.
**Đọc cùng:** [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md), [EXPERIMENT_REGISTRY.md](EXPERIMENT_REGISTRY.md), [AGENTS.md](AGENTS.md), [README.md](README.md).

> **Quyết định v7:** Baseline **31.67924 = E4 Public LB đã được người dùng xác nhận**, giữ nguyên làm fallback. Người dùng đã cung cấp **hai ZIP ThemBones milestone generators + milestone set**, đã kiểm tra tĩnh/manifest; **không đưa ZIP/dataset vào GitHub, không tạo GitHub Actions**. Bộ **05 notebook overnight** hiện tồn tại trong ZIP tạo tại cuộc trò chuyện (chưa upload lên repo, chưa chạy end-to-end trên Kaggle). Tập trung search chemistry loader exact, gauge search có gate riêng, invsqrt static audit, DQI forensic và chemistry candidate build/official verify. Không tuyên bố đã đạt 32 khi chưa có verifier và Public LB.

**Provenance ZIP nhận trực tiếp:** milestone set: 41 mục, **18/18 artifact** trong manifest được đối chiếu SHA256; generators: 968 mục, **967/967 file có mặt** đối chiếu SHA256, manifest còn khai báo `dataset-metadata.json` không nằm trong ZIP. Các ZIP chỉ tồn tại dưới dạng **conversation attachments / sandbox**, không nằm trong repo. Dataset ZIP ~65 MiB và ~7.4 MiB compressed; DQI `dqi_fileA.kmb` ~693 MB khi giải nén. Repo chỉ chứa báo cáo `datasets/thembones/README.md`, không có dataset bytes.

**Dependency finding:** generator bundle hỗ trợ phân tích/biên dịch invsqrt và chemistry loaders; **thiếu DQI base-kit/oracle và một số parent wrappers** để dựng lại DQI từ đầu. Chemistry source `chem/tools/chem_loaders_compile.py` hỗ trợ `price_table`/`build`, gauge tool hỗ trợ exact form changes (có check trong generator), nhưng **official kickmix/verifier không nằm trong hai ZIP này**. `RUN_VERIFY=False` trong donor notebook nghĩa là stored receipts, không phải official fresh verification.

**Lịch sử:** Kế hoạch v5 (khi 31.67924 chưa được người dùng xác nhận) lưu tại [commit 6ffe9fe](https://github.com/ptquanh/Google-Quantum-AI/commit/6ffe9fe68326874a0c1cd246e6c4b667c32ec9a3). Các screen P0/P1 và kết quả thất bại cũ còn nguyên trong Git history và [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md); **chỉ v7 và bảng chạy overnight ở mục 5 là thứ tự triển khai hiện hành**.

## 0. Trạng thái và provenance — không đánh đồng các loại bằng chứng

| Mốc | Public score | Bằng chứng | Vai trò |
|---|---:|---|---|
| **CURRENT BEST / THEM-3167924** | **31.67924** | **E4**, người dùng xác nhận đã copy nguyên notebook, chạy và nộp, nhận đúng score | **Baseline Public LB mới** cho mọi cải thiện tiếp theo |
| HIST-150K | 28.24094 | E4, có notebook trong repo, ZIP SHA256 `63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215` và verifier receipts | **Fallback tái lập lịch sử**, không phải current best |
| Evgeny | 28.24396 | Điểm notebook tác giả khác do người dùng báo; chưa được đội nộp | **DEFER**; không ưu tiên hơn 31.67924 |
| Maoxin | 28.24377 | Public donor khác; candidate upstream, chưa được đội nộp | **DEFER**; không ưu tiên hơn 31.67924 |

**Nguồn gốc current best:** [ThemBones — Gift from ThemBones VQCC 31.67924](https://www.kaggle.com/code/danishlynxthembones/gift-from-thembones-vqcc-31-67924). Bản 31.67924 là **kết quả nộp của người dùng từ bản sao notebook công khai**, **không phải thuật toán mới do đội tự thiết kế**. Phải giữ attribution, license/NOTICE và kiểm tra Competition Rules nếu dùng trong hồ sơ giải thưởng.

**ĐÃ NHẬN VÀ AUDIT TĨNH NOTEBOOK NGƯỜI DÙNG VÀ HAI ZIP DATASET:** `gift-from-thembones-vqcc-31-67924.ipynb` SHA256 `52c90d69f47750ca397a70ae2244444034b75af7068a856583b1747e3fa81703`, 22 cells. [Báo cáo audit chi tiết](THEMBONES_3167924_AUDIT.md). Notebook là **packer/manifest verifier, không chạy generator**; `RUN_VERIFY=False` in **stored receipts**, không phải fresh verifier. Nó khai báo KMB/NPZ SHA, 15 ANGLE loaders, Q/T/costs và 3 DQI tickets. **Chưa có trong repo:** raw user-submitted `.ipynb` dưới `notebooks/best/`, raw KMB/NPZ/ZIP, Kaggle scriptVersionId, fresh local verifier. Các hash declared trong notebook phải tách khỏi hashes của artifact đã rehash trong ZIP; 18/18 manifest entry của milestone set đã được kiểm tra. Điểm E4 của người dùng **không tự biến thành E3 fresh local verifier receipt**.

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

**Ưu tiên triển khai (generator/KMB bytes đã có trong ZIP đính kèm; chưa có trong repo):**
1. **P1-INV static cost screen:** tối ưu Toffoli/qubit của mạch 39Q mà không thay error phase; phải chứng minh đúng toàn domain và cleanup; nếu 39Q cố định, khoảng **≥49 Toffoli-equivalent/shot** cần tiết kiệm (2.9771% × 1,616.796). Đây là target, không phải candidate.
2. **P1-CHEM loader screen:** giữ nguyên NPZ và angle mapping, tìm ≥**401 Toffoli tổng** (T13,436 → ≤13,035) nếu Q405 và lambda không đổi. Vì loader forward+reverse, tương đương **≥201 Toffoli mỗi pass** trên 15 loaders (từ 3,468 → ≤3,267) nếu chỉ cải thiện loader. Đây là target, không phải kết quả. Không thử đổi fit bừa vì margin chemistry gần 0.
3. **P1-DQI dependency gate:** nếu có đủ decoder base-kit, kiểm converter GF(2^12), quotient, projective finish và wire reuse; nếu không, chỉ static audit / binary-level peephole có proof. Nếu Q/R cố định, cần ≥**10,242 Toffoli/shot** giảm để qua 32. Seed-dependent reroll tag **không thay đổi gate count**.

**Ba DQI tickets** `r46zd20Aa` (được nộp), `r46zd20Af`, `r46zd20Ag` chỉ khác `INFO_TAG reroll` và SHA, không khác gates. Chúng đều có stored score ~31.67924–31.67925, không phải hướng tối ưu 32+. Không rerun original.

## 2. P0 — Baseline & archive intake: ĐÃ NHẬN, KHÔNG UPLOAD DATASET

- Baseline notebook ThemBones 31.67924: user-submitted Public LB **E4**; forensic audit done; original donor notebook **không phải generator và không rerun**.
- ZIP generators và milestone set: user-uploaded, đọc trực tiếp từ attachment, đã so manifest; **không đưa vào GitHub** theo yêu cầu 21/11. SHA receipts được ghi ở `datasets/thembones/README.md` và báo cáo `THEMBONES_3167924_AUDIT.md`; không coi repo có các binary.
- Milestone set chứa **invsqrt.kmb**, **dqi_fileA.kmb** (cần stamping ticket `r46zd20Aa` khi lắp portfolio), **15 chemistry angle loaders**, `submission.npz`, stored verifier results. Không thay file DQI bằng ticket khác vì tag reroll không giảm gate.
- Nếu làm việc trên Kaggle: đính kèm **hai ZIP như Kaggle input datasets** (cần import vào session). **KHÔNG** tự động tải từ Kaggle/GitHub và **KHÔNG** yêu cầu lưu ZIP vào repo. Các script có path tác giả/`<HOME>` cần chuẩn hóa khi build.
- **Còn thiếu cho build+official verify:** official competition `kickmix` và `verifiers` (không có trong hai ZIP). Những kết quả có thể tạo chỉ từ hai ZIP là static audit và compiler price/gauge screens, **chưa phải valid submission**.
- **P0 gate: PASS (source intake + manifest audit).** Không chặn P1 vì chưa archive raw notebook vào repo. Nếu cần archive source notebook/ZIP khác sau này, phải có yêu cầu mới của người dùng; không tự ý lưu raw dataset lên GitHub.

## 3. P1 — Reverse-engineer *đúng phần sinh gain*, không tối ưu mù

**P1-0 — Pipeline and cost attribution (phần lớn đã xác định từ stored receipts; xem audit):**
- Phân loại cells: input/dependency restore, invsqrt generator, DQI generator, chemistry factorization+ANGLE synthesis, ZIP assembler, verifier/receipt, output.
- Xác định các task nào **thực sự được tính lại** và task nào chỉ import compiled artifacts. Ghi dependency DAG, data lineage và fingerprint.
- Trích official cost của `invsqrt` (Q, CCX/CCZ/T), `dqi` (Q, T, errors, `R(epsilon_+)`), `dfthcsos` (Q, T, `E_gap`, `lambda_eff`, shape, ANGLE Toffoli/width).
- So với HIST-150K **chỉ để giải thích gain lịch sử**; không dùng HIST-150K làm baseline cho candidate mới.
- Xếp hạng opportunity theo `predicted log-score gain / expected runtime`, điều kiện correctness và dependency availability; ưu tiên một task nếu có gain đủ để qua 32+.

**P1-INV — generator đã có, làm static screen trước:** phân tích phase polynomial, reversible arithmetic, qubit/T tradeoff và cleanup trên circuit 31.67924; không tái chạy 43Q affine/quadratic NO-GO cũ khi chưa chứng minh khác biệt kiến trúc. Chỉ mở compiler nếu static cost model có lợi trên source mới.

**P1-DQI — dependency gate chưa đạt để full rebuild:** xác định exact decoder, GF arithmetic, quotient/trace, conversion, phase/uncompute, bottleneck `Q^2*T*R(epsilon_+)`. DQI stochastic risk cần được đo **cho candidate thay đổi**, không rerun portfolio 31.67924 chỉ để thu thập bằng chứng trùng lặp.

**P1-CHEM — loader compiler đã có, ưu tiên search:** đọc **shape từ NPZ 31.67924**; không áp `R=8,B=143,C=44,N=76` của 28.24094 lên donor. Kiểm tensor approximation, Givens, QROM/ANGLE cost, qubit cap ≤128, quantization/error margin. Nếu đổi NPZ phải rebuild tất cả ANGLE loaders tương ứng; không trộn với baseline cũ.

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

## 5. Kế hoạch chạy qua đêm — 05 notebook (21/11/2026)

**Artifact đã tạo trong phiên chat:** `overnight_32plus_notebooks.zip` gồm đúng 5 `.ipynb`; notebook code đã được kiểm tra cấu trúc/cú pháp cell; **chưa chạy end-to-end** trên Kaggle, chưa có price-search results hay candidate đã xác minh. **Không upload bộ ZIP hoặc hai dataset gốc lên GitHub.** Dùng attachment ZIP từ cuộc trò chuyện, triển khai trực tiếp trên Kaggle.

| Thứ tự | Notebook | Giả thuyết và công việc thật sự | Output kỳ vọng | Gate/khó khăn |
|---|---|---|---|---|
| **1 — P1-CHEM-EXACT (ưu tiên cao nhất)** | `01_chem_exact_price_sweep.ipynb` | Cố định `submission.npz`, chạy `chem_loaders_compile.price_table` với **16 seeds × 4 efforts (1,2,4,8) × 3 engines (`blocks`, `groups`, `auto`) = 192 configurations**; `workers=1`; lưu mỗi candidate | `reports/chem_exact_progress.json` (resumable trong session và nếu copy file vào session mới), `reports/chem_exact_best.json` | Reference **3468 Toffoli/pass**, aim **≤3267**; exact price **không bằng official cost**; nếu thời gian/quota hạn chế phải giảm sweep có chủ đích |
| **2 — P1-CHEM-GAUGE (song song độc lập)** | `02_chem_gauge_search.ipynb` | Dùng `chem_loaders_gauge.search` thử `rounds = 1, 2, 4, 8`, xuất table word biến đổi, price bằng `price_table` | `gauge_candidates/words_rounds_*.npy`, `reports/chem_gauge_prices.json`, báo cáo lỗi từng round nếu có | Chỉ là search biểu diễn; dù generator có kiểm biến đổi local, **chưa phải phép thay NPZ + loaders an toàn**; phải kiểm chứng semantics/official chemistry; **notebook 04 hiện không tiêu thụ trực tiếp outputs gauge** |
| **3 — P1-INV-STATIC** | `03_invsqrt_static_optimizer.ipynb` | SHA check `invsqrt.kmb`, inventory AST/source, tìm function hot spots, đọc records/parser | `reports/invsqrt_source_inventory.json`, `reports/invsqrt_audit_summary.json` | Chỉ audit, **không sinh mạch invsqrt mới**; target cost **≤61177.84**, saving khoảng 49 Toffoli-equivalent/shot chưa được chứng minh |
| **4 — P1-DQI-FORENSIC** | `05_dqi_cost_forensics.ipynb` | Tóm tắt stored reports/salts/tickets và dependency gaps | `reports/dqi_constraints.json`, các bảng stdout | Không tự tái tạo hoặc optimize DQI: thiếu base-kit/oracle; ticket reroll không cải thiện gates; **không chạy full DQI verification** |
| **5 — P2-CHEM-BUILD (chỉ khi #1 có cấu hình tốt)** | `04_chem_build_verify_package.ipynb` | Đọc `chem_exact_progress.json` **nếu có trong chính session**; nếu không chạy compact fallback 4 seeds; `clc.build` 15 KMB giữ nguyên NPZ; official verify hai salts; đóng gói portfolio giữ invsqrt + stamped DQI ticket | `reports/chem_build_result.json`, `reports/chem_candidate_official_verification.json`, sau PASS mới tạo `candidate_32plus.zip` | **Hard gate:** có official `kickmix` + chemistry verifier từ competition dataset; kiểm signature verifier, Q≤128/loader và các metrics; **chưa test end-to-end**. ZIP này là candidate, không phải guaranteed 32+ submission |

### 5.1. Tiền kiểm cho mỗi Kaggle session

1. Attach đúng hai ZIP ThemBones từ người dùng trong `/kaggle/input/` (hay `/mnt/data` khi chạy local); code tìm theo tên chứa `thembones` + `generators`/`set` và giải nén dưới `/kaggle/working/vqcc_32plus/`.
2. Chạy cells import/locate → `GEN`, `SET`; xác thực baseline SHA (nhất là invsqrt), shape `angle_words` và tree edges. Báo rõ FileNotFoundError/ImportError thay vì tạo mock.
3. Với notebook 01, thử vài cấu hình trước, sau đó chạy 192 cấu hình khi thời gian cho phép. Kiểm tra công cụ price_table đúng phiên bản và quy đổi **15 loader per pass**; không kết luận đã giảm chemistry task-cost chỉ từ `per_pass`.
4. Notebook 02 có thể chạy độc lập trên session khác; bản thân output gauge không tự dùng để package. Các notebook 03/05 là static read và có thể chạy ngắn.
5. Với notebook 04 cần attach **official competition files** ngoài hai ZIP. **Không tự bỏ qua verifier để tạo output có vẻ valid.** Candidate phải pass 2 salts mới package; sau đó còn phải đo cost và full portfolio verifier nếu có.
6. Kaggle sessions không tự chia sẻ `/kaggle/working`. Để dùng `chem_exact_progress.json` của notebook 01 trong notebook 04, attach kết quả notebook 01 làm input hoặc copy chính xác file sang `reports/` trước cell chọn best. Output giữ trong Kaggle notebook Output khi Save Version; không giả định có shared filesystem.

### 5.2. GO / NO-GO và các ngưỡng định lượng

- **GO-P2-CHEM** chỉ khi exact compiler giảm Toffoli/pass **và** correct KMB build/word-match/cleanup. Với Q405, lambda giữ nguyên, target **≤13035** Toffoli (từ 13436) tương đương ≳401 total; nếu gain toàn bộ đến từ loader forward+reverse, cần đạt **≤3267/pass** (giảm ≥201/pass).
- **GO-GAUGE** đòi hỏi chứng minh `angle_words` ↔ NPZ / physical angles tương đương, rebuild **toàn bộ** các loaders phù hợp, verifier chemistry chính thức pass cả salts; không trộn gauge table với NPZ baseline một cách mặc định.
- **GO-INV** chỉ khi thực sự xuất được `.kmb` mới, chính xác functional/phase/cleanup và official cost giảm; static inventory không đủ.
- **GO-DQI** chỉ khi có đủ missing dependencies để rebuild hoặc phép peephole có proof và verifier đầy đủ; không thử đổi `INFO_TAG` như một tối ưu.
- **GO-SUBMIT** chỉ khi candidate ZIP có complete artifacts, official candidate verification pass và projected geometric score **>31.67924**, ưu tiên **≥32.00** có safety margin; E4 score chỉ ghi sau khi người dùng Kaggle submit thật.
- **NO-GO:** candidate thiếu validator, error của chemistry vượt tolerance, qubits vượt cap, không đồng nhất NPZ/ANGLE, giảm `per_pass` nhưng official score không tăng, hoặc có regression relative to 31.67924.

### 5.3. Checkpoint và phản hồi sau chạy

- Mỗi experiment lưu: tên notebook, SHA256 input ZIP và artifact, seed/effort/engine, version of compiler/verifier, elapsed time, cost estimates, lỗi exception và status rõ `screen`/`built`/`official-verified`/`submitted`.
- Files cần thu trước: `chem_exact_progress.json`, `chem_exact_best.json`, `chem_gauge_prices.json`, `invsqrt_source_inventory.json`, `dqi_constraints.json`; nếu #4 xây được, kèm `chem_build_result.json`, `chem_candidate_official_verification.json` và SHA candidate ZIP.
- Ưu tiên report cost reduction thực đo và verifier; nếu có một ứng viên đạt target chemistry thì dừng các search kém tiềm năng và chuẩn hóa candidate build/verification. Nếu không có gain đủ, đánh giá kết hợp các tác vụ thay vì khai báo đạt 32.
- Cập nhật `EXPERIMENT_LOG.md` / `EXPERIMENT_REGISTRY.md` khi **có output từ Kaggle**, theo evidence level E1/E2/E3/E4; **không ghi kết quả sweep tưởng tượng**.

## 6. Quy tắc cho agent tiếp theo (v7)

- **31.67924 là best Public LB được người dùng xác nhận đã nộp; 30+ đã đạt.**
- **Không chạy lại notebook ThemBones gốc** hoặc yêu cầu người dùng nộp lại để chứng minh score. Không tạo ZIP hoặc hash giả.
- Không đánh đồng *Public score E4* với *official local verifier receipt E3*; chưa có artifact trong repo.
- **Phải giữ attribution**: bản best là copy nguyên notebook công khai ThemBones. Kiểm Competition Rules trước khi nhận claim originality hoặc prize eligibility.
- **28.24094 là historical reproducible fallback, không còn current best**. Chỉ dùng để hiểu lịch sử và so sánh.
- Exact notebook source và 2 ZIP dataset đã được người dùng upload trong cuộc trò chuyện, đã audit tĩnh; **không upload dataset ZIP/compiled binaries vào GitHub hoặc thêm GitHub Actions**. Không mặc định source/assets hiện diện trong repo, và không tự ý archive raw notebook khi user chỉ yêu cầu phân tích.
- Cập nhật `EXPERIMENT_LOG.md` và `EXPERIMENT_REGISTRY.md` khi nhận source, có cost breakdown, có verifier receipt mới, hoặc user xác nhận submission mới.

- 5 notebook overnight là **exploratory**, không phải 5 official-verified submissions. Giữ provenance của cả 2 ZIP và báo cáo lỗi thực tế sau chạy; chỉ có official verifier PASS mới được chấm E3 và Kaggle LB mới là E4.
