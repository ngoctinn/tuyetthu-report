---
title: "Workshop 4.3.2 - Test backend API"
date: 2026-04-24
weight: 2
chapter: false
pre: " <b> 4.3.2 </b> "
---

# Workshop 4.3.2 - Test backend API

Sau khi backend đã được deploy, bước tiếp theo là kiểm tra xem API có đi đúng đường và trả về đúng hành vi hay không. Phần này giữ vai trò xác nhận rằng các output ở bước trước không chỉ tồn tại trên giấy mà thực sự dùng được cho luồng request/response của Lexi.

## Mục tiêu

- Kiểm tra backend chạy đúng sau khi deploy.
- Xác nhận request đi qua API, Lambda và lưu dữ liệu như mong đợi.
- Ghi lại các dấu hiệu kiểm chứng để có thể đối chiếu sau khi sửa lỗi.

## Mạch kiểm thử

- Gửi request đến endpoint đã deploy.
- Đối chiếu status code và body phản hồi với kỳ vọng.
- Kiểm tra log để xác nhận request đã đi qua đúng handler.
- Nếu request có ghi dữ liệu, kiểm tra lại persistence hoặc trạng thái lưu trữ.
- Ghi nhận thêm trường hợp denied nếu luồng đó là một phần của policy hoặc auth flow.

## Bảng kiểm thử

| Kiểm thử | Điều cần thấy |
| --- | --- |
| Request hợp lệ | Response đúng định dạng và đúng trạng thái |
| Request đi qua backend | Có log hoặc dấu hiệu xử lý ở Lambda/API |
| Request có persistence | Dữ liệu được ghi hoặc cập nhật đúng nơi |
| Request bị chặn | Hành vi denied khớp với policy hoặc auth |

## Kết quả mong muốn

Khi bước này hoàn tất, report có thể khẳng định backend đã được kiểm chứng sau deploy. Đó là điểm giúp phần workshop nối liền từ cấu hình sang vận hành thật, đồng thời tạo nền cho frontend integration ở chặng sau.

## Dữ kiện phải giữ lại

- Endpoint đã test.
- Status code và body phản hồi.
- Ghi chú cách xác nhận lại sau khi sửa.