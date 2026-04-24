---
title: "Worklog Tuần 6"
date: 2026-04-24
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Worklog Tuần 6

Tuần thứ sáu là tuần nối frontend với backend thật. Đây là lúc Lexi bắt đầu được nhìn như một ứng dụng hoàn chỉnh hơn, nơi cấu hình, xác thực, route và request/response cùng hoạt động trên một luồng thống nhất.

## Mục tiêu tuần

- Nối frontend với backend thật.
- Làm rõ luồng public -> auth -> protected app của Lexi.
- Xác nhận frontend đã dùng đúng output từ backend và có thể tương tác với hệ thống thật.

## Các công việc thực hiện trong tuần

| Ngày | Công việc | Ghi nhận |
| --- | --- | --- |
| Ngày 1 | Map các biến môi trường frontend từ output backend. | Cấu hình local có thể đọc đúng API và auth values. |
| Ngày 2 | Chạy frontend với cấu hình đã map để kiểm tra khả năng khởi động. | Xác nhận dev server và config đang hoạt động đúng chỗ. |
| Ngày 3 | Ghép auth flow vào app layout và route guard. | Tách được vùng public và protected trên giao diện. |
| Ngày 4 | Kiểm tra request thật từ UI sang backend và phản hồi trả về. | Có bằng chứng cho thấy frontend đang nói chuyện với backend thật. |
| Ngày 5 | Tổng hợp lại kết quả và ghi chú điểm nào cần sửa nếu route hay auth chưa khớp. | Hoàn chỉnh mạch public -> auth -> protected app cho report. |

## Kết quả đạt được trong tuần

- Frontend của Lexi đã có thể nhận cấu hình backend và đi qua luồng auth đúng hơn.
- Người đọc report có thể thấy rõ cách frontend không còn tách rời khỏi backend mà đã trở thành lớp trải nghiệm thật của hệ thống.
- Các bằng chứng trình duyệt, response và thay đổi UI tạo ra một mạch kiểm chứng đủ để dùng cho phần workshop và cleanup về sau.

## Thách thức & bài học kinh nghiệm

- Thách thức chính là đảm bảo các biến môi trường, route và auth state không bị lệch nhau giữa local và backend thật.
- Bài học lớn là frontend chỉ đáng tin khi nó phản ánh đúng output của backend và trạng thái đăng nhập của người dùng.
- Việc giữ browser evidence ngay sau mốc thay đổi giúp việc viết report sau đó bớt phụ thuộc vào trí nhớ.

## Kế hoạch tuần sau

- Chuyển sang kiểm thử, debug và tối ưu hệ thống.
- Tập trung vào những lỗi auth, token hoặc route guard có thể xuất hiện khi hệ thống ghép lại.
- Lưu lại bằng chứng trước/sau để khẳng định các lỗi đã được đóng.