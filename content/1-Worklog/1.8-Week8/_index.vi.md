---
title: "Worklog Tuần 8"
date: 2026-11-08
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Chạy nghiệm thu bảo mật của v0.2.0 và hỗ trợ đưa bản này lên prod.
* Ghi chỉ số cuối của các mô hình gợi ý so với baseline.
* Thêm AWS WAF trước CloudFront ở prod, kèm runbook.

### Các công việc đã làm trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 3 | - Nghiệm thu bảo mật S1–S6 cho v0.2.0 trên staging: tài khoản B gọi `GET` hoặc huỷ đơn của A đều nhận 404 với câu báo chung, đơn của A không đổi, cùng các ca S còn lại | 03/11 | 03/11 | `docs/releases/v0.2.0.md` |
| 3 | - Chuyển các mục threat model O1, O4, O5, O6, O8 sang "Đã có" kèm tên test, sau khi Hoàng xác nhận; thêm kết quả S1–S6 vào báo cáo bảo mật | 03/11 | 03/11 | Issue #325, PR #326 |
| 5 | - Ghi kết quả S1–S6 vào checklist v0.2.0 và sửa bảng theo góp ý của trưởng nhóm | 05/11 | 05/11 | Issue #339, PR #350 |
| 5 | - Chỉ số cuối của các mô hình so với baseline hàng bán chạy (offline, 4 seed) và cổng chất lượng đã chặn các phiên bản yếu trên dev và staging | 05/11 | 05/11 | Issue #353, PR #354 |
| 5 | - AWS WAF cho CloudFront ở prod (ADR-0006): stack `shop-prd-waf` ở us-east-1, 5 rule, log che header `authorization` và cookie; dev, staging không có WAF; cập nhật threat model C2 | 05/11 | 05/11 | #351 |
| 5 | - Duyệt environment `production` cho lần deploy prod của v0.2.0 (phải là người khác trưởng nhóm duyệt) | 05/11 | 05/11 | `docs/releases/v0.2.0.md` |
| 5–6 | - Sửa WAF theo review: core rule set chỉ đếm tới khi xem log lần đầu, rate limit chung chỉ đếm `/api/`; viết runbook WAF; runbook `recs-pipeline` giải thích báo nhầm ở lần deploy đầu; sửa câu truy vấn log và phần dọn WAF | 05/11 | 06/11 | Issue #371, PR #372 |

### Kết quả đạt được tuần 8:

* v0.2.0 lên prod với đặt hàng và gợi ý; các ca bảo mật S1–S6 của mình đều đạt, mình duyệt lần deploy prod.
* Chỉ số cuối của các mô hình đã ghi lại so với baseline, cổng chất lượng được chứng minh hoạt động trên môi trường thật.
* WAF cho prod đã merge kèm runbook, sẵn sàng tạo ở lần phát hành prod kế tiếp.

### Việc còn lại / tuần sau:

* Nghiệm thu v1.0.0-rc.1 (trang chi tiết sản phẩm và sự kiện).
* Chốt cách xử lý rủi ro C1 với trưởng nhóm.
* Kiểm log WAF trên prod sau khi deploy rc.1.
