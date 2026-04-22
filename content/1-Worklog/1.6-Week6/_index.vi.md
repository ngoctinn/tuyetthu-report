---
title: "Worklog Tuần 6"
date: 2026-04-13
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}



### Mục tiêu Tuần 6
* Kiểm thử end-to-end các luồng chính của Lexi đã triển khai, đặc biệt là xác thực, đọc/ghi profile và chuyển trạng thái onboarding.
* Tinh chỉnh backend, frontend và xử lý các lỗi phát sinh.
* Hoàn thiện tài liệu kỹ thuật và ghi chú kiểm thử.

Tuần này là giai đoạn xác nhận hệ thống đã đi đúng hướng trước khi bước sang phần chốt quy ước truy cập và cleanup. Nội dung cần làm rõ điều gì đã ổn định, điều gì vẫn còn phải sửa, và kết quả kiểm thử đang nói gì về trạng thái hiện tại của Lexi.

### Các công việc thực hiện trong tuần
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Chạy kiểm thử end-to-end cho các luồng chính <br> - Theo dõi log và phản hồi hệ thống                                                                  | 13/04/2026   | 13/04/2026      | - |
| 3   | - Sửa các lỗi API, state và validation phát sinh trong quá trình kiểm thử                                                                             | 14/04/2026   | 14/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Kiểm tra lại luồng dữ liệu và quyền truy cập <br> - Tối ưu phản hồi của một số API                                                                    | 15/04/2026   | 15/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Chạy lại các luồng sau khi sửa <br> - So sánh kết quả trước và sau khi tinh chỉnh                                                                      | 16/04/2026   | 16/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Tổng hợp các issues còn lại <br> - Cập nhật tài liệu và ghi chú kỹ thuật cho các tuần sau                                                               | 17/04/2026   | 17/04/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được trong Tuần 6

* **End-to-end stability:**
  * Xác nhận được các luồng chính của Lexi hoạt động ổn định hơn sau khi kiểm thử, đặc biệt là phần chuyển tiếp giữa auth và profile.

* **Issue fixing:**
  * Sửa được một số lỗi liên quan đến API, dữ liệu và trạng thái giao diện.

* **Technical notes:**
  * Có thêm ghi chú rõ ràng về các vấn đề kỹ thuật còn cần theo dõi ở tuần sau.

### Thách thức & Bài học kinh nghiệm

* **Thách thức:** Nhiều lỗi nhỏ chỉ lộ ra khi chạy lại flow nhiều lần, nên việc debug và xác nhận sửa xong tốn thời gian hơn dự tính.
* **Bài học:** So sánh kết quả trước và sau khi tinh chỉnh giúp nhận ra đâu là lỗi logic thật và đâu chỉ là vấn đề hiển thị hoặc trạng thái.

### Kế hoạch Tuần 7

* Tinh chỉnh giao diện và trải nghiệm người dùng ở mức cuối.
* Dọn các lỗi còn sót lại trên frontend, backend và report/workshop.
* Rà soát toàn bộ liên kết nội bộ để chuẩn bị chốt bản nộp.


