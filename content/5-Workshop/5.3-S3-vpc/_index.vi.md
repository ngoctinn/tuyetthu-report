---
title : "Kiến trúc và triển khai backend"
date : 2024-01-01 
weight : 3 
chapter : false
pre : " <b> 5.3. </b> "
---

#### Tổng quan backend Lexi
Backend của Lexi chịu trách nhiệm cho xác thực, dữ liệu hồ sơ và truy cập API. Phần này được tổ chức bằng AWS SAM và bao gồm:
- Mô-đun cơ sở dữ liệu cho DynamoDB.
- Mô-đun auth cho Amazon Cognito.
- API Gateway trung tâm.
- Các Lambda function cho `GET /profile` và `PATCH /profile`.

Backend cung cấp một API rõ ràng để frontend Next.js có thể sử dụng mà không cần biết chi tiết triển khai bên trong.

#### Nội dung

- [Triển khai backend stack](5.3.1-create-gwe/)
- [Kiểm thử backend API](5.3.2-test-gwe/)