---
title: "Worklog Tuần 7"
date: 2026-11-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Đưa job gợi ý mỗi đêm lên AWS: Lambda, lịch chạy, alarm và runbook.
* Kiểm thử bảo mật cho v0.2.0: rà soát IDOR, quét ZAP baseline, thí nghiệm đầu độc gợi ý.
* Viết bản nháp đầu tiên của báo cáo bảo mật.

### Các công việc đã làm trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Hạ tầng job mỗi đêm bằng CDK: Lambda, EventBridge Scheduler lúc 02:00, quyền tối thiểu theo ADR-0017 (5 quyền trên `recs`, Scan 4 cột của `products`, Scan `events`), alarm prod khi 26 giờ không có lần chạy thành công, và runbook `recs-pipeline` | 26/10 | 26/10 | Issue #274, PR #275 |
| 2 | - Test E2E cho API sự kiện: ghi được sự kiện, từ chối `PURCHASE` và `userId` do client gửi; threat model E1, E3, E4 chuyển sang "Đã có" | 26/10 | 26/10 | Issue #276, PR #277 |
| 3 | - Sửa job mỗi đêm chỉ in một dòng JSON để CloudWatch Logs Insights tách được các trường | 27/10 | 27/10 | Issue #293, PR #294 |
| 3 | - Rà soát IDOR cho API đơn hàng: integration test người khác biết đúng `orderId` (xem và huỷ đều trả 404), thêm E2E cho cursor tự chế, 401 và `no-store` | 27/10 | 27/10 | Issue #295, PR #296 |
| 3 | - Thí nghiệm đầu độc gợi ý cho threat model E2: so sánh cộng dồn sự kiện lặp với lấy trọng số lớn nhất mỗi cặp người dùng–sản phẩm; spam lặp một thao tác giảm từ 38–43% xuống 0–2% số gợi ý | 27/10 | 27/10 | Issue #287, PR #290 |
| 3 | - Quét OWASP ZAP baseline trên dev: 0 FAIL, 12 WARN, 56 PASS; ghi các header bảo mật còn thiếu và cách sửa vào threat model L4, C3, rồi sửa L4 theo góp ý của trưởng nhóm (server không lộ phiên bản; SRI, COEP chấp nhận là không áp dụng; CSP phải cho phép Cognito và Google Fonts) | 27/10 | 27/10 | Issues #297, #300, PRs #298, #301 |
| 3 | - Thống nhất với trưởng nhóm cách chia việc bảo mật: mình nhận WAF và rủi ro C1 (gọi thẳng API Gateway); viết ghi chú dữ liệu cho bản v0.2.0 (dev, staging trộn 365 ngày dữ liệu giả lập, prod chỉ dùng sự kiện thật) | 27/10 | 27/10 | `docs/releases/v0.2.0.md` |
| 7 | - Bản nháp báo cáo bảo mật: threat model, kết quả IDOR, kết quả ZAP, thí nghiệm đầu độc gợi ý và các rủi ro còn mở | 31/10 | 31/10 | Issue #309, PR #310 |

### Kết quả đạt được tuần 7:

* Job mỗi đêm chạy trên AWS lúc 02:00 với đúng các quyền cần dùng, có alarm ở prod và runbook.
* API sự kiện có test E2E, API đơn hàng đã được kiểm tra IDOR.
* Thí nghiệm đầu độc cho thấy lấy trọng số lớn nhất mỗi cặp người dùng–sản phẩm làm spam lặp gần như vô dụng, nên pipeline giữ luật này.
* Báo cáo bảo mật có bản nháp đầu tiên, gom hết kết quả tới thời điểm này.

### Việc còn lại / tuần sau:

* Nghiệm thu bảo mật S1–S6 cho v0.2.0 trên staging.
* Chỉ số cuối của mô hình so với baseline.
* AWS WAF cho CloudFront ở prod.
