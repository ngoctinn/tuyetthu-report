---
title: "Hướng dẫn Workshop 4.7-S3-vpc.2"
date: 2026-04-22
weight: 2
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.7-S3-vpc.2 - Kiểm thử gateway endpoint

## Mục tiêu hướng dẫn
- Kiểm tra xem gateway endpoint có thực sự cho phép truy cập S3 qua VPC hay không.
- Xác nhận bài lab đã tạo ra kết quả mạng đúng.

## AWS cần bám
- VPC, gateway endpoint, S3, IAM, CLI, route table.
- Khi mô tả kiểm thử, hãy liên hệ với việc bucket S3 trong Lexi phải truy cập được đúng cách từ môi trường đã kiểm soát.

## Liên hệ với Lexi
- Nêu rằng kỹ năng này giúp người viết hiểu cách kiểm chứng đường đi của tài nguyên trong một hệ thống như Lexi.
- Đây là phần củng cố tư duy kiểm thử hạ tầng và private access.
- Nếu cần ví dụ, có thể nói đến artifact audio hoặc file phụ trợ của Lexi đang nằm trong S3 và phải được kiểm soát đường đi truy cập.

## Khung viết bắt buộc
- Mục tiêu kiểm thử.
- Thao tác truy cập S3.
- Kiểm tra kết quả.
- Vấn đề nếu có.
- Kết luận.

## Gợi ý nội dung nên mô tả
- Upload/download object qua endpoint.
- So sánh kết quả trước và sau khi gắn route table.
- Ghi lại lỗi quyền truy cập hoặc cấu hình mạng nếu xuất hiện.
- Nên chèn ảnh ngay sau lần upload/download hoặc so sánh trước/sau để thể hiện endpoint đã hoạt động thật.

## Cách viết cho đúng chất kỹ thuật
- Đừng chỉ nói “test thành công”; hãy nêu cách test và dấu hiệu thành công.
- Phải chỉ rõ request đi qua endpoint như thế nào.
- Giữ trọng tâm ở kết quả kỹ thuật, không biến thành ghi chú học chung.
- Nếu có trước/sau khi gắn endpoint, hãy ghi rõ sự khác biệt để chứng minh private path đã hoạt động.