# Nhật ký thử nghiệm và best hiện tại — Google Quantum AI QCC

Cập nhật: **20/11/2026**. Đây là nguồn đối chiếu của repo cho kết quả thực nghiệm. [Kế hoạch cải thiện](IMPROVEMENT_PLAN.md) mô tả giả thuyết và ngân sách, có thể cũ hơn nhật ký này. Mọi con số dưới đây giữ riêng ba cấp bằng chứng: **điểm Kaggle người dùng đã nộp**, **verifier cục bộ**, và **ước lượng/nguồn tham khảo**.

## Trạng thái nhanh

- **CURRENT BEST E4 — 31.67924 (20/11/2026):** người dùng xác nhận đã **copy nguyên [notebook ThemBones](https://www.kaggle.com/code/danishlynxthembones/gift-from-thembones-vqcc-31-67924), chạy và nộp lên Kaggle, nhận đúng Public LB 31.67924**. Mục tiêu 30+ **đã đạt**; +3.43830 so với 28.24094. **Không rerun notebook gốc hoặc nộp lại để xác nhận.** Source .ipynb bản người dùng đã nộp, ZIP, manifest, SHA, per-task receipts **chưa có trong repo**; xem [source pending](notebooks/best/31.67924-SOURCE-PENDING.md). Giữ rõ attribution ThemBones.
- **HISTORICAL BEST / reproducible fallback 28.24094**, người dùng xác nhận ngày 20/11/2026 đã chạy và nộp portfolio 150k. Run `portfolio-150k-fbb2ff9f44` có `status=verified_improvement`; report chọn invsqrt và DQI từ manwithacat-150k, chemistry từ team-v60. Tăng **0.00596** so với v60 28.23498 và **0.14608** so với baseline 28.09486. [Notebook đã nộp, lưu theo điểm](notebooks/best/28.24094.ipynb) · [Notebook thí nghiệm](notebooks/experiments/qcc-150k-portfolio-check.ipynb). ZIP tạo ra có SHA256 `63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215`.
- **Mốc public trước đó 28.20027**, từ notebook frontier do người dùng xác nhận đã nộp ngày 19/11/2026. [Notebook frontier](notebooks/best/28.20027.ipynb).
- **Mốc public hybrid 28.15096** — người dùng xác nhận ngày 18/11/2026 đã chạy và nộp. Tăng **0.05610** so với baseline 28.09486. [Notebook hybrid](notebooks/best/28.15096.ipynb).
- **GM receipt của portfolio HIST-150K (28.24094), không phải current best:** 28.240963175903506 ở salt rỗng; **28.19785946409149** với cost DQI ở salt `notebook-verification`. Report JSON để `public_score=null` vì không chứa dữ liệu leaderboard. **31.67924 chưa có local cost/GM receipt trong repo**.
- P1A, P1B, P2A, P2B và P3A **chưa có bằng chứng tăng điểm public**. P2A có cải thiện local cực nhỏ, không thay đổi điểm hiển thị 28.09486.
- **HIST-150K Chemistry A0 structural audit PASS** (`chem-a0-75c6602ac4`), A0b replay PASS (`chem-a0b-2acb0ae6ba`); trục R/B trong report lịch sử cần assertion `R=8,B=143,C=44,N=76` nếu nghiên cứu lại 28.24094. **Không áp các shape/cost này cho ThemBones 31.67924 khi chưa đọc NPZ của bản mới.** A0d Evgeny/A0c Maoxin hạ ưu tiên.
- **Mục tiêu hiện hành 32+** (31.67924 E4 đã vượt mốc 30+). Notebook upload đã audit tĩnh: [báo cáo](THEMBONES_3167924_AUDIT.md); cần generator/milestone-set bytes để thử candidate, không rerun bản gốc.
- File nộp phải là **`/kaggle/working/submission.zip`**, đúng tên `submission.zip`. Một lượt chưa tạo được ZIP hoặc lỗi input không phải kết quả kiểm chứng.

## BEST-3167924 — Người dùng xác nhận Public LB 31.67924 · 20/11/2026

- **E4 submitted-public / user-confirmed:** người dùng thông báo: *“Tôi đã copy y chang notebook họ và nộp thì kết quả đúng là 31.67924, vậy nên ta không cần chạy lại nữa.”* Đây là bằng chứng từ người dùng về **submission của chính họ**, không chỉ score trong slug của notebook người khác.
- **Nguồn chính:** [Gift from ThemBones VQCC 31.67924](https://www.kaggle.com/code/danishlynxthembones/gift-from-thembones-vqcc-31-67924). **Provenance: bản sao nguyên notebook công khai ThemBones**; không claim originality. License/Competition Rules cần xem khi phát triển/nộp bài mới.
- **Score public mới:** **31.67924**; mốc trước **28.24094**; **+3.43830**. Mục tiêu 30+ đạt. **Không cần rerun notebook gốc hoặc verifier trên cùng submission chỉ để xác nhận score**.
- **Trạng thái artifact:** `notebooks/best/31.67924.ipynb` **chưa tồn tại trong repo** vì chưa nhận source chính xác; ZIP nộp, SHA, manifest, scriptVersionId, task-level costs và local verifier receipts **chưa có**. Không tạo notebook giả/ZIP giả. Có [provenance marker](notebooks/best/31.67924-SOURCE-PENDING.md) để agent biết bản best mới.
- **Mốc 28.24094** còn notebook và ZIP SHA trong repo, được giữ làm **historical reproducible fallback**; không còn là current best và không được dùng làm baseline so sánh candidate mới.
- **Hướng tiếp theo:** lấy `.ipynb` bản đã nộp **chỉ để lưu/đọc tĩnh**, phân tích 3 task, dependency DAG và cost receipts nếu sẵn; chọn task có ROI lớn nhất, thử thay đổi nhỏ và **chỉ chạy/verifier các candidate mới**. Score dự phóng không thay thế E4.
- **Plan hiện hành:** [v6](IMPROVEMENT_PLAN.md). Không thực hiện lại P0-L/A0e của v5 chỉ để chứng minh 31.67924.

## A0e-static — Đã audit notebook 31.67924 do người dùng upload · 20/11/2026

- **File:** `gift-from-thembones-vqcc-31-67924.ipynb`, 22 cells, SHA256 `52c90d69f47750ca397a70ae2244444034b75af7068a856583b1747e3fa81703`. **Read-only audit**; không chạy Kaggle/verifier, không tạo candidate mới.
- **Phát hiện chính:** notebook là **packer + hash checker + stored verifier receipts**, **không phải generator**. `RUN_VERIFY=False` theo mặc định. Generator nằm ở [milestone generators](https://www.kaggle.com/datasets/danishlynxthembones/vqcc-thembones-milestone-generators), mạch đã compile nằm ở [milestone set](https://www.kaggle.com/datasets/danishlynxthembones/vqcc-thembones-milestone-set). Generator dataset theo notebook còn thiếu base kit DQI và phụ thuộc folder layout.
- **Stored receipts cho scoring ticket `r46zd20Aa`:** invsqrt Q39, cost 63,055.04, 1,379.375 Toffoli/shot, 33 rotations, worst error/tolerance 0.99955454; DQI Q901, T≈343,998, cost ≈3.326690e11, 0/0 errors trên 102,400 shots ở mỗi salt; chemistry Q405, T13,436, cost 255,384,620.97, `W=(9,127,46)`, 15 loaders, errors 19.9959/19.9992 mHa.
- **DQI reroll:** `r46zd20Aa`, `r46zd20Af`, `r46zd20Ag` khác **INFO_TAG** và SHA/seed, **không khác gate**; không phải cải thiện tài nguyên. `submission.zip` = ticket `r46zd20Aa`, 18 members.
- **Hash được notebook khai báo:** invsqrt `c639a045edc88aedbe87a7befb716ae89fa3e2ad3227e3b3568787d7b104745c`, DQI scoring `859ff092df1a45fc48088b12eda6a36e0fe8d2be9b92c52aa6d4ee1033af6ebc`, chemistry NPZ `e05fb18f808e410ff126d68b8415e6fd4b33712760f35f90412e96ba6a331f73`. **Chưa rehash raw KMB/NPZ độc lập.**
- **Mục tiêu mới do người dùng chốt: 32+**, cost-product phải ≤0.97022917 baseline. Priorities: invsqrt exact resource screen; chemistry **exact NPZ** loader Toffoli screen; DQI dependency-gated. Không rerun original.
- **Báo cáo:** [THEMBONES_3167924_AUDIT.md](THEMBONES_3167924_AUDIT.md). **Chưa có** local candidate, fresh verifier run, new ZIP hay new public score. Giữ E4 31.67924.

## A0e — ThemBones frontier notebook 31.67924 · 20/11/2026 (LỊCH SỬ TRƯỚC KHI USER CONFIRM)

**Lưu ý:** Mục A0e này ghi lại tình trạng **trước** khi người dùng xác nhận submission. Các phát biểu “31.67924 chỉ có trong slug” và “không thay best” bên dưới là **snapshot lịch sử v5, đã được thay thế** bởi mục BEST-3167924 ở trên. **Nguồn:** [Kaggle — Gift from ThemBones VQCC 31.67924](https://www.kaggle.com/code/danishlynxthembones/gift-from-thembones-vqcc-31-67924).

- Điểm **31.67924** chỉ có trong URL/slug do người dùng gửi; chưa có receipt chứng minh version hiện tại đã đạt số đó. Snapshot [public leaderboard 19/11/2026](https://github.com/Acceleratorer/quantum-circuit-compilation-clean/blob/d3512fa4b3f381f6cb60c241723d0797370f10c3/kaggle/snapshots/2026-11-19/google-verifiable-quantum-circuit-compilation-publicleaderboard-2026-11-19T10-32-23.csv) xác nhận ThemBones #2 với **31.64282**; hai con số không được đồng nhất.
- So với team best public 28.24094: headline +3.43830. Nếu cùng metric và 31.67924 đúng, `(28.2409631759/31.67924)^3 ≈ 0.7084582`, tức donor có cost-product thấp hơn ≈29.154%; mục tiêu 30+ cần product ≤0.8342087664. **Không có breakdown invsqrt/DQI/chemistry** nên chưa biết nguồn gain.
- Đã thử truy cập URL notebook và Kaggle API công khai nhưng chưa lấy được exact source/output trong phiên này; GitHub code search chưa thấy bản mirror của notebook. Không suy đoán thuật toán từ tên.
- **Không thay best:** team public E4 vẫn **28.24094**; baseline ZIP SHA256 `63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215` và 18 members giữ nguyên. Chưa có run_id, candidate hash, verifier receipts hoặc score mới.
- **Ưu tiên A0e:** lấy đúng version `.ipynb`, `scriptVersionId`, metadata, `submission.zip` nếu có, receipts, các input dataset/notebook và license. Diff từng task với baseline. Chạy H_INV, H_DQI, H_CHEM (chemistry thay **nguyên nhóm** NPZ+loaders), sau đó kết hợp các task PASS. Kiểm default/secondary/stress salts và private-salt risk.
- Nếu source+ZIP có: GO forensic audit; chỉ ZIP: audit artifact có điều kiện license/rules; chỉ source: reproduce generator; chỉ URL: `blocked_source_missing`, tiếp tục P0a/P1 độc lập.
- Đầu ra cần tạo **sau khi có artifact**: `thembones_3167924_intake.json`, `thembones_3167924_task_manifest.csv`, `thembones_3167924_lineage.md`, `thembones_3167924_ablation.json` và official receipts. Không tự ghi PASS khi chưa chạy.

**Kế hoạch tại thời điểm lịch sử:** v5; **kế hoạch hiện hành là [v6](IMPROVEMENT_PLAN.md)**.

## A0d — External frontier lead: Evgeny Dvorkin 28.24396 · 20/11/2026

**Source:** [Kaggle notebook — Deep EDA with Analogies](https://www.kaggle.com/code/evgendvorkin/google-quantum-ai-deep-eda-with-analogies). Người dùng báo notebook đạt **28.24396**.

- Chênh so với best public đội 28.24094: **+0.00302** (≈ **+0.01069%** tương đối).
- Chênh so với Maoxin 28.24377: **+0.00019**.
- **Không đổi best:** best public của đội vẫn 28.24094; không thêm notebook này vào notebooks/best/, không thay baseline ZIP SHA 63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215.
- Kaggle URL/title đã được xác định, nhưng exact source/output của phiên bản đang có score 28.24396 chưa được thu thập trong repo; chưa có scriptVersionId, .ipynb snapshot, output ZIP, member manifest hay official task receipt.
- Đã tìm thấy một [GitHub mirror lịch sử V24](https://github.com/tobiasoberrauch/quantum/blob/main/docs/learn/00_foundation/notebooks/google-quantum-ai-deep-eda-with-analogies.ipynb). Bản đó mô tả EDA/analogies Factory–City–Kitchen và portfolio source checkpoint 25.14772; nó **không phải** exact version 28.24396. Không được lấy V24 làm donor hoặc gán những artifact lịch sử cho notebook hiện tại.
- Diễn giải tạm thời: đây là **E0 lead**, không phải E1/E2/E3 của đội. Headline score không cho biết task nào thay đổi; cần phân tích 18 member và task-level receipts trước khi quyết định.

**Yêu cầu đầu vào để hoàn tất A0d:** export đúng version hiện tại thành .ipynb, kèm output submission.zip/receipt hoặc gửi URL có scriptVersionId. Sau khi có, kiểm tra lineage, SHA256 18 member, task-level costs và salt; chỉ chạy verifier cho các task có bytes khác baseline. Nếu thiếu source/output, giữ trạng thái blocked_source_missing và tiếp tục P1-DQI/P1-INV, không suy đoán nội dung.

## Đối chiếu public frontier 20/11/2026

Người dùng báo notebook Koushik Rudra v60 đã chuyển private và thấy **28.24094 public** từ notebook manwithacat. Best của đội đã xác nhận là **28.23498**. Metadata API cho notebook manwithacat ghi public, phiên bản 156. ZIP công khai tải về có SHA256 `2ac10370a51c0167e940e43d657cf5df86ea5965b37122fd7fd2c105ca84d447`, khớp receipt SHA256 `670ed8259b2e862d23d43616199dc1e0ac9a393fa44a06cd21b949a1520c2459`. Source UTF-8 có SHA256 `a33892f4cec7859a07f2e94f655d8209e688948a586d8daf89de9d357fb73b4b`. Receipt ghi **28.24096317590351** GM từ các report đã có cho đúng artifact. Số lượt verifier mới trong notebook nguồn là 0. [Notebook manwithacat](https://www.kaggle.com/code/manwithacat/the-real-150k-was-the-friends-we-made) · [Receipt công khai](https://www.kaggle.com/api/v1/kernels/output/download/manwithacat/the-real-150k-was-the-friends-we-made/receipt.json).

| Task | Cost v60 đội, salt rỗng | Cost từ receipt manwithacat | Đối chiếu ZIP |
|---|---:|---:|---|
| Invsqrt | 74,383.69875786705 | 74,361.66973599327 | `acc7b9c86b4f65c0204194779a85d2c6b6631538316ffab2091c416a178f60a0`, 44Q, hơn 14 lệnh nhưng ít hơn 1 CCZ tĩnh. |
| DQI | 345,236,065,276.47076 | 345,118,737,157.6359 | `f6b555a64f5924254bb8478c7f95179f49aa1383434c2e8e9b692cde1c44c76b`, 890Q, giảm 124 CCX tĩnh, CCZ và CSWAP bằng nhau. |
| Chemistry | 294,642,169.5116752 | 294,642,169.51167506 | Cùng NPZ và loader 0/1. Loader 2–14 đổi hash. Cost bằng nhau trong sai số làm tròn. |

Giữ DQI và chemistry v60 rồi chỉ đổi invsqrt cho GM dự phóng **28.2377635927** với số từ receipt. Đổi cả hai ứng viên cho GM **28.2409631759** nếu cost khớp. Mô hình Poisson trong receipt của tác giả ước tính xác suất có ít nhất một lỗi DQI là **38.69%** với tập lượt đã lấy mẫu. Một lỗi đưa GM dự phóng tới khoảng **28.19787**, nên cả hai salt mặc định và `notebook-verification` phải được đo trước khi chọn decoder. Dự phóng này là số tham chiếu trước khi đội chạy portfolio; kết quả submission thực tế **28.24094** được ghi ở mục “Kết quả submission portfolio 150k”.

**Đổi đường nạp v60.** Bốn notebook thử nghiệm nhận output Kaggle của chính run v60 đạt 28.23498, ZIP lưu riêng hoặc thư mục giải nén. Chúng kiểm đủ 18 SHA256 thành phần và ghi SHA256 của ZIP thực sự nạp. Bản history trong `notebooks/best/` lưu đúng phiên bản đã nộp. SHA256 ZIP do đội đóng gói trong receipt là `ed67c23159adf6c2ddf291720763cadfd69bcae3ff8f7ddb4ff5499122f14dfe`. Tên ZIP nộp tiếp tục là `/kaggle/working/submission.zip`.

**Lượt A/B portfolio 150k — đã chạy, xác minh và nộp.** [Notebook portfolio 150k](notebooks/experiments/qcc-150k-portfolio-check.ipynb) chạy invsqrt 200.540.928 shots và DQI 102.400 shots mỗi salt. Run `portfolio-150k-fbb2ff9f44`, `status=verified_improvement`, có ba trial PASS:

| Task / salt | Cost được chọn | Lỗi value / phase | SHA256 circuit |
|---|---:|---:|---|
| Invsqrt / rỗng | 74,361.66973599327 | — | `acc7b9c86b4f65c0204194779a85d2c6b6631538316ffab2091c416a178f60a0` |
| DQI / rỗng | 345,118,737,157.6359 | 0 / 0 | `f6b555a64f5924254bb8478c7f95179f49aa1383434c2e8e9b692cde1c44c76b` |
| DQI / `notebook-verification` | 346,703,820,210.0891 | 1 / 0 | `f6b555a64f5924254bb8478c7f95179f49aa1383434c2e8e9b692cde1c44c76b` |

DQI ở salt thứ hai được chọn vì baseline cũng có 1 lỗi value / 0 phase và cost mới thấp hơn; `errors_no_worse=true`. Chemistry giữ đúng 16 thành phần team-v60 vì receipt cho cùng cost `294,642,169.51167506`; không chạy verifier chemistry mới trong report này. Report ghi GM **28.240963175903506** (default), **28.19785946409149** (alternate), ZIP đầu ra SHA256 `63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215`. Người dùng xác nhận public score **28.24094**. `public_score` trong JSON là null; public score là bằng chứng do người dùng cung cấp riêng. Baseline input ZIP là v60 của đội (`ed67c231...`), donor ZIP là manwithacat-150k (`a0a6a29f...`).

## Kết quả submission portfolio 150k · 20/11/2026

Người dùng xác nhận đã chạy [notebook lưu theo điểm](notebooks/best/28.24094.ipynb) (nguồn: [notebook portfolio 150k](notebooks/experiments/qcc-150k-portfolio-check.ipynb)), nộp `/kaggle/working/submission.zip` và nhận **28.24094 public**. Đây là best public mới của đội.

| Mốc | Điểm | Chênh lệch |
|---|---:|---:|
| Baseline ban đầu | 28.09486 | — |
| Hybrid Atakan | 28.15096 | +0.05610 |
| Frontier v60 của đội | 28.23498 | +0.08402 so với hybrid |
| **Portfolio 150k của đội** | **28.24094** | **+0.00596 so với v60** |

- Cải thiện từ v60: **+0.00596**, tương đương khoảng **+0.0211%** theo điểm số.
- Cải thiện tích lũy từ baseline 28.09486: **+0.14608**.
- GM dự phóng từ receipt nguồn trước khi chạy: **28.24096317590351**. Điểm public thực tế thấp hơn khoảng **0.00002318**, khớp rất sát dự phóng sau làm tròn.
- Đây là bằng chứng public score do người dùng xác nhận; report không chứa trường public score (`public_score=null`).
- `selection`: invsqrt = manwithacat-150k; DQI = manwithacat-150k; chemistry = team-v60 (`same_cost_in_upstream_receipt`).
- Manifest của 18 thành phần và SHA256 ZIP đầu ra đã được đọc trực tiếp từ report. `submission_zip_sha256=63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215`.

**Baseline cho mọi thử nghiệm tiếp theo:** dùng đúng manifest 18 thành phần này, không quay lại v60 28.23498. Notebook mới phải xác minh hash từng member trước khi thay đúng một task.

### Kết quả pilot Invsqrt 43Q trên portfolio 150k · 20/11/2026

[Notebook `qcc-150k-invsqrt43-frontier.ipynb`](notebooks/experiments/qcc-150k-invsqrt43-frontier.ipynb) đã chạy trên Kaggle. Report `invsqrt43_150k.json`, run `invsqrt43-150k-7da7bc2a9c`:

- `status=no_screened_43q_candidate`; `packaging_status=baseline_fallback`; `official_candidate_verifier=null`. **Không có candidate mới để nộp.**
- Input ZIP đúng baseline 28.24094, SHA256 `63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215`, `source_zip_sha256_matches_report=true`.
- Invsqrt input SHA256 `acc7b9c86b4f65c0204194779a85d2c6b6631538316ffab2091c416a178f60a0`, 44Q, cost **74,361.66973599327**. DQI và chemistry được giữ nguyên.
- Đã enumerate và test toàn bộ **2,932/2,932 gaps**; 1,172 sample fits, 1,745 không có quadratic fit, 13 projection collisions, 2 vượt cost budget.
- Dynamic focus: chỉ số 13,305–14,328; 335 full-domain cut fits chồng lấn focus. Union của các fit có thể phủ toàn bộ overload trong focus, nhưng MILP lower bound thư giãn vẫn cần **ít nhất 107 CCX**, trong khi ngân sách là **20 CCX**. Bound bỏ qua xung đột dây/endpoint nên chi phí khả thi thực tế không thể thấp hơn.
- Greedy focus selection còn 626 overloaded instructions chưa phủ; global partial selection còn 912 trong focus và allocator vẫn cần **44Q**. Full-domain replay của partial 44Q circuit PASS trên 3,133,452 inputs với HMR seeds `None` và `42`; đây không phải verifier PASS cho candidate 43Q.
- Output ZIP fallback SHA256 `dd0b448f4d541e854074e4fb72977cd2d6e15fcca2f5d87bc7ad46cdbc6df7b4`; report ghi lại đúng 18 member hashes baseline. ZIP này là bản đóng gói lại baseline, không phải cải thiện; không nộp như submission mới với kỳ vọng tăng điểm.

**Kết luận nghiên cứu:** không tăng `MAX_GAPS` hoặc lặp lại cùng quadratic-fit search; toàn bộ gap đã được kiểm tra. Hướng pebbling affine/quadratic hiện tại bị chặn bởi chi phí tối thiểu 107 CCX so với ngân sách 20. Kết quả này chỉ bác bỏ family candidate và budget hiện tại, không chứng minh mọi cách tối ưu Invsqrt 43Q đều bất khả thi.

## Kết quả 19/11/2026

| Lượt | Bằng chứng | Kết quả |
|---|---|---|
| Frontier invsqrt / chemistry | Người dùng xác nhận notebook trước đã nộp và dự phóng trùng public | **28.20027 public**, tăng **0.04931** so với hybrid. [Notebook lưu theo điểm](notebooks/best/28.20027.ipynb) trỏ tới cùng Git blob với phiên bản frontier trong repo. Chưa có report hoặc SHA ZIP của lượt nộp để xác định chính xác từng thành phần. |
| Koushik Rudra v60, nguồn public | Mã nguồn v1, receipt và ZIP lấy từ Kaggle. Đã so đủ 18 hash và hash ZIP | GM nguồn **28.2349757429761**. DQI 0 value/phase errors ở salt rỗng và `v60check`, 102,400 shot mỗi salt. Invsqrt kiểm 200,540,928 shot, worst ratio 0.9994556025 tại x=231. |
| [Bộ biên dịch v60 của đội](notebooks/best/28.23498.ipynb) | Người dùng xác nhận đã chạy và nộp trên Kaggle ngày 19/11, kèm `v60_experiment.json` | **28.23498 public**. Run `v60-fc105917b4` chọn v60 cho cả ba task, khớp SHA256 của toàn bộ 18 thành phần, năm lượt verifier đều PASS. |

### Verifier trên Kaggle của đội · v60-fc105917b4

Báo cáo `v60_experiment.json` có SHA256 `c878585c1c4295cbb278b61b4632dede0579d19fcb0b4ea63c7b47474f266f8a`. Run dùng output Koushik Rudra v60 và 19 file input chính thức, khớp toàn bộ hash đã ghim trong notebook v60 (Git blob `edb076ac057a1501c3b997dac31fea02ebb0d245`). `status = complete`, `packaging_status = v60_reproduced`. Manifest 18 thành phần trong report khớp từng member của ZIP nguồn.

| Task | Shots mỗi lượt | Cost salt rỗng | Cost `notebook-verification` | Chi tiết |
|---|---:|---:|---:|---|
| `invsqrt` | 200,540,928 | 74,383.69875786705 | — | PASS, 44Q, worst error/tolerance 0.9994556024791729 |
| `dqi` | 102,400 | 345,236,065,276.47076 | 346,821,523,694.0469 | PASS cả hai lượt. Lỗi giá trị/pha lần lượt 0/0 và 1/0, 890Q |
| `dfthcsos` | 78,080 | 294,642,169.5116752 | 294,642,169.5116752 | PASS cả hai lượt, 427Q, 14,706 Toffoli toàn block, 4,022 Toffoli mỗi pass ANGLE |

Local GM là **28.234975742976097** với salt rỗng và **28.191885599978065** khi dùng cost salt `notebook-verification` cho DQI và chemistry, kết hợp invsqrt salt rỗng. Một lỗi giá trị DQI đi kèm cost DQI tăng **0.45924%**, tương ứng GM giảm khoảng **0.04309**. Receipt upstream dùng salt thứ hai `v60check`, còn run của đội dùng `notebook-verification`.

ZIP do notebook của đội đóng gói tại `/kaggle/working/submission.zip` có SHA256 `ed67c23159adf6c2ddf291720763cadfd69bcae3ff8f7ddb4ff5499122f14dfe` theo report. Hash toàn ZIP khác ZIP nguồn, còn hash 18 member khớp ZIP nguồn. Run cũng sinh bản DQI giảm 42,781 CNOT và 0 CCX để nghiên cứu, với hash `745e76cbe51b02e86e428969ad382f8b73ed3503d82ec8ae52cf3ef9424bbdfc`. Manifest đầu ra chọn `dqi.kmb` gốc v60, SHA256 `4471b4933c18fd654a3ab7cf15cb01958b98ccbd9b2ce37d567289fff10962f5`. Điểm public lấy từ lượt nộp do người dùng xác nhận.

### Đối chiếu nguồn v60

| Task v60 | Cost mặc định upstream | Thành phần thắng |
|---|---:|---|
| Invsqrt | 74,383.69875786705 | Leo Tang đóng gói mạch Maoxin123 `ecf908fec987b61a9aee39ceba0d9082abf7236547997aebfde9018243773be5` |
| DQI | 345,236,065,276.47076 | Koushik áp dụng thêm 18 vị trí pair-window lên e208d350, SHA `4471b4933c18fd654a3ab7cf15cb01958b98ccbd9b2ce37d567289fff10962f5`. Cost salt thứ hai 345,235,997,565.9845. |
| Chemistry | 294,642,169.5116752 | Family Leo Tang `66c43c75…`, NPZ `6ef06081cb9c5752ee7235c86d480ddfc5db027f01e5d5d66a544dbda85d1958` và 15 loader. |

ZIP nguồn v60 SHA256 `5a7d4c93c07ab9c3bb90a4aec10af73c5636896b4ae6add87da936fef90baafe`. Receipt SHA256 `b707ed5fcb4d3f99b3e72738802879726cfc89fd512c53285ffe1f99ff850be4`. Source UTF-8 SHA256 `67da3e82204306c97d9ecac45fc54529c9446dfc090a3259fe421650e4163cb2`. [Notebook nguồn](https://www.kaggle.com/code/koushikrudra/qcc-v60-frontier-verified) · [Receipt](https://www.kaggle.com/api/v1/kernels/output/download/koushikrudra/qcc-v60-frontier-verified/receipt.json).

**DQI.** Trên 349,389 CCX tĩnh, 300,852 nằm trong các đoạn liên tiếp X/CX/SWAP/CCX có ít nhất 8 CCX, với 400 dạng theo phép đổi tên dây. Kernel `d4b9263a…` gồm 1,330 lệnh, 36 dây và 42 CCX, khớp 239 lần. Tách được 42 tích của hai dạng tuyến tính trên hai nhóm 12 bit, truyền vào một nhóm 12 đầu ra. Biên dịch lại các đoạn CNOT giảm 1,330 còn 1,151 lệnh, vẫn 42 CCX. Đã thực sự ghép 239 bản, bớt **42,781 CNOT**. Hash mạch mới `745e76cbe51b02e86e428969ad382f8b73ed3503d82ec8ae52cf3ef9424bbdfc`. So đủ 36 đa thức Boolean của hai mẫu cho cùng chứng nhận `79efd3c8b98d2d620571f3b96e6537ceb79104960ee48bcd6b3ce991c662bd0f`. Đảo toàn bộ splice tái lập đúng SHA gốc. Đây là đối chứng cho bước giảm CCX. Các phép gom tích đơn giản trên các block một tầng đã sàng lọc cũng chưa giảm được CCX.

**Invsqrt.** LP kiểm ràng buộc trên 3,133,452 đầu vào với luồng HMR=0. Biên tốt nhất sau refit là 2.107×10⁻¹² vòng. Bỏ riêng rotation ở các chỉ số 7016, 7068, 7106, 7156 cho biên lần lượt −3.012, −12.953, −29.889 và −70.875 (đơn vị 10⁻¹² vòng). Dùng giá đối ngẫu để chọn parity trong 22 bit đầu vào làm biên tăng lên 2.337, 2.568, 2.812 khi thêm 1, 2, 3 rotation. Tuy nhiên phần cost tổng hợp tương đương Toffoli tăng từ 238.602 lên 245.325, 252.078, 258.826. Thử đổi parity tại bốn vị trí rotation rồi refit cũng không vượt mức đối chứng. Không chọn các mạch này để nộp.

**Chemistry.** Kiểm toàn bộ 15 loader v60 bằng mô phỏng bit song song trên 1,220 địa chỉ, khởi tạo word đúng cho cả hai chiều, theo dõi hệ số pha của từng phép HMR, selection và cleanup. Không có phép thay CCX bằng tổ hợp affine trong quét cục bộ này. So thêm các output boristown, Manvender và Atakan science17, ba bộ có cùng vector đếm CCX từng loader với v60. Các loader prvsiyan từ bảng góc khác đều trượt phép kiểm giao diện trên v60. Pilot xoay trực giao cột của `[W; H2_I]` bảo toàn Gram trong 2.3×10⁻¹⁶, chỉ giảm thành phần Lambda bậc hai khoảng 1.3×10⁻⁹. Đã dừng các nhánh này.

**Kiểm tra đóng gói.** Đã chạy luồng notebook với ZIP nguồn thật và verifier giả lập cho bước chọn/đóng ZIP. Kết quả khớp đủ 18 member. Đã kiểm chiều thuận/nghịch trên KMB DQI thật và dùng fixture thay số CCX để thử cập nhật header/packet. GM của smoke test dùng cost từ receipt nguồn.

**Đầu vào và output.** Nguồn Koushik là đầu vào của lượt lịch sử. Notebook thử nghiệm hiện nạp v60 từ ZIP của lượt 28.23498 do đội lưu. Output 28.20027 của đội là tùy chọn để so từng task. Báo cáo `v60_experiment.json` lưu cost, salt, run_id, lựa chọn và hash ZIP. `dqi_kernel.json` lưu vị trí, ánh xạ dây, tensor và chứng nhận cho lần thay kernel kế. Phiên bản hiện tại tên ZIP cố định là `submission.zip`. Lượt verifier đầy đủ của đội đã chạy trên Kaggle và được ghi ở mục v60-fc105917b4.

### Chẩn đoán đỉnh 44Q của invsqrt v60 · 19/11/2026

Phân tích cục bộ mạch invsqrt 20,578 lệnh từ run v60, SHA256 `ecf908fec987b61a9aee39ceba0d9082abf7236547997aebfde9018243773be5`. Giữ riêng 22 dây đầu vào và theo dõi 22 dây tạm. Phân tích bảo thủ dựa trên dây biết chắc bằng 0 cho 448 khoảng đỉnh. Replay bit-parallel trên cả 3,133,452 đầu vào hợp lệ, theo các batch 524,288 và lần lượt với HMR=0 rồi một luồng HMR theo seed 42. Phép hợp các vị trí trước lệnh mà mỗi dây tạm có ít nhất một trường hợp khác 0 tăng từ 5,653 lên 5,972 khi thêm luồng seed 42.

Khoảng dài nhất xuất hiện ở cả hai phép đo, từ **1,671 đến 2,554** theo chỉ số lệnh bắt đầu từ 0, tổng 884 vị trí trước lệnh. Kiểm quan hệ affine trên 44 dây và hằng số tại vị trí 1,671, 2,113 và 2,554 với 524,288 đầu vào đầu tiên, HMR=0, cho hạng đầy đủ ở cả ba vị trí. Một phép thay dây bằng tổ hợp XOR trên các dây còn lại không giải quyết được ba điểm đó trong lịch hiện tại. Đây là kết quả phân tích và replay của mạch v60, chưa có mạch 43Q, verifier mới hay điểm nộp mới.

### Pilot giải tính và tính lại cho invsqrt v60 · 19/11/2026

Đã triển khai và chạy toàn bộ bước sàng lọc của [notebook pilot 43Q](notebooks/experiments/qcc-v60-invsqrt43-pilot.ipynb) trong workspace, trên đúng `invsqrt.kmb` v60 có SHA256 `ecf908fec987b61a9aee39ceba0d9082abf7236547997aebfde9018243773be5`. Report `invsqrt43_pilot.json` của lượt `invsqrt43-95b4554160` có SHA256 `4d8a9ac23d0b46d1d670068529cefe92fdc355308cd2610b8da0ef653d8db7de`. Trạng thái `no_screened_43q_candidate`. Lượt này dùng mạch v60 đã xác minh làm đầu vào và không gọi verifier chính thức vì chưa có ứng viên đạt 43Q. Không có `submission.zip` mới hoặc điểm public mới.

- Sàng lọc 2,932 khoảng nghỉ phù hợp với bộ cấp phát, dài ít nhất 8 vị trí và có hai điểm chèn ở cấp cao nhất. Dùng 4,363 giá trị x để tìm biểu thức XOR bậc tối đa hai ở hai đầu khoảng, rồi tổng hợp với phép biến đổi tuyến tính và CCX. Có 1,172 khoảng dưới ngân sách 19 CCX riêng lẻ trên mẫu và **1,165 khoảng** vẫn đúng ở cả hai đầu khi replay toàn bộ 3,133,452 giá trị x trên HMR=0 và HMR seed 42.
- Với 422 khoảng đã replay chạm đến vùng 1,671–2,554, bài toán phủ lỏng cần ít nhất **41 CCX thêm vào** chỉ cho vùng này, kể cả khi bỏ qua xung đột giữa các khoảng. Con số áp dụng cho tập lịch và biểu thức đã tổng hợp. Ngân sách cho mục tiêu 28.30 theo cost DQI salt kiểm tra là **19 CCX thêm vào**. Ước lượng hòa vốn với invsqrt v60 chỉ cho phép khoảng 39.31 CCX thêm vào nếu đầu ra thực sự xuống 43Q.
- Phép hợp tất cả các khoảng đạt replay còn bỏ trống 3,217 vị trí đỉnh theo bộ cấp phát. Ghép tham lam dưới ngân sách 19 CCX để được một lịch thử toàn mạch còn 6,354/8,451 vị trí đỉnh chưa phủ và vẫn cần **44Q**. Lịch thử 44Q khớp mặt nạ pha, mặt nạ rotation và cleanup trên toàn miền theo hai luồng HMR. Mạch thử nhỏ độc lập giảm từ 4Q xuống 3Q, kiểm phần ghép lại dây và phase replay.
- Các dây 22–25 giữ thông tin chuẩn hóa trong khoảng nghỉ dài. Ở mỗi cặp điểm cắt đã xét, tồn tại hai x có các dây còn lại giống nhau và dây cần bỏ khác nhau dưới HMR=0. Ví dụ trước lệnh 401, x=1,048,576 và x=16 cho cùng giá trị trên 43 dây còn lại khi bỏ dây 25. Cần đổi biểu diễn chuẩn hóa hoặc cách thực hiện khối số học để thay đổi ràng buộc này.

Đối chiếu dự phòng DQI trên mạch v60. Họ 42 CCX `d4b9263a…` có đủ hạng 12 trên cả 4,095 lát song tuyến ứng với đầu vào thứ nhất khác 0. Họ 41 CCX `a91007ef…` có 1,052 lát hạng 11. Họ 40 CCX `e28d0c25…` có 152 lát hạng 10 và 1,440 lát hạng 11. Tính chất đủ hạng của mọi lát khác 0 được bảo toàn qua đổi cơ sở khả nghịch riêng ở hai đầu vào và đầu ra, nên hai họ nhỏ hơn không thể thay thẳng cho họ 42 CCX bằng các đổi cơ sở như vậy. Chưa có mạch DQI thay thế.

### Notebook chạy song song qua đêm trên v60 · 19/11/2026

Hai notebook dùng ZIP nguồn SHA256 `5a7d4c93c07ab9c3bb90a4aec10af73c5636896b4ae6add87da936fef90baafe` và receipt đối chứng `v60-fc105917b4`. Ngân sách mặc định mỗi notebook là 45 phút tìm kiếm, cộng thời gian xác minh. Cài đúng runtime theo manifest SHA256 đã ghi của v60.

| Nhánh | Sàng lọc cục bộ trên v60 | Lượt Kaggle |
|---|---|---|
| [DQI tensor](notebooks/experiments/qcc-v60-dqi-tensor-night.ipynb) | `dqi-tensor-smoke-6192026`, 40 giây, 203.216 bước trong 32/400 họ, chưa tìm được template giảm CCX. SHA256 đầu vào `4471b4933c18fd654a3ab7cf15cb01958b98ccbd9b2ce37d567289fff10962f5`. SHA256 chẩn đoán `94dc00fb5fd2153ec8a139008f86051f217f507d26f4c421c67f5ebf0ef6207e`. | `dqi_tensor_night.json`, 102.400 shots mỗi salt khi có ứng viên. |
| [Chemistry gauge](notebooks/experiments/qcc-v60-chem-gauge-night.ipynb) | `chem-gauge-smoke-6192027`, 65 giây, 3.315 phép thử không đổi Lambda bậc hai từ 270.1148412823841. SHA256 đầu vào `6ef06081cb9c5752ee7235c86d480ddfc5db027f01e5d5d66a544dbda85d1958`. SHA256 chẩn đoán `e6490747aa091572f508df6155e1f5186c08288de0e708bebb6b958afeb71057`. | `chem_gauge_night.json`, 78.080 shots mỗi salt khi có ứng viên. |

Đã kiểm phép rút gọn tensor GF(2) trên fixture, ghép và đảo ghép hai họ toy KMB khớp SHA gốc, và gradient hóa học bằng sai phân tâm. Thử luồng báo cáo và đóng gói cho cả hai notebook với receipt giả lập qua bốn trường hợp: không có ứng viên, verifier báo lỗi, một salt tăng cost, và cả hai salt giảm cost. Trường hợp cuối tạo ZIP 18 member và khớp manifest. Hai lượt sàng lọc trên v60 chưa có verifier chính thức cho ứng viên, cost mới, GM mới, ZIP mới hoặc điểm public mới.

## Baseline đã xác nhận

Nguồn: notebook `notebooks/best/28.09486.ipynb`, kế thừa portfolio của [boristown](https://www.kaggle.com/code/boristown/qcc-gap-3-residue-repair-and-c43-native-compiler). User đã nộp và báo **28.09486**.

| Task | Cost local, salt rỗng | Thông tin tài nguyên | SHA256 thành phần |
|---|---:|---|---|
| `invsqrt` | 75006.37653863191 | 44 qubit, 200540928 shots | `f2cdab0b7afc2e76aca12451113ef618e6f7e575a35a29f58264602dafb48726` |
| `dqi` | 347375470571.73334 | 890 qubit, 102400 shots, 0 value/phase errors ở salt rỗng | `ccc2ab84ed713901c5642c58890fc664a16a4842c1ebdc80edb56b11c96d6c8d` |
| `dfthcsos` | 294762632.0817748 | T = 14712; Q = 427; `lambda_eff = 46.92160235009843`; 78080 shots | `submission.npz`: `bdae290f5d6ba5282d3c91c9d4c96479c6dce8c161a8dbf92332a38723dd935b` |

Notebook baseline chứa manifest đủ **18 member**, đối chiếu hash input chính thức và xác nhận cả ba task bằng verifier. ZIP từ bản chạy được ghi SHA256 `8bc371be4d318e74e97d4cbc26d892260fbb931f7e6706a828fbfbd14fda8d37`; hash này chỉ áp dụng đúng artifact trong output notebook đã lưu, không suy ra ZIP tạo lại sẽ giống từng byte. DQI ở salt `notebook-verification` có cost **348971057306.39703**, **1 value error**, 0 phase error; chemistry hai salt đều cost **294762632.0817748**.

## Các thử nghiệm của chúng ta

| Nhánh | Artifact / bằng chứng | Kết quả thực tế | Hướng xử lý |
|---|---|---|---|
| **P1A — DQI rewrite** | [Notebook](notebooks/experiments/qcc-p1a-dqi-rewrite.ipynb); báo cáo `dqi_experiment.json` người dùng gửi ngày 16/11 | `no_rewrites_found`, chọn baseline. `moved_hmr=0`, `late_cz=0`, `control_merge=0`, `ccx_cancel_pairs=0`; 369010 cổng ba qubit trước và sau; Q=890. | Dừng quét lại cùng họ phép đổi; chưa chứng minh DQI hết dư địa. |
| **P1B — chemistry ANGLE loader** | [Notebook](notebooks/experiments/qcc-p1b-chemistry-loader.ipynb); `chemistry_experiment.json` người dùng gửi ngày 16/11 | `no_rewrites_found`; 15 loader, mỗi loader `ccx_removed=0`, `operations_after=operations_before`; mỗi loader kiểm 2048 địa chỉ. | Không lặp cùng phép tối ưu trên artifact cũ. |
| **P2A — refit W/H2_I** | [Notebook](notebooks/experiments/qcc-p2a-chemistry-refit.ipynb); output đã chạy, `run_id=b1271229a4` | Verifier chemistry PASS hai salt, cost **294762631.41066974** so với **294762632.0817748**. Local GM **28.09487537782971**, tăng **2.132180298985986e-8**. User nộp, public vẫn **28.09486**. | Cải thiện số học cực nhỏ, chưa có tăng điểm có ý nghĩa; tránh refit dài trên cấu trúc/khởi tạo tương tự. |
| **P2B — invsqrt** | [Notebook](notebooks/experiments/qcc-p2b-invsqrt-optimization.ipynb); output `run_id=cd26c22bfc` | `no_screened_improvement`. Reuse affine không xuống 43Q; merge Toffoli = 0; refit góc không giảm cost; bỏ góc nhỏ nhất không khả thi trong miền đã thử. Thêm góc làm cost screen tăng **75006.42554 → 75121.00655**. Không có candidate qua verifier chính thức; user báo không thấy submission trong output. | Thử thay lịch tính/biểu diễn khi có giả thuyết mới; screen hai luồng measurement không thay verifier. |
| **P3A — giảm chiều chemistry C44 → C43/C42** | [Notebook](notebooks/experiments/qcc-p3a-chemistry-compression.ipynb) | User báo **điểm vẫn y như cũ**; chưa có `p3a_experiment.json` hoặc receipts cụ thể trong tài liệu hiện có. Notebook có `baseline_fallback` khi không nhận candidate. **Không suy đoán pilot nào đã chạy hoặc lý do không tăng điểm.** | Cần output/report để phân tích trước khi thử P3B. |
| **Shared products hybrid** | [Notebook](notebooks/best/28.15096.ipynb) · [nguồn Atakan, run 370565476](https://www.kaggle.com/code/atakanaldemir/qcc-shared-products-and-controlled-refits?scriptVersionId=370565476) | Lượt đầu lỗi `FileNotFoundError` ở `science17_package.json`. Repo sửa ở `4b39a8a`. Ngày 18/11 người dùng xác nhận đã chạy hybrid, nộp và đạt **28.15096 public**. | Lưu hybrid làm đối chứng; dùng manifest và receipts của đúng lượt nộp khi so từng task. |

**Lưu ý P2A:** output sàng lọc từng có `screened_cost≈214119646` và `projected_gm≈31.25353` do tính thiếu lượt ANGLE. Đây **không phải** cost/GM đã xác minh. Mỗi pass chemistry dùng **4025 Toffoli**, forward + reverse **8050**, toàn block encoding **14712**. Dùng cost chính thức **294762631.41066974** trong bảng trên.

**Thời gian đã quan sát:** lượt P2A người dùng chạy khoảng **40 phút 30 giây** cho toàn notebook; refit có ngân sách 30 phút. P2B khoảng **93 giây**. Không chuyển những số đó thành dự báo cho nhánh khác.

## Hybrid đã nộp — 28.15096 public

Bản sửa input trên `main` ở commit `4b39a8a9af7adbdd5dc3ecb6c1f553de6b5133c4`. Bằng chứng về điểm là kết quả nộp do người dùng báo. Chưa có `hybrid_experiment.json` của lượt đó để đối chiếu phiên bản chính xác, run_id, lựa chọn từng task, cấu hình đã gắn, salt, cost, GM local, receipts và SHA256 ZIP. GM **28.150958723289854** là số từ run upstream.

- Input baseline vẫn cần dữ liệu cuộc thi, chemistry C44 và nguồn DQI baseline đúng hash. Hai input bổ sung là [Atakan shared products, version 1](https://www.kaggle.com/datasets/atakanaldemir/qcc-shared-4022-loaders-and-own703-weights/versions/1) và [Grant merged closings, version 4](https://www.kaggle.com/datasets/grantprater/vqcc-dqi-61c8348d-merged-closings/versions/4). Gắn bằng **Add Input** hoặc bật **Settings → Internet → On** để notebook tải khi thiếu.
- Tên output cố định: `/kaggle/working/submission.zip`. Báo cáo: `/kaggle/working/hybrid_experiment.json`.
- Khi nhận report, liên kết `run_id`, `selection`, `members`, `local_default_gm`, `alternate_salt_gm` và `submission_zip_sha256` với lượt nộp. Cấu hình input bên trên mô tả notebook.

## Đối chiếu notebook Asterios ngày 18/11/2026

Đã kiểm nguồn v23, receipt upstream và bytes invsqrt nhúng. Tác giả sử dụng mạch Maoxin123 `d0227f3c…`, DQI boristown `5f901c55…` và bộ chemistry với NPZ leotang09 `4d63be3d…`. Receipt ghi PASS cả ba task tại salt mặc định, có 0 value/phase errors DQI. Dùng score thực của từng task cho GM **28.2004255183**. Tại thời điểm đối chiếu v23 ngày 18/11, best đã nộp của đội là **28.15096**. Khi đó chưa có run_id, ZIP của đội hoặc điểm nộp mới cho nhánh này.

Kiểm tra tại workspace: invsqrt 178411 byte, giải mã và mã hóa lại khớp SHA, 44Q/20526 lệnh. Scan trạng thái chắc chắn bằng 0 cho 448 đoạn đỉnh bảo thủ. Số liệu, quy tắc đếm, hash nguồn/receipt và các ngưỡng 43Q nằm trong [kế hoạch hiện hành](IMPROVEMENT_PLAN.md). Trạng thái là đã kiểm artifact và phân tích tĩnh; bước tiếp theo là verifier trên portfolio chỉ thay invsqrt.

## Frontier invsqrt và chemistry pilot — 18/11/2026

Notebook [qcc-frontier-invsqrt-chemistry.ipynb](notebooks/experiments/qcc-frontier-invsqrt-chemistry.ipynb) xác minh hybrid 18 member, thử invsqrt Maoxin123 `d0227f3c548ae7f1a409159a143cf4a401de56a2414a5230a3efc4b38e0a8160` từ Asterios v23 (371053062), rồi thử lập lịch và hai loader chemistry. Nạp ZIP hybrid khớp manifest nếu có, hoặc dựng từ Atakan v1 và Grant v4. Dùng verifier gốc, full shots và các salt đã ghi trong hybrid. Notebook tạo `/kaggle/working/submission.zip` và `frontier_experiment.json`.

Pilot cục bộ trên invsqrt thật dời 13 phép ghi và cấp phát lại ancilla. Kết quả vẫn 44Q, không giảm CCX. Replay giữ cùng phase mask, rotation mask, thanh ghi đầu vào và cleanup trên toàn miền 3133452 đầu vào với hai luồng HMR cố định. Với hai loader nhiều CCX nhất từ science17 (angle 0: 292, angle 1: 287), phép gom cặp tích không tìm được rewrite. Luồng chọn artifact và kiểm ZIP 18 member đã qua smoke test bằng verifier giả lập. Dự phóng 28.20027 dùng cost upstream. Người dùng xác nhận ngày 19/11 đã nộp notebook này và đạt **28.20027 public**. Chưa có run_id Kaggle, full receipt hoặc hash ZIP của lượt nộp.

### Sửa khởi tạo verifier Python 3.13 — 18/11/2026

Người dùng báo lượt Kaggle trên bản `5fbe12a` đã qua phần nạp nguồn Atakan v1 và Grant DQI v4, sau đó dừng trong `setup_inputs()` với `TypeError`. Lệnh tìm thư mục cài đặt gọi `sysconfig.get_path()` mà thiếu tên đường dẫn. Đã sửa thành `sysconfig.get_path('purelib')` trong tiến trình Python của venv. Kiểm tra cục bộ bằng Python 3.13.5 và 3.12.14 với tệp giả lập xác nhận `setup_inputs()` chép tệp vào đúng venv, kiểm SHA256 và ghi `inputs_ready`. Tại thời điểm sửa, chưa có kết quả verifier hoặc ZIP tạo từ bản sửa và best public là 28.15096.

## Triển khai notebook A0 — Chemistry Structure Audit · 20/11/2026

Đã tạo và commit notebook [qcc-150k-chemistry-structure-audit.ipynb](notebooks/experiments/qcc-150k-chemistry-structure-audit.ipynb), latest notebook commit `fac2833093346cc556b303dc20c2ccbf9013a518`.

**Trạng thái: `implemented_not_run`.** Đây là commit code notebook, không phải một lượt chạy Kaggle. Chưa có run_id Kaggle, report `chemistry_audit.json`, output CSV hoặc verifier receipt mới; không có cost/GM/public score nào được cập nhật.

Notebook có 10 cells (9 code cells), chức năng:
- Nạp ZIP 18-member hoặc thư mục chemistry và xác minh 16 SHA256 chemistry của baseline 28.24094.
- Parse KMB v2 theo packet layout chính thức: header, packet order/length, register targets, operation/operand streams, angle data, INFO_TAG, wire IDs và condition stack.
- Có parser self-test bằng KMB fixture tổng hợp; đây là kiểm tra parser, không phải bằng chứng về artifact cuộc thi.
- Inventory NPZ với shape/dtype/byte order, hash raw NPY members và hash nội dung; phân tích tree_edges.
- Tạo profile CSV cho 15 ANGLE loaders và JSON/Markdown audit report.
- Fingerprint official verifier files; tùy chọn chạy verifier chemistry ở hai salt nếu đặt `RUN_OFFICIAL_VERIFIER = True`.
- Không sửa KMB/NPZ và không tạo/ghi đè `submission.zip`.

Notebook mặc định không chạy verifier dài. Nó chỉ đánh dấu historical verifier có thể tái sử dụng khi manifest 16 member khớp v60 và official runtime hashes cũng khớp. Historical log ghi replay 1,220 địa chỉ cho cả forward/reverse, word initialization, HMR phase, selection và cleanup; notebook không tuyên bố đã chạy lại replay đó. Report cố ý giữ trạng thái `audit_structural_complete_mapping_pending` cho tới khi trục R/B/C và pairing loader-to-tree-edge/word được chứng minh; không được coi phép chia đều số edge cho 15 loader là mapping đã xác minh.

**Input cần gắn trên Kaggle:** Notebook Output của portfolio 28.24094 (hoặc private dataset chứa ZIP đã lưu) và official Google Verifiable Quantum Circuit Compilation competition data. Sau khi chạy, phải kiểm tra `chemistry_audit.json` và `chemistry_loader_profile.csv`. Nếu R/B/C axis semantics hoặc mapping loader-to-tree-edge còn unresolved, chưa được bắt đầu A1; cần hoàn tất phân tích A0b trước.

## Đối chiếu notebook Maoxin123 28.24377 — 20/11/2026

Nguồn người dùng tải lên: `qcc-28-24-4-022-toffoli-chemistry-loaders.ipynb`; Kaggle URL: https://www.kaggle.com/code/maoxin123/qcc-28-24-4-022-toffoli-chemistry-loaders. Metadata của file: 12 cells, Python 3.13.18, kernel version `371632571`, Papermill duration khoảng 838.69 giây. Notebook ghi local GM **28.2437834045**; người dùng báo public score của notebook là **28.24377**. Đây là kết quả tham khảo ngoài repo, **không đổi best public của đội** (vẫn 28.24094).

### Thành phần và verifier output trong notebook

| Task | Candidate SHA256 | Cost | Q | Ghi chú |
|---|---|---:|---:|---|
| Invsqrt | `d0a9a694fe04e17c50339dca2352ea45066fb11a09f05d606ae645780d5449db` | 74,339.70916236911 | 44 | worst error/tolerance 0.9994556025 |
| DQI | `edcf0e622ae130ca7f2faa88d816a380c400c1dc688fba119e485db734b8c425` | 345,116,150,327.71313 | 890 | default salt: 0 value errors, 0 phase errors |
| Chemistry | 15 KMB blobs embedded; weight blob SHA `a36006b11f7eda395e3acfd0a4bac2470360c5c536168a3155de0ea47cf38c04` | 294,643,137.73357135 | 427 | `lambda_eff=46.9217168180`, T=14,706 |

Chemistry receipt còn ghi `error_1=0.01999999973509546`, `error_2=0.019999999735098823`, `E_gap=3.9148980002646567`. Base NPZ đầu vào có SHA `bdae290f5d6ba5282d3c91c9d4c96479c6dce8c161a8dbf92332a38723dd935b`; notebook thay W và H2_I, giữ các array khác theo code. Shape W=(8,143,44), H2_I=(8,44). Output chỉ in prefix SHA NPZ `a73b25d27cae`, không ghi full hash.

### So sánh đúng với best portfolio 28.24094

Cost baseline lấy từ report `portfolio-150k-fbb2ff9f44`; candidate cost lấy từ execution output trong notebook Maoxin:

| Task | Baseline 28.24094 | Maoxin candidate | Cost change | Đánh giá |
|---|---:|---:|---:|---|
| Invsqrt | 74,361.66973599327 | 74,339.70916236911 | −21.960574 (−0.029532%) | tốt hơn |
| DQI | 345,118,737,157.6359 | 345,116,150,327.71313 | −2,586,829.923 (−0.000750%) | tốt hơn ở default salt |
| Chemistry | 294,642,169.5116752 | 294,643,137.73357135 | +968.221896 (+0.000329%) | **xấu hơn** |

Dùng reference cost chính thức, GM default baseline tính lại là **28.240963175903506**; GM từ ba cost Maoxin là **28.243783404513927**, tăng **0.00282022861**. Thay từng task riêng trên baseline cho thấy:
- Chỉ thay Invsqrt: GM **28.2437437746**, tăng 0.00278059868.
- Chỉ thay DQI: GM **28.2410337361**, tăng 0.00007056019.
- Chỉ thay Chemistry: GM **28.2409322418**, giảm 0.00003093409.

Vì vậy gần như toàn bộ uplift của portfolio 28.24377 đến từ Invsqrt; DQI đóng góp nhỏ; chemistry weights trong notebook Maoxin còn làm GM thấp đi một chút so với chemistry v60 của đội.

### Kết luận chemistry loader

Đã giải nén 15 KMB từ blob nhúng và tính lại SHA256; cả 15 hash đều khớp với digest ghi trong notebook. So với manifest v60 của đội, **14/15 loader byte-identical**. Chỉ `angle_k_2.kmb` khác:
- v60 baseline: `e620e957a4942bb9ddb1b246519d177f9de104ae27c95261a88bd9e7ed99303f`
- Maoxin candidate: `e620e957a4942bb9ddb1b246519d177f9de104ae27c95261a88bd9e7ed99303e`

v60 đã có 4,022 Toffoli/pass ANGLE, 8,044 Toffoli cho forward+reverse, tổng 14,706 Toffoli và 427 qubit. Do đó headline 4,022-Toffoli loaders không phải mức giảm Toffoli mới so với baseline của đội. Notebook tuyên bố nén CNOT layers khoảng 64%, nhưng CNOT compression không trực tiếp giảm official chemistry cost `lambda_eff × T × Q`. Chemistry candidate của Maoxin có cùng T/Q nhưng `lambda_eff` cao hơn, nên cost xấu hơn 968.22.

### Giới hạn của notebook tham khảo

- Cell verifier gọi mỗi official CLI một lần với default arguments; không truyền salt. DQI/chemistry alternate salt chưa được kiểm chứng. Markdown có ghi Invsqrt `s1`, nhưng code verifier trong notebook chỉ gọi một lần nên chưa có receipt `s1` trong file này.
- Notebook chỉ nhúng artifact cuối (KMB/weight blob), không chứa generator tạo XOR-difference loaders hoặc code corank-2 reduced-gradient refit. Có thể dùng làm artifact donor, không thể tái lập phương pháp từ notebook này.
- Không fingerprint SHA của official runtime/verifier files.
- ZIP output 50,489,754 bytes nhưng notebook không ghi full ZIP SHA256 và không assert manifest chính xác 18 members.

### Hành động và quyết định

1. **Giữ A0** làm audit baseline 28.24094, không thay bằng Maoxin candidate. A0 manifest đã có lỗi gõ SHA của v60 `angle_k_2`: code ban đầu ghi `…03e` (hash của Maoxin), trong khi report v60 chính thức ghi `…03f`. Đã sửa thành `…03f` ở commit `c40dba1be27207a3f2ce771df3ef14e6e31a5eff`. Đây là bug có thể khiến A0 từ chối đúng ZIP baseline; cần chạy lại A0 sau bản sửa.
2. Thêm A0b vào [IMPROVEMENT_PLAN.md](IMPROVEMENT_PLAN.md): so sánh/verify candidate Maoxin và các thành phần theo cả hai salt.
3. Ưu tiên kiểm chứng hybrid **Maoxin Invsqrt + Maoxin DQI + chemistry v60 hiện tại**. Không lấy Maoxin W/H2_I theo mặc định.
4. Kiểm tra DQI `edcf0e62` ở salt phụ, so value/phase errors với v60 (v60 salt phụ có 1 value error, 0 phase error); kiểm tra Invsqrt `s1` bằng verifier API.
5. Chỉ sau khi đủ receipt, hash runtime, manifest 18 member và full ZIP SHA mới đánh dấu candidate verified. Best public của đội vẫn là **28.24094** cho tới khi người dùng nộp và xác nhận.

## A0 parser self-test correction — 20/11/2026

Người dùng chạy notebook A0 trên Kaggle và báo lỗi tại cell parser self-test:

`ValueError: parser-self-test: unsupported/unknown operation byte 0x50 at op 3`.

**Root cause đã xác minh:** bảng `OP_NAMES` trong cell 3 bỏ sót hai operation types hợp lệ của KMB v2:
- `0x50 = HMR` (one-qubit target + one classical-bit target).
- `0xD0 = HMR_IF` (HMR có thêm one condition bit).

Đối chiếu enum chính thức trong [Kickmix binary format — Operation Types](https://github.com/quantumlib/Qualtran/blob/main/docs/kickmix/kickmix_binary_format.md): `HMR = 0x0 | OP_HAS_1Q | OP_HAS_1B`; `HMR_IF = 0x0 | OP_HAS_1Q | OP_HAS_1B | OP_HAS_COND`. Byte `0x50` do đó không phải byte hỏng hoặc packet offset sai; nó là HMR hợp lệ mà parser table đã bỏ sót.

**Đã sửa notebook** [qcc-150k-chemistry-structure-audit.ipynb](notebooks/experiments/qcc-150k-chemistry-structure-audit.ipynb):
- Thêm `0x50: HMR` và `0xD0: HMR_IF` vào `OP_NAMES`.
- Mở rộng synthetic fixture để cover cả HMR và HMR_IF.
- Cập nhật operation count từ 10 lên 11; one-qubit target count 4→5; one-bit target count 2→3; condition-bit count 2→3; cập nhật operand streams tương ứng.
- Self-test giờ assert HMR tổng 2, gồm một `HMR` và một `HMR_IF`.

Commit sửa parser: `6c82e2207df214e8c291d5946620893d544c996b`. Blob SHA sau sửa: `a76f6742370941d9ae8f6b1592a56086ac574eaa`. Đã fetch lại file và xác nhận các opcode/assertion/counts có trong notebook.

**Trạng thái:** code đã sửa và static content đã kiểm tra; chưa có bằng chứng người dùng đã chạy lại notebook trên Kaggle. Không ghi A0 PASS, không suy ra 15 KMB đã parse thành công. Bước tiếp theo: pull phiên bản notebook mới nhất, Save Version → Save & Run All; nếu self-test qua nhưng parser gặp opcode khác trong KMB thật, ghi byte/op index và đối chiếu enum chính thức trước khi sửa. Không bỏ qua opcode lạ.

## A0 parser self-test stale assertion — 20/11/2026

Sau khi sửa opcode HMR, người dùng chạy lại notebook và gặp `AssertionError` tại dòng:
`assert fixture["header"]["num_ops"] == 10`.

**Root cause:** fixture đã được mở rộng từ 10 lên 11 operation để cover thêm `HMR_IF (0xD0)`, nhưng assertion đếm operation vẫn giữ giá trị cũ 10. Đây là lỗi kiểm thử nội bộ, không phải lỗi KMB parser hoặc baseline artifact.

**Đã sửa** [qcc-150k-chemistry-structure-audit.ipynb](notebooks/experiments/qcc-150k-chemistry-structure-audit.ipynb):
- Đổi assertion `num_ops == 10` thành `num_ops == 11`.
- Thêm comment nêu rõ fixture cover 11 operations, bao gồm hai biến thể HMR.

Commit: `ea75a21942ce33cc507406f18832b11b2e71dd2d`. Blob SHA: `ae747b9b7ee3f41f1177630ade9ede9adbf90b9b`. Đã fetch lại notebook và xác nhận assertion cũ không còn; các assertion HMR=2, HMR=1, HMR_IF=1 và operand streams mới đều tồn tại.

**Trạng thái:** static verification PASS; chưa chạy lại notebook trên Kaggle và chưa xác nhận parser chạy qua các KMB thật. Người dùng cần cập nhật đúng phiên bản mới nhất và Save & Run All. Nếu cell self-test qua, tiếp tục kiểm tra report parser cho 15 KMB và mọi lỗi phát sinh tiếp theo.

## A0 — kết quả Kaggle run đầu tiên và filename false-negative — 20/11/2026

Người dùng upload executed notebook `google-quantum-ai-competition.ipynb`; Run ID `chem-a0-38c2066793`. Đã đọc toàn bộ output 10 cells.

### Kết quả đã xác nhận từ execution

- Parser self-test: **PASS**, bao gồm `HMR=1`, `HMR_IF=1`, tổng HMR=2; không còn lỗi opcode/assertion cũ.
- Baseline source: ZIP `/kaggle/input/notebooks/ptquanh/google-quantum-ai-competition/submission.zip`, bundle kind `full_18_member_portfolio`.
- Code `copy_manifest_from_zip` chỉ trả về thành công sau khi exact ZIP member set khớp `PORTFOLIO_MANIFEST` và SHA256 từng member đều pass. Do đó execution đã xác nhận **18/18 portfolio members** khớp manifest; trong đó chemistry 16/16.
- ZIP container SHA256 thực tế `dd0b448f4d541e854074e4fb72977cd2d6e15fcca2f5d87bc7ad46cdbc6df7b4`, khác ZIP SHA gốc `63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215`. Đây là container-byte mismatch/repackaging, không phải payload mismatch vì exact member manifest và member hashes đều đã xác minh.
- **15/15 ANGLE loaders parse PASS**, parse_errors rỗng; tất cả loader 128 qubit; selection width=11; word register width=8; static CCX sum=4,022 (không đồng nhất official Toffoli metric).
- NPZ SHA256 `6ef06081cb9c5752ee7235c86d480ddfc5db027f01e5d5d66a544dbda85d1958`; keys: U, W, H2_I, H1_I, Hsym_lower, tree_edges, angle_words.
  - U shape=(8,143,76); W=(8,143,44); H2_I=(8,44); H1_I scalar; Hsym_lower=(2926,); tree_edges=(75,2); angle_words=(1220,75).
  - tree_edges: 75 edges, 76 nodes, 1 component, forest, no self-loop, no duplicate undirected edges.
- Official competition runtime: `hash_match`; historical receipt eligible=True.
- Fresh official verifier: `not_run` (đúng cấu hình `RUN_OFFICIAL_VERIFIER=False`); không có fresh cost/score.

### Root cause của status audit_partial

Cell 6 so sánh `sorted(actual_angle_files)` với `expected_angle_files` tạo theo numeric index. Lexicographic sorting xếp `angle_k_10.kmb` trước `angle_k_2.kmb`; do đó check `angle_filename_set_matches` trả False dù 15/15 loader parse thành công và đủ tên. Đây là **false negative trong validation order**, không phải thiếu file.

### Đã sửa

Notebook `notebooks/experiments/qcc-150k-chemistry-structure-audit.ipynb`:
- So sánh exact filename sets + count thay vì list lexical.
- Thêm `missing_angle_files` và `unexpected_angle_files` vào loader summary.
- Thêm diagnostics in ra số file, missing và unexpected names.

Commit: `a5eaf7771b8f51958950000e0af1da58584ccd14`; notebook blob SHA: `19d837c29393fd69cd5d384be7337f757284d7f7`.

### Trạng thái sau lần chạy này và hành động tiếp

Execution hiện tại vẫn ghi `audit_partial` vì code chạy là phiên bản trước fix. Sau khi user chạy notebook commit mới, kỳ vọng status sẽ là `audit_structural_complete_mapping_pending` nếu các điều kiện khác giữ nguyên. Điều này chỉ có nghĩa structural audit đã qua; **không** có nghĩa A0 semantic mapping đã xong.

R/B/C axis labels và loader-to-tree-edge/word mapping vẫn unresolved. Official verifier fresh run chưa chạy. A1 chưa được mở cho tới khi A0b/source inspection xác minh mapping hoặc ghi rõ một kế hoạch A0b có bằng chứng; không suy diễn mapping từ 75 edges / 15 loaders.

## A0 rerun sau filename fix — structural audit PASS — 20/11/2026

Người dùng upload executed notebook `google-quantum-ai-competition(1).ipynb`. Run ID **`chem-a0-75c6602ac4`**. Đã đọc execution outputs của đủ 10 cells; execution_count 1–9 cho 9 code cells, không có traceback.

### Kết luận

**Status: `audit_structural_complete_mapping_pending` — structural checks PASS, semantic mapping vẫn pending.**

Input:
- Source path: `/kaggle/input/datasets/ptquanh/best-submission-of-gqai`
- Bundle kind: `chemistry_members_from_extracted_portfolio`
- Chemistry member hashes: 16/16 PASS.
- Lưu ý: lần chạy này dùng extracted chemistry dataset, không phải full 18-member ZIP. Không ghi nhận full-portfolio manifest/ZIP hash từ lần chạy này.

Parser:
- Self-test PASS; operation histogram gồm BIT_STORE1, CCX, CX, HMR, HMR_IF, INFO_TAG, POP_CONDITION, PUSH_CONDITION, X, X_IF, Z_POW — mỗi loại 1.
- ANGLE KMB parse: 15/15 PASS; parse_errors rỗng.
- Filename exact set angle_k_0..14: True; 15 files, không có missing/unexpected.
- Mỗi loader 128 qubit; selection width 11 (capacity 2,048); word register width 8.
- Static CCX sum 4,022, khớp historical angle-pass reference; đây không phải fresh official Toffoli resource metric.

NPZ:
- SHA256 `6ef06081cb9c5752ee7235c86d480ddfc5db027f01e5d5d66a544dbda85d1958`.
- Keys: U, W, H2_I, H1_I, Hsym_lower, tree_edges, angle_words.
- Shapes: U=(8,143,76); W=(8,143,44); H2_I=(8,44); H1_I scalar; Hsym_lower=(2926,); tree_edges=(75,2); angle_words=(1220,75).
- tree_edges: 75 edges, 76 nodes [0..75], 1 component, no self-loop, no duplicate undirected edge, cycle rank 0, forest; degree min 1, max 7.

Runtime/verifier:
- Official runtime status `hash_match`.
- Historical receipt eligible=True (conditional on matching 16 chemistry hashes and official runtime).
- Fresh official verifier `not_run` because `RUN_OFFICIAL_VERIFIER=False`.
- Historical reference only: Q=427, T=14,706, cost=294,642,169.5116752 on both recorded salts. These are not fresh measurements from this run.
- No submission.zip created or modified; no score/GM update.

Remaining A0 gate:
- `loader_to_tree_edge_mapping_verified=False`.
- `factorization_axis_labels_R_B_C_verified=False`.
- Status remains mapping_pending by design. Do not infer axis semantics from shape alone or infer 5 edges/loader from 75/15.
- This run's notebook prints only the CSV path `/kaggle/working/chemistry_loader_profile.csv` and JSON path `/kaggle/working/chemistry_audit.json`; the CSV/JSON contents were not embedded in the uploaded .ipynb output. Request these two artifacts separately before using per-loader ranking or writing a semantic mapper.

## A0b — Chemistry semantic & loader-to-tree-edge mapping audit — 20/11/2026

### Input artifacts received

Người dùng upload hai output từ A0 run `chem-a0-75c6602ac4`:
- `chemistry_audit.json`, SHA256 `bdec944aed81ac638c3b5863a7a3343af57d57e18ee10e68fc8f95012afdd656`.
- `chemistry_loader_profile.csv`, SHA256 `6ca7ffe90de79a91524db64b64f269d260879caabc979bfdc7b11f5c7952db49`, 4,531 bytes, 15 rows × 32 columns.

Chemistry NPZ SHA256: `6ef06081cb9c5752ee7235c86d480ddfc5db027f01e5d5d66a544dbda85d1958`. 16/16 chemistry member hashes match v60 manifest. Official verifier/runtime hashes in the JSON report match the pinned v60 runtime.

### CSV profile — observed facts

- 15/15 loaders parse PASS.
- All 15 have 128 qubits, 11-bit selection, five word registers `word_0..word_4`, each 8 bits.
- Therefore the observed circuit interface has `K=15`, `J=5`, `brot=8`.
- Static profile sums: CCX=4,022; HMR=1,129; reset-R=1,129; CX=214,814; total operations=224,256.
- Every KMB has `angle_words=0`, `unique_angle_words=0`, `info_tag_count=0`, and `z_pow=0`. These fields describe embedded KMB angle/Z_POW payload and INFO_TAG instructions; they do **not** imply that angle outputs are absent. The circuit outputs are exposed through the five `word_j` registers.
- Static CCX counts are not the official verifier's Toffoli-equivalent resource metric.

### NPZ shape and official-source contract

| Array | Shape | Working axis interpretation |
|---|---:|---|
| U | (8, 143, 76) | (B, R, N) |
| W | (8, 143, 44) | (B, R, C) |
| H2_I | (8, 44) | (B, C) |
| H1_I | scalar | scalar shift |
| Hsym_lower | (2,926,) | lower triangle for N=76 |
| tree_edges | (75, 2) | N−1 Givens edges |
| angle_words | (1,220, 75) | address × angle/edge index |

Official source excerpts and API signatures captured by A0 establish:
- Circuit selection addresses span `a < N + R*B`.
- `word_0..word_{J-1}` are output registers, each `brot` qubits.
- Official verifier decodes words as `theta/pi = word / 2**(brot - 1)` against the ordered Givens `tree_edges`.
- The verifier exposes `recover_words_from_circuits`, `register_layout`, `load_inputs`, `evaluate_words` and `reconstruct_u_vectors`.

Shape arithmetic is internally consistent:
- `N + R*B = 76 + 143*8 = 1,220` address rows.
- `N - 1 = 75` Givens edges.
- `K*J = 15*5 = 75` output words.

**Mapping hypothesis, not yet a verified result:** loader `k` maps to `angle_words[:, 5*k:5*(k+1)]`, and these columns map in order to `tree_edges[5*k:5*(k+1)]`. This is supported by the official register contract and dimensions, but exact per-loader replay is still required. Do not label it PASS based on shape arithmetic alone.

### A0b notebook committed

Created [`qcc-150k-chemistry-semantic-mapping.ipynb`](notebooks/experiments/qcc-150k-chemistry-semantic-mapping.ipynb).
- Latest notebook commit: `5e0e3ece3c244fe8d045fe5ca63315fd160f4848`.
- Notebook blob SHA256/SHA: `2e96e59b29fbd8378262714b20aa80517dbc8f6f`.
- 7 cells; notebook JSON structure checked after commit.
- Pins 16 chemistry member hashes and 13 official source/runtime hashes.
- Loads each KMB explicitly by numeric index; derives B/R/C/N, address domain, edge count, J/brot and selection width from the current NPZ + official API; fingerprints the `tree_edges` and `angle_words` reference arrays.
- Replays each of 15 KMBs independently with official `recover_words_from_circuits`; compares each output against its expected five-column `angle_words` slice; then checks the concatenated 1,220×75 table.
- Compares official `evaluate_words` metrics and reconstructs U vectors using the official math API.
- Writes incremental `chemistry_semantic_mapping.json`, `loader_edge_mapping.csv`, and `factorization_axis_analysis.md`.
- Does not include or redistribute official verifier source text, does not mutate baseline members, does not run the full official chemistry verifier, and does not create `submission.zip`.

**Status:** A0b code committed, **Kaggle execution pending**. A1 remains blocked until all 15 individual replays, the combined table equality and official word metrics pass. No fresh verifier cost, score or public-score change is claimed.

### A0b first execution result — run `chem-a0b-dbfa3f1676` — 20/11/2026

Received outputs:
- `chemistry_semantic_mapping.json`, SHA256 `a89fd60d97243c7dc2a327d3b2ae3cbf4ac15d03f14bff2346e82d57c2ce2a42`.
- `loader_edge_mapping.csv`, SHA256 `7f8b34f177846f900d03f143d1ffabd19e6adc4ebb157c171b3dd1060d101a1b`.
- `factorization_axis_analysis.md`, SHA256 `fd10b2908f97e68c3455a114f81f4767717df99593a7892d456c8c9563289965`.

Observed:
- 16/16 chemistry hashes and 13/13 official runtime/source hashes PASS.
- All factorization and interface checks PASS: (B=8,R=143,C=44,N=76), (N+RB=1,220), (N-1=75), (K=15,J=5,brot=8), selection width 11.
- The first replay reported only 1/15 isolated loader slices exact; combined table and reference metrics mismatched.
- **Do not interpret this as 14 bad loaders.** The first implementation called `recover_words_from_circuits((circuit,), num_angles=J, seed=42)` separately for each KMB. That does not reproduce the official family execution contract.

Official API contract recovered from hash-matched A0 source inspection:
- `verify.evaluate_circuits(inputs, circuits, tree_edges, ..., shots_per_address=64, seed=None, salt="")` is the official replay/evaluation path.
- It fingerprints the complete ordered family + factorization + tree, derives a seed from the fingerprint and salt, and calls `recover_words_from_circuits` for `inputs.num_orbitals - 1 = 75` angles.
- The complete ordered 15-circuit family must be passed together. Per-loader comparisons must be computed by slicing the full-family recovered table, not by invoking the verifier separately on each KMB.

### A0b NameError hotfix — 20/11/2026

The first corrected-family notebook had one stale metadata reference: `report["replay"]["seed"]` still read the removed `REPLAY_SEED` variable, causing a `NameError` in the config cell before replay began.

Fixed in commit `49ee0de456b5804fca7a66a7626a4098e0896772` (notebook blob `fc97b771a8f8e2b69d131f87a56bf451a37eeb49`):
- Replaced the stale fixed-seed field with `seed_policy` and the configured `OFFICIAL_SALTS`.
- After the official family fingerprint is computed, the notebook now writes `submission_sha256` and the salt-specific official seeds into the replay report.
- Re-scanned the entire notebook: zero remaining `REPLAY_SEED` references.
- No circuit, chemistry input, baseline ZIP, or submission artifact changed.

**Status:** code-level hotfix committed and checked. Kaggle Save Version → Run All is still required; no replay result or score is claimed from this patch.

### A0b corrected family-level replay notebook

Patched `qcc-150k-chemistry-semantic-mapping.ipynb`:
- Corrected commit: `9ecd38cf07d8ce083ae84619acb5cb5d75105b14`.
- Notebook blob: `e6cee0edd5a7a8f1bb4cd4b4f45f2685249fb035`.
- Uses official `verify_api.evaluate_circuits` with all 15 circuits, 64 shots/address and salts `""` and `"notebook-verification"`.
- Derives/report official submission digest and salt-specific seeds.
- Checks full recovered `(1,220,75)` table, every loader's 5-column slice, and official metrics against the NPZ `angle_words` reference.
- Isolated replay from run `chem-a0b-dbfa3f1676` is explicitly marked superseded and not authoritative.
- Still read-only: does not mutate KMB/NPZ, does not write `submission.zip`, and does not invoke outer `verify.verify`.

**Status at this notebook-commit stage:** mapping replay was pending when this code commit was recorded. It was subsequently completed in Kaggle run `chem-a0b-2acb0ae6ba`; see the following “A0b corrected family-level replay — successful Kaggle run” entry. A0b now passes its mapping gate. The outer `verify.verify` wrapper and fresh official cost receipt remain unrun.

### A0b corrected family-level replay — successful Kaggle run `chem-a0b-2acb0ae6ba` — 20/11/2026

**Received outputs from Kaggle:**
- `chemistry_semantic_mapping.json`, SHA256 `43cbe65f169acc2ff21b2b288d161081cfa86e41b06c970522ad57833de1829b`.
- `factorization_axis_analysis.md`, SHA256 `c879bf771ddacdd99cbd6b6cc244858e5edb0be987e78f016e9838340e9df67a`.
- `loader_edge_mapping.csv`, SHA256 `47745d9f69be7407536b3f1672136ed58c7546f2cdb202bbb317b0e291d820d8`.

**Verified from the output:**
- Run status: `semantic_mapping_verified`; warnings=[]; errors=[].
- Baseline chemistry manifest: 16/16 member SHA PASS.
- Pinned official source/runtime: 13/13 hashes PASS.
- Factorization axes: `U=(B,R,N)=(8,143,76)`, `W=(B,R,C)=(8,143,44)`, `H2_I=(B,C)=(8,44)`; derived `B=8,R=143,C=44,N=76`.
- Domain/interface: `N+R*B=1,220`; 75 angles/tree edges; `K=15,J=5,brot=8`; selection width 11.
- Official `evaluate_circuits` complete-family replay passed for both salts: `""` and `"notebook-verification"`; 64 shots/address = 78,080 expected shots per salt.
- For both salts: recovered shape `(1,220,75)`; full table exact match; official word metrics match reference words.
- Per-loader mapping: 15/15 slices PASS on both salts; loader k maps to columns `[5k:5(k+1))` and same-index tree-edge rows.
- Both salt rows report the same word-derived metrics: error_1=0.019999999987998396, error_2=0.019999999988000033, Lambda=283.1439626171074, E_SOS=-22144.188248000013, E_gap=3.914898000013636, lambda_eff=46.92156262935824.
- The replay resource fields report T=14,706 and Q=427, consistent with the historical chemistry receipt; **do not label this as a fresh outer verifier run**.

**Evidence boundary / decision:**
- `official_evaluate_circuits` ran; outer `verify.verify` wrapper status is `verify_wrapper_not_run`.
- No fresh official chemistry cost receipt, new GM, public score change, or submission ZIP was produced. Baseline 28.24094 and all 16 chemistry members remain unchanged.
- The earlier isolated replay (run `chem-a0b-dbfa3f1676`, 1/15 pass with arbitrary seed=42 and num_angles=J) remains superseded and is not evidence of bad loaders.
- **A0b mapping gate: PASS.** A1 QROM synthesis is unblocked. Per plan ordering, run A0c comparative audit of Maoxin123's 28.24377 candidate first, then A1 QROM synthesis if A0c does not supersede the near-term priority.

## Quy tắc ghi tiếp nhật ký

1. Trước khi thay code/đề xuất nhánh mới, đọc file này, notebook best, report mới nhất và [plan](IMPROVEMENT_PLAN.md). Nếu plan mâu thuẫn với bằng chứng mới, cập nhật plan hoặc nêu rõ chỗ đã lỗi thời.
2. Sau mỗi lượt chạy, thêm **ngày, nhánh, run_id, phiên bản notebook, hash artifact, cấu hình/salt, cost từng task, local GM, status/verifier, tên ZIP và điểm public nếu đã nộp**. Ghi rõ thông tin nào chưa có; không điền bằng ước lượng.
3. Chỉ đổi **best public** khi có điểm nộp được người dùng báo hoặc bằng chứng Kaggle tương đương; chỉ đổi **best local** khi verifier chính thức khớp đúng artifact. Đánh dấu riêng kết quả upstream, mô hình screen và dự phóng.
4. So điểm mới với best public đang ghi ở đầu nhật ký. Giữ baseline 28.09486 và manifest làm phương án dự phòng có thể phục hồi. ZIP cuối phải mang tên `submission.zip`, đúng 18 member và đối chiếu hash.
5. Nếu thiếu report hoặc đầu ra, ghi trạng thái **chưa rõ** và yêu cầu output cụ thể để chẩn đoán; không suy ra nguyên nhân hay tuyên bố thắng từ tên notebook.

## Nguồn để truy vết

- [Notebook best đã chạy](notebooks/best/28.09486.ipynb) và output verifier của nó.
- [Kế hoạch cải thiện](IMPROVEMENT_PLAN.md), đặc biệt các bài học P1–P2 và tiêu chí kiểm chứng P3.
- Notebook tương ứng trong `notebooks/experiments/`, hai report `dqi_experiment.json`, `chemistry_experiment.json` và output P2A/P2B do người dùng gửi; report JSON chưa được commit vào repo.
- [Atakan shared products, run 370565476](https://www.kaggle.com/code/atakanaldemir/qcc-shared-products-and-controlled-refits?scriptVersionId=370565476): kết quả của nguồn tham khảo, không phải kết quả nộp của repo.
