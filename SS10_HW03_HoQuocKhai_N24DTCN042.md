# BÀI 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

## 1. Nội dung Prompt thiết kế cho Antigravity

```text
Hãy đóng vai trò là một System Analyst chuyên nghiệp. 
[Ngữ cảnh]: Khối mã nguồn Java `CartService.java` hiện tại đang xử lý nghiệp vụ thêm sản phẩm vào giỏ hàng (addToCart) bằng cách nhận các tham số `userId`, `productId`, và `quantity`. Khối code này đã được hệ thống Index.
[Mục tiêu]: Dựa trên đoạn code đó, hãy thực hiện 2 tác vụ sau:
1. Chỉ ra các lỗ hổng logic nghiệp vụ nghiêm trọng trong khối mã hiện tại. Chú ý đào sâu vào các rủi ro thao túng dữ liệu (ví dụ: biến `quantity` truyền vào là số âm, hoặc số lượng mua vượt quá hàng tồn kho trong hệ thống Inventory).
2. Xây dựng lại danh sách "Quy tắc nghiệp vụ (Business Rules)" theo chuẩn tài liệu SRS đối với chức năng "Thêm vào giỏ hàng". Bộ phận Dev sẽ lấy tài liệu này làm căn cứ để vá code.
[Định dạng]: Phân tích lỗ hổng dưới dạng gạch đầu dòng (Bullet points). Sau đó trình bày danh sách Business Rules trong một bảng Markdown gọn gàng.
```

## 2. Phân tích lỗ hổng & Danh sách Business Rules (Phản hồi từ AI)

```markdown
Dưới góc độ phân tích hệ thống, đoạn mã `CartService` của bạn đang tiềm ẩn các lỗ hổng nghiệp vụ rất lớn. Dưới đây là phân tích chi tiết và quy tắc nghiệp vụ cập nhật:

### 1. Phân tích các lỗ hổng logic trong mã nguồn hiện tại
- **Lỗ hổng 1 (Injection logic số âm):** Hàm `addToCart` nhận biến `quantity` kiểu `int` nhưng không hề kiểm tra miền giá trị. Hacker có thể truyền `quantity = -100`. Hậu quả là tổng số lượng trong giỏ hàng sẽ bị trừ lùi (hoặc âm), dẫn đến lỗi tính tiền thanh toán ở các bước sau.
- **Lỗ hổng 2 (Vượt quá Tồn kho - Over-selling):** Code chỉ fetch `Product` lên để kiểm tra tồn tại (`orElseThrow`), nhưng hoàn toàn không kiểm tra xem số lượng mua `quantity` có vượt mức `product.getStock()` hiện tại hay không. Nếu kho chỉ còn 5 chiếc nhưng khách đặt 10 chiếc, hệ thống vẫn nhét vào giỏ hàng, dẫn đến đứt gãy luồng Fulfillment (Xử lý đơn).
- **Lỗ hổng 3 (Xử lý đồng thời - Race Condition):** Khi lưu cập nhật `item.setQuantity(...)`, không có cơ chế `Pessimistic/Optimistic Lock`. Nếu khách click nút "Add to Cart" 2 lần quá nhanh, số lượng có thể bị ghi đè sai lệch.

---

### 2. Danh sách Quy tắc nghiệp vụ cập nhật (Business Rules)
*Tài liệu dành cho đội Dev để thực hiện bản vá logic cho `CartService`.*

| ID | Tên Quy tắc (Rule Name) | Mô tả chi tiết (Description) | Thông báo lỗi (Error Message / Exception) |
| :--- | :--- | :--- | :--- |
| **BR-CART-01** | Kiểm tra số lượng hợp lệ (Positive Quantity) | Tham số `quantity` truyền vào BẮT BUỘC phải là số nguyên dương (> 0). | Ném `IllegalArgumentException`: *"Số lượng sản phẩm thêm vào giỏ hàng phải lớn hơn 0."* |
| **BR-CART-02** | Ràng buộc Tồn kho (Inventory Check) | Tổng số lượng mới (`item.getQuantity() + quantity`) TUYỆT ĐỐI KHÔNG ĐƯỢC vượt quá `product.getStock()` hiện tại. | Ném `OutOfStockException`: *"Sản phẩm đã vượt quá số lượng tồn kho cho phép."* |
| **BR-CART-03** | Khóa dữ liệu (Concurrency Control) | Khi lấy dữ liệu giỏ hàng và kiểm tra kho, phải áp dụng cơ chế khóa an toàn (VD: `@Version` trong Hibernate) để tránh ghi đè dữ liệu nếu thao tác liên tục. | Ném `OptimisticLockException` -> Báo Client *"Vui lòng thử lại".* |
| **BR-CART-04** | Cập nhật hoặc Thêm mới | Nếu sản phẩm đã có trong giỏ, cộng dồn `quantity` (tuân thủ BR-CART-02). Nếu chưa có, tạo bản ghi `CartItem` mới. | (Thực thi chuẩn theo logic hệ thống, Status 200 OK). |
```
