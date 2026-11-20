# Hướng dẫn cho agent — Kaggle Google Quantum AI QCC

## Đọc trước khi làm

- **Bắt buộc đọc toàn bộ [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md) ngay khi bắt đầu mọi lượt làm việc với repo**, kể cả khi agent mới được chuyển giao giữa cuộc trò chuyện. Đây là nguồn trạng thái về các thử nghiệm, best hiện tại và mức độ xác nhận kết quả.
- Đọc [IMPROVEMENT_PLAN.md](IMPROVEMENT_PLAN.md) để hiểu giả thuyết và ngân sách, cùng [EXPERIMENT_REGISTRY.md](EXPERIMENT_REGISTRY.md) để biết trạng thái/gate của từng nhánh. **Phần bắt đầu bằng “Kế hoạch kỹ thuật v6 — Google Quantum AI QCC: 31.67924 → cao hơn” là plan đang có hiệu lực; v5/v4/v3 lưu trong Git history.** Sau đó kiểm tra notebook/report liên quan. Nếu plan mâu thuẫn với nhật ký hoặc output mới, dùng bằng chứng mới và cập nhật plan.
- Không tự coi output upstream, local GM, screen/projected GM hoặc tên notebook là điểm public của người dùng.
- Lưu exact notebook đã nộp trong `notebooks/best/<điểm Public LB>.ipynb` **chỉ khi thực sự có source**. Với best mới 31.67924, source chưa có trong repo; xem `notebooks/best/31.67924-SOURCE-PENDING.md`. **Không tạo notebook giả**, không sao chép 28.24094 rồi đổi tên.

## Gate trước khi triển khai theo plan v6

- **CURRENT BEST E4: 31.67924.** Người dùng đã **copy nguyên notebook ThemBones**, chạy và nộp Kaggle, xác nhận Public LB đúng 31.67924. Mục tiêu 30+ **đã đạt**. Không cần chạy lại notebook gốc, nộp lại hoặc verify cùng ZIP chỉ để chứng minh score.
- **Provenance:** [ThemBones — Gift from ThemBones VQCC 31.67924](https://www.kaggle.com/code/danishlynxthembones/gift-from-thembones-vqcc-31-67924). Không claim đây là thuật toán gốc của đội; giữ credit/license/NOTICE và kiểm Competition Rules.
- **Source pending:** exact .ipynb người dùng đã nộp, submission ZIP, SHA, scriptVersionId, task-cost receipts **chưa có trong repo**. E4 score không đồng nghĩa đã có E3 local verifier receipts. Nếu người dùng cung cấp notebook/ZIP đã chạy, **chỉ tải, lưu, phân tích tĩnh**, không rerun.
- **28.24094 chỉ là historical reproducible fallback**, không phải baseline hiện hành để đánh giá candidate. Không đưa 28.24094 vào các notebook best mới bằng cách đổi tên.
- **Ưu tiên v6:** P0 nhận exact source đã nộp → P1 static pipeline/task-cost analysis trên 31.67924 → P2 thử tối ưu task có ROI cao nhất → official verifier **chỉ cho candidate mới** → P3 user submission. Chỉ cập nhật best E4 khi người dùng xác nhận điểm cao hơn 31.67924.
- **Chemistry:** baseline cũ 28.24094 có trục R/B đúng `R=8,B=143,C=44,N=76`, nhưng **không được gán cho ThemBones 31.67924** khi chưa đọc NPZ. Nếu thay factorization phải thay NPZ+ANGLE đồng bộ; ANGLE width ≤128. A0d Evgeny/A0c Maoxin/P1 cũ chỉ là tham khảo.
- Tách **E0 hypothesis, E1 static screen, E2 equivalence, E3 official-verified new candidate, E4 submitted-public**. Không tuyên bố đã có task costs/manifest/hashes cho 31.67924 nếu chưa đọc artifact.
- Sau mỗi thay đổi thực nghiệm, cập nhật registry + log; không sửa nguồn best gốc để thử nghiệm.

## Trong và sau thử nghiệm

- Giữ **31.67924** làm current Public LB baseline, **28.24094** làm historical reproducible fallback. Số member của submission 31.67924 **chưa xác định**, không ép 18 nếu chemistry donor có shape/ANGLE count khác. Đầu ra candidate mới vẫn phải tên chính xác `/kaggle/working/submission.zip` với các member hợp lệ.
- Phân biệt các trạng thái: ý tưởng/đã viết code/đã chạy cục bộ/đã qua verifier/đã nộp Kaggle. Không tuyên bố tăng điểm trước khi có bằng chứng phù hợp.
- Sau mỗi thử nghiệm, **cập nhật EXPERIMENT_LOG.md trong cùng thay đổi**: ngày, nhánh, phiên bản notebook, run_id, hash thành phần, nguồn và cấu hình input, chi phí, GM cục bộ, kết quả verifier, output ZIP và điểm public (nếu có). Nếu thiếu report thì ghi `chưa có`; không bịa số liệu.
- Khi best thay đổi, cập nhật mục “Trạng thái nhanh” và bảng kết quả trong nhật ký, kèm bằng chứng; đồng bộ phần trạng thái trong README/plan nếu chúng trở nên lỗi thời.
- Bảo toàn credit, LICENSE/NOTICE và kiểm tra hash của nguồn; không sửa verifier chính thức, số shots hoặc salt để tạo kết quả có vẻ tốt hơn.

Các chỉ dẫn này áp dụng cho toàn repo, đặc biệt `notebooks/best/` và `notebooks/experiments/`.
