---
title : "Kết nối xác thực và bố cục ứng dụng"
date : 2026-04-21 
weight : 2 
chapter : false
pre : " <b> 4.4.2 </b> "
---

Trong bước này, bố cục frontend và luồng xác thực được kết nối với backend để biến giao diện thành shell ứng dụng có bảo vệ của Lexi.

1. Thêm luồng đăng nhập và đăng xuất cho Cognito.
2. Bảo vệ các trang chỉ dành cho người dùng đã đăng nhập.
3. Xây dựng khung dashboard, navigation và màn hình profile.
4. Dùng API client dùng chung để gọi backend từ frontend.

Mục tiêu là giữ giao diện đơn giản, tập trung vào việc luyện tiếng Anh nhưng vẫn phản ánh cấu trúc của một sản phẩm thật.

#### Tóm tắt
Bước này biến frontend thành một ứng dụng có thể xác thực người dùng và hiển thị giao diện chính của Lexi, bao gồm dashboard, navigation và profile.