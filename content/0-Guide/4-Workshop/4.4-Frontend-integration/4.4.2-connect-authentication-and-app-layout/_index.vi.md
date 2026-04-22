---
title: "Hướng dẫn Workshop 4.4.2"
date: 2026-04-22
weight: 2
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.4.2 - Kết nối xác thực và bố cục ứng dụng

## Mục tiêu hướng dẫn
- Nối luồng đăng nhập/xác thực vào bố cục ứng dụng chính.
- Biến frontend từ giao diện public thành protected app shell.

## AWS cần bám
- Cognito, route guard/proxy, Next.js App Router, browser devtools.

## Liên hệ với Lexi
- Giải thích cách người dùng đi từ trang công khai sang khu vực riêng của Lexi.
- Nêu rõ app layout, navigation và trạng thái đăng nhập liên kết với nhau ra sao.

## Khung viết bắt buộc
- Mục tiêu tích hợp.
- Cấu hình authentication.
- Route protection.
- App layout và navigation.
- Kết quả.

## Gợi ý nội dung nên mô tả
- Kiểm tra login/logout.
- Xác nhận redirect đúng.
- Thử các route cần bảo vệ.
- Kiểm tra layout sau khi có trạng thái auth.

## Cách viết cho đúng chất kỹ thuật
- Đừng chỉ nói “connect auth”; phải mô tả luồng người dùng cụ thể.
- Nên ghi rõ trạng thái public/protected thay đổi thế nào.
- Đây là chỗ để cho thấy frontend đã bắt đầu vận hành như một ứng dụng thật.