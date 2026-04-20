---
title : "Giới thiệu"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### Mục tiêu workshop Lexi
+ Hiểu cách tách backend và frontend trong dự án Lexi.
+ Nắm được cách các thành phần API Gateway, Lambda, Cognito và DynamoDB kết nối với nhau.
+ Kiểm tra luồng gọi từ giao diện web sang backend theo cách đơn giản và dễ giải thích.

#### Tổng quan về workshop
Trong workshop này, dự án Lexi được xem xét như một ứng dụng full-stack.
+ **`lexi-be`** đại diện cho tầng backend được triển khai bằng AWS SAM.
+ **`lexi-fe`** đại diện cho tầng frontend được xây dựng bằng Next.js và React.
+ Luồng tích hợp bắt đầu từ giao diện người dùng, đi qua API Gateway, rồi đến Lambda và DynamoDB thông qua cơ chế xác thực.

Workshop này được dùng để giải thích cách dự án được ghép nối trong quá trình thực tập và vì sao các dịch vụ AWS được chọn là phù hợp cho một sản phẩm nhỏ nhưng thực tế.

Báo cáo không cần thêm sơ đồ riêng ở đây vì trọng tâm là luồng tích hợp giữa backend và frontend.
