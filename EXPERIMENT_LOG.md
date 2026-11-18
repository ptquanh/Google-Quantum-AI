# Nhật ký thử nghiệm và best hiện tại — Google Quantum AI QCC

Cập nhật: **18/11/2026**. Đây là nguồn đối chiếu của repo cho kết quả thực nghiệm. [Kế hoạch cải thiện](IMPROVEMENT_PLAN.md) mô tả giả thuyết và ngân sách, có thể cũ hơn nhật ký này. Mọi con số dưới đây giữ riêng ba cấp bằng chứng: **điểm Kaggle người dùng đã nộp**, **verifier cục bộ**, và **ước lượng/nguồn tham khảo**.

## Trạng thái nhanh

- **Best public đã xác nhận của chúng ta: 28.09486**, từ [notebook baseline đã chạy](notebooks/best/qcc-gap-3-residue-repair-and-c43-native-compiler%281%29.ipynb). Đây là bản an toàn để so sánh và fallback.
- **Local GM của baseline với salt rỗng: 28.094875356507906**. Khác với điểm public đã quan sát.
- P1A, P1B, P2A, P2B và P3A **chưa có bằng chứng tăng điểm public**. P2A có cải thiện local cực nhỏ, không thay đổi điểm hiển thị 28.09486.
- [Hybrid shared products](notebooks/experiments/qcc-shared-products-hybrid.ipynb) dựa trên nguồn tham khảo có **GM upstream được báo cáo 28.150958723289854 (xấp xỉ 28.15096)**. Chưa có kết quả chạy hết notebook hybrid của chúng ta hoặc điểm nộp Kaggle do người dùng cung cấp. **Không ghi 28.15096 là best của chúng ta.**
- File nộp phải là **`/kaggle/working/submission.zip`**, đúng tên `submission.zip`. Một lượt chưa tạo được ZIP hoặc lỗi input không phải kết quả kiểm chứng.

## Baseline đã xác nhận

Nguồn: notebook `notebooks/best/qcc-gap-3-residue-repair-and-c43-native-compiler(1).ipynb`, kế thừa portfolio của [boristown](https://www.kaggle.com/code/boristown/qcc-gap-3-residue-repair-and-c43-native-compiler). User đã nộp và báo **28.09486**.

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
| **Shared products hybrid** | [Notebook](notebooks/experiments/qcc-shared-products-hybrid.ipynb); [notebook Atakan, run 370565476](https://www.kaggle.com/code/atakanaldemir/qcc-shared-products-and-controlled-refits?scriptVersionId=370565476) | Phối hợp invsqrt 44Q của Maoxin123, DQI closings của Grant Prater và chemistry loader/own703. Điểm **28.15096 là upstream tham khảo**, chưa phải submission của chúng ta. Lượt chạy user báo `FileNotFoundError` tại `science17_package.json`, dừng trước ZIP. Đã sửa notebook trong repo: ưu tiên input đã gắn, hoặc tải các dataset public version ghim và kiểm SHA256; hướng dẫn bật Kaggle Internet. Chưa có kết quả chạy lại sau sửa. | Chạy lại trên Kaggle; đọc `hybrid_experiment.json`, receipts và `submission.zip`; sau khi nộp mới cập nhật best public. |

**Lưu ý P2A:** output sàng lọc từng có `screened_cost≈214119646` và `projected_gm≈31.25353` do tính thiếu lượt ANGLE. Đây **không phải** cost/GM đã xác minh. Mỗi pass chemistry dùng **4025 Toffoli**, forward + reverse **8050**, toàn block encoding **14712**. Dùng cost chính thức **294762631.41066974** trong bảng trên.

**Thời gian đã quan sát:** lượt P2A người dùng chạy khoảng **40 phút 30 giây** cho toàn notebook; refit có ngân sách 30 phút. P2B khoảng **93 giây**. Không chuyển những số đó thành dự báo cho nhánh khác.

## Bản hybrid đang chờ đối chiếu

Notebook hybrid nguồn hiện trên `main` được sửa ở commit `4b39a8a9af7adbdd5dc3ecb6c1f553de6b5133c4`. Phần tìm input đã được kiểm tra cú pháp, dùng input gắn sẵn, cache khi tải và chặn hash sai bằng bài test cô lập. **Chưa chạy đầy đủ verifier Kaggle hoặc quan sát điểm public của bản này.**

- Input baseline vẫn cần dữ liệu cuộc thi, chemistry C44 và nguồn DQI baseline đúng hash. Hai input bổ sung là [Atakan shared products, version 1](https://www.kaggle.com/datasets/atakanaldemir/qcc-shared-4022-loaders-and-own703-weights/versions/1) và [Grant merged closings, version 4](https://www.kaggle.com/datasets/grantprater/vqcc-dqi-61c8348d-merged-closings/versions/4). Gắn bằng **Add Input** hoặc bật **Settings → Internet → On** để notebook tải khi thiếu.
- Tên output cố định: `/kaggle/working/submission.zip`. Báo cáo: `/kaggle/working/hybrid_experiment.json`.
- Chỉ xem là candidate mới khi các hash, verifier và ZIP cuối đều PASS; trạng thái `mixed_portfolio_packaged`/`baseline_fallback` có thể vẫn dùng thành phần baseline. Nếu input hoặc verifier lỗi, ghi lỗi và không tuyên bố đạt 28.15096.

## Quy tắc ghi tiếp nhật ký

1. Trước khi thay code/đề xuất nhánh mới, đọc file này, notebook best, report mới nhất và [plan](IMPROVEMENT_PLAN.md). Nếu plan mâu thuẫn với bằng chứng mới, cập nhật plan hoặc nêu rõ chỗ đã lỗi thời.
2. Sau mỗi lượt chạy, thêm **ngày, nhánh, run_id, phiên bản notebook, hash artifact, cấu hình/salt, cost từng task, local GM, status/verifier, tên ZIP và điểm public nếu đã nộp**. Ghi rõ thông tin nào chưa có; không điền bằng ước lượng.
3. Chỉ đổi **best public** khi có điểm nộp được người dùng báo hoặc bằng chứng Kaggle tương đương; chỉ đổi **best local** khi verifier chính thức khớp đúng artifact. Đánh dấu riêng kết quả upstream, mô hình screen và dự phóng.
4. Giữ baseline 28.09486 làm mốc fallback đến khi một submission mới được xác nhận tốt hơn. Không coi tệp ZIP còn lại từ session cũ là artifact hiện hành. ZIP cuối phải mang tên `submission.zip`, đúng 18 member và đối chiếu hash.
5. Nếu thiếu report hoặc đầu ra, ghi trạng thái **chưa rõ** và yêu cầu output cụ thể để chẩn đoán; không suy ra nguyên nhân hay tuyên bố thắng từ tên notebook.

## Nguồn để truy vết

- [Notebook best đã chạy](notebooks/best/qcc-gap-3-residue-repair-and-c43-native-compiler%281%29.ipynb) và output verifier của nó.
- [Kế hoạch cải thiện](IMPROVEMENT_PLAN.md), đặc biệt các bài học P1–P2 và tiêu chí kiểm chứng P3.
- Notebook tương ứng trong `notebooks/experiments/`, hai report `dqi_experiment.json`, `chemistry_experiment.json` và output P2A/P2B do người dùng gửi; report JSON chưa được commit vào repo.
- [Atakan shared products, run 370565476](https://www.kaggle.com/code/atakanaldemir/qcc-shared-products-and-controlled-refits?scriptVersionId=370565476): kết quả của nguồn tham khảo, không phải kết quả nộp của repo.
