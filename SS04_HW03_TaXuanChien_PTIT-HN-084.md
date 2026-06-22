# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

## 1. Phân tích lý do Prompt thô dễ bỏ sót lỗi

Prompt thô:

> "Mã này bị lỗi gì?"

là một prompt quá ngắn và thiếu ngữ cảnh nên rất dễ khiến AI bỏ sót lỗi logic.

### Nguyên nhân

#### 1. Code không có lỗi cú pháp

Đoạn mã biên dịch thành công:

```java
for (int j = i; j < arr.length; j++)
```

Đây là cú pháp Java hoàn toàn hợp lệ.

Không có:

* Compile Error.
* Runtime Exception.
* Cảnh báo từ trình biên dịch.

Do đó AI có thể kết luận sai rằng chương trình hoạt động bình thường.

---

#### 2. Không cung cấp ca kiểm thử thực tế

Prompt không đưa ra dữ liệu đầu vào và kết quả thực tế.

Ví dụ:

```java
int[] arr = {1, 2, 3, 4};
```

Mảng này không có phần tử trùng lặp.

Tuy nhiên chương trình lại trả về:

```java
1
```

Nếu không có ca kiểm thử cụ thể, AI có thể không phát hiện được hành vi bất thường.

---

#### 3. Không định hướng AI kiểm tra lỗi logic

Prompt chỉ hỏi chung chung:

> "Mã này bị lỗi gì?"

AI có thể chỉ tập trung vào:

* Lỗi cú pháp.
* Lỗi biên dịch.
* Lỗi NullPointerException.

mà bỏ qua lỗi nghiệp vụ (Business Logic Error).

---

#### 4. Không yêu cầu đánh giá thuật toán

Prompt không yêu cầu:

* Phân tích độ phức tạp.
* Đề xuất thuật toán tối ưu hơn.

Do đó AI có thể chỉ sửa lỗi nhỏ mà không cải thiện hiệu năng.

---

### Kết luận

Prompt thô thiếu:

* Vai trò.
* Ngữ cảnh.
* Ca kiểm thử.
* Ràng buộc.
* Định dạng đầu ra.

Điều này làm giảm khả năng phát hiện lỗi logic ẩn bên trong chương trình.

---

# 2. Prompt tối ưu mới thiết kế

Bạn hãy đóng vai trò là một **Code Auditor (Chuyên gia kiểm tra chất lượng mã nguồn Java)**.

Tôi nghi ngờ đoạn mã dưới đây có lỗi logic mặc dù chương trình biên dịch và chạy bình thường.

## Mã nguồn cần phân tích

```java
public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}
```

## Ca kiểm thử thực tế

```java
int[] arr = {1, 2, 3, 4};
```

Kết quả mong muốn:

```text
null
```

vì mảng không có phần tử trùng lặp.

Kết quả thực tế:

```text
1
```

## Yêu cầu

1. Phân tích từng vòng lặp để xác định lỗi logic.
2. Giải thích nguyên nhân gốc rễ khiến hàm luôn trả về phần tử đầu tiên.
3. Chỉ ra dòng mã gây lỗi.
4. Đánh giá độ phức tạp thuật toán hiện tại.
5. Tái thiết kế thuật toán bằng HashSet.
6. Giảm độ phức tạp từ O(N²) xuống O(N).
7. Giữ nguyên chữ ký phương thức:

```java
public static Integer findDuplicate(int[] arr)
```

8. Trả về mã nguồn Java hoàn chỉnh sau khi sửa.
9. Giải thích ngắn gọn lý do giải pháp mới hiệu quả hơn.

## Định dạng đầu ra

* Phần 1: Phân tích lỗi.
* Phần 2: Root Cause.
* Phần 3: Mã nguồn đã sửa.
* Phần 4: So sánh độ phức tạp O(N²) và O(N).

---

# 3. Mã nguồn Java đã sửa sử dụng HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        Set<Integer> seen = new HashSet<>();

        for (int number : arr) {
            if (seen.contains(number)) {
                return number;
            }
            seen.add(number);
        }

        return null;
    }

    public static void main(String[] args) {

        int[] arr1 = {1, 2, 3, 4};
        System.out.println(findDuplicate(arr1)); // null

        int[] arr2 = {1, 2, 3, 2, 5};
        System.out.println(findDuplicate(arr2)); // 2
    }
}
```

## Giải thích giải pháp

### Thuật toán cũ

* Dùng hai vòng lặp lồng nhau.
* Độ phức tạp:

```text
O(N²)
```

* Lỗi do:

```java
for (int j = i; j < arr.length; j++)
```

Khi:

```java
i = 0
j = 0
```

thì:

```java
arr[0] == arr[0]
```

luôn đúng.

Do đó hàm trả về ngay phần tử đầu tiên.

---

### Thuật toán mới

Sử dụng HashSet:

1. Nếu phần tử chưa xuất hiện:

   * Thêm vào Set.

2. Nếu phần tử đã tồn tại trong Set:

   * Đây chính là phần tử trùng lặp đầu tiên.
   * Trả về ngay.

Độ phức tạp:

```text
Thời gian: O(N)
Bộ nhớ phụ: O(N)
```

Nhanh hơn đáng kể so với giải pháp dùng hai vòng lặp lồng nhau.
