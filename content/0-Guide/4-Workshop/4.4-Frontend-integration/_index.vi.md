---
title: "Hướng dẫn Workshop 5.4"
date: 2026-04-22
weight: 4
draft: true
chapter: false
---

# Hướng dẫn Workshop 5.4 - Tích hợp frontend

## Mục tiêu hướng dẫn
- Nối frontend Lexi với backend đã triển khai.
- Làm rõ cách authenticated app shell và dữ liệu thật được ghép vào giao diện.

## Các file guide con

- [5.4.1 Prepare frontend](5.4.1-prepare/_index.vi.md)
- [5.4.2 Connect authentication and app layout](5.4.2-connect-authentication-and-app-layout/_index.vi.md)
- [5.4.3 Verify frontend API flow](5.4.3-verify-frontend-api-flow/_index.vi.md)
- [5.4.4 End-to-end browser check](5.4.4-end-to-end-browser-check/_index.vi.md)

## AWS cần bám
- Cognito, API Gateway, Lambda, DynamoDB, CloudWatch.
- Kết hợp với Next.js App Router, env vars, browser devtools, và công cụ test API.

## Liên hệ với Lexi
- Giải thích việc frontend chuyển từ giao diện độc lập sang khu vực có bảo vệ của Lexi.
- Nêu cách dashboard, profile và onboarding bắt đầu dùng dữ liệu thật từ backend.

## Khung viết bắt buộc
- Mục tiêu tích hợp.
- Chuẩn bị frontend.
- Nối authentication.
- Nối app shell và route guard.
- Kiểm thử trình duyệt.
- Kết quả.

## Gợi ý nội dung nên mô tả
- Cấu hình biến môi trường.
- Kiểm tra login/logout.
- Xác nhận route bảo vệ, gọi API từ frontend, xem phản hồi trên trình duyệt.

## Cách viết cho đúng chất kỹ thuật
- Phải nêu rõ chuyển biến của frontend sau khi có backend output.
- Mô tả lỗi tích hợp nếu có và cách xác nhận đã sửa.
- Ưu tiên mô tả luồng người dùng thay vì chỉ nói về component.