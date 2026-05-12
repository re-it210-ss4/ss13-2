Phần 1: Phân tích
Tại sao bắt buộc có @Id? Hibernate cần một "chìa khóa" (Primary Key) để phân biệt các bản ghi. Nếu không có @Id, Hibernate không biết đối tượng nào ứng với dòng nào trong DB để thực hiện các lệnh Update/Delete.

Cấu hình tên bảng khác tên Class: Sử dụng annotation @Table(name = "tên_bảng").
