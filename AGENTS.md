# Hướng dẫn cho agent — Kaggle Google Quantum AI QCC

## Đọc trước khi làm

- **Bắt buộc đọc toàn bộ [EXPERIMENT_LOG.md](EXPERIMENT_LOG.md) ngay khi bắt đầu mọi lượt làm việc với repo**, kể cả khi agent mới được chuyển giao giữa cuộc trò chuyện. Đây là nguồn trạng thái về các thử nghiệm, best hiện tại và mức độ xác nhận kết quả.
- Đọc [IMPROVEMENT_PLAN.md](IMPROVEMENT_PLAN.md) để hiểu giả thuyết và ngân sách, cùng [EXPERIMENT_REGISTRY.md](EXPERIMENT_REGISTRY.md) để biết trạng thái/gate của từng nhánh. **Phần bắt đầu bằng “Kế hoạch kỹ thuật v5 — Google Quantum AI QCC: 28.24094 → 30+” là plan đang có hiệu lực; v4/v3 được lưu trong Git history, mọi phần v2 và “Lịch sử kế hoạch” chỉ để truy vết.** Sau đó kiểm tra notebook/report liên quan. Nếu plan mâu thuẫn với nhật ký hoặc output mới, dùng bằng chứng mới và cập nhật plan.
- Không tự coi output upstream, local GM, screen/projected GM hoặc tên notebook là điểm public của người dùng.
- Lưu notebook đạt mốc public đã xác nhận của đội trong `notebooks/best/` với tên `<điểm Public LB>.ipynb`. Giữ phiên bản tạo ra submission đạt mốc đó và cập nhật link trong nhật ký.

## Gate trước khi triển khai theo plan v5

- **P0a là blocker cho chemistry:** A0b full-family replay PASS, nhưng report cũ đảo nhãn R/B. Official contract dùng `U=(R,B,N)=(8,143,76)`, `W=(R,B,C)=(8,143,44)`, `H2_I=(R,C)=(8,44)`. Không dùng nhãn B=8/R=143 trong cost model, shape sweep hoặc notebook mới. Chỉ coi lỗi được sửa khi notebook/report chạy lại và resource assertions khớp T=14,706, Q=427.
- Tách **E0 (hypothesis), E1 (screen), E2 (equivalence), E3 (official-verified), E4 (submitted-public)**. Không nâng mức bằng chứng từ public notebook, static count, model projection hoặc SHA không khớp. Với ThemBones, snapshot leaderboard 31.64282 chỉ xác nhận team score tại ngày snapshot; 31.67924 trong slug không tự xác nhận exact notebook ZIP.
- Ưu tiên v5: **P0-L/A0e ThemBones 31.67924** (URL slug/lead, không phải score đã tái lập) và P0a chemistry axis contract chạy song song. Pin exact source+scriptVersionId+outputs, lineage, SHA task, rồi H_INV/H_DQI/H_CHEM one-task hybrid; chemistry phải thay nguyên nhóm NPZ+ANGLE, không ép donor 15 ANGLE. A0d Evgeny và A0c Maoxin là fallback; nếu A0e thiếu source/ZIP thì BLOCKED, không trì hoãn P1-DQI/P1-INV. Chỉ triển khai compiler P2 sau GO gate; không lặp các nhánh NO-GO.
- Khi triển khai notebook mới, tạo/cập nhật `EXPERIMENT_REGISTRY.md` cùng thay đổi; nhật ký đầy đủ vẫn là `EXPERIMENT_LOG.md`. Registry là bản đồ trạng thái ngắn, không thay thế receipts/log.

## Trong và sau thử nghiệm

- Giữ portfolio public mới nhất của đội làm baseline và fallback. Tại ngày 20/11/2026, baseline là **28.24094** với manifest 18 member trong `EXPERIMENT_LOG.md` / report `portfolio_150k_check.json`; 28.09486 chỉ là mốc lịch sử, không dùng làm fallback mới. Đầu ra nộp bài phải tên chính xác `/kaggle/working/submission.zip`, có đủ 18 member hợp lệ; không đổi tên theo nhánh/run_id.
- Phân biệt các trạng thái: ý tưởng/đã viết code/đã chạy cục bộ/đã qua verifier/đã nộp Kaggle. Không tuyên bố tăng điểm trước khi có bằng chứng phù hợp.
- Sau mỗi thử nghiệm, **cập nhật EXPERIMENT_LOG.md trong cùng thay đổi**: ngày, nhánh, phiên bản notebook, run_id, hash thành phần, nguồn và cấu hình input, chi phí, GM cục bộ, kết quả verifier, output ZIP và điểm public (nếu có). Nếu thiếu report thì ghi `chưa có`; không bịa số liệu.
- Khi best thay đổi, cập nhật mục “Trạng thái nhanh” và bảng kết quả trong nhật ký, kèm bằng chứng; đồng bộ phần trạng thái trong README/plan nếu chúng trở nên lỗi thời.
- Bảo toàn credit, LICENSE/NOTICE và kiểm tra hash của nguồn; không sửa verifier chính thức, số shots hoặc salt để tạo kết quả có vẻ tốt hơn.

Các chỉ dẫn này áp dụng cho toàn repo, đặc biệt `notebooks/best/` và `notebooks/experiments/`.
