# Kế hoạch cải thiện notebook từ baseline 28.09486

Cập nhật: 16/11/2026. Trạng thái: kế hoạch đã chốt, chưa triển khai các thí nghiệm.

## 1. Baseline đã được xác nhận — không có giai đoạn dựng lại P0

Dùng trực tiếp notebook người dùng đã gửi và chạy thành công:

- File: `qcc-gap-3-residue-repair-and-c43-native-compiler(1).ipynb`.
- Điểm người dùng xác nhận: **28.09486**.
- Điểm local lưu trong notebook: **28.094875356507906**.
- Nguồn công khai: [boristown — QCC: Gap-3 Residue Repair and C43 Native Compiler](https://www.kaggle.com/code/boristown/qcc-gap-3-residue-repair-and-c43-native-compiler).
- Các nhận xét trong kế hoạch áp dụng cho file đã gửi; notebook công khai có thể được cập nhật sau đó.

**Chấp nhận notebook này làm baseline ngay.** Không dành một milestone để tái tạo baseline, xây framework mới hoặc chạy lại toàn bộ baseline trước khi bắt đầu cải thiện. Giữ các cell dựng artifact, runtime, verifier và đóng gói hiện có; sửa hoặc thêm cell tối ưu trực tiếp vào một phiên bản cải tiến của notebook.

Bản gốc là mốc đối chiếu và phương án dự phòng. Các cell kiểm chứng sẵn có vẫn dùng để kiểm tra kết quả mới; việc bỏ P0 không có nghĩa bỏ kiểm chứng thay đổi.

Tài liệu này là plan; chưa phải notebook cải tiến hoặc kết quả tăng điểm đã đo.

## 2. Số liệu đối chiếu đã có

| Task | Cost trong lượt salt rỗng | Đặc điểm bản hiện tại |
|---|---:|---|
| invsqrt | 75006.37653863191 | 44 qubit |
| dqi | 347375470571.73334 | 890 qubit |
| dfthcsos | 294762632.0817748 | T = 14712; Q = 427; lambda_eff = 46.92160235009843; 4025 Toffoli/pass |

Hash thành phần đang hoạt động, lấy từ notebook:

| Thành phần | SHA-256 |
|---|---|
| invsqrt.kmb | `f2cdab0b7afc2e76aca12451113ef618e6f7e575a35a29f58264602dafb48726` |
| dqi.kmb | `ccc2ab84ed713901c5642c58890fc664a16a4842c1ebdc80edb56b11c96d6c8d` |
| dfthcsos/submission.npz | `bdae290f5d6ba5282d3c91c9d4c96479c6dce8c161a8dbf92332a38723dd935b` |

Notebook hiện tại chủ yếu khôi phục artifact đã tối ưu rồi kiểm chứng. Script `refit_dfthc_v2.py` được ghi ra đĩa nhưng không được gọi để tìm kiếm trong luồng chạy chính. Vì vậy, cần thêm bước tạo candidate mới vào notebook.

Các archive 4033, script chuẩn bị 4030 và ghi chú C43 là tài liệu lịch sử; không dùng kết quả của chúng thay cho kiểm chứng candidate trên bộ 4025 hiện tại.

## 3. Thứ tự triển khai

| Ưu tiên | Thay đổi trực tiếp trong notebook | Đầu ra cần có |
|---|---|---|
| P1-A | Mở rộng phép tối ưu mạch DQI | Candidate DQI mới, cost và lỗi so với mốc đã có |
| P1-B | Tối ưu các ANGLE loader chemistry | Bộ loader tương thích, cost toàn chemistry giảm |
| P2-A | Thực sự chạy refit chemistry với ngân sách giới hạn | Factorization mới và cost được verifier xác nhận |
| P2-B | Tối ưu lịch tính/uncompute của invsqrt | Candidate giảm tích qubit × chi phí cổng |
| P3 | Thay cấu trúc factorization chemistry | Bộ factorization/loader mới nếu P1–P2 không còn đủ dư địa |

Thực hiện từng nhánh thay đổi, đo kết quả rồi mới ghép những cải tiến tương thích. Không cần làm hết các nhánh mới có notebook sử dụng được: mỗi nhánh thành công có thể tạo một phiên bản notebook hoàn chỉnh.

### P1-A — Mở rộng compiler DQI

Cơ sở: `_apply_hw27()` trong bộ vá hiện tại chỉ tìm target qubit 864 và chốt đúng 8 vị trí. `_apply_cmerge()` chỉ xử lý một số mẫu CCX liên tiếp.

Các sửa đổi:

1. Thêm cell tối ưu sau khi notebook khôi phục được DQI `ccc2ab84`.
2. Tổng quát hóa tìm kiếm HW-27 sang mọi target phù hợp. Không áp lại 8 phép vá đã có trong baseline.
3. Kiểm tra đầy đủ target, control, classical record và điều kiện pha trước khi thay CCX bằng HMR + CZ có điều kiện.
4. Mở rộng control merge sang cửa sổ lớn hơn, chỉ di chuyển cổng khi xác nhận giao hoán và không vi phạm phụ thuộc.
5. Nếu ít cơ hội giảm cổng, phân tích vòng đời ancilla để thử tái sử dụng qubit và các lịch tính lại.
6. Ghi số ứng viên tìm thấy, số phép biến đổi được chấp nhận, Q, T, lỗi và cost thực tế.

Tiêu chí: giảm `R(epsilon_plus) × Q² × T`, không chỉ giảm số cổng tĩnh hoặc số qubit.

Ví dụ: giảm 890 xuống 880 qubit có lợi khi tích R × T tăng dưới khoảng 2,29%. Đây là điều kiện đánh đổi, chưa phải khả năng giảm qubit đã được chứng minh.

Kiểm tra nhanh các phản ví dụ DQI đã biết nếu có đầu vào tái hiện; sau đó dùng verifier chuẩn để đánh giá candidate.

### P1-B — Tối ưu ANGLE loader chemistry

Cơ sở: tổng hiện tại là 4025 Toffoli/pass và 14712 Toffoli cho toàn block encoding.

Các sửa đổi:

1. Tái sử dụng chẩn đoán và bộ đọc mạch đang có để xem chi phí từng loader.
2. Tìm biểu thức AND/XOR dùng chung và tối ưu cả khâu tạo, sử dụng và dọn ancilla.
3. Thử resynthesis cục bộ của phần giải mã coded words; trước mắt giữ nguyên bảng angle words và cây Givens.
4. Kiểm tra cả chiều forward/reverse, phase, selection và trạng thái scratch theo đúng giao diện loader.
5. Tính lại cost toàn chemistry trước khi chọn candidate.

Nếu giảm 100 Toffoli ở mỗi pass và cả hai lượt đều được giảm, tổng T giảm 200. Không lấy tiết kiệm của một đoạn nhân lên khi chưa đo toàn mạch.

Giảm chiều rộng một loader có thể không giảm Q = 427 của toàn hệ thống. Dùng resource breakdown hiện tại để xác định phần nào đang quyết định đỉnh sử dụng qubit.

### P2-A — Refit chemistry có giới hạn ngân sách

Cơ sở: refit được audit báo cáo đã giảm cost từ 294800829.22 xuống 294762632.08, tương đương khoảng 0,01296%; mức tăng GM có điều kiện khoảng 0,00121.

Các sửa đổi:

1. Chỉnh đường dẫn và imports của `refit_dfthc_v2.py` để dùng runtime, dữ liệu chính thức và factorization hiện tại trong notebook.
2. Thêm lời gọi optimizer; bắt đầu với W/H2_I, giữ angle words, tree và loader.
3. Cập nhật phần tính GM dự phóng: bỏ cost invsqrt/DQI lịch sử và mặc định T = 14722; dùng số liệu của portfolio đang xét.
4. Thử vài cấu hình Stage A/B, số biến zero được mở lại và warm-start.
5. Thử active-set linh hoạt thay cho việc luôn ép cả hai sai số sát trần và E_gap sát sàn; coi đây là giả thuyết cần so sánh.
6. Lưu NPZ rồi đọc lại và kiểm chứng bằng toán học/verifier chính thức trước khi dùng.

Ngân sách khởi đầu đề xuất: tối đa khoảng 30 phút cho nhánh refit, có checkpoint. Nếu chỉ cải thiện rất nhỏ trong khi P1 còn ứng viên, ưu tiên quay lại tối ưu cấu trúc.

Không giảm margin hoặc tăng iterations một cách máy móc. Theo dõi biên sai số, E_gap, Lambda và độ ổn định số học.

### P2-B — Invsqrt: giảm qubit hoặc chi phí cổng

1. Phân tích liveness và các qubit tạm trong mạch 44Q đang dùng.
2. Thử rescheduling/recompute để hướng tới 43Q nếu cấu trúc cho phép.
3. Đo cả qubit và Toffoli-equivalent; giữ candidate chỉ khi tích này giảm.
4. Khi thay góc hoặc mức chính xác, kiểm tra sai số trên miền đầu vào và phase/cleanup.
5. Chạy verifier đầy đủ cho candidate cuối.

Mốc 43Q là mục tiêu thử nghiệm, chưa phải kết quả hay cam kết.

### P3 — Chemistry: thay đổi cấu trúc để tìm mức tăng lớn hơn

Chỉ mở nhánh này sau khi đã có số liệu về dư địa P1–P2:

- Thử giảm chiều factorization, ví dụ C = 44 xuống 43, rồi refit.
- Thử thay nhóm thành phần hoặc cách biểu diễn bảng angle.
- Nếu đổi angle words hoặc cây Givens, tái biên dịch các loader tương ứng.
- Đánh giá toàn bộ tích lambda_eff × T × Q, bao gồm chi phí state preparation.
- Giữ đúng điều kiện sai số và giới hạn mạch của verifier.

Không suy luận rằng C giảm một đơn vị chắc chắn giúp điểm: lambda_eff và chi phí các phần khác có thể tăng.

## 4. Cách tích hợp vào notebook hiện có

Luồng notebook cải tiến:

1. **Khôi phục nguồn baseline:** dùng các cell đang hoạt động và các hash nguồn đã có.
2. **Sinh candidate:** thêm cell tối ưu theo nhánh đang thử, có cấu hình bật/tắt.
3. **Kiểm tra và chọn:** lưu candidate riêng; lỗi kiểm chứng hoặc không cải thiện thì dùng thành phần baseline.
4. **Tính điểm:** đọc kết quả verifier của các thành phần thực sự được chọn.
5. **Đóng gói:** dùng cell tạo ZIP hiện có, cập nhật manifest theo thành phần đã chọn.

Các hash baseline tiếp tục xác nhận đúng nguồn đầu vào. Candidate có hash mới, nên cần cập nhật kiểm tra hash ở verifier/đóng gói để đối chiếu manifest candidate thay vì buộc candidate phải bằng baseline.

Bổ sung một bảng kết quả ngắn ngay trong notebook: tên thí nghiệm, task, hash, Q, T/Toffoli-equivalent, lỗi, cost, GM và thời gian. Chỉ cần mức ghi nhận này; không tách thành một dự án xây framework.

Giữ nguyên attribution, LICENSE và NOTICE của các nguồn được kế thừa.

## 5. Kiểm chứng theo thay đổi, không tái dựng baseline

- Bắt đầu cải thiện ngay từ kết quả 28.09486 đã xác nhận.
- Dùng kiểm tra nhanh để loại candidate hỏng; chạy verifier đầy đủ cho candidate có triển vọng.
- Giữ cấu hình chính thức khi báo điểm cuối: invsqrt 200540928 shots, DQI 102400 shots; chemistry 78080 verified shots theo notebook đang dùng.
- Với thành phần không đổi, có thể dùng kết quả đã có để dự phóng GM và ghi rõ kết quả nào được tái sử dụng. Bản notebook cuối vẫn chạy các cell verifier sẵn có trên portfolio được chọn trước khi đóng gói.
- Chỉ mở rộng kiểm tra nhiều salt khi đánh giá candidate DQI có triển vọng, không coi đó là milestone P0 bắt buộc.
- Dùng các salt được chọn trước và một tập xác nhận riêng; không chọn candidate chỉ vì gặp salt thuận lợi.
- Nếu cần so sánh từng đầu vào chính xác giữa hai mạch, dùng bộ test có đầu vào cố định: đổi hash mạch có thể đổi mẫu ngay cả khi cùng salt.

Notebook đã ghi cost DQI ở salt thứ hai là 348971057306.39703 với 1 value error, trong khi salt rỗng có 0 value error. Giữ nguyên hai task còn lại thì GM tương ứng khoảng 28.05199. Vì thế cải thiện nhỏ cần được xác nhận đủ để phân biệt với dao động.

Các lần chạy đối chứng bổ sung chỉ thực hiện khi cần giải quyết nghi vấn cụ thể hoặc đánh giá candidate, không yêu cầu người dùng tái chứng minh baseline đã chạy thành công.

## 6. Mốc định lượng và tiêu chí hoàn thành

Bảng dưới dùng local GM 28.094875356507906 để tính độ nhạy. Đây là kịch bản có điều kiện, không phải kết quả thực nghiệm.

| Kịch bản, các yếu tố khác giữ nguyên | GM xấp xỉ |
|---|---:|
| Giảm 1% cost của một task | 28.18915 |
| Giảm 5% cost của một task | 28.57936 |
| Giảm 10% cost của một task | 29.09910 |
| Invsqrt 44 → 43Q, chi phí cổng không tăng | 28.31100 |
| DQI 890 → 880Q, R và T không đổi | 28.30731 |
| Chemistry giảm 100 Toffoli/pass ở cả hai lượt, lambda_eff và Q không đổi | 28.22335 |

Để đạt 29 cần giảm khoảng 9,07% cost một task, hoặc giảm đều khoảng 3,12% cả ba task. Để đạt 30 cần khoảng 17,87% hoặc 6,35% tương ứng.

Một phiên bản cải tiến hoàn thành khi:

- Notebook chạy từ đầu đến cuối với các input đã khai báo.
- Candidate mới vượt kiểm chứng thích hợp, cost cải thiện so với số liệu đối chiếu, và có ghi nhận biến động nếu liên quan.
- Tắt cell tối ưu hoặc candidate thất bại vẫn chọn được thành phần baseline đúng hash.
- ZIP chứa đúng những artifact đã kiểm chứng; bảng điểm khớp portfolio đó.
- Phân biệt rõ điểm dự phóng local và điểm thực tế sau khi người dùng nộp Kaggle.

## 7. Phạm vi cập nhật lần này

Lần cập nhật này chốt và lưu kế hoạch sửa notebook. Chưa chạy thí nghiệm tối ưu, sửa notebook, upload notebook gốc hoặc nộp Kaggle.

Tài nguyên: [cuộc thi và metric](https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation), notebook đính kèm và các script/receipt nhúng trong bản đã review.
