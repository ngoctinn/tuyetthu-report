---
title: "Hướng dẫn Workshop 4.5"
date: 2026-04-22
weight: 5
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.5 - Chính sách truy cập

## Mục tiêu hướng dẫn
- Hiểu và ghi lại phần access control của Lexi.
- Làm rõ ranh giới giữa phần public và protected của hệ thống.

## AWS cần bám
- IAM, Cognito, token validation, policy/role configuration, CloudWatch nếu cần xác minh.
- Có thể nhắc thêm S3 hoặc các tài nguyên liên quan nếu policy chạm tới chúng.
- Nếu có luồng speaking realtime, có thể nhắc quyền `execute-api:ManageConnections`; nếu có tài nguyên dữ liệu, nói rõ quyền DynamoDB/S3 chỉ mở đúng phạm vi Lexi cần.

## Liên hệ với Lexi
- Giải thích cách policy bảo vệ app shell, API và dữ liệu người dùng của Lexi.
- Nêu rõ vì sao chỉ người dùng đã xác thực mới đi vào phần private.
- Nêu rõ policy đang bảo vệ gì trong `lexi-be`: bảng `LexiApp`, Cognito-authenticated routes, hoặc kết nối WebSocket cho speaking nếu bài viết có nhắc đến.

## Khung viết bắt buộc
- Mục tiêu policy.
- Thiết kế quyền truy cập.
- Kiểm tra allowed/denied access.
- Tác động lên Lexi.
- Kết quả.

## Gợi ý nội dung nên mô tả
- Định nghĩa hoặc rà soát roles/policies.
- Test các trường hợp được phép và bị chặn.
- Xác nhận token hoặc quyền truy cập hoạt động đúng.
- Nên chèn ảnh ngay sau phần test allowed/denied hoặc sơ đồ policy để làm rõ ranh giới truy cập của Lexi.

## Cách viết cho đúng chất kỹ thuật
- Viết theo hướng least privilege và access boundary rõ ràng.
- Đừng chỉ kể tên policy; hãy nói policy đó bảo vệ cái gì trong Lexi.
- Phần này nên cho thấy lớp bảo vệ chứ không phải chỉ là cấu hình kỹ thuật.
- Mỗi policy nên chỉ ra rõ tài nguyên nào được bảo vệ và request nào bị chặn để người đọc thấy ranh giới truy cập.
- Nên có ít nhất một phép thử allowed/denied để chứng minh policy không chỉ tồn tại trên giấy.
- Nếu chưa có test case hoặc dấu hiệu xác minh, phần policy vẫn chưa đủ để coi là hoàn tất.