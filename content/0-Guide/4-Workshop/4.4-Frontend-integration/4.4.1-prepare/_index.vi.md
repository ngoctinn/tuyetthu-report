---
title: "Hướng dẫn Workshop 5.4.1"
date: 2026-04-22
weight: 1
draft: true
chapter: false
---

# Hướng dẫn Workshop 5.4.1 - Chuẩn bị frontend

## Mục tiêu hướng dẫn
- Chuẩn bị frontend Lexi để có thể kết nối với backend đã deploy.
- Bảo đảm cấu hình môi trường khớp với output của backend.

## AWS cần bám
- Cognito output values, API URL, AWS-related env vars, Next.js, Node.js, pnpm.

## Liên hệ với Lexi
- Chỉ ra cách frontend dùng output từ backend deployment để gọi API và nhận dạng người dùng.
- Nêu rõ đây là bước chuyển từ chuẩn bị sang tích hợp thật.

## Khung viết bắt buộc
- Mục tiêu chuẩn bị.
- Nhận output từ backend.
- Cấu hình môi trường frontend.
- Kiểm tra chạy local.
- Kết quả.

## Gợi ý nội dung nên mô tả
- Cấu hình biến môi trường.
- Cài dependency.
- Kiểm tra app khởi động được và nhận đúng config.
- Ghi lại vấn đề nếu biến nào chưa khớp.

## Cách viết cho đúng chất kỹ thuật
- Phải nói rõ biến nào đến từ backend và dùng vào đâu.
- Không viết như một bước setup chung chung.
- Gắn chặt với `lexi-fe` và mục tiêu tích hợp ở các bước sau.