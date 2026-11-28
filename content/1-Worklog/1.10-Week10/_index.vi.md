---
title: "Worklog Tuần 10"
date: 2026-11-22
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Đóng rủi ro L9: đăng xuất mọi thiết bị sau khi đặt lại mật khẩu.
* Viết chương workshop 5.5 (gợi ý và bảo mật dữ liệu).
* Chạy các ca nghiệm thu của mình cho v1.0.0.

### Các công việc đã làm trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Cập nhật runbook WAF theo kết quả kiểm prod và chế độ chặn | 16/11 | 16/11 | Issue #459, PR #460 |
| 2 | - Rủi ro L9: trigger Post confirmation của Cognito gọi `AdminUserGlobalSignOut` sau khi đặt lại mật khẩu, nên phiên cũ trên các thiết bị khác bị thu hồi | 16/11 | 16/11 | Issue #461, PR #464 |
| 3 | - Thử lỗi của trigger trên dev cùng trưởng nhóm: lỗi IAM trả `UserLambdaValidationException`, throttle trả `UnexpectedLambdaException`, và Cognito đổi mật khẩu trước khi trigger chạy | 17/11 | 17/11 | Issue #475 |
| 3 | - Giấu chi tiết lỗi của trigger khỏi trình duyệt (mã cố định `SESSION_REVOKE_FAILED`) và thêm alarm prod theo Errors + Throttles bằng metric math, vì hàm bị throttle có 0 Errors | 17/11 | 17/11 | Issue #475, PR #476 |
| 3 | - Chương workshop 5.5 (gợi ý tự xây và bảo mật dữ liệu): sinh dữ liệu và đánh giá mô hình ở máy, chạy pipeline trên AWS, ẩn danh dữ liệu người dùng, thí nghiệm đầu độc và chi phí | 17/11 | 17/11 | Issue #480, PR #486 |
| 5 | - Sửa chương 5.5 theo review; ghi vào threat model (L14) giới hạn đổi username và email qua Cognito | 19/11 | 19/11 | PRs #504, #506 |
| CN | - Nghiệm thu v1.0.0 trên staging, ca N1, N4, N5, N7: đơn 3 món đúng tổng tiền chuyển từ `PENDING` sang `CONFIRMED`; đổi mật khẩu thì đăng xuất mọi nơi (refresh token cũ bị thu hồi); username sai luật bị từ chối, tên hợp lệ hiện ngay trên header; đường dẫn không có hiện trang 404 | 22/11 | 22/11 | `docs/releases/v1.0.0.md` |

### Kết quả đạt được tuần 10:

* Rủi ro L9 đã đóng: đặt lại mật khẩu thì đăng xuất mọi thiết bị, lỗi không lộ chi tiết, prod có alarm.
* Chương workshop 5.5 đã merge sau review.
* Các ca v1.0.0 của mình đều đạt trên staging.

### Việc còn lại / tuần sau:

* Chụp ảnh minh hoạ cho chương 5.5 trên stack sandbox riêng.
* Nghiệm thu v1.0.1.
