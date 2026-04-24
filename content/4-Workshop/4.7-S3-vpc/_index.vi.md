---
title: "Workshop 4.7 - S3 qua VPC"
date: 2026-04-24
weight: 7
chapter: false
pre: " <b> 4.7. </b> "
---

# Workshop 4.7 - S3 qua VPC

Đây là nhánh bổ trợ của workshop dùng để mô tả cách Lexi hoặc môi trường thực hành truy cập S3 qua VPC gateway endpoint. Phần này không phải trục chính của luồng delivery, nhưng nó giúp làm rõ tư duy private access và cách network path thay đổi khi tài nguyên đi qua endpoint riêng.

## Mục tiêu

- Mô tả private access đến S3 qua VPC gateway endpoint.
- Làm rõ network path thay đổi như thế nào.
- Có bằng chứng trước/sau để đối chiếu khi cần giải thích kiến trúc.

## Mạch thực hiện

- Tạo gateway endpoint cho S3.
- Gắn endpoint vào route table liên quan.
- Kiểm tra lại trạng thái trước và sau khi gắn endpoint.
- Thử truy cập S3 để xác nhận private path hoạt động.

## Dấu hiệu cần ghi nhận

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Route table gắn đúng | Lưu lượng có thể đi qua endpoint |
| Endpoint ở trạng thái sẵn sàng | S3 private path đã được mở |
| Test trước/sau | Thấy rõ thay đổi của network path |
| Output truy cập S3 | Xác nhận endpoint hoạt động thật |

## Kết quả mong muốn

Khi phần này hoàn tất, report có thể giải thích rõ S3 được truy cập theo đường private như thế nào và vì sao điều đó quan trọng trong một hệ thống có yêu cầu kiểm soát truy cập tốt hơn. Đây là nền tư duy hữu ích cho những chỗ cần nhấn mạnh network path trong Lexi.

## Các phần con

- [4.7.1 Create gateway endpoint](4.7.1-create-gwe/)
- [4.7.2 Test gateway endpoint](4.7.2-test-gwe/)

## Dữ kiện phải có

- Route table hoặc endpoint liên quan.
- Trạng thái trước/sau khi gắn endpoint.
- Bằng chứng test truy cập S3.