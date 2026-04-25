title: "Thông tin báo cáo"
date: 2026-04-21
weight: 1
chapter: false
---

# Thông tin báo cáo

## Tổng quan báo cáo thực tập Lexi

### 1. Thông tin báo cáo

&emsp; **Họ và tên:** Nguyễn Thị Tuyết Thư

&emsp; **Số điện thoại:** 0866442903

&emsp; **Email:** nguyenthituyetthu.03@gmail.com

&emsp; **Trường:** Đại học Sài Gòn

&emsp; **Công ty thực tập:** Công ty TNHH Amazon Web Services Vietnam

&emsp; **Vị trí thực tập:** Thực tập sinh

&emsp; **Thời gian thực tập:** Từ ngày 09/03/2026 đến ngày 02/05/2026

![Ảnh đại diện](/images/avatar.png?featherlight=false)

### 2. Tổng quan dự án

Lexi là một MVP web app luyện speaking tiếng Anh với AI, flashcards và progress tracking. Hệ thống được chia thành ba phần rõ ràng: `lexi-be` là backend chạy bằng AWS SAM và Python 3.12, `lexi-fe` là frontend chạy bằng Next.js App Router, React 19 và Tailwind CSS v4, còn `lexi-report` là site báo cáo viết bằng Hugo.

Luồng người dùng đi theo thứ tự public marketing -> auth -> protected app shell -> onboarding guard -> dashboard. Hiện tại, auth và profile đã được nối với backend thật, speaking session dùng WebSocket riêng, và một số màn hình nội bộ vẫn giữ mock-first để local development không bị đứt mạch.

### 3. Cấu trúc báo cáo

1. [Worklog](1-Worklog/)
2. [Proposal](2-Proposal/)
3. [Events](3-EventParticipated/)
4. [Workshop](4-Workshop/)
5. [Tự đánh giá](5-Self-evaluation/)
6. [Chia sẻ, đóng góp ý kiến](6-Feedback/)

### 4. Ghi chú

Trang này là điểm vào thông tin tổng quan của báo cáo. Phần proposal sẽ trình bày rõ hướng đề xuất dự án, còn các phần còn lại mô tả quá trình thực tập theo thứ tự.
