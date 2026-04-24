---
title: "Workshop 4.4.3 - Verify frontend API flow"
date: 2026-04-24
weight: 3
chapter: false
pre: " <b> 4.4.3 </b> "
---

# Workshop 4.4.3 - Verify frontend API flow

Sau khi frontend đã có config và auth flow, bước tiếp theo là chứng minh nó thực sự gọi backend thật. Phần này ghi lại cách request đi ra từ trình duyệt, backend phản hồi ra sao và UI đổi trạng thái thế nào sau khi nhận response.

## Mục tiêu

- Chứng minh frontend gọi backend thật.
- Làm rõ UI đổi thế nào sau response.
- Đối chiếu luồng trình duyệt với backend để tránh mô tả cảm tính.

## Mạch kiểm chứng

- Xác định màn hình hoặc hành động nào kích hoạt request.
- Theo dõi request trong browser hoặc devtools.
- Đối chiếu payload và response với backend đã deploy.
- Quan sát UI sau phản hồi để biết dữ liệu nào đã được cập nhật.

## Bảng kiểm chứng

| Kiểm chứng | Điều cần ghi lại |
| --- | --- |
| Action trên màn hình | Từ đâu request được kích hoạt |
| Request/response | Payload, status hoặc body phản hồi |
| Devtools evidence | Dấu hiệu request đã đi qua browser |
| UI state sau response | Giao diện đổi như thế nào sau khi nhận dữ liệu |

## Kết quả mong muốn

Khi bước này hoàn tất, report có thể khẳng định frontend không chỉ hiển thị giao diện mà còn đang giao tiếp với backend thật. Đó là bằng chứng quan trọng để nối chặng frontend integration với phần browser check cuối cùng.

## Dữ kiện phải có

- Payload hoặc response.
- Browser/devtools evidence.
- Đối chiếu với backend nếu cần.