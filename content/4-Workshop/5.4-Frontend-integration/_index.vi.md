---
title : "Tích hợp frontend Lexi"
date : 2026-04-21 
weight : 4 
chapter : false
pre : " <b> 4.4. </b> "
---

#### Tổng quan frontend Lexi
Phần frontend của Lexi được xây dựng bằng Next.js và React. Nó tiêu thụ output từ backend, xử lý xác thực và hiển thị các màn hình chính trong một shell có bảo vệ.

Frontend chịu trách nhiệm:
- Nhận các giá trị output của backend từ biến môi trường.
- Xử lý xác thực người dùng.
- Hiển thị dashboard và thông tin profile cho người học.
- Gửi dữ liệu cập nhật trở lại backend.

Phần này cho thấy thời điểm ứng dụng bắt đầu có cảm giác hoàn chỉnh từ phía người dùng. Mục tiêu không chỉ là hiển thị màn hình mà còn phải đảm bảo luồng auth, luồng dữ liệu và bố cục được bảo vệ cùng hoạt động như một ứng dụng thống nhất, đặc biệt là các luồng onboarding, profile và dashboard.

#### Bước này chứng minh gì
Sau khi tích hợp, Lexi có thể xác thực người dùng, hiển thị app shell chính và đọc hoặc cập nhật dữ liệu profile thật thay vì dùng dữ liệu giả lập.

#### Nội dung

- [Chuẩn bị môi trường frontend cho Lexi](5.4.1-prepare/)
- [Kết nối xác thực và bố cục ứng dụng](5.4.2-connect-authentication-and-app-layout/)
- [Kiểm thử luồng frontend tới API của Lexi](5.4.3-verify-frontend-api-flow/)
- [Kiểm tra end-to-end trên trình duyệt](5.4.4-end-to-end-browser-check/)

Đây là bước biến frontend thành khu vực ứng dụng chính của Lexi, không còn là một giao diện độc lập. Từ đây, report có thể mô tả rõ cách người dùng đi từ trang public vào app shell, rồi tiếp tục sang các màn hình học tập.