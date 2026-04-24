---
title: "Worklog Tuần 5"
date: 2026-04-24
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Worklog Tuần 5

Tuần thứ năm là tuần đi vào backend triển khai thật. Đây là mốc quan trọng vì từ đây Lexi không còn chỉ là câu chuyện kiến trúc mà đã có các output deploy có thể dùng ngay cho frontend và cho các phần kiểm chứng kỹ thuật sau đó.

## Mục tiêu tuần

- Bắt đầu đi vào backend triển khai thật.
- Xác nhận các output deploy có thể dùng cho frontend.
- Ghi lại cách backend trở thành hợp đồng thật của hệ thống.

## Các công việc thực hiện trong tuần

| Ngày | Công việc | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Ngày 1 | Chuẩn bị template và cấu hình trước khi deploy backend. | 06/04/2026 | 06/04/2026 | - |
| Ngày 2 | Chạy quy trình build/deploy backend. | 07/04/2026 | 07/04/2026 | https://cloudjourney.awsstudygroup.com/ |
| Ngày 3 | Rà lại output sinh ra sau deploy như `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `LoginUrl`. | 08/04/2026 | 08/04/2026 | https://cloudjourney.awsstudygroup.com/ |
| Ngày 4 | Gọi thử API hoặc kiểm tra log để xác nhận backend đang phản hồi đúng. | 09/04/2026 | 09/04/2026 | https://cloudjourney.awsstudygroup.com/ |
| Ngày 5 | Tổng hợp kết quả và lưu lại phần nào của backend phục vụ trực tiếp cho các phần sau. | 10/04/2026 | 10/04/2026 | - |

## Kết quả đạt được trong tuần

- Backend Lexi đã có trạng thái triển khai rõ ràng và các output có thể sử dụng lại ở phía frontend.
- Các giá trị định danh và endpoint quan trọng đã được ghi nhận để tránh lệch cấu hình ở tuần sau.
- Report có thể mô tả backend như một lớp thật của hệ thống thay vì chỉ là mô tả kỹ thuật chung chung.

## Thách thức & bài học kinh nghiệm

- Thách thức của tuần này là giữ cho quy trình deploy và việc ghi nhận output đi cùng nhau, tránh deploy xong nhưng thiếu bằng chứng.
- Bài học quan trọng là backend chỉ thực sự hoàn chỉnh khi output của nó có thể được dùng lại ở bước kế tiếp.
- Việc kiểm tra log và phản hồi ngay sau deploy giúp giảm rủi ro hiểu sai trạng thái hệ thống.

## Kế hoạch tuần sau

- Chuyển các output backend sang cấu hình frontend.
- Bắt đầu ghép auth flow và app layout vào giao diện Lexi.
- Kiểm chứng xem frontend đã gọi được backend thật hay chưa.