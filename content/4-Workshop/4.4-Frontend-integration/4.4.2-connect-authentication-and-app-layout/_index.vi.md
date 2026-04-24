---
title: "Workshop 4.4.2 - Connect authentication and app layout"
date: 2026-04-24
weight: 2
chapter: false
pre: " <b> 4.4.2 </b> "
---

# Workshop 4.4.2 - Connect authentication and app layout

Phần này mô tả cách Lexi ghép xác thực vào app layout và route guard để phân biệt rõ vùng public với vùng protected. Đây là bước giúp người đọc thấy giao diện không còn là màn hình đơn lẻ mà đã trở thành một luồng ứng dụng có kiểm soát trạng thái.

## Mục tiêu

- Ghép auth flow vào app layout.
- Làm rõ public và protected thay đổi thế nào.
- Chứng minh người dùng đi qua app shell theo đúng trạng thái xác thực.

## Mạch thực hiện

- Kiểm tra hành vi login và logout.
- Quan sát redirect khi người dùng chưa đăng nhập hoặc vừa xác thực xong.
- Xác nhận route guard chặn hoặc mở đúng khu vực.
- Kiểm tra app shell, navigation hoặc layout sau khi auth thành công.

## Những dấu hiệu cần thấy

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Màn hình public | Người dùng chưa vào vùng bảo vệ |
| Redirect sau auth | Luồng điều hướng hoạt động đúng |
| Route guard | Vùng protected được bảo vệ đúng cách |
| App shell sau login | Giao diện chính đã vào trạng thái sử dụng được |

## Kết quả mong muốn

Khi bước này hoàn tất, người đọc có thể thấy Lexi đã tách rõ public và protected, và auth không còn là lớp kiểm tra riêng lẻ mà đã trở thành một phần của trải nghiệm điều hướng trong frontend.

## Dữ kiện phải có

- Màn hình trước và sau khi auth.
- Route hoặc redirect behavior.
- Ghi chú lỗi và cách xác nhận lại nếu có.