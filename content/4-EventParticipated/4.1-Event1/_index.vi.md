---
title: "Sự kiện 1"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# FCAJ Buildrathon 2026 Kickoff và talkshow "The Thinking Behind Building The Bot"

- **Ngày:** 26/09/2026
- **Địa điểm:** Văn phòng AWS Việt Nam, tòa Bitexco, TP. Hồ Chí Minh
- **Vai trò:** Người tham dự
- **Đối tác:** CMC Global

![Check-in cùng bạn trong nhóm tại buổi kickoff](kickoff-2026-09-26-checkin.jpg?width=420px)

### Nội dung chính

- Lễ khởi động FCAJ Buildrathon 2026 cho các thực tập sinh của chương trình.
- Talkshow của CMC Global về **Market Slack Bot** nội bộ. Diễn giả kể bot được xây từng phần như thế nào:
  - Yêu cầu từ Slack đi qua **Socket Mode** (WebSocket); **response gate** quyết định bot nên trả lời tin nào trong kênh; **Claude Code** chạy với luật, file `SOUL.md` của bot, bộ nhớ của thread và tin nhắn, rồi in ra JSON.
  - `SOUL.md` mô tả từng bot: tên, vai trò, mô tả, model, và **scope** bắt buộc dùng cho bộ phân loại chạy trên mọi tin nhắn trong kênh. Tin ngoài scope bị bỏ qua (fail-closed), không có cách tắt.
  - Các phần thêm sau: **bot-schedule** cho lượt chạy theo lịch, **internal API** cho các job của ứng dụng, **cron + database** cho bộ nhớ và job định kỳ.
  - Thông điệp chính: *"Each piece answered a question I actually faced. Every piece had a reason to exist."*
- Một slide về thị trường việc làm IT ở Việt Nam: lương trung vị theo vị trí và số năm kinh nghiệm (nguồn: ITviec).

![Market Slack Bot: toàn cảnh](kickoff-2026-09-26-market-slack-bot.jpg)

![Jobs on market](kickoff-2026-09-26-jobs-on-market.jpg)

### Điều mình học được

- **Chỉ xây những gì vấn đề thật cần.** Bot không có đủ thành phần ngay từ đầu; mỗi phần được thêm khi gặp vấn đề. Mình áp dụng ý này cho pipeline gợi ý mỗi đêm: cổng chất lượng và con trỏ ACTIVE được thêm vì nhóm cần cách chuyển phiên bản an toàn, không phải để cho đủ.
- **Mặc định là fail-closed.** Cổng scope bỏ qua mọi thứ nó không chắc. Đây cũng là cách mình làm bảo mật trong dự án: từ chối những gì không được cho phép rõ ràng (ví dụ API sự kiện từ chối `PURCHASE` và mọi `userId` do client gửi).
- **Hiểu thị trường.** Bảng lương cho thấy kinh nghiệm ảnh hưởng thế nào tới thu nhập ở từng vị trí, giúp mình nghĩ về kỹ năng cần xây sau kỳ thực tập.
