---
title: "Tự đánh giá"
date: 2026-11-28
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong thời gian thực tập tại **First Cloud AI Journey Workforce Bootcamp** của **Amazon Web Services Việt Nam** từ **14/09/2026** đến **14/12/2026**, mình làm việc trong nhóm ba người với dự án [shop-ai](https://github.com/hhieuann/shop-ai), một shop linh kiện máy tính serverless trên AWS có hệ thống gợi ý sản phẩm tự xây. Là sinh viên An toàn thông tin của nhóm, phần của mình là dữ liệu, mô hình gợi ý và pipeline chạy mỗi đêm, module events và bảo mật.

Những việc mình đã làm, có dẫn chứng trong worklog và trên GitHub:

* **Gợi ý sản phẩm:** luật kết hợp cho "Thường mua kèm", lọc cộng tác theo sản phẩm cho "Dành cho bạn", và baseline hàng bán chạy; job mỗi đêm trên Lambda và EventBridge Scheduler ghi kết quả theo phiên bản, chỉ chuyển sang bản mới khi không kém baseline.
* **Dữ liệu và quyền riêng tư:** module events lưu lượt xem, thêm giỏ và mua hàng với ID người dùng được thay bằng mã băm HMAC, và tự xoá sau 90 ngày.
* **Bảo mật:** threat model, test IDOR, quét ZAP baseline, thí nghiệm đầu độc gợi ý, AWS WAF cho CloudFront ở prod, và rủi ro L9 (đăng xuất mọi thiết bị sau khi đặt lại mật khẩu) kèm alarm.
* **Phát hành:** nghiệm thu chéo các bản v0.1.0, v0.2.0, v1.0.0-rc.1, v1.0.0 và v1.0.1, review các PR phát hành và duyệt deploy prod.
* **Báo cáo:** chương workshop 5.5 với ảnh chụp từ stack sandbox riêng, và sơ đồ kiến trúc chính vẽ tay dùng cho bài nộp của nhóm.

Qua công việc này mình cải thiện kỹ năng AWS (Lambda, DynamoDB, Cognito, WAF, CloudWatch, CDK), Python và TypeScript, viết test, và làm việc nhóm bằng issue, pull request và code review.

Để nhìn lại quá trình thực tập một cách khách quan, mình tự đánh giá theo các tiêu chí sau:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Hiểu biết về ngành, áp dụng kiến thức vào thực tế, sử dụng công cụ, chất lượng công việc | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Tiếp thu kiến thức mới và học nhanh | ✅ | ☐ | ☐ |
| 3 | **Chủ động** | Tự tìm hiểu, nhận việc mà không chờ chỉ dẫn | ☐ | ✅ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành công việc đúng hạn, đảm bảo chất lượng | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật** | Tuân thủ giờ giấc, nội quy, quy trình làm việc | ✅ | ☐ | ☐ |
| 6 | **Tính cầu tiến** | Sẵn sàng nhận góp ý và cải thiện bản thân | ✅ | ☐ | ☐ |
| 7 | **Giao tiếp** | Trình bày ý tưởng, báo cáo công việc rõ ràng | ☐ | ✅ | ☐ |
| 8 | **Hợp tác nhóm** | Làm việc hiệu quả với đồng nghiệp, tham gia nhóm | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng đồng nghiệp, đối tác, môi trường làm việc | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Nhận diện vấn đề, đề xuất giải pháp, sáng tạo | ✅ | ☐ | ☐ |
| 11 | **Đóng góp vào dự án/tổ chức** | Hiệu quả công việc, ý tưởng cải tiến, được ghi nhận trong nhóm | ✅ | ☐ | ☐ |
| 12 | **Tổng thể** | Đánh giá chung về cả quá trình thực tập | ✅ | ☐ | ☐ |

### Cần cải thiện

* **Chủ động:** mình chủ yếu nhận việc do trưởng nhóm giao và review bài của bạn khi được nhờ. Mình muốn tự đề xuất việc và cải tiến sớm hơn.
* **Quản lý thời gian:** có việc xong sát hạn, ví dụ ảnh minh hoạ cho chương 5.5. Mình muốn chừa thời gian dự phòng cho các bước phụ thuộc vào deploy AWS.
* **Giao tiếp:** báo cáo tiến độ của mình đôi khi dài hoặc chậm. Mình muốn báo ngắn hơn, thường xuyên hơn, và hỏi giúp đỡ sớm hơn khi bị kẹt.
