# Khác biệt mục đích cấu hình Logging giữa Dev và Prod

- **Môi trường Dev: ưu tiên quan sát nhanh, hỗ trợ debug**  
  Ở Dev, lập trình viên cần thấy log ngay trên console khi chạy ứng dụng, xem được cả chi tiết luồng xử lý, biến, stack trace… nên thường bật mức DEBUG. Mục tiêu chính là dễ debug, không quan trọng chuyện log chiếm nhiều dung lượng hay lưu trữ lâu dài.

- **Môi trường Prod: ưu tiên ổn định, lưu trữ và phân tích dài hạn**  
  Ở Prod, hệ thống chạy lâu ngày, số lượng request lớn, nếu ghi log DEBUG ra console/file sẽ nhanh chóng làm đầy ổ cứng và gây tốn I/O. Vì vậy chỉ nên log từ mức INFO trở lên, lưu vào file cố định (ví dụ app.log) và có cơ chế xoay vòng (rotation) để vừa giữ được lịch sử đủ dài cho việc điều tra sự cố, vừa không làm tràn dung lượng.

- **Rotation và retention: cân bằng giữa “đủ dữ liệu” và “an toàn tài nguyên”**  
  Quy tắc “cắt file khi >10MB, giữ tối đa 30 ngày” ở Prod giúp đảm bảo: log không phình vô hạn, mỗi file nhỏ dễ tải về và phân tích, nhưng vẫn có đủ dữ liệu 30 ngày gần nhất để trace lỗi, audit hành vi hệ thống mà không làm đầy ổ cứng server.
