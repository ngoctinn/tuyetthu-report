---
title: "Workshop 4.3.1 - Deploy backend stack"
date: 2026-04-24
weight: 1
chapter: false
pre: " <b> 4.3.1 </b> "
---

# Workshop 4.3.1 - Deploy backend stack

Đây là bước đưa backend Lexi từ mã nguồn sang một stack AWS có thể dùng thật. Mục đích của phần này không chỉ là cho thấy lệnh deploy đã chạy xong, mà còn là ghi lại những output sinh ra để các phần sau của report có thể dùng lại một cách nhất quán.

## Mục tiêu

- Deploy stack backend thật lên AWS.
- Lấy các output cần cho frontend và các bước sau.
- Ghi lại trạng thái deploy như một checkpoint kỹ thuật có thể kiểm chứng.

## Mạch thực hiện

- Chuẩn bị template và kiểm tra cấu hình trước khi deploy.
- Chạy build bằng SAM để bảo đảm artifact và cấu hình hạ tầng khớp nhau.
- Deploy stack lên môi trường AWS đã chọn.
- Theo dõi output sau deploy để lấy các giá trị sẽ dùng ở frontend và workshop.
- Xác nhận stack đã dựng xong bằng cách kiểm tra resource và output chính.

## Output quan trọng

| Output | Ý nghĩa trong report |
| --- | --- |
| `ApiUrl` | Điểm vào chính của backend cho frontend |
| `WebSocketUrl` | Đường dẫn cho các luồng realtime |
| `UserPoolId` | Mã định danh của Cognito user pool |
| `UserPoolClientId` | Client config cho auth flow |
| `LoginUrl` | Điểm nối giữa public flow và auth flow |

## Kết quả mong muốn

Khi bước này hoàn tất, backend Lexi đã có trạng thái triển khai rõ ràng, các output đã sẵn sàng dùng lại và frontend có thể lấy đó làm cấu hình đầu vào. Từ đây, report có một mốc kỹ thuật cụ thể để nói rằng backend không còn ở dạng thiết kế mà đã thành hợp đồng thật của hệ thống.

## Dữ kiện phải giữ lại

- Stack hoặc region đã deploy.
- Resource và output sinh ra.
- Ảnh hoặc log xác nhận deploy thành công.