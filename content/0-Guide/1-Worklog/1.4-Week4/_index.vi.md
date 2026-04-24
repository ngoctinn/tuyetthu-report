---
title: "Guide Worklog Tuần 4"
date: 2026-04-22
weight: 4
draft: true
chapter: false
---

# Hướng dẫn Worklog Tuần 4

## Mục tiêu hướng dẫn
- Hoàn thiện góc nhìn kiến trúc trước khi vào backend thực thi.
- Buộc người viết phải nêu trade-off, không chỉ ghi thao tác.

## AWS cần bám
- EC2, S3, VPC, RDS, sơ đồ kiến trúc, công cụ vẽ flow/architecture.
- Nếu có so sánh dịch vụ, phải nêu rõ lý do chọn và lý do loại bỏ.
- So sánh trực tiếp kiến trúc EC2/RDS với stack thật của Lexi như API Gateway, Lambda, Cognito, DynamoDB và S3 để giải thích vì sao hệ thống đi theo serverless.

## Cần liên hệ với Lexi
- Giải thích vì sao Lexi cần phân tách backend, frontend và dữ liệu rõ ràng.
- Nêu cách kiến thức tuần này ảnh hưởng đến cách chọn dịch vụ ở các tuần sau.
- Nhắc rõ luồng public marketing -> auth -> protected app -> onboarding guard -> dashboard để người viết thấy kiến trúc không chỉ là tài nguyên mà còn là hành trình người dùng.

## Khung viết bắt buộc
- Mục tiêu tuần.
- Kiến thức AWS.
- Lab/so sánh dịch vụ.
- Liên hệ với Lexi.
- Kết quả.
- Thách thức.
- Định hướng tuần tiếp theo.

## Gợi ý nội dung nên mô tả
- Thiết kế sơ đồ, so sánh service options, đọc tài liệu course/repo/video.
- Kiểm tra luồng tài nguyên và quyền truy cập.
- Ghi lại các lựa chọn kiến trúc và lý do của chúng.
- Nếu có loại bỏ RDS hoặc EC2 khỏi phương án cuối, hãy giải thích vì sao Lexi không cần chúng trong phần backend chính.

## Cách viết cho đúng chất kỹ thuật
- Phải có phần “đã cân nhắc gì” và “chọn vì sao”.
- Đây là tuần thể hiện tư duy kiến trúc, không chỉ thực hành lẻ.
- Tránh nhồi kiến thức chung chung mà không gắn vào Lexi.
- Nếu loại bỏ một phương án hạ tầng, cần nói rõ trade-off và lý do phù hợp hơn với Lexi.