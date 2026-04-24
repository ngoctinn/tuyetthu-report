---
title: "Workshop 4.8 - S3 onprem"
date: 2026-04-24
weight: 8
chapter: false
pre: " <b> 4.8. </b> "
---

# Workshop 4.8 - S3 onprem

Phần này mô tả nhánh mô phỏng private connectivity từ môi trường on-prem hoặc host test sang S3. Nó được giữ như một phần mở rộng của cùng câu chuyện network, giúp report có thêm ví dụ về interface endpoint, private DNS và cách name resolution ảnh hưởng đến truy cập.

## Mục tiêu

- Mô phỏng private connectivity từ môi trường on-prem.
- Làm rõ private DNS và interface endpoint ảnh hưởng thế nào đến truy cập.
- Có một chuỗi test trước/sau đủ rõ để đối chiếu.

## Mạch thực hiện

- Chuẩn bị host test hoặc môi trường mô phỏng.
- Tạo interface endpoint cho dịch vụ cần dùng.
- Kiểm tra truy cập endpoint từ host test.
- Mô phỏng DNS để thấy sự khác biệt giữa public và private resolution.

## Dấu hiệu cần ghi nhận

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Host test sẵn sàng | Có điểm xuất phát cho private connectivity |
| Interface endpoint | Đường kết nối riêng đã tồn tại |
| Private DNS | Name resolution có thể đổi hành vi truy cập |
| Before/after evidence | Chứng minh thay đổi của truy cập và DNS |

## Kết quả mong muốn

Sau khi phần này hoàn tất, report có thể dùng nó như một ví dụ bổ sung về việc AWS private connectivity được kiểm chứng ra sao trong một môi trường mô phỏng. Điều này giúp phần workshop khép lại bằng một góc nhìn mạng đầy đủ hơn.

## Các phần con

- [4.8.1 Prepare environment](4.8.1-prepare/)
- [4.8.2 Create interface endpoint](4.8.2-create-interface-endpoint/)
- [4.8.3 Test endpoint](4.8.3-test-endpoint/)
- [4.8.4 DNS simulation](4.8.4-dns-simulation/)

## Dữ kiện phải có

- Host test hoặc môi trường mô phỏng.
- Endpoint, security group hoặc private DNS.
- Bằng chứng trước/sau cho truy cập và DNS.