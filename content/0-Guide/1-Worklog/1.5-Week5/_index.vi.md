---
title: "Guide Worklog Tuần 5"
date: 2026-04-22
weight: 5
draft: true
chapter: false
---

# Hướng dẫn Worklog Tuần 5

## Mục tiêu hướng dẫn
- Đi vào backend serverless đã được triển khai.
- Chuyển từ học kiến thức sang triển khai đầu tiên của Lexi.

## AWS cần bám
- Lambda, API Gateway, DynamoDB, SAM, CloudWatch logs, request/response testing, `template.yaml`, `config/database.yaml`, `config/auth.yaml`, `LexiApi`, `SpeakingWebSocketApi`.
- Phải nói rõ đây là dịch vụ nào và dùng vào bước nào.

## Cần liên hệ với Lexi
- Nối phần học này vào các API nền tảng của Lexi như profile, auth, onboarding, speaking sessions, vocabulary translation hoặc luồng dữ liệu chính.
- Nếu backend có thay đổi, phải chỉ ra request đi qua đâu và dữ liệu được lưu thế nào.

## Khung viết bắt buộc
- Mục tiêu tuần.
- AWS học và lab.
- Backend work on Lexi.
- Kết quả.
- Vấn đề gặp phải.
- Định hướng tuần tiếp theo.

## Gợi ý nội dung nên mô tả
- Tạo hoặc sửa Lambda, deploy API bằng SAM, test endpoint, đọc logs.
- Kiểm tra dữ liệu ghi vào DynamoDB.
- Ghi rõ output nào đã kiểm tra được như `ApiUrl`, `WebSocketUrl`, `UserPoolId` hoặc `UserPoolClientId`.
- Ghi lại lỗi backend nếu có và cách chẩn đoán.

## Cách viết cho đúng chất kỹ thuật
- Phải mô tả rõ luồng request và data flow.
- Không được chỉ viết “triển khai backend” mà không có service cụ thể.
- Tuần này phải cho thấy kiến thức AWS đã bắt đầu đi vào sản phẩm thật.
- Nếu có output deploy hoặc xác nhận runtime, phải ghi rõ chúng được dùng cho phần nào của Lexi.