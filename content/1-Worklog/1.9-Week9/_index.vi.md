---
title: "Worklog Tuần 9"
date: 2026-11-15
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Chạy các ca nghiệm thu của mình cho v1.0.0-rc.1 trên staging.
* Chốt rủi ro C1 (gọi thẳng API Gateway, bỏ qua WAF).
* Kiểm WAF trên prod sau khi deploy rc.1.

### Các công việc đã làm trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Chốt rủi ro C1 với trưởng nhóm: chấp nhận và ghi là giới hạn đã biết cho rc.1, vì muốn tắt URL `execute-api` cần custom domain với ACM mà nhóm không có; cập nhật `threat-model.md` | 09/11 | 09/11 | PR #407, `docs/security/threat-model.md` |
| 3 | - Nghiệm thu rc.1 trên staging, ca W1–W3 và E1: trang chi tiết sản phẩm mới trên máy tính và điện thoại 440 px, panel thông số (cuộn, mục lục, Esc trả focus), sản phẩm không có hiện đúng câu báo và API trả 404; bảng `events` có `VIEW`, `ADD_TO_CART` với `userIdHash` 64 ký tự, không có email hay `userId` gốc, TTL 90 ngày | 10/11 | 10/11 | `docs/releases/v1.0.0-rc.1.md` |
| 3 | - Báo `/favicon.ico` trả 403 (bản build chưa có favicon; S3 chỉ cho CloudFront đọc nên file không có trả 403 thay vì 404) | 10/11 | 10/11 | Issue #431 |
| 4 | - Review và duyệt PR phát hành `release/v1.0.0` → `main` cho rc.1, cùng Hoàng | 11/11 | 11/11 | PR #430 |
| 6 | - Kiểm WAF trên prod theo runbook: đặt rồi huỷ một đơn và gửi request thử có `<script>` trong query; trưởng nhóm chạy câu Logs Insights: request thử bị đếm (COUNT), 0 BLOCK, 49 request khác bị đếm đều mang payload thử trong `Referer` (không phải chặn nhầm) | 13/11 | 13/11 | `docs/runbooks/waf.md` |

### Kết quả đạt được tuần 9:

* Các ca rc.1 của mình đều đạt; sự kiện từ website được ghi đúng và ẩn danh trên staging.
* Rủi ro C1 đã có quyết định rõ ràng và được ghi là giới hạn đã biết.
* WAF prod hoạt động, không chặn nhầm, nên core rule set có thể chuyển từ đếm sang chặn.

### Việc còn lại / tuần sau:

* Cập nhật runbook WAF theo kết quả kiểm prod và chế độ chặn.
* Rủi ro L9: đăng xuất mọi thiết bị sau khi đặt lại mật khẩu.
