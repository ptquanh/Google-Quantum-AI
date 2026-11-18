# Hướng dẫn cho agent — Kaggle Google Quantum AI QCC

## Đọc trước khi làm

- **Bắt buộc đọc toàn bộ [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md) ngay khi bắt đầu mọi lượt làm việc với repo**, kể cả khi agent mới được chuyển giao giữa cuộc trò chuyện. Đây là nguồn trạng thái về các thử nghiệm, best hiện tại và mức độ xác nhận kết quả.
- Đọc [IMPROVEMENT_PLAN.md](IMPROVEMENT_PLAN.md) để hiểu giả thuyết và ngân sách, rồi kiểm tra notebook/report liên quan. Nếu plan cũ mâu thuẫn với nhật ký hoặc output mới, dùng bằng chứng mới và ghi rõ sự khác biệt.
- Không tự coi output upstream, local GM, screen/projected GM hoặc tên notebook là điểm public của người dùng.
- Lưu notebook đạt mốc public đã xác nhận của đội trong `notebooks/best/` với tên `<điểm Public LB>.ipynb`. Giữ phiên bản tạo ra submission đạt mốc đó và cập nhật link trong nhật ký.

## Trong và sau thử nghiệm

- Giữ bản baseline đã xác nhận 28.09486 để đối chiếu và làm fallback. Đầu ra nộp bài phải tên chính xác `/kaggle/working/submission.zip`, có đủ 18 member hợp lệ; không đổi tên theo nhánh/run_id.
- Phân biệt các trạng thái: ý tưởng/đã viết code/đã chạy cục bộ/đã qua verifier/đã nộp Kaggle. Không tuyên bố tăng điểm trước khi có bằng chứng phù hợp.
- Sau mỗi thử nghiệm, **cập nhật EXPERIMENT_LOG.md trong cùng thay đổi**: ngày, nhánh, phiên bản notebook, run_id, hash thành phần, nguồn và cấu hình input, chi phí, GM cục bộ, kết quả verifier, output ZIP và điểm public (nếu có). Nếu thiếu report thì ghi `chưa có`; không bịa số liệu.
- Khi best thay đổi, cập nhật mục “Trạng thái nhanh” và bảng kết quả trong nhật ký, kèm bằng chứng; đồng bộ phần trạng thái trong README/plan nếu chúng trở nên lỗi thời.
- Bảo toàn credit, LICENSE/NOTICE và kiểm tra hash của nguồn; không sửa verifier chính thức, số shots hoặc salt để tạo kết quả có vẻ tốt hơn.

Các chỉ dẫn này áp dụng cho toàn repo, đặc biệt `notebooks/best/` và `notebooks/experiments/`.
