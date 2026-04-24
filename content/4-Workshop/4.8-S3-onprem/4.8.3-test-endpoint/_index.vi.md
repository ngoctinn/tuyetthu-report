---
title: "Workshop 4.8.3 - Test endpoint"
date: 2026-04-24
weight: 3
chapter: false
pre: " <b> 4.8.3 </b> "
---

# Workshop 4.8.3 - Test endpoint

Sau khi endpoint đã được tạo, bước này kiểm tra từ host test xem kết nối riêng có hoạt động thật hay không. Phần này giúp report phân biệt rõ trường hợp thành công và thất bại thay vì chỉ mô tả kết quả bằng cảm tính.

## Mục tiêu

- Kiểm tra endpoint hoạt động thật.
- Phân biệt trường hợp thành công và thất bại.
- Ghi lại output đủ rõ để đối chiếu sau này.

## Mạch kiểm thử

- Gửi request từ host test đến dịch vụ mục tiêu.
- Ghi lại response hoặc lỗi nhận được.
- So sánh trạng thái trước và sau khi endpoint có hiệu lực.
- Chốt lại dấu hiệu nào chứng minh endpoint hoạt động đúng.

## Dấu hiệu cần ghi nhận

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Output test | Có bằng chứng request đã chạy |
| Thành công | Endpoint hoạt động đúng |
| Thất bại | Cần ghi rõ nguyên nhân để debug |
| Before/after | Cho thấy thay đổi rõ ràng sau khi cấu hình |

## Kết quả mong muốn

Khi bước này hoàn tất, report có thể khẳng định endpoint không chỉ tồn tại mà còn thực sự chở được lưu lượng từ host test. Đây là bằng chứng quan trọng để phần DNS simulation có ý nghĩa hơn.

## Dữ kiện phải có

- Output test.
- Dấu hiệu thành công/thất bại.
- Ghi rõ lỗi nếu truy cập không được.