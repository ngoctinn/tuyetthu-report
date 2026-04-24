---
title: "Hướng dẫn Workshop 4.3"
date: 2026-04-22
weight: 3
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.3 - Triển khai backend

## Mục tiêu hướng dẫn
- Deploy backend Lexi lên AWS và xác minh các đầu ra cần thiết cho frontend.
- Hiểu rõ luồng từ infrastructure đến API hoạt động thật.
- Làm rõ backend stack của Lexi gồm `template.yaml`, nested stack database/auth và các Lambda/API/WebSocket dùng chung cho ứng dụng.

## Các file guide con

- [4.3.1 Deploy backend stack](4.3.1-deploy-backend-stack/_index.vi.md)
- [4.3.2 Test backend API](4.3.2-test-backend-api/_index.vi.md)

## AWS cần bám
- AWS SAM, CloudFormation, API Gateway, Lambda, DynamoDB, Cognito, CloudWatch, WebSocket API, S3, `template.yaml`, `config/database.yaml`, `config/auth.yaml`.
- Nếu kiểm thử API, có thể dùng Postman hoặc công cụ tương đương.

## Liên hệ với Lexi
- Nêu backend deployment tạo ra các output cần cho frontend, đặc biệt là API URL và các giá trị cấu hình Cognito cho Lexi.
- Chỉ ra backend đã trở thành hợp đồng thực tế cho frontend như thế nào.
- Khi viết, ưu tiên các output thật như `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId` và `LoginUrl`.

## Khung viết bắt buộc
- Mục tiêu deploy.
- Chuẩn bị trước khi deploy.
- Deploy backend stack.
- Xác minh output.
- Test API.
- Kết quả và vấn đề.

## Gợi ý nội dung nên mô tả
- Chạy deploy stack.
- Kiểm tra output và trạng thái resource.
- Gọi thử endpoint, xem log, xác minh dữ liệu ghi xuống DynamoDB.
- Nên chèn ảnh ngay sau bước deploy hoặc sau khi kiểm tra output và log để minh họa stack, API URL và trạng thái xác minh.

## Cách viết cho đúng chất kỹ thuật
- Phải mô tả request đi qua đâu và kết quả trả về là gì.
- Đừng chỉ nói “deploy backend”; phải cho thấy đã kiểm chứng thành công như thế nào.
- Nếu có lỗi, ghi cách sửa và cách test lại.
- Mỗi mục con nên chỉ rõ output hoặc kiểm chứng nào chứng minh bước deploy đó đã hoàn tất.
- Nên nêu luôn checkpoint nào mở đường cho bước frontend integration, để người đọc thấy backend deployment không đứng riêng lẻ.