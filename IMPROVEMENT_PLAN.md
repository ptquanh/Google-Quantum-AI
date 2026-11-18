# Kế hoạch cải thiện điểm — mục tiêu 28.30

## Mốc hiện hành ngày 18/11/2026

Người dùng đã chạy notebook hybrid và nộp được **28.15096 public**. Các số liệu P1–P3A bên dưới dùng mốc lịch sử 28.09486. Bằng chứng chi tiết nằm trong [nhật ký](EXPERIMENT_LOG.md).

Từ 28.15096 lên 28.30, tích ba cost phải còn tối đa `(28.15096 / 28.30)^3 = 0.98428377` lần hiện tại. Nếu chỉ đổi invsqrt, cần giảm cost khoảng 1.572%. Với cost invsqrt tham chiếu upstream 74797.36536, mục tiêu sàng lọc là khoảng 73621.83. Hiệu chỉnh ngưỡng theo receipt của lượt nộp khi có.

Ưu tiên thử đổi lịch tính trên invsqrt hybrid 44Q của Maoxin123. Xác định các giá trị còn sống tại đỉnh qubit, thử giải phóng một ancilla rồi tính lại trước lần dùng tiếp theo. Nếu đạt 43Q, mức tăng chi phí cổng hiệu dụng tối đa để đủ 28.30 là khoảng 0.7174%, tương đương khoảng 12.20 đơn vị mỗi shot theo cost tham chiếu. Screen toàn miền và chạy verifier chính thức cho candidate. Nếu vẫn cải thiện nhưng chưa đủ mục tiêu, giữ phần tiết kiệm và ghép với một task khác đã kiểm chứng. Chưa có kết quả chạy nhánh này.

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

- Bản gốc: [notebooks/best/qcc-gap-3-residue-repair-and-c43-native-compiler(1).ipynb](notebooks/best/qcc-gap-3-residue-repair-and-c43-native-compiler%281%29.ipynb).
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
