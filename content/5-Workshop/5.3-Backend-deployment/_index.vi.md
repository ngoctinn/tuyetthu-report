---
title : "Triển khai backend Lexi"
date : 2026-04-21 
weight : 3 
chapter : false
pre : " <b> 4.3. </b> "
---

#### Backend Lexi đã triển khai
Backend của Lexi chịu trách nhiệm cho xác thực, dữ liệu hồ sơ và truy cập API. Phần này được tổ chức bằng AWS SAM để tạo ra các đầu ra mà frontend cần dùng trong giai đoạn tích hợp, và bao gồm:
- Mô-đun cơ sở dữ liệu cho DynamoDB.
- Mô-đun auth cho Amazon Cognito.
- API Gateway trung tâm.
- Các Lambda function cho `GET /profile` và `PATCH /profile`.

Backend cung cấp một API rõ ràng để frontend Next.js có thể sử dụng mà không cần biết chi tiết triển khai bên trong.

Sau bước này, Lexi có đầy đủ các output quan trọng như API URL, UserPoolId và UserPoolClientId để frontend nối vào thật.

#### Nội dung

- [Triển khai backend stack](5.3.1-deploy-backend-stack/)
- [Kiểm thử backend API](5.3.2-test-backend-api/)