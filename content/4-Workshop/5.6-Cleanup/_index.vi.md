---
title : "Dọn dẹp và bàn giao Lexi"
date : 2026-04-21 
weight : 6 
chapter : false
pre : " <b> 4.6. </b> "
---

Xin chúc mừng bạn đã hoàn thành workshop cho Lexi.

Workshop này đã cho thấy cách backend, frontend và lớp kiểm soát truy cập kết hợp với nhau để tạo thành một ứng dụng full-stack hoạt động được.

Dọn dẹp là phần cuối của luồng triển khai chứ không phải việc làm thêm sau cùng. Nó khép lại workshop bằng cách chỉ ra nên giữ gì, nên xóa gì và phần nào cần được giữ sẵn cho report cuối và buổi demo.

Phần này cũng là dấu chấm hết cho chuỗi triển khai của Lexi: sau cleanup, toàn bộ workshop được giữ ở trạng thái gọn, dễ hiểu và sẵn sàng cho việc nộp báo cáo hoặc dựng lại khi cần.

#### Các bước dọn dẹp
1. Dừng các development server của frontend và backend.
2. Xóa các build output tạm thời như `.next` và `.aws-sam` nếu không còn dùng nữa.
3. Xóa dữ liệu test đã tạo trong quá trình kiểm thử API.
4. Xóa các stack hoặc tài nguyên tạm thời nếu đã tạo cho workshop.
5. Chỉ giữ lại những tài nguyên cần thiết cho báo cáo cuối cùng và các buổi demo sau này.

#### Checklist bàn giao
1. Xác nhận rằng các link của report cuối vẫn trỏ về cây workshop canonical.
2. Lưu lại các ảnh chụp màn hình hoặc ghi chú cần giữ cho submission.
3. Giữ môi trường project ở mức tối thiểu để có thể dựng lại demo nhanh.

#### Ghi chú cuối
Sau khi dọn dẹp, Lexi ở trạng thái sẵn sàng nộp, có thể dựng lại nhanh khi cần demo và dễ tiếp tục phát triển về sau.