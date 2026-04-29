# Hướng Dẫn Trình Bày Tuần Làm Việc - Presentation Guide

## Tổng Quan / Overview

Tài liệu này cung cấp hướng dẫn chuẩn để trình bày nội dung cho tất cả các tuần làm việc (Week 1-12) trong báo cáo thực tập. Mỗi tuần nên tuân theo cấu trúc này để đảm bảo tính nhất quán và dễ đọc.

This document provides a standard presentation guide for all weeks (Week 1-12) in the internship report. Each week should follow this structure to ensure consistency and readability.

---

## Cấu Trúc Chuẩn / Standard Structure

### 1. **Tiêu Đề Tuần / Week Title**
```markdown
### Tuần [X]: [Tên Chủ Đề Chính]
```
**Ví dụ / Example:**
- Tuần 1: Khởi động, Chuẩn bị cá nhân & Thiết lập nhóm
- Tuần 2: Nâng cao Networking & Triển khai Database
- Tuần 3: Phát triển Backend & Tích hợp API

**Yêu cầu / Requirements:**
- Ngắn gọn, rõ ràng (3-5 từ chính)
- Phản ánh nội dung chính của tuần
- Sử dụng tiếng Việt và tiếng Anh

---

### 2. **Mục Tiêu Tuần / Weekly Objectives**
```markdown
### Mục tiêu Tuần [X]:

* Mục tiêu 1: [Mô tả chi tiết]
* Mục tiêu 2: [Mô tả chi tiết]
* Mục tiêu 3: [Mô tả chi tiết]
```

**Yêu cầu / Requirements:**
- 3-5 mục tiêu chính
- Mỗi mục tiêu phải rõ ràng, đo lường được
- Sử dụng bullet points (*)
- Có thể bao gồm các mục tiêu con với dấu gạch ngang (-)

**Ví dụ / Example:**
```markdown
### Mục tiêu Tuần 2:

* Nâng cao kỹ năng Networking: VPC Peering, Transit Gateway
* Triển khai Database: RDS, DynamoDB, cấu hình sao lưu
* Tham gia sự kiện AWS re:Invent 2025 Recap
* Bắt đầu phác thảo proposal cho dự án Lexi
* Tìm hiểu IAM roles và policies cho dự án
```

---

### 3. **Nội Dung Công Việc / Work Content**
```markdown
### Nội dung công việc:

| Thứ | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Trạng thái | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- | --- |
| Thứ 2 | **[Tiêu đề công việc]** <br> - Chi tiết 1 <br> - Chi tiết 2 | DD/MM/YYYY | DD/MM/YYYY | ✅ Hoàn thành | [Link 1](url)<br> [Link 2](url) |
```

**Yêu cầu / Requirements:**

#### Cột "Thứ" (Day):
- Thứ 2, Thứ 3, Thứ 4, Thứ 5, Thứ 6, Thứ 7, Chủ nhật
- Hoặc: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday

#### Cột "Công việc" (Work):
- **Tiêu đề in đậm** cho công việc chính
- Sử dụng `<br>` để ngắt dòng
- Sử dụng `-` cho các chi tiết con
- Có thể sử dụng `&emsp;` để thụt lề

#### Cột "Ngày Bắt Đầu" & "Ngày Hoàn Thành" (Dates):
- Format: DD/MM/YYYY
- Ví dụ: 09/03/2026

#### Cột "Trạng thái" (Status):
- ✅ Hoàn thành (Completed)
- 🔄 Đang tiến hành (In Progress)
- ⏳ Chưa bắt đầu (Not Started)
- ⚠️ Gặp vấn đề (Issues)

#### Cột "Tài Liệu Tham Khảo" (References):
- Sử dụng markdown links: `[Tên](url)`
- Ngăn cách bằng `<br>`
- Có thể để trống nếu không có tài liệu

**Ví dụ / Example:**
```markdown
| Thứ 2 | **Chuẩn bị cá nhân** <br> - Cập nhật tên và ảnh đại diện WhatsApp <br> - Tạo hồ sơ LinkedIn <br> - Kết nối LinkedIn với tất cả Admin | 09/03/2026 | 09/03/2026 | ✅ Hoàn thành | - |
| Thứ 3 | **Thiết lập liên lạc nhóm** <br> - Tạo nhóm Zalo <br> - Tham gia GitHub repositories | 10/03/2026 | 10/03/2026 | ✅ Hoàn thành | [AWS Free Tier](url)<br> [GitHub Docs](url) |
```

---

### 4. **Kết Quả / Results**
```markdown
### Kết quả:

* **Danh mục 1:**
  * ✅ Kết quả 1
  * ✅ Kết quả 2
  * ✅ Kết quả 3

* **Danh mục 2:**
  * ✅ Kết quả 4
  * ✅ Kết quả 5
```

**Yêu cầu / Requirements:**
- Nhóm kết quả theo danh mục (category)
- Sử dụng ✅ cho kết quả hoàn thành
- Sử dụng 🔄 cho kết quả đang tiến hành
- Sử dụng ⚠️ cho kết quả gặp vấn đề
- Mỗi kết quả phải cụ thể, đo lường được
- Có thể bao gồm số liệu, thống kê

**Ví dụ / Example:**
```markdown
### Kết quả:

* **Chuẩn bị cá nhân:**
  * ✅ Hồ sơ WhatsApp được cập nhật (Tên + Ảnh đại diện)
  * ✅ Hồ sơ LinkedIn được tạo và kết nối với Admin

* **Networking & Infrastructure:**
  * ✅ VPC được triển khai với 2 subnets (công khai/riêng tư)
  * ✅ Route Tables được cấu hình cho định tuyến lưu lượng
  * ✅ Security Groups được thiết lập với các quy tắc vào/ra
  * ✅ Các instance EC2 được triển khai trong VPC
```

---

### 5. **Bài Học / Lessons Learned**
```markdown
### Bài học:

* **Bài học 1:** [Tiêu đề] - [Mô tả chi tiết bài học]

* **Bài học 2:** [Tiêu đề] - [Mô tả chi tiết bài học]

* **Bài học 3:** [Tiêu đề] - [Mô tả chi tiết bài học]
```

**Yêu cầu / Requirements:**
- 2-4 bài học chính
- Mỗi bài học phải có tiêu đề rõ ràng
- Mô tả chi tiết, có thể bao gồm:
  - Vấn đề gặp phải
  - Giải pháp áp dụng
  - Kết quả và bài rút ra
- Có tính ứng dụng thực tế

**Ví dụ / Example:**
```markdown
### Bài học:

* **Bài học 1: Quản lý chi phí AWS** - Việc đầu tiên cần làm trên AWS là thiết lập AWS Budgets và Billing Alerts để kiểm soát chi phí. Nếu không giám sát, các dịch vụ chạy liên tục có thể gây ra chi phí không mong muốn vượt quá gói AWS Free Tier.

* **Bài học 2: Nguyên tắc Least Privilege** - Nguyên tắc Least Privilege là cơ bản trong quản lý IAM. Mỗi người dùng/vai trò chỉ nên có quyền tối thiểu cần thiết để thực hiện công việc của họ, không nên cấp quyền admin cho tất cả.

* **Bài học 3: Bảo mật Networking** - VPC, Security Groups, và Network ACLs là ba lớp bảo mật quan trọng trong AWS networking. Hiểu rõ cách chúng hoạt động giúp thiết kế hệ thống an toàn hơn.
```

---

### 6. **Kế Hoạch Tuần Tiếp Theo / Next Week Plan**
```markdown
### Kế hoạch Tuần [X+1]:

* Mục tiêu 1 cho tuần tiếp theo
* Mục tiêu 2 cho tuần tiếp theo
* Mục tiêu 3 cho tuần tiếp theo
* Mục tiêu 4 cho tuần tiếp theo
* Mục tiêu 5 cho tuần tiếp theo
```

**Yêu cầu / Requirements:**
- 3-5 mục tiêu cho tuần tiếp theo
- Phải liên kết với kế hoạch tổng thể
- Có thể bao gồm:
  - Tiếp tục công việc chưa hoàn thành
  - Bắt đầu công việc mới
  - Tham gia sự kiện, workshop
  - Phát triển kỹ năng mới
- Sử dụng bullet points (*)

**Ví dụ / Example:**
```markdown
### Kế hoạch Tuần 2:

* Hoàn thành Module 2 labs: VPC Peering, cấu hình nâng cao Transit Gateway
* Thực hành RDS Database (Lab 6): Tạo instance RDS, cấu hình sao lưu, thiết lập các bản sao đọc
* Tham gia sự kiện AWS re:Invent 2025 Recap để cập nhật các tính năng AWS mới
* Bắt đầu phác thảo proposal cho dự án Lexi dựa trên nền tảng AWS đã thiết lập
* Tìm hiểu các vai trò IAM và chính sách cho dự án Lexi
```

---

## Hướng Dẫn Chi Tiết / Detailed Guidelines

### Định Dạng Markdown / Markdown Formatting

#### Tiêu Đề / Headings
```markdown
### Tiêu đề cấp 3 (cho tiêu đề tuần)
#### Tiêu đề cấp 4 (cho các phần con)
```

#### Danh Sách / Lists
```markdown
* Bullet point cấp 1
  * Bullet point cấp 2
    * Bullet point cấp 3

- Dấu gạch ngang cấp 1
  - Dấu gạch ngang cấp 2
```

#### Bảng / Tables
```markdown
| Cột 1 | Cột 2 | Cột 3 |
| --- | --- | --- |
| Dữ liệu 1 | Dữ liệu 2 | Dữ liệu 3 |
```

#### Định Dạng Văn Bản / Text Formatting
```markdown
**In đậm** - Sử dụng cho tiêu đề công việc, danh mục
*In nghiêng* - Sử dụng cho nhấn mạnh
`Code` - Sử dụng cho tên dịch vụ, lệnh
[Link](url) - Sử dụng cho tài liệu tham khảo
```

#### Ngắt Dòng / Line Breaks
```markdown
<br> - Ngắt dòng trong bảng
&emsp; - Thụt lề (4 khoảng trắng)
```

---

### Biểu Tượng / Icons

| Biểu Tượng | Ý Nghĩa | Sử Dụng |
| --- | --- | --- |
| ✅ | Hoàn thành | Trạng thái, Kết quả |
| 🔄 | Đang tiến hành | Trạng thái, Kết quả |
| ⏳ | Chưa bắt đầu | Trạng thái |
| ⚠️ | Gặp vấn đề | Trạng thái, Kết quả |
| 📁 | Thư mục | Cấu trúc |
| 📄 | Tệp | Cấu trúc |
| 🔗 | Liên kết | Tài liệu tham khảo |

---

### Quy Ước Đặt Tên / Naming Conventions

#### Tên Tệp / File Names
```
_index.md          - Tiếng Anh (English)
_index.vi.md       - Tiếng Việt (Vietnamese)
```

#### Tên Thư Mục / Folder Names
```
1.1-Week1
1.2-Week2
1.3-Week3
...
1.12-Week12
```

#### Tên Tuần / Week Names
```
Tuần 1, Tuần 2, ..., Tuần 12
Week 1, Week 2, ..., Week 12
```

---

## Danh Sách Kiểm Tra / Checklist

Trước khi hoàn thành mỗi tuần, hãy kiểm tra:

- [ ] Tiêu đề tuần rõ ràng, ngắn gọn
- [ ] Mục tiêu tuần (3-5 mục tiêu)
- [ ] Bảng nội dung công việc đầy đủ (7 ngày)
- [ ] Trạng thái công việc được cập nhật (✅, 🔄, ⏳, ⚠️)
- [ ] Tài liệu tham khảo có liên kết hợp lệ
- [ ] Kết quả được nhóm theo danh mục
- [ ] Bài học (2-4 bài học)
- [ ] Kế hoạch tuần tiếp theo (3-5 mục tiêu)
- [ ] Định dạng markdown đúng
- [ ] Không có lỗi chính tả
- [ ] Cả tiếng Anh và tiếng Việt (nếu có)

---

## Ví Dụ Hoàn Chỉnh / Complete Example

Xem file `lexi-report/content/1-Worklog/1.1-Week1/_index.vi.md` để xem ví dụ hoàn chỉnh.

---

## Ghi Chú / Notes

- Mỗi tuần nên có 2 tệp: `_index.md` (tiếng Anh) và `_index.vi.md` (tiếng Việt)
- Cập nhật ngày tháng theo lịch thực tế
- Sử dụng tài liệu tham khảo từ AWS, GitHub, hoặc các nguồn đáng tin cậy
- Bài học phải có tính ứng dụng thực tế và có thể chia sẻ với người khác
- Kế hoạch tuần tiếp theo phải liên kết với kế hoạch tổng thể của dự án

---

**Cập nhật lần cuối / Last Updated:** 2026-04-29
**Phiên bản / Version:** 1.0
