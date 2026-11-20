# Google Quantum AI — Verifiable Quantum Circuit Compilation

Kho lưu trữ phục vụ quá trình nghiên cứu và phát triển lời giải cho cuộc thi **[Google Quantum AI - Verifiable Quantum Circuit Compilation](https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation)** trên Kaggle.

> **Mục tiêu:** tối ưu các mạch lượng tử có thể kiểm chứng để giảm số qubit và số cổng đắt đỏ, qua đó hạ chi phí phần cứng cho các ứng dụng lượng tử thực tế.

## Tổng quan

Máy tính lượng tử sửa lỗi cần rất nhiều tài nguyên. Trong đó:

- **Logical qubit** quyết định quy mô phần cứng.
- **Toffoli/T gate** là các phép toán đắt đỏ, ảnh hưởng lớn đến thời gian chạy.
- **Ancilla** là qubit tạm và phải được trả về trạng thái sạch sau tính toán.

Thay vì huấn luyện trên một tập dữ liệu truyền thống, cuộc thi yêu cầu kết hợp **AI coding agents**, tối ưu cổ điển và hiểu biết thuật toán trong một vòng lặp:

1. Sinh hoặc chỉnh sửa mạch.
2. Kiểm chứng mạch bằng bộ verifier.
3. Đo chi phí tài nguyên.
4. Giữ lại các phương án đúng nhưng nhỏ và nhanh hơn.

Các mạch trong cuộc thi thuộc họ **kickmix**: logic cổ điển khả nghịch, cổng pha và measurement-based uncomputation. Cấu trúc này cho phép fuzz-test mạch rất lớn trên máy tính cổ điển mà không cần phần cứng lượng tử.

## Ba benchmark

| Task | Lĩnh vực | Bài toán tối ưu | Chi phí |
|---|---|---|---|
| `invsqrt` | Năng lượng nhiệt hạch | Nén mạch pha nghịch đảo căn bậc hai cố định $1/\sqrt{x}$ dùng trong mô phỏng tương tác Coulomb | $Q \times C$, với $C = \text{Toffolis} + \text{T gates}/4$ |
| `dqi` | Tối ưu tổ hợp | Tối ưu bộ giải mã syndrome Reed–Solomon khả nghịch cho Decoded Quantum Interferometry | $R(\epsilon_+) \times Q^2 \times T$ |
| `dfthcsos` | Hóa học lượng tử & năng lượng sạch | Đồng tối ưu tensor factorization, cây Givens rotation và QROM cho mô phỏng FeMoCo | $\lambda_{\mathrm{eff}} \times T \times Q$ |

Trong đó:

- $Q$: số qubit mỗi shot.
- $T$: số cổng Toffoli mỗi shot.
- $\epsilon_+$: cận tin cậy trên của tỉ lệ lỗi decoder trong task `dqi`.
- $R(\epsilon)=\frac{\ln 2}{-\ln(\frac{1}{2}+2\sqrt{\epsilon})}$.
- $\lambda_{\mathrm{eff}}=\sqrt{E_{\mathrm{gap}}(2\Lambda-E_{\mathrm{gap}})}$.
- Với `dfthcsos`, mạch `ANGLE` rộng hơn **128 qubit** sẽ bị từ chối.

## Cách tính điểm

Điểm tổng là trung bình nhân của mức cải thiện so với baseline trên cả ba benchmark:

```math
\text{Score}
=
\left(
\prod_{b=1}^{3}
\frac{\text{cost}^{\mathrm{ref}}_b}{\text{cost}_b}
\right)^{1/3}
```

**Điểm càng cao càng tốt.** Vì dùng trung bình nhân, một task yếu có thể kéo giảm đáng kể điểm tổng; tối ưu cân bằng cả ba task thường quan trọng hơn chỉ tập trung vào một task.

## Định dạng submission

Nộp một tệp `.zip` có cấu trúc:

```text
submission.zip
├── invsqrt.kmb           # hoặc invsqrt.kmx
├── dqi.kmb               # hoặc dqi.kmx
└── dfthcsos/
    ├── angle_k_0.kmb     # mỗi circuit có thể dùng .kmb hoặc .kmx
    ├── angle_k_1.kmb
    ├── ...
    ├── angle_k_<n-1>.kmb
    └── submission.npz
```

Yêu cầu quan trọng:

- Các mạch trong `dfthcsos` phải được đánh số từ `0`, liên tục và không được thiếu chỉ số.
- `submission.npz` chứa factorization `U`, `W`, `H2_I`, `H1_I`, `Hsym_lower` và cây Givens `tree_edges`.
- Một lượt chấm điểm mất khoảng **45 phút**.
- Luôn chạy verifier cục bộ trước khi nộp để tránh mất lượt submission vì lỗi cấu trúc hoặc tính đúng đắn.

## Timeline

Mọi deadline đều là **23:59 UTC** của ngày tương ứng, trừ khi ban tổ chức thông báo khác.

| Mốc | Thời gian |
|---|---:|
| Bắt đầu cuộc thi | 22/10/2026 |
| Mid-Competition Milestone Prize | 20/11/2026 |
| Kết thúc giai đoạn Longest Leader Prize | 04/01/2027 |
| Entry Deadline | 13/01/2027 |
| Team Merger Deadline | 13/01/2027 |
| Final Submission Deadline | 20/01/2027 |

Lưu ý:

- Muốn nhận **Mid-Competition Milestone Prize**, đội đứng đầu public leaderboard tại deadline phải công khai notebook theo yêu cầu.
- Với **Longest Leader Prize**, notebook đủ điều kiện và các dataset liên quan phải được công khai trước deadline tương ứng.
- Người tham gia phải chấp nhận luật cuộc thi trước Entry Deadline.

## Giải thưởng

Tổng giá trị giải thưởng: **150.000 USD**.

### Leaderboard prizes — 100.000 USD

| Hạng | Giải thưởng |
|---:|---:|
| 1 | 50.000 USD |
| 2 | 25.000 USD |
| 3 | 10.000 USD |
| 4 | 5.000 USD |
| 5 | 5.000 USD |
| 6 | 5.000 USD |

### Additional prizes — 50.000 USD

- Mid-Competition Milestone Prize: **10.000 USD**
- Longest Leader Prize: **10.000 USD**
- Single Task Performance Prizes: **30.000 USD**

Các giải bổ sung vẫn chịu yêu cầu của cuộc thi về giấy phép, khả năng tái lập và tài liệu hóa lời giải.

## Trạng thái thực nghiệm và hướng tiếp theo

[Nhật ký thử nghiệm và best hiện tại](EXPERIMENT_LOG.md) là nguồn đối chiếu bắt buộc trước khi phát triển hoặc nộp bản mới.

- **CURRENT BEST PUBLIC 31.67924** — người dùng xác nhận đã **sao chép nguyên [notebook công khai ThemBones](https://www.kaggle.com/code/danishlynxthembones/gift-from-thembones-vqcc-31-67924), chạy và nộp Kaggle**, nhận đúng 31.67924. Mục tiêu 30+ đã đạt, +3.43830 so với 28.24094. **Không chạy lại bản gốc chỉ để xác nhận.** Exact source notebook và ZIP chưa lưu trong repo; [trạng thái source pending](notebooks/best/31.67924-SOURCE-PENDING.md). Ghi rõ provenance ThemBones, không claim originality.
- **HISTORICAL reproducible fallback 28.24094**, người dùng xác nhận đã chạy và nộp portfolio 150k ngày 20/11/2026. [Notebook lịch sử](notebooks/best/28.24094.ipynb) · [Notebook thí nghiệm](notebooks/experiments/qcc-150k-portfolio-check.ipynb).
- [Nhật ký thử nghiệm](EXPERIMENT_LOG.md) lưu report **lịch sử 28.24094** `portfolio_150k_check.json`, run `portfolio-150k-fbb2ff9f44`, manifest 18 thành phần và SHA256 ZIP `63af4283…`. **Không áp các hashes/costs này cho 31.67924**.
- [Pilot Invsqrt 43Q trên portfolio 150k](notebooks/experiments/qcc-150k-invsqrt43-frontier.ipynb) đã chạy nhưng không tìm được candidate trong ngân sách 20 CCX; ZIP đầu ra là baseline fallback, không nộp như cải thiện. Chi tiết trong [Experiment Log](EXPERIMENT_LOG.md).
- [Baseline trước đó](notebooks/best/28.09486.ipynb) đạt 28.09486. Các nhánh P1A, P1B, P2A, P2B và P3A chưa có bằng chứng tăng điểm public.
- **Mục tiêu hiện hành: 32+** (30+ đã đạt). Đã **audit tĩnh notebook user-upload** 31.67924, SHA256 `52c90d69f47750ca397a70ae2244444034b75af7068a856583b1747e3fa81703`: notebook là **packer**, generator nằm ở Kaggle dataset riêng. [Báo cáo audit](THEMBONES_3167924_AUDIT.md) · [Plan v6](IMPROVEMENT_PLAN.md). Cần raw KMB/NPZ và generator source để tối ưu, **không rerun notebook gốc**. [Registry](EXPERIMENT_REGISTRY.md).

## Tài nguyên chính thức

- [Trang cuộc thi trên Kaggle](https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation)
- [Thông báo của Google Open Source Blog](https://opensource.googleblog.com/2026/10/announcing-verifiable-quantum-circuit-compilation-competition-on-kaggle.html)
- [Qualtran trên GitHub](https://github.com/quantumlib/Qualtran)
- [Định dạng mạch kickmix `.kmx`](https://github.com/quantumlib/Qualtran/blob/main/docs/kickmix/kickmix_format.md)
- [Companion paper — arXiv:2610.23832](https://arxiv.org/abs/2610.23832)

## Quy tắc sử dụng repo

Không commit trực tiếp các tệp submission dung lượng lớn, output tạm hoặc dữ liệu có điều khoản hạn chế. Khi chia sẻ notebook, dataset hay lời giải, cần tuân thủ đầy đủ [Competition Rules](https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation/rules) và yêu cầu về tính tái lập của Kaggle.
