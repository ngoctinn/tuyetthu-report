## Tuần 7: Authentication & Multi-Agent System

**Ngày:** 20/04/2026 - 26/04/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

### Mục tiêu Tuần 7:

* **Xây dựng Login/Signup UI:** Tạo login form, signup form, password reset form
* **Cấu hình Cognito OAuth:** Setup OAuth flow, redirect URIs, token management
* **Quản lý Phiên:** Session storage, token refresh logic, session persistence
* **Áp dụng Clean Architecture Cơ bản:** Domain layer, Application layer cơ bản
* **Thiết kế Multi-Agent System:** Tutor Agent, Role-play Agent, Analyst Agent (chỉ thiết kế)
* **Phân tích Cơ bản:** Tìm hiểu các chỉ số phân tích, lập kế hoạch kiến trúc phân tích
* **Kiểm thử Auth Flow:** Test login/signup/logout

### Nội dung công việc:

| Thứ | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Trạng thái | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- | --- |
| **Thứ 2** | **Xây dựng Login/Signup UI** (4h) <br> - Tạo login page với form validation <br> - Tạo signup page với password confirmation <br> - Styling với Tailwind CSS | 20/04/2026 | 20/04/2026 | ✅ Hoàn thành | [Amazon Cognito](https://docs.aws.amazon.com/cognito/)<br>[React Forms](https://react.dev/reference/react-dom/components/input) |
| **Thứ 3** | **Cấu hình Cognito OAuth** (3h) <br> - Setup AWS SDK configuration <br> - Cấu hình OAuth flow (Authorization Code) <br> - Cấu hình redirect URIs <br> - Cấu hình token management (access, ID, refresh tokens) | 21/04/2026 | 21/04/2026 | ✅ Hoàn thành | [Cognito OAuth](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html) |
| **Thứ 4** | **Quản lý Phiên & Phân tích Cơ bản** (6h) <br> - Triển khai session storage (localStorage/sessionStorage) <br> - Tạo token refresh logic <br> - Xử lý token expiration <br> - **Tìm hiểu Phân tích Cơ bản (2h):** Các chỉ số phân tích, công cụ phân tích <br> - **Lập kế hoạch Kiến trúc Phân tích (1h):** Xác định chỉ số cần theo dõi, công cụ cần sử dụng | 22/04/2026 | 22/04/2026 | ✅ Hoàn thành | [Token Management](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-authentication-flow.html)<br>[Analytics](https://aws.amazon.com/analytics/) |
| **Thứ 5** | **Áp dụng Clean Architecture Cơ bản** (3h) <br> - Tạo Domain layer: Entities, Use Cases cơ bản <br> - Tạo Application layer: Controllers, DTOs cơ bản <br> - Tách biệt business logic từ presentation layer | 23/04/2026 | 23/04/2026 | ✅ Hoàn thành | [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) |
| **Thứ 6** | **Thiết kế Multi-Agent System** (4h) <br> - Thiết kế Tutor Agent: Teaching logic <br> - Thiết kế Role-play Agent: Practice logic <br> - Thiết kế Analyst Agent: Analysis logic <br> - Thiết kế Agent orchestration cơ bản: Routing, context management | 24/04/2026 | 24/04/2026 | ✅ Hoàn thành | [Multi-Agent Systems](https://en.wikipedia.org/wiki/Multi-agent_system) |
| **Thứ 7** | **Kiểm thử & Bảo mật** (2h) <br> - Kiểm thử auth flow: login/signup/logout <br> - Kiểm thử protected routes <br> - Kiểm thử token refresh | 25/04/2026 | 25/04/2026 | ✅ Hoàn thành | [OWASP Security](https://owasp.org/www-project-web-security-testing-guide/) |
| **Chủ nhật** | **Tổng kết & Chuẩn bị Tuần 8** (2h) <br> - Review checklist Tuần 7 <br> - Ghi chép issues & lessons learned <br> - Chuẩn bị resources cho Tuần 8 <br> - Cập nhật documentation | 26/04/2026 | 26/04/2026 | ✅ Hoàn thành | [AWS Documentation](https://docs.aws.amazon.com/) |

### 🎓 AWS Services được học:

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **Cognito** | Authentication | ✅ User Pool configured |
| **Lambda** | Agent logic | ✅ Functions ready |
| **DynamoDB** | Context storage | ✅ Tables created |
| **API Gateway** | API endpoints | ✅ Endpoints configured |
| **Bedrock** | AI models | ✅ Models available |

### Kết quả:

* **Authentication Flow Hoàn chỉnh:**
  * ✅ Login page được xây dựng với form validation
  * ✅ Signup page được tạo với password confirmation
  * ✅ Cognito OAuth được cấu hình đúng

* **Session Management:**
  * ✅ Session storage được triển khai
  * ✅ Token refresh logic hoạt động
  * ✅ Token expiration được xử lý

* **Protected Routes:**
  * ✅ Người dùng chưa đăng nhập không thể truy cập protected screens
  * ✅ Redirect sau login đưa đúng về app area
  * ✅ Logout flow hoạt động chính xác

* **Clean Architecture Cơ bản:**
  * ✅ Domain layer được tạo (Entities, Use Cases cơ bản)
  * ✅ Application layer được tạo (Controllers, DTOs cơ bản)
  * ✅ Separation of concerns được đạt được

* **Multi-Agent System Design:**
  * ✅ Tutor Agent được thiết kế (Teaching logic)
  * ✅ Role-play Agent được thiết kế (Practice logic)
  * ✅ Analyst Agent được thiết kế (Analysis logic)
  * ✅ Agent orchestration cơ bản được thiết kế

* **Analytics Foundation:**
  * ✅ Các chỉ số phân tích cơ bản được hiểu rõ
  * ✅ Kiến trúc phân tích cho Lexi được lập kế hoạch
  * ✅ Các công cụ cần sử dụng được xác định

### Bài học:

* **Bài học 1: Cognito OAuth Flow** - OAuth 2.0 Authorization Code flow là cách an toàn nhất để xác thực người dùng. Hiểu rõ flow này giúp tránh các lỗi bảo mật phổ biến.

* **Bài học 2: Token Management** - Quản lý token đúng cách (access token, ID token, refresh token) là crucial. Access token nên có thời gian sống ngắn.

* **Bài học 3: Clean Architecture Cơ bản** - Tách biệt Domain và Application layers làm cho code dễ test và maintain. Mỗi layer có trách nhiệm rõ ràng.

* **Bài học 4: Multi-Agent System Design** - Thiết kế hệ thống đa tác nhân yêu cầu suy nghĩ về orchestration và context management giữa các agents.

* **Bài học 5: Analytics Planning** - Lập kế hoạch phân tích từ sớm giúp theo dõi hiệu suất ứng dụng và hành vi người dùng.

### Kế hoạch Tuần 8:

* **Triển khai Learning Flow:** Xây dựng Dashboard, Vocabulary, Flashcard screens
* **WebSocket Integration:** Tích hợp real-time chat qua WebSocket
* **Unit Testing:** Viết unit tests cho Lambda functions
* **Production Deployment:** Triển khai lên AWS Amplify
* **Monitoring & Optimization:** Setup CloudWatch, tối ưu hóa chi phí

---

## 📊 Thống kê Tuần 7:

| Tiêu chí | Giá trị |
|----------|--------|
| **Tổng thời gian** | 32 giờ |
| **Số ngày làm việc** | 7 ngày |
| **Số AWS services** | 5 services |
| **Số hoạt động** | 15+ hoạt động |
| **Khả thi** | ✅ 80% |

---

**Cập nhật:** 29/04/2026  
**Trạng thái:** ✅ Hoàn thành
