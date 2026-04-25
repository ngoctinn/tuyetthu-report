# Hướng dẫn Workshop Lexi

## Tổng quan
Hướng dẫn này ghi lại chuỗi delivery của Lexi theo thứ tự setup -> backend deployment -> frontend integration -> policy/hardening -> cleanup. Mỗi phần đều phải chỉ ra đầu ra đã xác minh và cách chúng được dùng lại trong `lexi-be`, `lexi-fe` và `lexi-report`.

## Nội dung chính

1. [Tổng quan](4.1-Overview/)
2. [Điều kiện tiên quyết](4.2-Prerequisites/)
3. [Thiết lập Frontend](4.3-Frontend/)
4. [Thiết lập Backend](4.4-Backend/)
5. [Kiểm thử policy và hardening](4.5-Policy-and-Hardening/)
6. [CI/CD](4.6-CICD/)
7. [Dọn dẹp tài nguyên](4.7-Cleanup/)

## Đầu ra cần chốt

- `ApiUrl`
- `WebSocketUrl`
- `UserPoolId`
- `UserPoolClientId`
- `LoginUrl`
- Các biến `NEXT_PUBLIC_*` ở frontend

## Cách dùng bộ workshop này

- Mỗi phần phải có checkpoint, ảnh hoặc log xác minh.
- Mỗi phần phải ghi rõ trạng thái hoàn thiện hoặc mock-first nếu chưa live.
- Mỗi phần phải cho thấy Lexi tiến gần hơn đến trạng thái bàn giao.

### Chỗ trống bằng chứng

- Ảnh chụp:
- Log:
- Output:
                                