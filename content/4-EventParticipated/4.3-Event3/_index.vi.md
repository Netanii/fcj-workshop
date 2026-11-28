---
title: "Sự kiện 3"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Buổi talk về AWS Security Agent: design review và kiểm thử xâm nhập có AI hỗ trợ

- **Ngày:** 24/10/2026
- **Địa điểm:** Văn phòng AWS Việt Nam, tòa Bitexco, TP. Hồ Chí Minh
- **Vai trò:** Người tham dự
- **Diễn giả:** Nguyễn Tuấn Thịnh

![Tại buổi talk](security-agent-2026-10-24-checkin.jpg?width=360px)

### Nội dung chính

Buổi talk giới thiệu **AWS Security Agent**, dịch vụ của AWS giúp nhóm phát triển kiểm tra bảo mật trong suốt vòng đời phát triển:

- **Design security review:** agent đọc tài liệu thiết kế và đối chiếu với các yêu cầu bảo mật mà tổ chức định nghĩa một lần, trước khi viết code.
- **Code security review:** có thể review pull request trong repo GitHub đã kết nối.
- **Kiểm thử xâm nhập theo yêu cầu:** các AI agent tìm hiểu ứng dụng từ tài liệu, mã nguồn và tài khoản test, rồi chạy chuỗi tấn công vào ứng dụng web đã deploy (bao phủ OWASP Top 10) và báo cáo lỗ hổng kèm đường tấn công và cách sửa.
- **Quy tắc an toàn:** chỉ được bắt đầu kiểm thử sau khi chứng minh sở hữu mục tiêu, các request tới URL ngoài mục tiêu bị chặn, có thể khai báo URL ngoài phạm vi, tài khoản test lưu trong AWS Secrets Manager hoặc lấy từ hàm Lambda. Công cụ này hỗ trợ chứ không thay thế kiểm thử xâm nhập chuyên nghiệp.
- Diễn giả chia sẻ tài liệu: hướng dẫn bắt đầu, cách chạy kiểm thử xâm nhập và design review, tài liệu chính thức và trang giá.

![Slide tài liệu tham khảo](security-agent-2026-10-24-slide.jpg)

### Điều mình học được

- Đây là buổi gần nhất với chuyên ngành và phần việc của mình trong dự án. Trước đó mình kiểm tra shop bằng threat model, test IDOR và quét OWASP ZAP baseline; buổi talk cho thấy agent có thể dùng ngữ cảnh của ứng dụng để tìm lỗi mà công cụ quét bỏ sót.
- **Review thiết kế trước khi viết code** giống cách nhóm làm với threat model: phát hiện lỗi thiết kế sớm thì rẻ hơn sửa sau khi deploy.
- **Phạm vi và quyền sở hữu là trước tiên.** Chứng minh sở hữu và chặn URL khác cũng là nguyên tắc mình theo khi kiểm thử: chỉ kiểm thử hệ thống mình sở hữu hoặc được phép.
