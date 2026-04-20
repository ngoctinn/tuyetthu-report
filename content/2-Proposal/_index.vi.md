---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

Tại phần này, bạn cần tóm tắt dự án thực tế mà bạn **dự tính** sẽ phát triển trong thời gian thực tập.

# Nền tảng Lexi
## Ứng dụng luyện nói tiếng Anh với AI và flashcard

### 1. Tóm tắt điều hành
Lexi là dự án thực tế được phát triển trong kỳ thực tập. Đây là một ứng dụng web hỗ trợ người học luyện nói tiếng Anh với sự trợ giúp của AI, đồng thời quản lý quá trình học thông qua flashcard và hồ sơ người dùng. Hệ thống được chia thành hai phần chính: `lexi-be` là backend serverless trên AWS và `lexi-fe` là frontend Next.js. Backend xử lý xác thực, dữ liệu hồ sơ và các API ứng dụng bằng các dịch vụ AWS, còn frontend cung cấp giao diện thân thiện cho người học.

### 2. Tuyên bố vấn đề
*Vấn đề hiện tại*  
Nhiều người học tiếng Anh gặp khó khăn trong việc luyện nói đều đặn vì thiếu một môi trường đơn giản để thực hành có hướng dẫn, theo dõi tiến độ và ôn lại từ vựng nhanh chóng. Các công cụ hiện có thường rời rạc, phức tạp hoặc không phù hợp với nhu cầu sử dụng hằng ngày của người mới học.

*Giải pháp*  
Lexi cung cấp trải nghiệm học tập tập trung, kết hợp luyện nói với hỗ trợ AI, flashcard và giao diện quản lý dễ sử dụng. Backend được xây dựng bằng AWS SAM và Python, sử dụng Amazon API Gateway, AWS Lambda, Amazon Cognito và DynamoDB cho xác thực và quản lý hồ sơ. Frontend được xây dựng bằng Next.js và React, giúp người dùng truy cập các tính năng học tập thông qua giao diện đơn giản và rõ ràng. Cách tách lớp này giúp hệ thống dễ mở rộng và bảo trì.

*Lợi ích và giá trị mang lại*  
Lexi giúp người học luyện nói đều đặn hơn, ôn từ vựng nhanh hơn và quản lý việc học trong cùng một nơi. Với kỳ thực tập, dự án cũng thể hiện việc áp dụng thực tế kiến trúc serverless trên AWS, phát triển frontend hiện đại và tổ chức hệ thống rõ ràng giữa backend và frontend. Đây là một sản phẩm portfolio phù hợp vì được xây dựng từ đầu và có thể mở rộng thêm các tính năng học tập trong tương lai.

### 3. Kiến trúc giải pháp
Nền tảng sử dụng backend AWS serverless cho logic xử lý chính và Next.js cho giao diện người dùng. Backend cung cấp các API liên quan đến hồ sơ và tính năng ứng dụng thông qua API Gateway và Lambda, lưu dữ liệu trong DynamoDB, và bảo vệ quyền truy cập bằng Amazon Cognito. Frontend gọi các API này để hiển thị trải nghiệm người dùng trên trình duyệt. Kiến trúc được mô tả như sau:

![Kiến trúc backend Lexi](/images/2-Proposal/lexi_backend_architecture.png)

![Kiến trúc nền tảng Lexi](/images/2-Proposal/lexi_platform_architecture.png)

*Dịch vụ AWS sử dụng*  
- **Amazon API Gateway**: Expose các endpoint backend cho frontend.  
- **AWS Lambda**: Chạy logic backend cho hồ sơ và các tính năng liên quan.  
- **Amazon Cognito**: Xử lý xác thực và danh tính người dùng.  
- **Amazon DynamoDB**: Lưu trữ dữ liệu ứng dụng phía backend.  
- **AWS SAM**: Quản lý hạ tầng backend dưới dạng code.  

*Thiết kế thành phần*  
- **Frontend**: `lexi-fe` cung cấp giao diện web bằng Next.js và React.  
- **Backend API**: `lexi-be` phục vụ các API của hồ sơ và ứng dụng.  
- **Xác thực**: Amazon Cognito quản lý đăng nhập và quyền truy cập an toàn.  
- **Lưu trữ dữ liệu**: DynamoDB lưu dữ liệu liên quan đến người dùng và ứng dụng.  
- **Mô hình triển khai**: Backend được tổ chức thành các tài nguyên AWS serverless, frontend là một ứng dụng web tách riêng.

### 4. Triển khai kỹ thuật
*Các giai đoạn triển khai*  
Dự án được phát triển theo từng bước nhỏ, thực tế để backend và frontend đi cùng nhau:
1. Xác định phạm vi và kiến trúc dự án: làm rõ các tính năng học tập cốt lõi và cách tách giữa `lexi-be` và `lexi-fe`.  
2. Xây dựng nền tảng backend: tạo dự án SAM, cấu hình xác thực, cơ sở dữ liệu và API hồ sơ.  
3. Xây dựng nền tảng frontend: tạo cấu trúc ứng dụng Next.js, các trang và component dùng lại.  
4. Tích hợp và kiểm thử: kết nối frontend với backend, xác minh xác thực và test các luồng chính.  

*Yêu cầu kỹ thuật*  
- Backend: AWS SAM, Python, API Gateway, Lambda, Cognito và DynamoDB.  
- Frontend: Next.js, React, TypeScript và tích hợp AWS Amplify khi cần.  
- Cấu trúc code: phân tách rõ giữa application, domain, infrastructure và interface ở backend.  
- Trải nghiệm người dùng: giao diện đơn giản, dễ hiểu cho quy trình học tiếng Anh.

### 5. Lộ trình & Mốc triển khai
- Trước thực tập: rà soát ý tưởng và xác định kiến trúc cơ bản.  
- Tuần 1-2: tìm hiểu stack, thiết lập repository và thống nhất nền tảng backend/frontend.  
- Tuần 3-6: triển khai các API backend chính, các trang frontend và luồng dữ liệu.  
- Tuần 7-8: kiểm thử, hoàn thiện và chuẩn bị báo cáo.

### 6. Ước tính ngân sách
Dự án được thiết kế để giữ chi phí hạ tầng ở mức thấp nhờ sử dụng các dịch vụ serverless và số lượng tài nguyên quản lý nhỏ.

*Chi phí hạ tầng*  
- **AWS Lambda**: chi phí thấp vì chỉ chạy cho một số hàm backend.  
- **Amazon API Gateway**: số lượng request nhỏ cho các API của ứng dụng.  
- **Amazon Cognito**: xác thực cho người dùng cuối.  
- **Amazon DynamoDB**: lưu trữ nhẹ cho dữ liệu ứng dụng.  
- **Hosting frontend**: chi phí phụ thuộc nền tảng triển khai Next.js được chọn.  

Tổng chi phí dự kiến thấp vì backend chỉ phục vụ phạm vi dự án nhỏ và không cần máy chủ chạy liên tục.

- **Chi phí phát triển**: chủ yếu là thời gian triển khai và kiểm thử của thực tập sinh.

### 7. Đánh giá rủi ro
*Ma trận rủi ro*  
- Thay đổi phạm vi tính năng: ảnh hưởng trung bình, xác suất trung bình.  
- Lỗi tích hợp giữa frontend và backend: ảnh hưởng cao, xác suất trung bình.  
- Không khớp giữa xác thực và mô hình dữ liệu: ảnh hưởng trung bình, xác suất thấp.  

*Chiến lược giảm thiểu*  
- Giữ phạm vi dự án nhỏ và tập trung vào các tính năng cốt lõi.  
- Kiểm thử sớm hợp đồng API giữa `lexi-be` và `lexi-fe`.  
- Dùng mô hình dữ liệu rõ ràng và luồng xác thực đơn giản.  

*Kế hoạch dự phòng*  
- Nếu một tính năng quá lớn, tạm hoãn và giữ MVP ổn định.  
- Nếu tích hợp lỗi, kiểm thử backend API độc lập trước để cô lập nguyên nhân.

### 8. Kết quả kỳ vọng
*Cải tiến kỹ thuật*:  
Dự án tạo ra một nền tảng học tiếng Anh hoạt động được với backend serverless và frontend hiện đại. Dự án thể hiện việc sử dụng AWS thực tế và cấu trúc full-stack rõ ràng.  

*Giá trị dài hạn*  
Lexi có thể được mở rộng thêm các bài luyện nói, flashcard và luồng học có hỗ trợ AI sau kỳ thực tập.