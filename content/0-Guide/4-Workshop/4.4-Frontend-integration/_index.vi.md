---
title: "Hướng dẫn Workshop 4.4"
date: 2026-04-22
weight: 4
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.4 - Tích hợp frontend

## Mục tiêu hướng dẫn
- Nối frontend Lexi với backend đã triển khai.
- Làm rõ cách authenticated app shell và dữ liệu thật được ghép vào giao diện.
- Bám đúng luồng người dùng của Lexi: public marketing -> auth -> protected app -> onboarding guard -> dashboard.

## Các file guide con

- [4.4.1 Prepare frontend](4.4.1-prepare/_index.vi.md)
- [4.4.2 Connect authentication and app layout](4.4.2-connect-authentication-and-app-layout/_index.vi.md)
- [4.4.3 Verify frontend API flow](4.4.3-verify-frontend-api-flow/_index.vi.md)
- [4.4.4 End-to-end browser check](4.4.4-end-to-end-browser-check/_index.vi.md)

## AWS cần bám
- Cognito, API Gateway, Lambda, DynamoDB, CloudWatch, `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_AWS_REGION`, `NEXT_PUBLIC_COGNITO_USER_POOL_ID`, `NEXT_PUBLIC_COGNITO_CLIENT_ID`, `NEXT_PUBLIC_WS_URL`.
- Kết hợp với Next.js App Router, env vars, browser devtools, và công cụ test API.

## Liên hệ với Lexi
- Giải thích việc frontend chuyển từ giao diện độc lập sang khu vực có bảo vệ của Lexi.
- Nêu cách profile và onboarding bắt đầu dùng dữ liệu thật từ backend; nếu nhắc dashboard thì chỉ mô tả đúng phần nào đã nối thật và phần nào còn là giao diện/mẫu hiển thị.
- Nếu nhắc realtime, hãy ghi rõ đây là phần WebSocket của speaking session hoặc phần mock mode khi chưa có `NEXT_PUBLIC_WS_URL`.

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
- Nên chèn ảnh ngay sau các bước login, nối app shell, hoặc kiểm thử API trên trình duyệt để minh họa trạng thái giao diện và luồng người dùng.

## Cách viết cho đúng chất kỹ thuật
- Phải nêu rõ chuyển biến của frontend sau khi có backend output.
- Mô tả lỗi tích hợp nếu có và cách xác nhận đã sửa.
- Ưu tiên mô tả luồng người dùng thay vì chỉ nói về component.
- Mỗi bước nên chỉ ra biến môi trường, route, hoặc màn hình nào xác nhận frontend đã nối đúng backend.
- Phần kết phải cho thấy frontend đã chuyển từ trạng thái public sang protected app thật.