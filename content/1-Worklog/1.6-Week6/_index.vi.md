### Mục tiêu Tuần 6

* Khởi tạo frontend Lexi bằng Next.js App Router, React 19, Tailwind CSS v4 và React Query.
* Tách rõ các route public, auth, app và admin.
* Kết nối frontend với output backend và kiểm chứng luồng truy cập đầu tiên.

### Các công việc thực hiện trong tuần

| Ngày | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- |
| 1 | - Khởi tạo project `lexi-fe` <br>&emsp; + Cài đặt dependencies và xác nhận cấu trúc Next.js App Router <br>&emsp; + Chuẩn hóa script dev/build để chạy local ổn định | 05/03/2026 | 05/03/2026 | [Next.js](https://nextjs.org/) |
| 2 | - Thiết lập route groups <br>&emsp; + Tạo public pages, auth pages và protected app shell <br>&emsp; + Cấu hình layout tách biệt để dễ mở rộng sau này | 06/03/2026 | 06/03/2026 | - |
| 3 | - Đồng bộ biến môi trường <br>&emsp; + Nối `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_WS_URL` và các biến Cognito <br>&emsp; + Kiểm tra frontend đọc đúng output backend từ sandbox | 07/03/2026 | 07/03/2026 | - |
| 4 | - Dựng dashboard shell <br>&emsp; + Tạo khung dashboard, sidebar/nav và các component dùng chung <br>&emsp; + Chuẩn bị chỗ cho learn, flashcards, profile và speaking session | 09/03/2026 | 09/03/2026 | - |
| 5 | - Kiểm tra các luồng truy cập chính <br>&emsp; + Xác minh public page không bị khóa, còn app shell yêu cầu đăng nhập <br>&emsp; + Test redirect sau login và fallback khi thiếu env | 10/03/2026 | 10/03/2026 | - |
| 6 | - Smoke test local <br>&emsp; + Chạy frontend cùng backend sandbox để kiểm tra kết nối thật <br>&emsp; + Ghi nhận lỗi route hoặc env mismatch nếu có | 11/03/2026 | 11/03/2026 | - |

### Kết quả đạt được trong Tuần 6

* **Nền tảng Frontend:**
  * `lexi-fe` được khởi tạo theo đúng kiến trúc App Router, với các nhóm route rõ ràng cho public, auth và protected app.

* **Kết nối Backend:**
  * Frontend đọc được output backend thông qua biến môi trường và sẵn sàng gọi API / WebSocket thật.

* **Khung Giao diện:**
  * Dashboard shell và các component dùng chung đã đủ để triển khai tiếp các luồng học tập cốt lõi của Lexi.

### Thách thức & Bài học kinh nghiệm

* **Thách thức:**
  * Sai lệch giữa biến môi trường local và output backend có thể làm toàn bộ luồng auth bị đứt ngay từ đầu.
* **Giải pháp:**
  * Kiểm tra từng biến `NEXT_PUBLIC_*` và test từng route riêng trước khi ghép toàn bộ luồng.
* **Bài học:**
  * Với một app web như Lexi, cấu trúc route và contract env phải rõ ràng trước khi đi sâu vào UI chi tiết.

### Kế hoạch Tuần 7

* Hoàn thiện luồng đăng nhập và đăng xuất bằng Cognito.
* Làm ổn định token handling và route guard.
* Bắt đầu kiểm thử bảo mật cho luồng auth.
