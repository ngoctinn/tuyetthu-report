---
title: "Workshop 4.7.1 - Create gateway endpoint"
date: 2026-04-24
weight: 1
chapter: false
pre: " <b> 4.7.1 </b> "
---

# Workshop 4.7.1 - Create gateway endpoint

Phần này ghi lại bước tạo gateway endpoint cho S3 và gắn nó vào route table phù hợp. Đây là thao tác nền để luồng truy cập đi qua private path thay vì phụ thuộc vào đường public mặc định.

## Mục tiêu

- Tạo gateway endpoint cho S3.
- Gắn endpoint vào đúng route table.
- Khóa lại cấu hình mạng cần thiết cho các bước test tiếp theo.

## Mạch thực hiện

- Xác định VPC và route table cần gắn endpoint.
- Tạo gateway endpoint cho S3 trong khu vực tương ứng.
- Cập nhật route table để lưu lượng đi qua endpoint.
- Kiểm tra lại trạng thái endpoint và route sau khi cấu hình.

## Dấu hiệu cần ghi nhận

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Endpoint được tạo | Tài nguyên private access đã tồn tại |
| Route table được gắn | Lưu lượng có thể đi qua endpoint |
| Console/config screenshot | Có bằng chứng cấu hình rõ ràng |
| Endpoint sẵn sàng | Có thể chuyển sang bước test |

## Kết quả mong muốn

Sau bước này, report có thể mô tả được điểm gắn kết giữa VPC và S3 bằng một endpoint cụ thể, thay vì chỉ nói chung rằng “truy cập private đã được bật”.

## Dữ kiện phải có

- Config hoặc screenshot console.
- Route table liên quan.
- Xác nhận endpoint đã sẵn sàng.