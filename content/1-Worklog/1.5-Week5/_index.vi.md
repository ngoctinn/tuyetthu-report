---
title: "Worklog Tuần 5"
date: 2026-04-06
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}



### Mục tiêu Tuần 5
* Phát triển các luồng người dùng chính trên frontend Lexi, bao gồm protected shell, dashboard, profile và onboarding.
* Kết nối frontend với backend của Lexi thông qua auth flow và profile API, rồi kiểm tra end-to-end.
* Hoàn thiện giao diện cơ bản và ghi lại các vấn đề còn lại.

Tuần này là thời điểm các output từ backend bắt đầu xuất hiện rõ trên giao diện người dùng. Những ghi chú trong tuần 5 nên cho thấy cách `lexi-fe` chuyển từ một frontend độc lập sang app shell có xác thực, profile và dashboard thật.

### Các công việc thực hiện trong tuần
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Rà soát cấu trúc frontend <br>&emsp; + App router <br>&emsp; + Layouts <br>&emsp; + Shared components <br> - Xác định các trang cần ưu tiên                                                  | 06/04/2026   | 06/04/2026      | - |
| 3   | - Thiết lập luồng gọi API và auth provider <br> - Kiểm tra cách truyền dữ liệu giữa các component                                                      | 07/04/2026   | 07/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Xây dựng và tinh chỉnh các màn hình chính <br>&emsp; + Profile <br>&emsp; + Dashboard <br>&emsp; + Các form liên quan                                                     | 08/04/2026   | 08/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Chạy thử luồng end-to-end giữa frontend và backend <br> - Quan sát phản hồi API và trạng thái giao diện                                                | 09/04/2026   | 09/04/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Sửa các lỗi giao diện / API phát sinh <br> - Ghi lại các điểm cần cải thiện và chuẩn bị cho tuần tiếp theo                                             | 10/04/2026   | 10/04/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được trong Tuần 5

* **Frontend structure:**
  * Nắm được cách frontend của Lexi được tổ chức và cách `app`, shared components, providers và auth flow kết nối với nhau.

* **Real integration:**
  * Kết nối được frontend với backend ở mức chạy thật và kiểm tra được các luồng end-to-end cho xác thực và truy cập profile.

* **Main screens:**
  * Hoàn thiện được các màn hình chính và xử lý được các lỗi giao diện hoặc API ban đầu.

### Thách thức & Bài học kinh nghiệm

* **Thách thức:** Khi frontend bắt đầu gọi backend thật, các vấn đề về state, routing và responsive lộ ra nhiều hơn so với lúc dựng màn hình độc lập.
* **Bài học:** Chạy end-to-end sớm và ghi chú rõ lỗi phát sinh giúp việc sửa ở tuần sau bớt bị dàn trải.

### Kế hoạch Tuần 6

* Kiểm thử end-to-end các luồng chính, đặc biệt là auth, profile và onboarding.
* Tinh chỉnh backend, frontend và xử lý các lỗi phát sinh trong quá trình test.
* Cập nhật lại ghi chú kỹ thuật và kết quả kiểm thử để chuẩn bị cho giai đoạn hoàn thiện.


