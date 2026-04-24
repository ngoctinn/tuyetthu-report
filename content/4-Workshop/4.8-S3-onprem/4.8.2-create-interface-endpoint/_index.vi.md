---
title: "Workshop 4.8.2 - Create interface endpoint"
date: 2026-04-24
weight: 2
chapter: false
pre: " <b> 4.8.2 </b> "
---

# Workshop 4.8.2 - Create interface endpoint

Phần này ghi lại bước tạo interface endpoint cho dịch vụ cần dùng và gắn các điều kiện truy cập liên quan như private DNS hoặc security group. Đây là lớp cấu hình giúp private connectivity có thể hoạt động từ host test.

## Mục tiêu

- Tạo interface endpoint cho dịch vụ cần dùng.
- Khóa private DNS hoặc security group nếu cần.
- Chuẩn bị đường kết nối riêng để bước test có thể chứng minh được hiệu lực.

## Mạch thực hiện

- Xác định service cần endpoint.
- Tạo interface endpoint trong VPC phù hợp.
- Cấu hình security group hoặc private DNS nếu cần.
- Kiểm tra lại trạng thái endpoint sau khi tạo.

## Dấu hiệu cần ghi nhận

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Console/config screenshot | Có bằng chứng cấu hình rõ ràng |
| SG/DNS liên quan | Kết nối riêng được kiểm soát đúng |
| Endpoint sẵn sàng | Có thể chuyển sang test |

## Kết quả mong muốn

Sau bước này, report có thể mô tả được thành phần private connectivity đã được dựng lên như thế nào và những điều kiện nào kiểm soát đường đi của request.

## Dữ kiện phải có

- Console/config screenshot.
- Cấu hình endpoint và SG/DNS liên quan.
- Dấu hiệu endpoint đã sẵn sàng.