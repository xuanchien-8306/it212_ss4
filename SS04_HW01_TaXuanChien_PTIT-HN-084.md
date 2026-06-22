# BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế Prompt tối ưu hóa mã nguồn)

## Đáp án lựa chọn

**Phương án B**

---

## Phân tích tại sao phương án B là tối ưu nhất

Phương án B đáp ứng đầy đủ 5 thành phần quan trọng của một Prompt chất lượng cao:

| Thành phần | Có trong phương án B? | Phân tích |
|------------|----------------------|-----------|
| Vai trò (Role) | ✅ | "Hãy đóng vai trò là một Java Senior Developer" giúp AI hiểu góc nhìn chuyên môn cần sử dụng. |
| Mục tiêu (Task/Goal) | ✅ | Yêu cầu rõ ràng: tái cấu trúc logic rẽ nhánh lồng nhau thành Guard Clauses (return sớm). |
| Ngữ cảnh (Context) | ✅ | Xác định đối tượng là class `DiscountService` với logic rẽ nhánh phức tạp cần refactor. |
| Ràng buộc (Constraints) | ✅ | Giữ nguyên nghiệp vụ, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11. |
| Định dạng đầu ra (Output Format) | ✅ | Yêu cầu xuất mã nguồn Java hoàn chỉnh và giải thích ngắn bằng tiếng Việt. |

### Ưu điểm của phương án B

1. **Mục tiêu rất cụ thể**
   - AI biết chính xác phải chuyển đổi từ nested if-else sang Guard Clauses.
   - Giảm nguy cơ AI thực hiện các kiểu refactor khác không mong muốn.

2. **Bảo toàn nghiệp vụ**
   - Có ràng buộc rõ ràng: giữ nguyên logic tính chiết khấu.
   - Tránh việc AI vô tình thay đổi kết quả tính toán.

3. **Đảm bảo tính tương thích**
   - Chỉ định Java 11.
   - Tránh việc AI sử dụng cú pháp của các phiên bản Java mới hơn.

4. **Định dạng đầu ra rõ ràng**
   - Trả về code hoàn chỉnh.
   - Có phần giải thích giúp người đọc dễ kiểm tra và đánh giá kết quả.

5. **Tăng Steerability (Khả năng điều hướng AI)**
   - AI được hướng dẫn chi tiết về cách thực hiện.
   - Kết quả nhất quán và sát yêu cầu hơn.

---

## Phân tích loại trừ phương án A

### Nội dung

> "Tái cấu trúc code Java trên để nó đẹp hơn."

### Nhược điểm

#### 1. Thiếu Vai trò (Role)
Không xác định AI cần đóng vai trò gì.

#### 2. Mục tiêu mơ hồ
"Đẹp hơn" là khái niệm chủ quan.

AI có thể:
- Đổi tên biến.
- Tách method.
- Thêm comment.
- Chuyển sang switch-case.

Mà không nhất thiết sử dụng Guard Clauses.

#### 3. Không có ràng buộc
Không yêu cầu:
- Giữ nguyên nghiệp vụ.
- Giữ nguyên đầu vào/đầu ra.
- Giữ nguyên phiên bản Java.

Dễ phát sinh lỗi logic.

#### 4. Không quy định định dạng đầu ra
AI có thể chỉ giải thích mà không cung cấp mã nguồn hoàn chỉnh.

### Kết luận

Phương án A quá chung chung, khả năng điều hướng thấp, dễ tạo ra kết quả không đúng mong muốn.

---

## Phân tích loại trừ phương án C

### Nội dung

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

### Nhược điểm

#### 1. Stream API không phù hợp

Bài toán hiện tại là:

- Điều kiện rẽ nhánh.
- Quyết định nghiệp vụ.
- Tính toán chiết khấu.

Trong khi Stream API được thiết kế chủ yếu cho:

- Danh sách dữ liệu.
- Collection.
- Xử lý tập hợp phần tử.

Do đó việc ép sử dụng Stream là không phù hợp.

#### 2. Mâu thuẫn với mục tiêu Guard Clauses

Đề bài yêu cầu:

- Refactor sang Guard Clauses.

Nhưng Prompt lại ép:

- Sử dụng Stream API.

AI có thể đi sai hướng hoàn toàn.

#### 3. Nguy cơ làm giảm khả năng đọc hiểu

Code có thể ngắn hơn nhưng:

- Khó bảo trì.
- Khó debug.
- Khó hiểu với đội phát triển.

Đi ngược tinh thần Clean Code.

#### 4. Không có ràng buộc giữ nguyên nghiệp vụ

Prompt không yêu cầu bảo toàn logic.

AI có thể vô tình thay đổi điều kiện tính toán.

### Kết luận

Phương án C hướng AI đến một kỹ thuật không phù hợp với bài toán, làm tăng nguy cơ sai logic và giảm tính dễ đọc của mã nguồn.

---

# Kết luận cuối cùng

**Đáp án đúng: B**

Lý do:

- Đầy đủ 5 thành phần Prompt quan trọng:
  - Vai trò (Role)
  - Mục tiêu (Goal)
  - Ngữ cảnh (Context)
  - Ràng buộc (Constraints)
  - Định dạng đầu ra (Output Format)

- Hướng dẫn AI rõ ràng về:
  - Kỹ thuật refactor cần áp dụng (Guard Clauses).
  - Giữ nguyên nghiệp vụ.
  - Giữ nguyên kiểu dữ liệu.
  - Sử dụng Java 11.
  - Trả về mã nguồn hoàn chỉnh.

=> Đây là Prompt có khả năng điều hướng AI tốt nhất và giảm thiểu rủi ro phát sinh lỗi logic trong quá trình tái cấu trúc mã nguồn.