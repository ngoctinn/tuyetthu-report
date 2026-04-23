---
title : "Triển khai backend stack Lexi"
date : 2026-04-21 
weight : 1 
chapter : false
pre : " <b> 4.3.1 </b> "
---

Mục tiêu của bước này là đưa backend Lexi lên AWS để lấy các output dùng cho frontend.

Đây là điểm mà thiết kế backend chuyển thành hạ tầng chạy thật. Khi stack được deploy, Lexi không còn chỉ là sơ đồ hay tài liệu mô tả nữa mà đã có API, DynamoDB table, Cognito resources và các giá trị cấu hình để frontend kết nối vào.

1. Mở repository `lexi-be` trong workspace.
2. Build backend stack bằng SAM.

```
sam build --use-container
```

3. Triển khai stack lên AWS.

```
sam deploy --guided
```

4. Nhập tên stack của dự án, region đích và xác nhận IAM cần thiết.
5. Kiểm tra việc triển khai tạo ra bảng DynamoDB, tài nguyên Cognito, API Gateway và Lambda functions.
6. Lưu các output, đặc biệt là API URL, UserPoolId và UserPoolClientId vì chúng cần cho frontend.

#### Tóm tắt
Bước này xây dựng nền tảng backend cho Lexi và chuẩn bị các giá trị mà frontend sẽ dùng trong bước tích hợp thật.