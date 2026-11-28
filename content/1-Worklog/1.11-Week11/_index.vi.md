---
title: "Worklog Tuần 11"
date: 2026-11-28
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Hoàn thành ảnh minh hoạ cho chương 5.5.
* Vẽ tay lại sơ đồ kiến trúc chính theo góp ý của mentor.
* Chạy các ca nghiệm thu của mình cho v1.0.1, review các PR phát hành và duyệt deploy prod.
* Chép các phần nhóm sang trang báo cáo này.

### Các công việc đã làm trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2–3 | - Deploy stack sandbox riêng `shop-sbx-nhan` để làm theo chương 5.5 từng bước: build web, bootstrap CDK, tạo khoá HMAC trong SSM, dùng shop để tạo sự kiện, chạy job mỗi đêm và kiểm bảng `recs`; chụp 13 ảnh, che account ID, email và user ID | 23/11 | 24/11 | Chapter 5.5 |
| 5–7 | - Vẽ lại sơ đồ kiến trúc chính bằng draw.io từ bản của trưởng nhóm: 34 mũi tên với 4 loại đường, đánh số luồng 1–13 kèm danh sách luồng riêng, làm nổi khu vực gợi ý AI, nhãn tên đậm và ghi chú nhạt, có chú giải; sau đó sửa 3 chỗ theo trưởng nhóm (trừ kho ở `ordering`, nhãn S3, mũi tên tới Parameter Store) | 26/11 | 28/11 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| 6 | - Nghiệm thu v1.0.1 trên staging, ca M1, M2, T2, T4: bật xác thực hai lớp bằng ứng dụng xác thực (câu báo mã sai, không tự gửi, nhãn "Đang bật"), đăng nhập chỉ hỏi mã khi đang bật, đăng xuất ở một tab thì tab kia về trang chủ, giỏ khách ở hai tab được gộp sau khi đăng nhập. Phát hiện đồng hồ điện thoại bị lệch nên mã trên app bị từ chối; mã tạo từ cùng khoá theo giờ máy tính thì được nhận | 27/11 | 27/11 | `docs/releases/v1.0.1.md`, [RFC 6238 (TOTP)](https://datatracker.ietf.org/doc/html/rfc6238) |
| 6 | - Review PR ghi kết quả nghiệm thu: cả 9 dòng có `||`, thành 6 ô trong bảng 5 cột nên GitHub ẩn cả cột kết quả; duyệt sau khi sửa | 27/11 | 27/11 | PR #574 |
| 6 | - Review và duyệt PR phát hành `release/v1.0.1` → `main` (kiểm chỉ có tài liệu thay đổi sau nghiệm thu), duyệt environment `production` cho tag `v1.0.1`, và duyệt PR đưa nhánh release về `develop` | 27/11 | 27/11 | PRs #575, #577 |
| 6 | - Chạy lại ca T4 theo nhờ của Hoàng, bật "Keep log" trong DevTools, để hỗ trợ issue #573 | 27/11 | 27/11 | Issue #573 |
| 7 | - Chép các phần nhóm (Proposal, Blogs, Workshop và sơ đồ tương tác) từ trang của trưởng nhóm và sửa link sơ đồ; hoàn thành worklog tuần 6–12 | 28/11 | 28/11 | [fcj-workshop](https://github.com/Netanii/fcj-workshop) |

### Kết quả đạt được tuần 11:

* Chương 5.5 có đủ 13 ảnh, chụp trên stack AWS thật.
* Sơ đồ kiến trúc chính đã theo góp ý của mentor và được dùng cho bài nộp của nhóm.
* v1.0.1 lên prod: đủ 9/9 ca nghiệm thu đạt, mình review các PR phát hành và duyệt deploy prod.
* Trang này đã có các phần nhóm giống trang của các bạn trong nhóm.

### Việc còn lại / tuần sau:

* Nộp báo cáo và link Workshop trước 30/11.
* Sửa issue #571 ("Thường mua kèm" ra món không liên quan) cho bản sau.
