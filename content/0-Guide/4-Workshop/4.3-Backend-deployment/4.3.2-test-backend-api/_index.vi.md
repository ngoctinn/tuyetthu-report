---
title: "Hướng dẫn Workshop 4.3.2"
date: 2026-04-22
weight: 2
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.3.2 - Kiểm thử backend API

## Mục tiêu hướng dẫn
- Kiểm thử các API backend sau khi deploy để xác nhận contract hoạt động thật.
- Chứng minh dữ liệu có thể đi qua backend và lưu bền vững.

## AWS cần bám
- API Gateway, Lambda, DynamoDB, Cognito, CloudWatch, Postman hoặc công cụ test API.
- Ưu tiên các route thật của Lexi như `GET /profile`, `PATCH /profile`, `POST /onboarding/complete`, `GET /scenarios` hoặc những endpoint đã được deploy thực tế.

## Liên hệ với Lexi
- Giải thích cách API backend trở thành giao diện thật mà frontend của Lexi sẽ gọi.
- Nêu rõ luồng GET/PATCH hoặc luồng tương tự đã được xác nhận như thế nào.
- Nếu nhắc tới dữ liệu, hãy gắn nó với `lexi-be` và bảng DynamoDB single-table thay vì mô tả API chung chung.

## Khung viết bắt buộc
- Mục tiêu test.
- Chuẩn bị request.
- Test từng endpoint.
- Kiểm tra log và persistence.
- Kết quả.

## Gợi ý nội dung nên mô tả
- Gửi request đã xác thực.
- Kiểm tra status code, response body, và dữ liệu trong DynamoDB.
- Đối chiếu log backend để xác nhận request đi đúng đường.
- Nêu rõ request nào đi qua Cognito authorizer và request nào cần token để frontend truy cập được.
- Chèn ảnh ngay sau phần test request hoặc khi đối chiếu log/DynamoDB để minh họa kết quả xác minh API.

## Cách viết cho đúng chất kỹ thuật
- Mô tả request, phản hồi và thay đổi dữ liệu theo thứ tự rõ ràng.
- Nếu phát hiện lỗi, phải ghi cách chẩn đoán và xác nhận sau khi sửa.
- Đây là bước chứng minh backend không chỉ deploy được mà còn hoạt động đúng.
- Phải trình bày theo thứ tự request -> response -> log -> persistence để người đọc thấy rõ luồng kiểm thử.
- Chèn placeholder cho ảnh request test, log backend, và output đối chiếu DynamoDB ngay sau từng endpoint.