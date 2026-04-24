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
- Ưu tiên các luồng thật như profile và onboarding, vì đây là những màn hình frontend của Lexi đã dùng dữ liệu backend rõ nhất.

## Liên hệ với Lexi
- Nêu cách profile, onboarding hoặc các màn hình khác của Lexi lấy dữ liệu thật từ backend.
- Giải thích luồng dữ liệu từ request đến UI state.
- Nêu rõ dữ liệu nào đã được xác minh từ backend để giữ đúng phạm vi của `lexi-fe`.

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
- Đối chiếu response với endpoint tương ứng như `GET /profile` hoặc `POST /onboarding/complete` để người đọc thấy rõ contract đang chạy thật.
- Chèn ảnh ngay sau lúc request chạy hoặc khi đối chiếu UI với backend để minh họa luồng dữ liệu thật.

## Cách viết cho đúng chất kỹ thuật
- Phải nêu rõ frontend nhận dữ liệu gì và dùng nó thế nào.
- Nếu có lỗi mapping hoặc auth, hãy ghi cách phát hiện và sửa.
- Đây là phần chứng minh backend và frontend đã nối được với nhau.
- Phải chỉ ra màn hình nào kích hoạt request, request đi qua đâu, và UI thay đổi thế nào sau phản hồi.
- Chèn placeholder cho ảnh request, UI state và output browser devtools ngay sau phần xác minh.