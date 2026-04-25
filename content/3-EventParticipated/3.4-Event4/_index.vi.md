# AWS Cloud Mastery 3

**Ngày:** 11 tháng 4, 2026
**Địa điểm:** Hội trường A - Đại học FPT TP.HCM, TP. Hồ Chí Minh
**Vai trò:** Người tham dự (FCJ Cloud Intern - Team NeuraX)

## Mô tả sự kiện

"Cloud Mastery 3" là buổi meetup cuối cùng trong chuỗi Cloud Mastery. Nội dung tập trung rất sâu vào AWS Networking và Security, giúp intern và developer hiểu cách xây dựng hệ thống truy cập an toàn, tối ưu chi phí hạ tầng mạng và bảo vệ ứng dụng trước các cuộc tấn công bên ngoài.

## Các hoạt động chính

Sự kiện được chia thành 3 phiên kỹ thuật về mạng, danh tính và bảo mật ứng dụng:

**Phiên 1: VPC Networking - NAT Gateway, Security Group & NACL**  
Phân tích luồng dữ liệu mạng, cơ chế ephemeral port của NAT Gateway (1024–65535) và sự khác nhau giữa Zonal và Regional NAT. Đi sâu so sánh Security Groups (Stateful, gắn ở lớp ENI) với Network ACLs (Stateless, gắn ở lớp Subnet, xử lý rule theo thứ tự tăng dần).

**Phiên 2: IAM Deep Dive, SSO & SCP**
Tập trung vào Identity and Access Management (IAM). Nhấn mạnh best practices như principle of least privilege, tránh dùng wildcard `*`, và bật MFA. Giới thiệu AWS IAM Identity Center (trước đây là SSO), phân biệt Permission Boundaries với SCPs - Service Control Policies.

**Phiên 3: Application Security & AWS Firewalls**
Giải quyết bài toán bảo mật khi hệ thống mở rộng và đối mặt với các cuộc tấn công bot hoặc DDoS. Giới thiệu 4 dịch vụ: AWS WAF, AWS Shield, AWS Network Firewall và AWS Firewall Manager.

## Kết quả

- **Multi-layer firewall setup:** Hiểu rõ cách kết hợp Security Groups để bảo vệ host và Network ACLs để kiểm soát traffic ở lớp subnet.
- **Secure credentials management:** Giảm tối đa việc dùng Long-term Access Keys và chuyển dần sang Short-term credentials qua STS và SSO.
- **Avoiding critical security leaks:** Hiểu rõ mức độ rủi ro khi commit `.env` chứa secret keys lên GitHub.
- **Protecting scale costs:** Nhận ra Auto Scaling không có WAF và Shield phía trước có thể làm chi phí tăng đột biến khi gặp tấn công application-layer.
- Những nguyên tắc này áp dụng trực tiếp vào Lexi: route guard, token handling, least privilege và cách giữ secret/`NEXT_PUBLIC_*` tách bạch giữa frontend và backend.
