---
title : "Tổng quan workshop Lexi"
date : 2026-04-21 
weight : 1
chapter : false
pre : " <b> 4.1. </b> "
---

#### Mục tiêu của workshop Lexi
- Ghi lại cách backend, frontend, xác thực, profile và report kết nối trong cùng một project.
- Làm rõ mỗi bước trong workshop đã tạo ra đầu ra gì cho Lexi.
- Chứng minh luồng từ chuẩn bị môi trường, triển khai backend, nối frontend, kiểm soát truy cập đến kiểm thử end-to-end trên trình duyệt.

#### Tổng quan về workshop
Workshop này không phải một lab AWS rời rạc. Nó mô tả cách Lexi được ghép thành một ứng dụng full-stack có xác thực, dữ liệu hồ sơ và giao diện người dùng đồng bộ.
- **`lexi-be`** đại diện cho tầng backend được triển khai bằng AWS SAM.
- **`lexi-fe`** đại diện cho tầng frontend được xây dựng bằng Next.js và React.
- Luồng tích hợp bắt đầu từ giao diện người dùng, đi qua API Gateway, rồi đến Lambda và DynamoDB thông qua cơ chế xác thực.

Workshop này được dùng để giải thích cách project được ghép nối trong quá trình thực tập, vì sao các dịch vụ AWS được chọn phù hợp cho một sản phẩm nhỏ nhưng có thật, và mỗi bước đóng góp gì cho báo cáo cuối cùng.

Sơ đồ tổng thể đã được mô tả ở phần kiến trúc; trong workshop này trọng tâm là hành trình triển khai, kiểm thử và bàn giao.

Chương này được giữ theo hướng thực dụng: mỗi phần sau đó đều cho thấy đã chuẩn bị gì, đã triển khai gì và đã kiểm tra gì trước khi chuyển sang bước kế tiếp.
