---
title: "Hướng dẫn Workshop 4.4.3"
date: 2026-04-22
weight: 3
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.4.3 - Xác minh luồng API của frontend

## Mục tiêu hướng dẫn
- Xác minh frontend gọi backend đúng và dữ liệu đi đúng luồng.
- Kiểm tra việc hiển thị dữ liệu thật trên giao diện.

## AWS cần bám
- API Gateway, Lambda, DynamoDB, Cognito, CloudWatch, Postman, browser devtools.

## Liên hệ với Lexi
- Nêu cách profile, onboarding hoặc các màn hình khác của Lexi lấy dữ liệu thật từ backend.
- Giải thích luồng dữ liệu từ request đến UI state.

## Khung viết bắt buộc
- Mục tiêu xác minh.
- Gọi API từ frontend.
- Kiểm tra response và UI.
- Đối chiếu backend/database.
- Kết quả.

## Gợi ý nội dung nên mô tả
- Mở màn hình frontend và kích hoạt request.
- Kiểm tra payload, response, headers và log.
- So sánh dữ liệu hiển thị với dữ liệu trong backend.

## Cách viết cho đúng chất kỹ thuật
- Phải nêu rõ frontend nhận dữ liệu gì và dùng nó thế nào.
- Nếu có lỗi mapping hoặc auth, hãy ghi cách phát hiện và sửa.
- Đây là phần chứng minh backend và frontend đã nối được với nhau.