---
title : "Triển khai backend Lexi"
date : 2026-04-21 
weight : 3 
chapter : false
pre : " <b> 4.3. </b> "
---

#### Backend Lexi đã triển khai
Backend của Lexi là lớp kỹ thuật trung tâm của hệ thống. Nó chịu trách nhiệm cho xác thực, dữ liệu hồ sơ và truy cập API, đồng thời được tổ chức bằng AWS SAM để giữ cho business logic tách khỏi hạ tầng AWS. Phần này tạo ra các đầu ra mà frontend cần dùng trong giai đoạn tích hợp, và bao gồm:
- Mô-đun cơ sở dữ liệu cho DynamoDB.
- Mô-đun auth cho Amazon Cognito.
- API Gateway trung tâm.
- Các Lambda function cho `GET /profile` và `PATCH /profile`.

Backend cung cấp một API rõ ràng để frontend Next.js có thể sử dụng mà không cần biết chi tiết triển khai bên trong. Đây là điểm mà thiết kế backend chuyển thành hợp đồng thực tế cho ứng dụng.

Sau bước này, Lexi có đầy đủ các output quan trọng như API URL, UserPoolId và UserPoolClientId để frontend nối vào thật.

Phần này đi theo đúng thứ tự triển khai thực tế: dựng hạ tầng trước, deploy stack sau, kiểm thử endpoint rồi mới lưu lại các output để mở đường cho frontend integration.

#### Vì sao bước này quan trọng
Không có backend thì frontend chỉ có dữ liệu mô phỏng. Bước deploy tạo ra hợp đồng thật giữa auth, lưu hồ sơ và khung ứng dụng.

#### Nội dung

- [Triển khai backend stack](5.3.1-deploy-backend-stack/)
- [Kiểm thử backend API](5.3.2-test-backend-api/)