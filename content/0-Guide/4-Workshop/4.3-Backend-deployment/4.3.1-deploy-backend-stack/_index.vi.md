---
title: "Hướng dẫn Workshop 4.3.1"
date: 2026-04-22
weight: 1
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.3.1 - Triển khai backend stack

## Mục tiêu hướng dẫn
- Đưa backend Lexi lên AWS bằng một lần deploy có thể kiểm chứng.
- Hiểu cách hạ tầng và mã nguồn backend chuyển thành stack thật.

## AWS cần bám
- AWS SAM, CloudFormation, IAM, API Gateway, Lambda, DynamoDB, Cognito, CloudWatch, `template.yaml`, `SpeakingAudioBucket`, `LEXI_TABLE_NAME`.
- Có thể ghi thêm các lệnh deploy hoặc build nếu cần làm rõ bước thực hiện.

## Liên hệ với Lexi
- Nêu rõ backend stack tạo ra những output nào cho `lexi-fe`.
- Giải thích vì sao bước này biến backend thành nền tảng mà các phần sau có thể dùng được.
- Phần này nên chạm tới `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId` và nói rõ chúng được frontend dùng để đi vào `lexi-fe`.

## Khung viết bắt buộc
- Mục tiêu deploy.
- Chuẩn bị trước khi deploy.
- Deploy backend stack.
- Kiểm tra output.
- Quan sát log và trạng thái stack.
- Kết quả.

## Gợi ý nội dung nên mô tả
- Chạy build/deploy stack.
- Xác nhận tài nguyên được tạo đúng.
- Kiểm tra output như API URL, các giá trị cấu hình Cognito hoặc các giá trị cấu hình khác.
- Nếu stack tạo ra bucket hay bảng cho Lexi, hãy ghi rõ tài nguyên đó phục vụ cho phần nào của ứng dụng.
- Nếu có lỗi, ghi cách đọc log và sửa.
- Nên chèn ảnh ngay sau bước deploy hoặc sau khi kiểm tra output để minh họa stack, tài nguyên được tạo và các giá trị đầu ra.

## Cách viết cho đúng chất kỹ thuật
- Phải cho thấy đây không chỉ là chạy lệnh deploy mà còn là xác minh backend đã sẵn sàng.
- Nêu cụ thể output nào phục vụ cho frontend.
- Tránh mô tả chung chung; ưu tiên chi tiết về stack, resource và kết quả.
- Nên chốt lại bằng ảnh hoặc log deploy để người đọc thấy stack đã tạo ra resource và output thật.