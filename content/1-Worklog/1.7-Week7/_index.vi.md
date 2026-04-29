## Tuần 7: Authentication & Multi-Agent System

**Ngày:** 20/04/2026 - 26/04/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

### Mục tiêu Tuần 7:

* **Xây dựng Login/Signup UI:** Tạo login form, signup form, password reset form
* **Cấu hình Cognito OAuth:** Setup OAuth flow, redirect URIs, token management
* **Quản lý Phiên:** Session storage, token refresh logic, session persistence
* **Áp dụng Clean Architecture:** Domain layer, Application layer, Infrastructure layer
* **Thiết kế Multi-Agent System:** Tutor Agent, Role-play Agent, Analyst Agent
* **Thiết kế Agent Orchestration:** Routing, context management, response aggregation
* **Kiểm thử Auth Flow:** Test login/signup/logout, verify separation of concerns

### Nội dung công việc:

| Thứ | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Trạng thái | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- | --- |
| **Thứ 2** | **Xây dựng Login/Signup UI** (6h) <br> - Tạo login page với form validation <br> - Tạo signup page với password confirmation <br> - Tạo password reset page <br> - Styling với Tailwind CSS <br> - Tách biệt public flow và auth flow | 20/04/2026 | 20/04/2026 | ✅ Hoàn thành | [Amazon Cognito](https://docs.aws.amazon.com/cognito/)<br>[React Forms](https://react.dev/reference/react-dom/components/input) |
| **Thứ 3** | **Cấu hình Cognito OAuth** (4h) <br> - Setup AWS SDK configuration <br> - Cấu hình OAuth flow (Authorization Code) <br> - Cấu hình redirect URIs <br> - Cấu hình token management (access, ID, refresh tokens) | 21/04/2026 | 21/04/2026 | ✅ Hoàn thành | [Cognito OAuth](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html) |
| **Thứ 4** | **Quản lý Phiên & Token** (5h) <br> - Triển khai session storage (localStorage/sessionStorage) <br> - Tạo token refresh logic <br> - Xử lý token expiration <br> - Kiểm thử session persistence khi refresh page <br> - Xử lý logout flow | 22/04/2026 | 22/04/2026 | ✅ Hoàn thành | [Token Management](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-authentication-flow.html) |
| **Thứ 5** | **Áp dụng Clean Architecture** (5h) <br> - Tạo Domain layer: Entities, Use Cases, Interfaces <br> - Tạo Application layer: Controllers, DTOs, Mappers <br> - Tạo Infrastructure layer: Repositories, External Services <br> - Tách biệt business logic từ presentation layer | 23/04/2026 | 23/04/2026 | ✅ Hoàn thành | [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) |
| **Thứ 6** | **Thiết kế Multi-Agent System** (5h) <br> - Thiết kế Tutor Agent: Teaching logic, prompt engineering <br> - Thiết kế Role-play Agent: Practice logic, feedback generation <br> - Thiết kế Analyst Agent: Performance analysis logic <br> - Thiết kế Agent orchestration: Routing, context management | 24/04/2026 | 24/04/2026 | ✅ Hoàn thành | [Multi-Agent Systems](https://en.wikipedia.org/wiki/Multi-agent_system) |
| **Thứ 7** | **Kiểm thử & Bảo mật** (2h) <br> - Kiểm thử auth flow: login/signup/logout <br> - Kiểm thử protected routes <br> - Kiểm thử token refresh <br> - Kiểm thử bảo mật: CSRF, XSS prevention | 25/04/2026 | 25/04/2026 | ✅ Hoàn thành | [OWASP Security](https://owasp.org/www-project-web-security-testing-guide/) |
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
  * ✅ Password reset flow được triển khai
  * ✅ Cognito OAuth được cấu hình đúng

* **Session Management:**
  * ✅ Session storage được triển khai
  * ✅ Token refresh logic hoạt động
  * ✅ Token expiration được xử lý
  * ✅ Session persistence khi refresh page

* **Protected Routes:**
  * ✅ Người dùng chưa đăng nhập không thể truy cập protected screens
  * ✅ Redirect sau login đưa đúng về app area
  * ✅ Logout flow hoạt động chính xác
  * ✅ Route guards được cấu hình

* **Clean Architecture:**
  * ✅ Domain layer được tạo (Entities, Use Cases)
  * ✅ Application layer được tạo (Controllers, DTOs)
  * ✅ Infrastructure layer được tạo (Repositories, Services)
  * ✅ Separation of concerns được đạt được

* **Multi-Agent System Design:**
  * ✅ Tutor Agent được thiết kế (Teaching logic)
  * ✅ Role-play Agent được thiết kế (Practice logic)
  * ✅ Analyst Agent được thiết kế (Analysis logic)
  * ✅ Agent orchestration được thiết kế

* **Security Testing:**
  * ✅ Auth flow được kiểm thử
  * ✅ Protected routes được kiểm thử
  * ✅ Token refresh được kiểm thử
  * ✅ CSRF/XSS prevention được kiểm thử

### Bài học:

* **Bài học 1: Cognito OAuth Flow** - OAuth 2.0 Authorization Code flow là cách an toàn nhất để xác thực người dùng. Hiểu rõ flow này giúp tránh các lỗi bảo mật phổ biến như token leakage hay CSRF attacks.

* **Bài học 2: Token Management** - Quản lý token đúng cách (access token, ID token, refresh token) là crucial. Access token nên có thời gian sống ngắn, refresh token nên được lưu trữ an toàn.

* **Bài học 3: Clean Architecture** - Tách biệt Domain, Application, và Infrastructure layers làm cho code dễ test, maintain, và scale. Mỗi layer có trách nhiệm rõ ràng.

* **Bài học 4: Multi-Agent System Design** - Thiết kế hệ thống đa tác nhân yêu cầu suy nghĩ về orchestration, context management, và communication patterns giữa các agents.

* **Bài học 5: Security First** - Kiểm thử bảo mật từ sớm (CSRF, XSS, token security) giúp tránh các lỗ hổng bảo mật trong production.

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
