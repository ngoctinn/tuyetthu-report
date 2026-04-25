### Mục tiêu Tuần 7

* Hoàn thiện luồng đăng nhập và đăng xuất của Lexi bằng Cognito.
* Thiết lập token/session handling và route guard cho app shell.
* Kiểm thử bảo mật ban đầu cho luồng xác thực.

### Các công việc thực hiện trong tuần

| Ngày | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- |
| 1 | - Xây dựng màn hình Sign In / Sign Up <br>&emsp; + Tách rõ luồng public và luồng auth trong app <br>&emsp; + Kiểm tra callback sau khi đăng nhập thành công | 12/03/2026 | 12/03/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/) |
| 2 | - Cấu hình đăng nhập Cognito <br>&emsp; + Đồng bộ User Pool, Client ID và callback URL <br>&emsp; + Xác nhận người dùng đi từ login sang protected route đúng cách | 13/03/2026 | 13/03/2026 | - |
| 3 | ⭐ **SỰ KIỆN:** AWS Cloud Mastery 1 | 14/03/2026 | 14/03/2026 | - |
| 4 | - Quản lý session sau đăng nhập <br>&emsp; + Kiểm tra cách giữ trạng thái đăng nhập khi refresh trang <br>&emsp; + Xử lý luồng logout và quay lại public route | 16/03/2026 | 16/03/2026 | - |
| 5 | - Kiểm thử route guard <br>&emsp; + Xác nhận các route protected không mở khi chưa đăng nhập <br>&emsp; + Test redirect về login khi token không còn hợp lệ | 17/03/2026 | 17/03/2026 | - |
| 6 | - Rà soát bảo mật auth <br>&emsp; + Kiểm tra claims và logic phân quyền trên frontend <br>&emsp; + Ghi lại các edge case liên quan đến session và môi trường | 18/03/2026 | 18/03/2026 | [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) |

### Kết quả đạt được trong Tuần 7

* **Luồng Auth Hoàn chỉnh:**
  * Đăng nhập và đăng xuất của Lexi đã chạy xuyên suốt giữa public route và protected app shell.

* **Route Bảo vệ rõ ràng:**
  * Người dùng chưa đăng nhập không thể đi vào các màn hình nội bộ, còn callback sau login đã đưa đúng về vùng ứng dụng.

* **Kiểm thử bảo mật ban đầu:**
  * Các kịch bản session hết hạn và redirect lỗi được ghi nhận sớm để tránh ảnh hưởng sang các tuần tích hợp sau.

### Thách thức & Bài học kinh nghiệm

* **Thách thức:**
  * Callback URL và biến môi trường Cognito nếu lệch một chỗ là toàn bộ flow đăng nhập có thể bị đứt.
* **Bài học:**
  * Auth là lớp nền tảng nhất của Lexi, nên cần kiểm tra claims, redirect và route guard ngay từ đầu.

### Kế hoạch Tuần 8

* Bắt đầu xây dựng các màn hình học tập cốt lõi của Lexi.
* Tích hợp luồng speaking session qua WebSocket.
* Cải thiện dashboard và các trạng thái UI còn thiếu.
