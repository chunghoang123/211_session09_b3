
## Tại sao Parameterized Logging ({}) tối ưu hơn dấu + ?

- Khi sử dụng dấu +, Java phải nối chuỗi trước khi gửi cho Logger.
- Việc nối chuỗi vẫn diễn ra ngay cả khi mức log hiện tại không được ghi.
- Điều này làm tốn CPU và bộ nhớ không cần thiết.

Ví dụ:

logger.debug("Product: " + productId + ", Qty: " + qty);

Chuỗi vẫn được tạo dù DEBUG đang bị tắt.

Ngược lại:

logger.debug("Product: {}, Qty: {}", productId, qty);

SLF4J chỉ thay thế giá trị vào {} khi log level được bật.
Nhờ đó giảm số lượng đối tượng String được tạo ra và cải thiện hiệu năng.

Ngoài ra @Slf4j của Lombok tự động sinh Logger cho class,
giúp tránh lặp code và hạn chế khai báo sai Logger.