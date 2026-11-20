# Từ 28.24094 public đến 30+

## Ưu tiên sau submission 28.24094 · 20/11/2026

### Baseline đã khóa từ report

Report `portfolio_150k_check.json`, run `portfolio-150k-fbb2ff9f44`, có `status=verified_improvement`. Người dùng xác nhận public score của submission là **28.24094**; report để `public_score=null` vì không chứa trạng thái leaderboard. Notebook đã nộp được lưu tại [notebooks/best/28.24094.ipynb](notebooks/best/28.24094.ipynb).

| Task | Thành phần đang dùng | Cost salt rỗng | Cost `notebook-verification` |
|---|---|---:|---:|
| Invsqrt | manwithacat-150k, 44Q | 74,361.66973599327 | — |
| DQI | manwithacat-150k, 890Q | 345,118,737,157.6359 | 346,703,820,210.0891 |
| Chemistry | team-v60, 427Q | 294,642,169.51167506 | 294,642,169.51167506 |

DQI alternate có 1 value error / 0 phase error; baseline cùng salt cũng có 1 / 0 và cost baseline cao hơn. Vì vậy report đánh dấu `errors_no_worse=true` và chọn DQI manwithacat. Chemistry không được verifier chạy lại trong report; 16 thành phần được giữ nguyên vì receipt upstream cho cùng cost.

- GM receipt default: **28.240963175903506**.
- GM alternate: **28.19785946409149**.
- ZIP đầu ra: SHA256 `63af428340c43c415712039020d5db709fd0b379692c0badbc476aa43e4e4215`.
- Manifest 18 thành phần trong report là nguồn chuẩn. Không dùng ZIP v60 cũ làm baseline mới.

### Kết quả pilot Invsqrt 43Q · 20/11/2026

[Notebook `qcc-150k-invsqrt43-frontier.ipynb`](notebooks/experiments/qcc-150k-invsqrt43-frontier.ipynb) đã chạy; report `invsqrt43_150k.json`, run `invsqrt43-150k-7da7bc2a9c` kết luận `no_screened_43q_candidate` và `baseline_fallback`.

- Toàn bộ 2,932 gaps đã được kiểm tra; tăng `MAX_GAPS` không có ích.
- 335 fit overlap focus; relaxed MILP lower bound cần tối thiểu 107 CCX, lớn hơn ngân sách 20. Greedy không phủ được focus và partial global allocation vẫn 44Q.
- Full-domain replay PASS chỉ áp dụng cho partial circuit 44Q, không phải 43Q candidate; không có official candidate verifier receipt.
- ZIP đầu ra là baseline đóng gói lại (18 member hashes đúng baseline), SHA256 `dd0b448f4d541e854074e4fb72977cd2d6e15fcca2f5d87bc7ad46cdbc6df7b4`; **không nộp ZIP này để kỳ vọng cải thiện điểm**.

### Hướng tiếp theo

1. Dừng family pebbling affine/quadratic với ngân sách 20 CCX; không lặp lại cùng search trên cùng 44Q circuit.
2. Chuyển sang **chemistry loader synthesis** trên đúng NPZ/15 loader v60: chọn batch 0–1 làm pilot, tìm cách phân hoạch bit địa chỉ và tái tổng hợp đa đầu ra; tính cả forward/reverse, HMR phase, cleanup và resource toàn block. Không lặp lại gauge rotation 3–6 cột đã không giảm Lambda.
3. Nếu muốn quay lại Invsqrt, cần một phép biến đổi khác về cấu trúc (không chỉ thay subset gap hoặc nới số lượng gap), và phải có phân tích cost trước khi chạy verifier tốn kém.
4. Chỉ mở lại DQI khi có template hoặc phân rã mới ngoài 400 họ đã screen; không quét lại cùng family tensor đã thất bại.

Mỗi lượt chỉ đổi một task, giữ manifest 17 thành phần còn lại, đo verifier với đúng salt và tính lại GM default/alternate. Không dùng ước lượng local hoặc điểm public của upstream thay cho verifier của candidate cuối.

### Sau pilot invsqrt

Nếu không có candidate:

1. Không lặp lại cùng phép fit trên cùng mạch. Lưu các gap không thể biểu diễn, collision witnesses và đoạn pressure chưa phủ vào log.
2. Chuyển sang **chemistry loader synthesis** trên đúng NPZ/15 loader v60: chọn batch 0–1 làm pilot, tìm cách phân hoạch bit địa chỉ và tái tổng hợp đa đầu ra; tính cả forward/reverse, HMR phase, cleanup và resource toàn block. Không lặp lại gauge rotation 3–6 cột đã không giảm Lambda.
3. Chỉ mở lại DQI khi có template hoặc phân rã mới ngoài 400 họ đã screen; không quét lại cùng family tensor đã thất bại.

Mỗi lượt chỉ đổi một task, giữ manifest 17 thành phần còn lại, đo verifier với đúng salt và tính lại GM default/alternate. Không dùng ước lượng local hoặc điểm public của upstream thay cho verifier của candidate cuối.

[Nhật ký thử nghiệm và best hiện tại](EXPERIMENT_LOG.md) là nguồn sự thật cho trạng thái đã chạy; phần bên dưới là kế hoạch lịch sử tại mốc 28.23498.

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
