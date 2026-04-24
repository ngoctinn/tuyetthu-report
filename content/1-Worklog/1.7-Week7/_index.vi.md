---
title: "Worklog Tuần 7"
date: 2026-04-24
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Worklog Tuần 7

Tuần thứ bảy tập trung vào kiểm thử, debug và tối ưu hệ thống. Đây là giai đoạn dùng các dấu hiệu thật từ trình duyệt, log và output để xác định chỗ nào chưa ổn, sau đó sửa và kiểm chứng lại ngay trên cùng một luồng.

## Mục tiêu tuần

- Kiểm thử, debug và tối ưu hệ thống.
- Xử lý các lỗi auth, token hoặc route guard nếu có.
- Đóng các lỗi còn tồn đọng để tiến gần hơn tới trạng thái sẵn sàng bàn giao.

## Các công việc thực hiện trong tuần

| Ngày | Công việc | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Ngày 1 | Chạy lại các luồng quan trọng để phát hiện lỗi còn sót. | 20/04/2026 | 20/04/2026 | - |
| Ngày 2 | Kiểm tra log, browser devtools hoặc output liên quan tới lỗi. | 21/04/2026 | 21/04/2026 | https://cloudjourney.awsstudygroup.com/ |
| Ngày 3 | Sửa các lỗi auth, token, route guard hoặc request flow nếu có. | 22/04/2026 | 22/04/2026 | https://cloudjourney.awsstudygroup.com/ |
| Ngày 4 | Chạy lại test sau khi sửa để xác nhận lỗi đã được đóng. | 23/04/2026 | 23/04/2026 | https://cloudjourney.awsstudygroup.com/ |
| Ngày 5 | Tổng hợp các lỗi đã xử lý và ghi lại phần nào của hệ thống đã ổn định hơn. | 24/04/2026 | 24/04/2026 | - |

## Kết quả đạt được trong tuần

- Các lỗi phát sinh trong quá trình ghép hệ thống đã được phát hiện và xử lý theo hướng có kiểm chứng.
- Bộ bằng chứng test, log và browser state giúp report có thể nói rõ quá trình debug chứ không chỉ nói kết quả cuối.
- Lexi đã tiến gần hơn tới trạng thái ổn định nhờ việc kiểm thử và xác nhận lại liên tục.

## Thách thức & bài học kinh nghiệm

- Thách thức lớn nhất là debug những vấn đề nằm giữa nhiều lớp như auth, route guard và request flow.
- Bài học quan trọng là sửa xong chưa đủ, phải chạy lại đúng luồng cũ để chứng minh lỗi thật sự đã được đóng.
- Khi đã có cách ghi nhận before/after rõ ràng, việc mô tả chất lượng hệ thống trở nên đáng tin cậy hơn nhiều.

## Kế hoạch tuần sau

- Chuyển sang cleanup, final verification và bàn giao.
- Rà lại trạng thái cuối của hệ thống sau khi đã xử lý các lỗi chính.
- Chốt phần cuối của report bằng bằng chứng rõ ràng về việc hệ thống đã sẵn sàng nộp.