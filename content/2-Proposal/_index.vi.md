---
title: "Kết quả triển khai"
date: 2026-04-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

Phần này tóm tắt dự án đã được triển khai trong kỳ thực tập, để người đọc nhìn vào là thấy rõ Lexi đã hoàn thành những gì thay vì những gì chỉ mới dự định làm.

# Nền tảng Lexi đã triển khai
## Ứng dụng luyện nói tiếng Anh với backend và frontend hoàn chỉnh

### 1. Tóm tắt điều hành
Lexi là dự án được triển khai trong kỳ thực tập. Đây là một nền tảng web hỗ trợ người học tiếng Anh với các luồng xác thực, quản lý hồ sơ người dùng, onboarding và trải nghiệm học tập chính trong cùng một hệ thống. Dự án được chia thành hai phần chính: `lexi-be` là backend serverless trên AWS và `lexi-fe` là frontend Next.js. Đến cuối kỳ thực tập, luồng người dùng chính từ đăng nhập đến khu vực ứng dụng bảo vệ đã được triển khai và kết nối xuyên suốt.

### 2. Bối cảnh thực hiện
Lexi được xây dựng để giải quyết một nhu cầu học tập rất thực tế: nhiều người học cần một không gian đơn giản để luyện nói đều đặn, theo dõi tiến độ và xem lại tài liệu học tập mà không phải chuyển qua nhiều công cụ rời rạc. Giải pháp đã triển khai kết hợp những phần quan trọng nhất cho luồng đó, bao gồm khung ứng dụng rõ ràng, truy cập có xác thực, dữ liệu hồ sơ và các giao diện học tập chính.

### 3. Kiến trúc đã triển khai
Hệ thống đã triển khai sử dụng backend AWS serverless cho logic xử lý chính và Next.js cho giao diện người dùng. Backend cung cấp các API về hồ sơ và ứng dụng thông qua API Gateway và Lambda, lưu dữ liệu trong DynamoDB, đồng thời bảo vệ truy cập bằng Amazon Cognito. Frontend tiêu thụ các API này và hiển thị trải nghiệm người học trên trình duyệt. Kiến trúc của phiên bản đã hoàn thành được mô tả như sau:

![Kiến trúc backend Lexi](/images/2-Proposal/edge_architecture.jpeg)

![Kiến trúc nền tảng Lexi](/images/2-Proposal/platform_architecture.jpeg)

### Dịch vụ AWS sử dụng
- **Amazon API Gateway**: cung cấp các endpoint backend cho frontend.
- **AWS Lambda**: chạy logic backend cho hồ sơ và các tính năng liên quan.
- **Amazon Cognito**: xử lý xác thực và định danh người dùng.
- **Amazon DynamoDB**: lưu trữ dữ liệu ứng dụng phía backend.
- **AWS SAM**: quản lý hạ tầng backend dưới dạng code.

### Cấu trúc thành phần
- **Frontend**: `lexi-fe` cung cấp giao diện web bằng Next.js và React.
- **Backend API**: `lexi-be` phục vụ các API của hồ sơ và ứng dụng.
- **Xác thực**: Amazon Cognito quản lý đăng nhập và quyền truy cập an toàn.
- **Lưu trữ dữ liệu**: DynamoDB lưu dữ liệu liên quan đến người dùng và ứng dụng.
- **Mô hình triển khai**: backend được tổ chức thành các tài nguyên AWS serverless, frontend là một ứng dụng web tách riêng.

### 4. Các hạng mục đã hoàn thành
Các phần việc đã xong được nhóm lại dưới đây để người đọc nhìn là thấy ngay giá trị đã tạo ra:

1. Dựng nền tảng backend với SAM, xác thực, tài nguyên cơ sở dữ liệu và các API hồ sơ.
2. Kết nối frontend với backend thông qua các lời gọi API dùng chung và các request có xác thực.
3. Triển khai luồng ứng dụng có bảo vệ để người dùng đã đăng nhập đi vào khu vực chính thay vì các trang công khai.
4. Hoàn thiện luồng onboarding và profile để người dùng mới có thể thiết lập ban đầu và người dùng hiện có có thể cập nhật thông tin.
5. Tổ chức ứng dụng theo các lớp frontend và backend dùng lại được để codebase dễ bảo trì.
6. Hoàn thiện site báo cáo và tài liệu mô tả lại quá trình thực tập theo cách dễ đọc.

### 5. Tiến độ triển khai
- Tuần 1-2: làm quen stack, thiết lập repository và thống nhất nền tảng backend/frontend.
- Tuần 3-4: xác nhận kiến trúc và dựng nền tảng backend, frontend chính.
- Tuần 5-6: triển khai các API lõi, route được bảo vệ và các luồng người dùng.
- Tuần 7-8: kiểm thử hệ thống, sửa lỗi, hoàn thiện kết quả và chuẩn bị báo cáo cuối cùng.

### 6. Ghi chú kỹ thuật
Dự án cố ý dùng các khối serverless để hệ thống cuối cùng dễ vận hành và rẻ hơn khi chạy. Backend không cần server luôn bật, còn frontend được tách rõ khỏi lớp API, nhờ đó giải pháp dễ mở rộng về sau.

### 7. Thách thức và cách xử lý
Các thách thức chính nằm ở việc ghép hành vi frontend và backend, giữ xác thực nhất quán với mô hình dữ liệu, và giữ phạm vi đủ nhỏ để hoàn thành đúng thời gian. Những điểm này được xử lý bằng cách kiểm thử hợp đồng API sớm, giữ bộ tính năng thực tế và cải tiến liên tục trên các luồng đã triển khai thay vì mở rộng sang các phần không cần thiết.

### 8. Kết quả đạt được
Lexi hiện là một nền tảng học tập full-stack hoạt động được với backend serverless, frontend hiện đại và luồng rõ ràng từ xác thực đến ứng dụng chính. Dự án thể hiện việc sử dụng AWS theo hướng thực tế, phân tách trách nhiệm rõ ràng và cho thấy kết quả thực tập hoàn chỉnh có thể tiếp tục mở rộng với các tính năng học tập bổ sung.