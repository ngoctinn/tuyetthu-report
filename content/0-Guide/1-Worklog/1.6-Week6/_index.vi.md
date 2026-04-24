---
title: "Guide Worklog Tuần 6"
date: 2026-04-22
weight: 6
draft: true
chapter: false
---

# Hướng dẫn Worklog Tuần 6

## Mục tiêu hướng dẫn
- Tích hợp backend với frontend.
- Hoàn thiện luồng xác thực và dữ liệu sống của Lexi.

## AWS cần bám
- API Gateway, Lambda, DynamoDB, Cognito, CloudWatch, Postman hoặc công cụ test API.
- Nếu có phần frontend, phải ghi rõ biến môi trường đã dùng như `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_AWS_REGION`, `NEXT_PUBLIC_COGNITO_USER_POOL_ID`, `NEXT_PUBLIC_COGNITO_CLIENT_ID` và `NEXT_PUBLIC_WS_URL`.
- Nên ghi rõ công cụ nào dùng để test và kiểm tra lỗi.

## Cần liên hệ với Lexi
- Nối frontend vào backend thật.
- Kiểm tra login, profile, onboarding hoặc các luồng có dữ liệu thật, đồng thời nêu rõ người dùng đi từ public marketing sang auth, protected app shell và onboarding guard như thế nào.

## Khung viết bắt buộc
- Mục tiêu tuần.
- AWS integration.
- Test thực hành.
- Gắn với Lexi frontend/backend.
- Kết quả.
- Khó khăn.
- Định hướng tuần tiếp theo.

## Gợi ý nội dung nên mô tả
- Xác thực token, gọi API từ frontend, debug lỗi tích hợp, đối chiếu response với database.
- Thử end-to-end để xác nhận dữ liệu đi đúng đường.
- Khi speaking session hoặc realtime được nhắc đến, phải ghi rõ đây là WebSocket của speaking session và đối chiếu với `NEXT_PUBLIC_WS_URL`.
- Ghi lại lỗi phát hiện trong quá trình nối hệ thống.

## Cách viết cho đúng chất kỹ thuật
- Không được dừng ở mức “tích hợp frontend và backend”.
- Phải nêu lỗi gì đã phát hiện, kiểm tra bằng gì, và sửa ở lớp nào.
- Tuần này phải cho thấy Lexi đã bắt đầu hoạt động như một hệ thống liền mạch.
- Nếu frontend đã nối backend thật, phải ghi rõ đang dùng biến môi trường, client hay endpoint nào để xác nhận luồng đó.