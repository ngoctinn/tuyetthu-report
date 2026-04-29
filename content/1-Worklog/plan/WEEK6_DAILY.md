# 📅 TUẦN 6: Frontend Foundation & AI Integration - Chi tiết theo ngày

**Ngày:** 13/04/2026 - 19/04/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

---

## 📋 Lịch trình chi tiết (7 ngày)

| Ngày | Thứ | Thời gian | Công việc | Kết quả |
|------|-----|----------|----------|--------|
| **1** | **T2** | **6h** | • Khởi tạo Next.js project (2h): Create Next.js app, install dependencies<br>• Cấu hình TypeScript (1h): Setup TypeScript, tsconfig.json<br>• Thiết lập route groups (2h): Create (public), (auth), (app) directories<br>• Cấu hình environment (1h): Setup .env.local, API URL | ✅ Next.js project ready<br>✅ TypeScript configured<br>✅ Route groups ready |
| **2** | **T3** | **4h** | • Cấu hình environment variables (1h): API URL, Cognito config<br>• Tích hợp Transcribe (2h): Setup AWS SDK, create Transcribe component<br>• Kiểm thử Transcribe (1h): Test speech-to-text | ✅ Env configured<br>✅ Transcribe integrated<br>✅ Tested |
| **3** | **T4** | **5h** | • Tích hợp Polly (2h): Setup AWS SDK, create Polly component<br>• Kiểm thử Polly (1h): Test text-to-speech<br>• Xây dựng UI shell (2h): Create Layout, Navigation components | ✅ Polly integrated<br>✅ Tested<br>✅ UI shell ready |
| **4** | **T5** | **5h** | • Tạo Dashboard layout (2h): Create dashboard page, components<br>• Bắt đầu state management (1h): Setup Zustand/Redux<br>• Tạo Vocabulary state (1h): State for vocabulary management<br>• Tạo Flashcard state (1h): State for flashcard management | ✅ Dashboard layout ready<br>✅ State setup<br>✅ Vocabulary state<br>✅ Flashcard state |
| **5** | **T6** | **5h** | • Tạo Dashboard components (2h): Statistics, progress, learning cards<br>• Tạo Vocabulary components (2h): Vocabulary list, add/edit/delete<br>• Tạo Flashcard components (1h): Flashcard display, review | ✅ Dashboard components<br>✅ Vocabulary components<br>✅ Flashcard components |
| **6** | **T7** | **2h** | • Kiểm thử Transcribe + Polly (1h): Test integration<br>• Kiểm thử state management (1h): Test state updates | ✅ Transcribe + Polly tested<br>✅ State management tested |
| **7** | **CN** | **2h** | • Tổng kết tuần 6 (1h): Review checklist, document learnings<br>• Chuẩn bị tuần 7 (1h): Đọc tuần 7 plan, chuẩn bị resources | ✅ Tuần 6 hoàn thành<br>✅ Tuần 7 sẵn sàng |

---

## 🎓 AWS Services học

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **Bedrock** | LLM models | ✅ Model catalog |
| **Transcribe** | Speech-to-text | ✅ Integrated |
| **Polly** | Text-to-speech | ✅ Integrated |
| **Cognito** | Authentication | ✅ Configured |
| **Lambda** | Backend logic | ✅ Connected |

---

## 💡 Bài học chính

1. **Next.js App Router**
   - Route groups organization
   - Nested layouts
   - Dynamic routes
   - Lexi: (public), (auth), (app)

2. **Amazon Transcribe**
   - Speech-to-text
   - Multi-language support
   - Real-time & batch
   - Lexi: Voice input

3. **Amazon Polly**
   - Text-to-speech
   - Natural voices
   - Multiple languages
   - Lexi: Voice output

4. **Frontend-Backend Integration**
   - Environment variables
   - API connectivity
   - Authentication flow

5. **State Management**
   - Zustand or Redux
   - Global state
   - Persistence

---

## ✅ Kết quả đạt được

✅ **Frontend Foundation**
- Next.js project created
- Route groups configured
- TypeScript setup
- Component structure

✅ **AI Capabilities**
- Transcribe integrated
- Polly integrated
- Voice input working
- Voice output working

✅ **Frontend-Backend Integration**
- Environment variables configured
- API connectivity tested
- Authentication flow

✅ **UI Framework**
- Dashboard shell
- Navigation components
- Layout structure

✅ **State Management**
- Vocabulary state
- Flashcard state
- Global state setup

---

## 🎨 Frontend Architecture

**Route Groups:**
```
app/
├── (public)/
│   ├── page.tsx (Landing)
│   └── layout.tsx
├── (auth)/
│   ├── login/page.tsx
│   ├── signup/page.tsx
│   └── layout.tsx
└── (app)/
    ├── dashboard/page.tsx
    ├── vocabulary/page.tsx
    ├── flashcard/page.tsx
    └── layout.tsx
```

**State Management:**
- Vocabulary store (Zustand)
- Flashcard store (Zustand)
- User store (Zustand)
- Global state (Context)

---

## 🎤 AI Services Details

**Amazon Transcribe:**
- Language: English, Vietnamese
- Format: MP3, WAV, FLAC
- Real-time: Supported
- Accuracy: ~95%

**Amazon Polly:**
- Voices: 50+ available
- Languages: 30+ supported
- Format: MP3, OGG, PCM
- Speed: Adjustable

---

## 🔗 Liên hệ với Lexi

Tuần 6 → Frontend + AI Services
         ↓
Lexi cần:
- Next.js (Frontend framework)
- Bedrock (AI agents)
- Transcribe (Speech-to-text)
- Polly (Text-to-speech)
- Cognito (Authentication)

**Kết quả:** Lexi frontend với AI capabilities

---

## 📊 Thống kê tuần 6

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
