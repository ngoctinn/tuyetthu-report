## Tuần 3: Bảo mật & Xác thực

**Ngày:** 23/03/2026 - 29/03/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

### Mục tiêu Tuần 3:

* **Triển khai Serverless:** Cập nhật Lambda runtime, triển khai FSx file system
* **Bảo mật cơ sở:** Kích hoạt Security Hub, cấu hình AWS Config
* **Mã hóa dữ liệu:** Tạo KMS customer-managed keys, cấu hình key rotation
* **Xác thực người dùng:** Cấu hình Cognito User Pool, enable MFA
* **Tự động hóa:** Viết Lambda functions cho tag scanning, EC2 on/off automation
* **Kiểm toán bảo mật:** Đạt 85% security score, xác định các điểm cần cải thiện
* **Phác thảo Proposal:** Tiếp tục phác thảo proposal cho dự án Lexi

### Nội dung công việc:

| Thứ | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Trạng thái | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- | --- |
| **Thứ 2** | **Triển khai FSx & Cập nhật Lambda** (6h) <br> - Triển khai Amazon FSx: Create file system, configure throughput <br> - Sửa lỗi Lambda runtime: Update nodejs12.x → nodejs20.x <br> - Kiểm thử Lambda functions: Verify runtime update <br> - Nhập VM làm AMI: Import Ubuntu 22.04 LTS, create custom AMI <br> - Verify AMI: Test AMI launch | 23/03/2026 | 23/03/2026 | ✅ Hoàn thành | [Amazon FSx](https://docs.aws.amazon.com/fsx/)<br>[Lambda Runtime](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html) |
| **Thứ 3** | **Kích hoạt Security Hub & AWS Config** (4h) <br> - Kích hoạt AWS Security Hub: Enable Security Hub, select standards <br> - Cấu hình Security Hub checks: Enable AWS Foundational Security Best Practices <br> - Review findings: Analyze security findings <br> - Tạo remediation plan: Plan fixes for findings | 24/03/2026 | 24/03/2026 | ✅ Hoàn thành | [AWS Security Hub](https://docs.aws.amazon.com/securityhub/)<br>[AWS Config](https://docs.aws.amazon.com/config/) |
| **Thứ 4** | **Cấu hình KMS Encryption** (5h) <br> - Tạo KMS customer-managed keys: Create key, set key policy <br> - Cấu hình KMS key rotation: Enable automatic key rotation <br> - Encrypt S3 bucket: Enable default encryption with KMS <br> - Encrypt RDS: Enable encryption at rest | 25/03/2026 | 25/03/2026 | ✅ Hoàn thành | [AWS KMS](https://docs.aws.amazon.com/kms/)<br>[KMS Key Rotation](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html) |
| **Thứ 5** | **Viết Lambda Automation** (5h) <br> - Viết Lambda - Tag scanning: Function to scan tags, identify untagged resources <br> - Viết Lambda - EC2 on/off: Function to turn on/off EC2 based on schedule <br> - Kiểm thử Lambda functions: Verify automation works | 26/03/2026 | 26/03/2026 | ✅ Hoàn thành | [AWS Lambda](https://docs.aws.amazon.com/lambda/)<br>[Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) |
| **Thứ 6** | **Cấu hình Cognito Authentication** (5h) <br> - Cấu hình Cognito User Pool: Create user pool, configure policies <br> - Cấu hình Cognito MFA: Enable MFA, configure MFA settings <br> - Cấu hình password policies: Set password requirements <br> - Tạo test user: Create test user, verify signup/login | 27/03/2026 | 27/03/2026 | ✅ Hoàn thành | [Amazon Cognito](https://docs.aws.amazon.com/cognito/)<br>[Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pools.html) |
| **Thứ 7** | **Kiểm thử & Tài liệu** (2h) <br> - Kiểm thử Security Hub: Verify security score, review findings <br> - Kiểm thử Lambda + Cognito: Test automation and authentication <br> - Tài liệu hóa cấu hình bảo mật | 28/03/2026 | 28/03/2026 | ✅ Hoàn thành | [AWS Documentation](https://docs.aws.amazon.com/) |
| **Chủ nhật** | **Tổng kết & Chuẩn bị Tuần 4** (2h) <br> - Review checklist Tuần 3 <br> - Ghi chép security improvements <br> - Chuẩn bị resources cho Tuần 4 <br> - Cập nhật documentation | 29/03/2026 | 29/03/2026 | ✅ Hoàn thành | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) |

### 🎓 AWS Services được học:

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **Lambda** | Serverless compute | ✅ Functions |
| **Security Hub** | Security monitoring | ✅ 85% score |
| **AWS Config** | Compliance tracking | ✅ Enabled |
| **KMS** | Encryption | ✅ Keys created |
| **Cognito** | Authentication | ✅ User Pool |
| **IAM** | Access control | ✅ Policies |
| **FSx** | File system | ✅ Configured |

### Kết quả:

* **Serverless Foundation:**
  * ✅ Lambda runtime được cập nhật (nodejs12.x → nodejs20.x)
  * ✅ FSx file system được triển khai
  * ✅ Custom AMI được tạo (Ubuntu 22.04 LTS)

* **Security Hardening:**
  * ✅ Security Hub được kích hoạt
  * ✅ AWS Config được cấu hình
  * ✅ Security score đạt 85%
  * ✅ Compliance checks được bật

* **Encryption & Key Management:**
  * ✅ KMS customer-managed keys được tạo
  * ✅ Key rotation được cấu hình
  * ✅ S3 bucket được encrypt với KMS
  * ✅ RDS được encrypt at rest

* **Automation:**
  * ✅ Lambda function - Tag scanning
  * ✅ Lambda function - EC2 on/off automation
  * ✅ Automation được kiểm thử thành công

* **Authentication:**
  * ✅ Cognito User Pool được tạo
  * ✅ MFA được enable
  * ✅ Password policies được cấu hình
  * ✅ Test user được tạo và kiểm thử

### Bài học:

* **Bài học 1: Lambda Runtime Updates** - Luôn cập nhật Lambda runtime để tránh deprecated versions. Sử dụng latest stable version (nodejs20.x, Python 3.12). Giải pháp: Kiểm tra runtime support schedule, cập nhật trước khi deprecated. Kết quả: Lambda functions hoạt động ổn định, tránh lỗi compatibility.

* **Bài học 2: Security Hub & Compliance** - Security Hub phản ánh trung thực tình trạng bảo mật. Đạt 85% security score là tốt, nhưng cần tiếp tục cải thiện. Giải pháp: Áp dụng Least Privilege liên tục, không phải cài đặt mặc định. Kết quả: Hệ thống AWS có bảo mật tốt.

* **Bài học 3: KMS Encryption** - Mã hóa dữ liệu nhạy cảm bằng KMS customer-managed keys. Enable key rotation tự động. Giải pháp: Sử dụng KMS cho S3, RDS, DynamoDB. Kết quả: Dữ liệu được bảo vệ bằng encryption.

* **Bài học 4: Cognito Authentication** - User Pool management, MFA security, password policies. Giải pháp: Cấu hình MFA bắt buộc, password requirements mạnh. Kết quả: Xác thực người dùng an toàn.

* **Bài học 5: IAM Permission Boundaries** - Giới hạn quyền hạn bằng permission boundaries. Áp dụng Least Privilege principle. Giải pháp: Tạo IAM roles với quyền tối thiểu, sử dụng permission boundaries. Kết quả: Giảm rủi ro bảo mật.

### Kế hoạch Tuần 4:

* **Web Security:** Tìm hiểu AWS WAF, CloudFront, Route 53
* **AI/ML:** Khám phá Amazon Bedrock, SageMaker
* **Phác thảo Proposal:** Tiếp tục phác thảo proposal cho dự án Lexi
* **Chuẩn bị kiến thức:** Bảo mật và mạng cho Lexi

---

## 📊 Thống kê Tuần 3:

| Tiêu chí | Giá trị |
|----------|--------|
| **Tổng thời gian** | 32 giờ |
| **Số ngày làm việc** | 7 ngày |
| **Số AWS services** | 7 services |
| **Số hoạt động** | 20+ hoạt động |
| **Khả thi** | ✅ 90% |

---

**Cập nhật:** 29/04/2026  
**Trạng thái:** ✅ Hoàn thành
