# 📅 TUẦN 7: Authentication & Multi-Agent System - Chi tiết theo ngày

**Ngày:** 20/04/2026 - 26/04/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

---

## 📋 Lịch trình chi tiết (7 ngày)

| Ngày | Thứ | Thời gian | Công việc | Kết quả |
|------|-----|----------|----------|--------|
| **1** | **T2** | **6h** | • Xây dựng Login page UI (2h): Create login form, styling<br>• Xây dựng Signup page UI (2h): Create signup form, styling<br>• Xây dựng Password reset UI (2h): Create password reset form | ✅ Login UI ready<br>✅ Signup UI ready<br>✅ Password reset UI |
| **2** | **T3** | **4h** | • Cấu hình Cognito OAuth flow (2h): Setup OAuth, redirect URIs<br>• Cấu hình token management (2h): Access token, ID token, refresh token | ✅ OAuth flow ready<br>✅ Token management |
| **3** | **T4** | **5h** | • Quản lý phiên (2h): Session storage, token refresh logic<br>• Áp dụng Clean Architecture - Domain layer (2h): Entities, use cases, interfaces<br>• Kiểm thử auth flow (1h): Test login/signup/logout | ✅ Session management<br>✅ Domain layer<br>✅ Auth tested |
| **4** | **T5** | **5h** | • Áp dụng Clean Architecture - Application layer (2h): Controllers, DTOs, mappers<br>• Áp dụng Clean Architecture - Infrastructure layer (2h): Repositories, external services<br>• Thiết kế Multi-Agent system (1h): Architecture overview | ✅ Application layer<br>✅ Infrastructure layer<br>✅ Agent architecture |
| **5** | **T6** | **5h** | • Thiết kế Tutor Agent (2h): Teaching logic, prompt engineering<br>• Thiết kế Role-play Agent (2h): Practice logic, feedback generation<br>• Thiết kế Analyst Agent (1h): Performance analysis logic | ✅ Tutor Agent designed<br>✅ Role-play Agent designed<br>✅ Analyst Agent designed |
| **6** | **T7** | **2h** | • Thiết kế Agent orchestration (1h): Routing, context management<br>• Kiểm thử Clean Architecture (1h): Verify separation of concerns | ✅ Orchestration designed<br>✅ Architecture verified |
| **7** | **CN** | **2h** | • Tổng kết tuần 7 (1h): Review checklist, document learnings<br>• Chuẩn bị tuần 8 (1h): Đọc tuần 8 plan, chuẩn bị resources | ✅ Tuần 7 hoàn thành<br>✅ Tuần 8 sẵn sàng |

---

## 🎓 AWS Services học

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **Cognito** | Authentication | ✅ User Pool |
| **Lambda** | Agent logic | ✅ Functions |
| **DynamoDB** | Context storage | ✅ Tables |
| **API Gateway** | API endpoints | ✅ Endpoints |
| **Bedrock** | AI models | ✅ Agents |

---

## 💡 Bài học chính

1. **Clean Architecture**
   - Separation of concerns
   - Testability
   - Maintainability
   - Lexi: Domain → Application → Infrastructure

2. **Multi-Agent System**
   - Tutor Agent (Giáo viên)
   - Role-play Agent (Diễn kịch)
   - Analyst Agent (Phân tích)
   - Orchestration layer

3. **Context Memory**
   - Lưu trữ ngữ cảnh cuộc trò chuyện
   - Personalization
   - Learning history
   - Lexi: DynamoDB context storage

4. **Authentication Security**
   - Cognito User Pool
   - Token management
   - Session security

---

## ✅ Kết quả đạt được

✅ **Authentication Flow**
- Login/Signup working
- Cognito integration
- Token management
- Session persistence

✅ **Clean Architecture**
- Domain layer
- Application layer
- Infrastructure layer
- Testability improved

✅ **Multi-Agent System**
- Tutor Agent (Teaching)
- Role-play Agent (Practice)
- Analyst Agent (Feedback)
- Agent orchestration

✅ **Context Memory**
- Conversation storage
- Context retrieval
- Personalization

---

## 🏗️ Clean Architecture Layers

**Domain Layer:**
- Entities (User, Vocabulary, Flashcard)
- Use Cases (Learn, Practice, Analyze)
- Interfaces (Repositories, Services)

**Application Layer:**
- Controllers (API endpoints)
- DTOs (Data Transfer Objects)
- Mappers (Domain ↔ DTO)

**Infrastructure Layer:**
- Repositories (DynamoDB)
- External Services (Bedrock, Cognito)
- Adapters (AWS SDK)

---

## 🤖 Multi-Agent System Design

**Tutor Agent:**
- Role: Teaching
- Input: User question
- Output: Explanation + Examples
- Model: Bedrock Claude
- Context: Learning history

**Role-play Agent:**
- Role: Practice partner
- Input: User response
- Output: Feedback + Correction
- Model: Bedrock Claude
- Context: Conversation history

**Analyst Agent:**
- Role: Performance analysis
- Input: Session data
- Output: Insights + Recommendations
- Model: Bedrock Claude
- Context: Learning progress

**Agent Orchestration:**
- Route to appropriate agent
- Manage context
- Aggregate responses
- Store interactions

---

## 🔐 Authentication Flow

**Login Flow:**
1. User enters credentials
2. Cognito validates
3. Returns ID token + Access token
4. Store tokens in session
5. Redirect to dashboard

**Signup Flow:**
1. User enters email + password
2. Cognito creates user
3. Send verification email
4. User verifies email
5. User can login

**Token Refresh:**
1. Check token expiration
2. If expired, use refresh token
3. Get new access token
4. Update session

---

## 🔗 Liên hệ với Lexi

Tuần 7 → Multi-Agent System + Clean Architecture
         ↓
Lexi cần:
- Cognito Auth (Login/Signup)
- Lambda Agents (Tutor, Role-play, Analyst)
- DynamoDB Context (Memory)
- API Gateway (Communication)
- Clean Architecture (Design)

**Kết quả:** Lexi multi-agent system hoàn chỉnh

---

## 📊 Thống kê tuần 7

| Tiêu chí | Giá trị |
|----------|--------|
| Tổng thời gian | 32 giờ |
| Số ngày làm việc | 7 ngày |
| Số AWS services | 5 services |
| Số hoạt động | 15+ hoạt động |
| Khả thi | ✅ 80% |

---

**Kế hoạch được cập nhật:** 29/04/2026  
**Trạng thái:** ✅ Sẵn sàng thực hiện
