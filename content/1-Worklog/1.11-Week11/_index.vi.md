### Mục tiêu Tuần 11

* Khắc phục các lỗi còn lại sau giai đoạn kiểm thử.
* Chạy lại toàn bộ regression test trên Lexi.
* Đóng các ticket bảo mật và bug còn tồn đọng.

### Các công việc thực hiện trong tuần

| Ngày | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- |
| 1 | - Khắc phục lỗi authorization <br>&emsp; + Rà lại logic kiểm tra ownership ở backend <br>&emsp; + Viết lại các test xác nhận user chỉ thao tác được trên dữ liệu của mình | 09/04/2026 | 09/04/2026 | [OWASP Authorization Testing](https://owasp.org/www-project-web-security-testing-guide/) |
| 2 | - Sửa lỗi ổn định frontend <br>&emsp; + Giải quyết các vấn đề state và cache trong app shell <br>&emsp; + Kiểm tra lại luồng refresh sau khi đăng nhập | 10/04/2026 | 10/04/2026 | - |
| 3 | ⭐ **SỰ KIỆN:** AWS Cloud Mastery 3 (FPT Uni) | 11/04/2026 | 11/04/2026 | - |
| 4 | - Kiểm thử chất lượng toàn diện <br>&emsp; + Test end-to-end auth → learn → speaking → profile <br>&emsp; + Xác nhận các màn hình nội bộ không còn đứt mạch dữ liệu | 13/04/2026 | 13/04/2026 | - |
| 5 | - Kiểm tra lại bảo mật <br>&emsp; + Chạy lại các kịch bản test đã dùng ở tuần trước <br>&emsp; + Xác nhận các lỗi đã vá không tái xuất hiện | 14/04/2026 | 14/04/2026 | [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) |
| 6 | - Đóng ticket và chuẩn bị tài liệu <br>&emsp; + Đóng các ticket bug và security còn mở <br>&emsp; + Chuẩn bị ghi chú cho buổi thuyết trình cuối | 15/04/2026 | 15/04/2026 | - |

### Kết quả đạt được trong Tuần 11

* **Lỗi quan trọng đã được xử lý:**
  * Các điểm cần hardening ở lớp authorization và frontend state đã được vá và kiểm tra lại.

* **Ứng dụng ổn định hơn:**
  * Luồng auth, learn, speaking và profile chạy liên tục mà không còn đứt mạch như trước.

* **Sẵn sàng cho demo cuối:**
  * Toàn bộ ticket quan trọng đã được đóng để chuyển sang tuần thuyết trình.

### Thách thức & Bài học kinh nghiệm

* **Thách thức:**
  * Sửa lỗi authorization mà không làm hỏng format dữ liệu frontend mong đợi cần kiểm thử lại nhiều vòng.
* **Bài học:**
  * Sửa lỗi của Lexi là công việc phối hợp giữa frontend, backend và security, không thể xử lý tách rời.

### Kế hoạch Tuần 12

* Thuyết trình báo cáo dự án cuối cùng trước FCJ Mentors.
* Hoàn tất đối soát ngân sách cùng IA-1 teammate.
* Bàn giao kiến thức và hoàn thiện tài liệu dự án.
