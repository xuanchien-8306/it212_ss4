# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## Đáp án lựa chọn

**Phương án B**

---

# Giải thích tại sao phương án B là lựa chọn tối ưu nhất

Phương án B:

> "Hàm fib đệ quy trên có độ phức tạp O(2^N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."

Đây là ví dụ điển hình của **Iterative Prompting** (Prompt lặp) vì người dùng không yêu cầu AI làm lại từ đầu mà phản hồi dựa trên kết quả trước đó và đưa thêm các ràng buộc kỹ thuật cụ thể để cải thiện chất lượng lời giải.

---

## Phân tích theo các tiêu chí kỹ thuật

### 1. Chỉ rõ nguyên nhân vấn đề

Prompt xác định chính xác:

```text
Hàm fib đệ quy có độ phức tạp O(2^N)
```

Điều này giúp AI hiểu:

* Vấn đề không nằm ở cú pháp.
* Vấn đề nằm ở hiệu năng thuật toán.

---

### 2. Chỉ rõ mục tiêu tối ưu

Prompt yêu cầu:

```text
Đưa độ phức tạp thời gian về O(N)
```

AI sẽ phải:

* Loại bỏ đệ quy thuần túy.
* Sử dụng Dynamic Programming.

---

### 3. Chỉ rõ kỹ thuật cần dùng

Prompt quy định:

```text
Dynamic Programming
(Tabulation hoặc Memoization)
```

Nhờ đó AI không phải suy đoán hướng giải quyết.

---

### 4. Có ràng buộc kỹ thuật rõ ràng

Prompt yêu cầu:

```text
Giữ nguyên kiểu trả về long
```

Điều này giúp:

* Không phá vỡ API hiện có.
* Dễ thay thế vào hệ thống đang chạy.

---

### 5. Tăng khả năng điều hướng (Steerability)

Prompt mô tả:

* Vấn đề.
* Nguyên nhân.
* Kỹ thuật mong muốn.
* Độ phức tạp mục tiêu.
* Ràng buộc đầu ra.

=> AI gần như không thể hiểu sai yêu cầu.

---

# Phân tích nhược điểm của phương án A

Phương án A:

> "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

## Nhược điểm

### 1. Mơ hồ

AI không biết:

* Chậm ở đâu.
* Chậm đến mức nào.
* Mục tiêu hiệu năng là gì.

---

### 2. Không chỉ rõ kỹ thuật

AI có thể chọn:

* Dynamic Programming.
* Memoization.
* Iterative Loop.
* Matrix Exponentiation.
* Parallel Computing.

Tất cả đều có thể được xem là "tối ưu hơn".

---

### 3. Không có ràng buộc

Không yêu cầu:

* Giữ kiểu trả về.
* Giữ chữ ký hàm.
* Độ phức tạp mong muốn.

Kết quả dễ không đồng nhất.

---

### Kết luận

Prompt A thiếu tính định hướng và có nguy cơ tạo ra nhiều lời giải khác nhau.

---

# Phân tích nhược điểm của phương án C

Phương án C:

> "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

## Nhược điểm

### 1. Giải quyết sai vấn đề

Vấn đề gốc:

```text
Thuật toán O(2^N)
```

không phải:

```text
Thiếu đa luồng
```

---

### 2. Parallel không làm thay đổi độ phức tạp

Thuật toán vẫn là:

```text
O(2^N)
```

chỉ phân phối công việc sang nhiều luồng hơn.

Ví dụ:

```text
1.000.000 phép tính
```

vẫn là:

```text
1.000.000 phép tính
```

chỉ được chia cho nhiều CPU.

---

### 3. Stream API không phù hợp

Fibonacci là bài toán:

* Đệ quy.
* Quy hoạch động.

không phải bài toán xử lý Collection.

Do đó Stream API không phải lựa chọn tự nhiên.

---

### 4. Tăng chi phí quản lý luồng

Parallel Stream có thể:

* Tạo thêm overhead.
* Tăng chi phí đồng bộ.
* Chậm hơn với dữ liệu nhỏ.

---

### Kết luận

Phương án C tập trung vào tối ưu thực thi thay vì tối ưu thuật toán, nên không giải quyết nguyên nhân cốt lõi của vấn đề.

---

# Kết luận cuối cùng

## Đáp án đúng: B

Lý do:

* Xác định đúng nguyên nhân hiệu năng kém: thuật toán đệ quy O(2^N).
* Chỉ rõ kỹ thuật cần áp dụng: Dynamic Programming.
* Đặt mục tiêu cụ thể: O(N).
* Có ràng buộc kỹ thuật rõ ràng: giữ kiểu trả về long.
* Thể hiện đúng tinh thần Iterative Prompting: phản hồi trên kết quả trước đó và hướng AI cải tiến theo tiêu chí đo lường được.

=> Phương án B là Prompt có khả năng điều hướng AI tốt nhất và tạo ra lời giải tối ưu nhất cho bài toán Fibonacci.
