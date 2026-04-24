---
title: "Hướng dẫn Workshop 4.1"
date: 2026-04-22
weight: 1
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.1 - Tổng quan

## Mục tiêu hướng dẫn
- Đặt toàn bộ workshop vào một chuỗi delivery hoàn chỉnh cho Lexi.
- Giải thích vai trò của từng chặng workshop thay vì kể rời từng lab.
- Cho thấy chuỗi delivery này đi từ setup, backend deployment, frontend integration đến bàn giao của `lexi-be`, `lexi-fe`.

## AWS cần bám
- AWS SAM, API Gateway, Lambda, Cognito, DynamoDB single-table, CloudWatch, IAM, WebSocket API, S3.
- Nếu cần, chỉ nhắc công cụ ở mức tổng quan; không sa vào setup chi tiết.

## Liên hệ với Lexi
- Nêu workshop này giúp ghép backend, frontend, access control và report thành một hệ thống thống nhất như thế nào.
- Chỉ ra vì sao các đầu ra ở các bước sau đều phục vụ cho Lexi.
- Có thể nhắc thẳng các output và mốc dùng lại như `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `NEXT_PUBLIC_*` và các API profile/onboarding/speaking của backend.

## Khung viết bắt buộc
- Mục tiêu workshop.
- Phạm vi và luồng triển khai.
- Các đầu ra chính.
- Liên hệ với Lexi.
- Bài học tổng quan.

## Gợi ý nội dung nên mô tả
- Review toàn bộ chuỗi workshop.
- Vẽ hoặc đọc lại sơ đồ delivery.
- Xác định đầu ra nào đến từ từng giai đoạn.
- Nên chèn ảnh ngay sau sơ đồ hoặc đoạn tổng quan luồng để người đọc nhìn được mạch delivery trước khi vào chi tiết.

## Cách viết cho đúng chất kỹ thuật
- Giữ phần overview ngắn, không lặp lại chi tiết của các mục sau.
- Viết như một bản dẫn nhập cho chuỗi triển khai, không phải phần tổng kết.
- Chỉ nói những gì giúp người đọc hiểu toàn bộ mạch workshop.
- Nếu overview không chỉ ra được checkpoint hoặc đầu ra chính của từng chặng, phần này vẫn còn quá chung.