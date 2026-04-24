---
title: "Workshop 4.7.2 - Test gateway endpoint"
date: 2026-04-24
weight: 2
chapter: false
pre: " <b> 4.7.2 </b> "
---

# Workshop 4.7.2 - Test gateway endpoint

Sau khi gateway endpoint đã được tạo, bước tiếp theo là kiểm tra xem lưu lượng S3 có thật sự đi theo private path hay không. Phần này giúp report có được bằng chứng before/after rõ ràng thay vì chỉ dựa vào cấu hình.

## Mục tiêu

- Kiểm tra endpoint có hoạt động như mong đợi.
- Chứng minh private path đã đổi thật.
- Ghi lại kết quả test để làm bằng chứng kỹ thuật.

## Mạch kiểm thử

- Thực hiện một thao tác truy cập S3, chẳng hạn upload, download hoặc liệt kê đối tượng.
- Ghi lại trạng thái trước khi endpoint được gắn nếu có.
- Lặp lại kiểm tra sau khi endpoint đã hoạt động.
- Đối chiếu khác biệt để xác nhận private path đã được áp dụng.

## Dấu hiệu cần ghi nhận

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Output test | Cho thấy thao tác đã chạy thật |
| Before/after | Chứng minh endpoint có tác động |
| Thành công | Private access hoạt động đúng |
| Lỗi permission/network | Có thể dùng để giải thích nếu test không qua |

## Kết quả mong muốn

Khi bước này hoàn tất, report có thể nói rõ endpoint không chỉ được tạo ra mà còn được kiểm chứng bằng một thao tác truy cập thật. Điều đó làm cho phần network branch có giá trị kỹ thuật thay vì chỉ là mô tả cấu hình.

## Dữ kiện phải có

- Output test.
- So sánh before/after.
- Ghi chú lỗi permission hoặc network nếu xuất hiện.