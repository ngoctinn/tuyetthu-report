## Tuần 5: Infrastructure as Code & Backend Sandbox

**Ngày:** 06/04/2026 - 12/04/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

### Mục tiêu Tuần 5:

* **Phân tích Architecture:** Phân tích lexi-be structure, xác định components
* **Thiết kế SAM Template:** Thiết kế Lambda functions, DynamoDB tables, API Gateway
* **Triển khai Backend:** Triển khai SAM template, tạo DynamoDB tables
* **Cấu hình DynamoDB:** Tạo indexes, cấu hình TTL
* **Đồng bộ Frontend:** Cập nhật environment variables, API URL
* **Ước tính Chi phí:** Ước tính chi phí production, cấu hình budget alerts
* **Kiểm thử:** End-to-end testing, performance testing

### Nội dung công việc:

| Thứ | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Trạng thái | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- | --- |
| **Thứ 2** | **Phân tích Architecture & Thiết kế SAM** (6h) <br> - Phân tích lexi-be: Review code structure, identify components <br> - Thiết kế SAM template: Plan Lambda functions, DynamoDB tables, API Gateway <br> - Viết SAM template: Create template.yaml with resources | 06/04/2026 | 06/04/2026 | ✅ Hoàn thành | [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/)<br>[SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-command-reference.html) |
| **Thứ 3** | **Triển khai SAM & Tạo DynamoDB** (4h) <br> - Triển khai SAM template: Deploy using SAM CLI <br> - Tạo DynamoDB tables: Vocabulary, Flashcard, Conversation tables <br> - Verify deployment: Check resources created | 07/04/2026 | 07/04/2026 | ✅ Hoàn thành | [AWS SAM Deploy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-deploying.html)<br>[DynamoDB](https://docs.aws.amazon.com/dynamodb/) |
| **Thứ 4** | **Cấu hình DynamoDB & Đồng bộ Frontend** (5h) <br> - Cấu hình DynamoDB indexes: Global Secondary Indexes, Local Secondary Indexes <br> - Cấu hình DynamoDB TTL: Set TTL for temporary data <br> - Đồng bộ frontend environment: Update API URL, Cognito config <br> - Kiểm thử API connectivity: Test API endpoints | 08/04/2026 | 08/04/2026 | ✅ Hoàn thành | [DynamoDB Indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html)<br>[DynamoDB TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) |
| **Thứ 5** | **Ước tính Chi phí & Cấu hình Budget** (5h) <br> - Ước tính chi phí: Use AWS Pricing Calculator <br> - Phân tích chi phí từng service: Lambda, DynamoDB, Bedrock, Transcribe, Polly <br> - Cấu hình AWS Budgets alerts: Set budget threshold, alerts | 09/04/2026 | 09/04/2026 | ✅ Hoàn thành | [AWS Pricing Calculator](https://calculator.aws/)<br>[AWS Budgets](https://docs.aws.amazon.com/awsbudgets/) |
| **Thứ 6** | **Kiểm thử Sandbox** (5h) <br> - Kiểm thử end-to-end: Test all API endpoints <br> - Performance testing: Measure response times, throughput <br> - Optimization: Identify bottlenecks, optimize | 10/04/2026 | 10/04/2026 | ✅ Hoàn thành | [API Testing](https://docs.aws.amazon.com/apigateway/)<br>[Performance Testing](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) |
| **Thứ 7** | **Kiểm thử & Tài liệu** (2h) <br> - Final verification: Verify all components working <br> - Document sandbox setup: Create setup guide <br> - Tài liệu hóa cấu hình | 11/04/2026 | 11/04/2026 | ✅ Hoàn thành | [AWS Documentation](https://docs.aws.amazon.com/) |
| **Chủ nhật** | **Tổng kết & Chuẩn bị Tuần 6** (2h) <br> - Review checklist Tuần 5 <br> - Ghi chép learnings <br> - Chuẩn bị resources cho Tuần 6 <br> - Cập nhật documentation | 12/04/2026 | 12/04/2026 | ✅ Hoàn thành | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) |

### 🎓 AWS Services được học:

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **AWS SAM** | Infrastructure as Code | ✅ Template |
| **Lambda** | Serverless compute | ✅ Functions |
| **Cognito** | Authentication | ✅ User Pool |
| **DynamoDB** | NoSQL database | ✅ Tables |
| **S3** | Object storage | ✅ Buckets |
| **API Gateway** | API management | ✅ Endpoints |
| **AWS Budgets** | Cost alerts | ✅ Configured |

### Kết quả:

* **Backend Sandbox:**
  * ✅ SAM template được tạo
  * ✅ Lambda functions được triển khai
  * ✅ DynamoDB tables được tạo (Vocabulary, Flashcard, Conversation)
  * ✅ API Gateway endpoints được cấu hình

* **Frontend-Backend Integration:**
  * ✅ Environment variables được cấu hình
  * ✅ API connectivity được kiểm thử
  * ✅ Authentication flow hoạt động
  * ✅ Frontend outputs được chốt

* **Cost Management:**
  * ✅ Chi phí được ước tính: ~$462/tháng (production)
  * ✅ Sandbox: ~$50/tháng
  * ✅ Budget alerts được cấu hình
  * ✅ Cost breakdown được phân tích

* **Infrastructure as Code:**
  * ✅ SAM template được version control
  * ✅ Reproducible deployment
  * ✅ Easy to scale
  * ✅ Tự động hóa triển khai

### Bài học:

* **Bài học 1: AWS SAM** - Serverless Application Model tự động hóa triển khai. Version control, reproducible deployment. Giải pháp: Sử dụng SAM template.yaml cho Lexi. Kết quả: Infrastructure as Code, dễ quản lý.

* **Bài học 2: Cost Estimation** - Ước tính chi phí trước khi triển khai. Cảnh báo ngân sách sớm. Phân tích chi phí từng service. Giải pháp: Sử dụng AWS Pricing Calculator, cấu hình budget alerts. Kết quả: Chi phí được kiểm soát.

* **Bài học 3: Sandbox vs Production** - Sandbox: Phát triển & kiểm thử (~$50/tháng). Production: Thực tế (~$462/tháng). Khác biệt chi phí lớn. Giải pháp: Tối ưu hóa trước khi production. Kết quả: Chi phí tối ưu.

* **Bài học 4: DynamoDB Design** - Partition keys, sort keys, Global Secondary Indexes, TTL. Thiết kế tốt giúp performance tốt. Giải pháp: Thiết kế DynamoDB schema cẩn thận. Kết quả: Performance tốt, chi phí thấp.

* **Bài học 5: Frontend-Backend Contract** - Chốt output backend sớm. Frontend phụ thuộc trực tiếp vào outputs. Giải pháp: Định nghĩa API contract rõ ràng. Kết quả: Phát triển song song hiệu quả.
  * ✅ Authentication flow hoạt động
  * ✅ Frontend outputs được chốt

* **Cost Management:**
  * ✅ Chi phí được ước tính: ~$462/tháng (production)
  * ✅ Sandbox: ~$50/tháng
  * ✅ Budget alerts được cấu hình
  * ✅ Cost breakdown được phân tích

* **Infrastructure as Code:**
  * ✅ SAM template được version control
  * ✅ Reproducible deployment
  * ✅ Easy to scale
  * ✅ Tự động hóa triển khai

### Bài học:

* **Bài học 1: AWS SAM** - Serverless Application Model tự động hóa triển khai. Version control, reproducible deployment. Giải pháp: Sử dụng SAM template.yaml cho Lexi. Kết quả: Infrastructure as Code, dễ quản lý.

* **Bài học 2: Cost Estimation** - Ước tính chi phí trước khi triển khai. Cảnh báo ngân sách sớm. Phân tích chi phí từng service. Giải pháp: Sử dụng AWS Pricing Calculator, cấu hình budget alerts. Kết quả: Chi phí được kiểm soát.

* **Bài học 3: Sandbox vs Production** - Sandbox: Phát triển & kiểm thử (~$50/tháng). Production: Thực tế (~$462/tháng). Khác biệt chi phí lớn. Giải pháp: Tối ưu hóa trước khi production. Kết quả: Chi phí tối ưu.

* **Bài học 4: DynamoDB Design** - Partition keys, sort keys, Global Secondary Indexes, TTL. Thiết kế tốt giúp performance tốt. Giải pháp: Thiết kế DynamoDB schema cẩn thận. Kết quả: Performance tốt, chi phí thấp.

* **Bài học 5: Frontend-Backend Contract** - Chốt output backend sớm. Frontend phụ thuộc trực tiếp vào outputs. Giải pháp: Định nghĩa API contract rõ ràng. Kết quả: Phát triển song song hiệu quả.

### Kế hoạch Tuần 6:

* **Frontend Initialization:** Khởi tạo frontend Lexi bằng Next.js App Router
* **Route Structure:** Tách rõ các tuyến đường công khai, xác thực, protected
* **Backend Integration:** Kết nối frontend với backend outputs
* **Authentication Flow:** Kiểm tra luồng truy cập ban đầu
* **UI Components:** Xây dựng UI components cơ bản
* **Testing:** Kiểm thử frontend-backend integration

---

## 📊 Thống kê Tuần 5:

| Tiêu chí | Giá trị |
|----------|--------|
| **Tổng thời gian** | 32 giờ |
| **Số ngày làm việc** | 7 ngày |
| **Số AWS services** | 7 services |
| **Số hoạt động** | 15+ hoạt động |
| **Khả thi** | ✅ 85% |

---

**Cập nhật:** 29/04/2026  
**Trạng thái:** ✅ Hoàn thành
