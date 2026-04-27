### Tuần 7: Dự án Lexi - Thiết kế và Hiện thực hóa Multi-Agent

### Mục tiêu Tuần 7:

* Hoàn thiện luồng đăng nhập và đăng xuất bằng Cognito.
* Áp dụng Clean Architecture vào cấu trúc Lexi.
* Xây dựng cơ chế điều phối Multi-Agent.
* Thiết lập Context Memory cho Agent.

### Nội dung công việc:

| Ngày | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- |
| 1 | - Xây dựng màn hình Sign In / Sign Up <br>&emsp; + Tách rõ luồng public và luồng auth trong app <br>&emsp; + Kiểm tra callback sau khi đăng nhập thành công | 12/03/2026 | 12/03/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/) |
| 2 | - Cấu hình đăng nhập Cognito <br>&emsp; + Đồng bộ User Pool, Client ID và callback URL <br>&emsp; + Xác nhận người dùng đi từ login sang protected route đúng cách | 13/03/2026 | 13/03/2026 | - |
| 3 | ⭐ **SỰ KIỆN:** AWS Cloud Mastery 1 | 14/03/2026 | 14/03/2026 | - |
| 4 | - Quản lý session sau đăng nhập <br>&emsp; + Kiểm tra cách giữ trạng thái đăng nhập khi refresh trang <br>&emsp; + Xử lý luồng logout và quay lại public route | 16/03/2026 | 16/03/2026 | - |
| 5 | - Áp dụng Clean Architecture vào Lexi <br>&emsp; + Tách biệt logic nghiệp vụ từ presentation layer <br>&emsp; + Xây dựng cơ chế điều phối Multi-Agent: Tutor Agent, Role-play Agent, Analyst Agent | 17/03/2026 | 17/03/2026 | - |
| 6 | - Thiết lập Context Memory <br>&emsp; + Xây dựng cơ chế lưu trữ ngữ cảnh để Agent ghi nhớ lịch sử cuộc trò chuyện <br>&emsp; + Kiểm tra route guard và bảo mật auth | 18/03/2026 | 18/03/2026 | [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) |

### Kết quả:

* **Luồng Auth Hoàn chỉnh:**
  * Đăng nhập và đăng xuất của Lexi đã chạy xuyên suốt giữa public route và protected app shell.

* **Route Bảo vệ rõ ràng:**
  * Người dùng chưa đăng nhập không thể đi vào các màn hình nội bộ, còn callback sau login đã đưa đúng về vùng ứng dụng.

* **Hoàn thành khung xương kỹ thuật của hệ thống Lexi với khả năng mở rộng cao.**

* **Kiểm thử bảo mật ban đầu:**
  * Các kịch bản session hết hạn và redirect lỗi được ghi nhận sớm để tránh ảnh hưởng sang các tuần tích hợp sau.

### Bài học:

* **Bài học 1:** Auth là lớp nền tảng nhất của Lexi, nên cần kiểm tra claims, redirect và route guard ngay từ đầu.
* **Bài học 2:** Clean Architecture enables scalability.

### Kế hoạch Tuần 8:

* Xây dựng các màn hình học tập cốt lõi của Lexi.
* Tích hợp luồng speaking session qua WebSocket.
* Cải thiện dashboard và các trạng thái UI còn thiếu.
