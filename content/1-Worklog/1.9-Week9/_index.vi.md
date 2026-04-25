### Mục tiêu Tuần 9

* Kiểm thử end-to-end các luồng learn, profile và speaking của Lexi.
* Cải thiện UX cho các màn hình nội bộ.
* Rà soát bảo mật cho auth và WebSocket endpoint.

### Các công việc thực hiện trong tuần

| Ngày | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- |
| 1 | - Kiểm thử luồng dashboard và learn <br>&emsp; + Xác nhận điều hướng từ public sang app shell rồi vào khu vực học <br>&emsp; + Ghi nhận các trạng thái loading và empty state | 26/03/2026 | 26/03/2026 | - |
| 2 | - Kiểm thử hồ sơ người dùng <br>&emsp; + Đối chiếu dữ liệu profile và onboarding giữa frontend và backend <br>&emsp; + Kiểm tra lại các trường hiển thị sau khi cập nhật | 27/03/2026 | 27/03/2026 | - |
| 3 | - Kiểm thử speaking session <br>&emsp; + Xác nhận kết nối WebSocket và luồng gửi nhận phản hồi <br>&emsp; + Ghi nhận các trường hợp fallback khi kết nối không ổn định | 28/03/2026 | 28/03/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api.html) |
| 4 | - Đánh giá UX nội bộ <br>&emsp; + Tổng hợp feedback cho dashboard, learn và speaking <br>&emsp; + Tinh chỉnh hierarchy, spacing và trạng thái điều hướng | 30/03/2026 | 30/03/2026 | - |
| 5 | - Kiểm tra bảo mật luồng auth <br>&emsp; + Rà soát redirect, token expiry và protected route behavior <br>&emsp; + Xác nhận user không thể truy cập nội dung nội bộ khi chưa đăng nhập | 31/03/2026 | 31/03/2026 | [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) |
| 6 | - Tổng hợp báo cáo test <br>&emsp; + Ghi lại các lỗi UI/UX và các điểm cần hardening <br>&emsp; + Gửi danh sách việc cần hoàn thiện cho tuần tiếp theo | 01/04/2026 | 01/04/2026 | - |

### Kết quả đạt được trong Tuần 9

* **Luồng tính năng được xác nhận:**
  * Dashboard, learn, profile và speaking đã được kiểm thử end-to-end để bảo đảm hoạt động đúng.

* **UX được cải thiện:**
  * Feedback cho các màn hình nội bộ đã đủ rõ để tinh chỉnh trạng thái và điều hướng.

* **Bảo mật được rà soát:**
  * Auth flow và WebSocket access được kiểm tra lại để giảm rủi ro truy cập sai phạm vi.

### Thách thức & Bài học kinh nghiệm

* **Thách thức:**
  * Realtime flow luôn có nguy cơ phát sinh lỗi khó tái hiện nếu mạng không ổn định.
* **Bài học:**
  * QA cho Lexi phải bao phủ cả route behavior, data sync và trạng thái kết nối realtime.

### Kế hoạch Tuần 10

* Rà soát sâu các boundary của backend và route guard.
* Hoàn thiện sơ đồ kiến trúc của Lexi.
* Chuẩn bị bộ deliverables cho phần tổng kết.
