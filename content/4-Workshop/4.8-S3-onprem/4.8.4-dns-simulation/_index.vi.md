---
title: "Workshop 4.8.4 - DNS simulation"
date: 2026-04-24
weight: 4
chapter: false
pre: " <b> 4.8.4 </b> "
---

# Workshop 4.8.4 - DNS simulation

Phần này mô tả tác động của private DNS lên truy cập. Mục tiêu là cho thấy name resolution thay đổi kết quả như thế nào khi truy vấn đi qua endpoint riêng thay vì đi theo hành vi public mặc định.

## Mục tiêu

- Mô tả tác động của private DNS lên truy cập.
- Cho thấy name resolution thay đổi kết quả như thế nào.
- Có so sánh trước/sau đủ rõ để dùng trong report.

## Mạch thực hiện

- Ghi nhận trạng thái trước khi bật private DNS.
- Bật private DNS hoặc cấu hình tương đương.
- Kiểm tra lại truy cập và name resolution sau thay đổi.
- So sánh kết quả trước và sau để giải thích tác động.

## Dấu hiệu cần ghi nhận

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Before/after | Thấy được sự thay đổi hành vi |
| DNS output | Chỉ ra name resolution đã đổi |
| Access behavior | Xác nhận việc truy cập bị ảnh hưởng |
| Ảnh/log | Có bằng chứng minh họa nếu cần |

## Kết quả mong muốn

Khi bước này hoàn tất, report có thể dùng nó để giải thích vì sao private DNS là một phần quan trọng của private connectivity, đặc biệt trong môi trường mô phỏng on-prem hoặc host test.

## Dữ kiện phải có

- Kết quả so sánh trước/sau.
- Output DNS hoặc access behavior.
- Ảnh hoặc log minh họa nếu có.