---
title : "Tích hợp frontend"
date : 2024-01-01 
weight : 4 
chapter : false
pre : " <b> 4.4. </b> "
---

#### Tổng quan frontend Lexi
Phần frontend của Lexi được xây dựng bằng Next.js và React. Nó tiêu thụ API backend, xử lý giao diện người dùng và hiển thị các tính năng học tập theo bố cục đơn giản.

Frontend chịu trách nhiệm:
- Nhận các giá trị output của backend từ biến môi trường.
- Xử lý xác thực người dùng.
- Hiển thị dashboard và thông tin profile cho người học.
- Gửi dữ liệu cập nhật trở lại backend.

#### Nội dung

- [Chuẩn bị môi trường frontend](5.4.1-prepare/)
- [Xây dựng xác thực và bố cục](5.4.2-create-interface-enpoint/)
- [Kiểm thử luồng frontend tới API](5.4.3-test-endpoint/)
- [Kiểm tra end-to-end trên trình duyệt](5.4.4-dns-simulation/)