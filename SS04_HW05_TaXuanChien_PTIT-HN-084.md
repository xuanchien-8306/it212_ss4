# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm tra Giao dịch Đáng ngờ - Fraud Detector)

# 1. Ý đồ thiết kế quy trình 2 bước

Mục tiêu của quy trình là không chỉ yêu cầu AI sinh mã nguồn mà còn áp dụng cơ chế **AI Verification** (kiểm chứng chéo bằng AI) để phát hiện các điểm yếu về hiệu năng.

## Bước 1 - Code Generation

Yêu cầu AI sinh mã nguồn đúng nghiệp vụ:

* Phát hiện giao dịch vượt quá 100.000.000 VND.
* Phát hiện giao dịch bất thường về vị trí địa lý trong vòng dưới 10 phút.
* Xử lý dữ liệu lỗi biên.
* Ưu tiên tính đúng đắn nghiệp vụ trước.

Kết quả thường là thuật toán dễ hiểu nhưng có thể sử dụng vòng lặp lồng nhau O(N²).

---

## Bước 2 - Performance Audit

Yêu cầu một AI khác (hoặc cùng AI ở lượt chat tiếp theo) đóng vai trò chuyên gia tối ưu thuật toán:

* Phân tích độ phức tạp.
* Tìm điểm nghẽn hiệu năng.
* Đề xuất cấu trúc dữ liệu phù hợp.
* Tối ưu về O(N log N).

Mục tiêu là tạo quy trình:

```text
Sinh mã → Kiểm toán → Tối ưu → Kiểm chứng lại
```

giống quy trình Review Code trong dự án thực tế.

---

# 2. Prompt sinh mã nguồn (Bước 1)

## Code Generation Prompt

Bạn là một Senior Java Backend Developer.

Hãy xây dựng chức năng phát hiện giao dịch đáng ngờ cho hệ thống FinTech SmartCheck.

### Nghiệp vụ

Một giao dịch bị đánh dấu Fraud nếu:

1. Giá trị giao dịch lớn hơn 100.000.000 VND.

2. Xuất hiện hai giao dịch liên tiếp trên cùng cardId:

   * Thực hiện ở hai địa điểm khác nhau.
   * Khoảng cách thời gian dưới 10 phút.

Ví dụ:

```text
CardId = CARD001

08:00 Hanoi
08:08 Saigon
```

=> Cả hai giao dịch đều bị đánh dấu Fraud.

---

### Mô hình dữ liệu

```java
class Transaction {
    private String transactionId;
    private String cardId;
    private long amount;
    private String location;
    private LocalDateTime transactionTime;
}
```

---

### Yêu cầu kỹ thuật

1. Tạo class:

```java
FraudDetector
```

2. Tạo phương thức:

```java
List<Transaction> detectFraud(List<Transaction> transactions)
```

3. Sử dụng Java 8 Date Time API:

```java
LocalDateTime
Duration
```

4. Xử lý dữ liệu lỗi biên:

* transactions == null
* transactions.isEmpty()
* cardId null
* location null
* transactionTime null

5. Không làm thay đổi dữ liệu đầu vào.

6. Trả về danh sách giao dịch đáng ngờ.

7. Viết đầy đủ code Java hoàn chỉnh.

8. Giải thích ngắn gọn độ phức tạp thuật toán.

---

### Định dạng đầu ra

* Phân tích giải pháp.
* Mã nguồn Java hoàn chỉnh.
* Độ phức tạp thuật toán.

---

# 3. Prompt kiểm chứng chéo hiệu năng (Bước 2)

## Performance Audit Prompt

Bạn là chuyên gia tối ưu thuật toán Java và Code Performance Auditor.

Dưới đây là mã nguồn FraudDetector được sinh bởi AI ở bước trước.

Hãy thực hiện kiểm toán hiệu năng.

### Nhiệm vụ

1. Phân tích độ phức tạp thời gian hiện tại.

2. Chỉ rõ:

   * Có sử dụng vòng lặp lồng nhau hay không.
   * Điểm nghẽn hiệu năng khi số lượng giao dịch đạt 10.000 phần tử.

3. Ước lượng ảnh hưởng của thuật toán O(N²).

4. Đề xuất thuật toán tối ưu hơn.

5. Bắt buộc tối ưu bằng cách:

* Gom nhóm theo cardId bằng HashMap.
* Sắp xếp giao dịch theo transactionTime.
* Chỉ so sánh các giao dịch lân cận trong cùng cardId.

6. Mục tiêu:

```text
O(N log N)
```

7. Không làm thay đổi nghiệp vụ phát hiện Fraud.

8. Viết lại mã nguồn Java hoàn chỉnh sau tối ưu.

9. So sánh:

```text
Phiên bản cũ
vs
Phiên bản mới
```

về:

* Time Complexity
* Memory Complexity
* Khả năng mở rộng

---

### Định dạng đầu ra

* Phần 1: Phân tích hiệu năng.
* Phần 2: Điểm nghẽn.
* Phần 3: Giải pháp tối ưu.
* Phần 4: Mã nguồn Java mới.
* Phần 5: Bảng so sánh.

---

# 4. Minh chứng thực tế - Log Chat Bước 1

## User

Hãy xây dựng FraudDetector theo yêu cầu đã mô tả.

---

## AI

Phân tích:

Giải pháp ban đầu sử dụng cách duyệt từng giao dịch và so sánh với các giao dịch khác cùng cardId.

Độ phức tạp:

```text
O(N²)
```

Mã nguồn:

```java
import java.time.Duration;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        List<Transaction> result = new ArrayList<>();

        if (transactions == null || transactions.isEmpty()) {
            return result;
        }

        Set<Transaction> suspicious = new HashSet<>();

        for (Transaction tx : transactions) {

            if (tx == null) {
                continue;
            }

            if (tx.getAmount() > 100_000_000L) {
                suspicious.add(tx);
            }
        }

        for (int i = 0; i < transactions.size(); i++) {

            Transaction t1 = transactions.get(i);

            if (t1 == null) {
                continue;
            }

            for (int j = i + 1; j < transactions.size(); j++) {

                Transaction t2 = transactions.get(j);

                if (t2 == null) {
                    continue;
                }

                if (!t1.getCardId().equals(t2.getCardId())) {
                    continue;
                }

                long minutes =
                        Math.abs(Duration.between(
                                t1.getTransactionTime(),
                                t2.getTransactionTime()
                        ).toMinutes());

                if (minutes < 10 &&
                        !t1.getLocation().equals(t2.getLocation())) {

                    suspicious.add(t1);
                    suspicious.add(t2);
                }
            }
        }

        result.addAll(suspicious);

        return result;
    }
}
```

---

# 5. Minh chứng thực tế - Log Chat Bước 2

## User

Hãy kiểm toán hiệu năng đoạn code FraudDetector trên.

---

## AI

### Phân tích hiệu năng

Code hiện tại sử dụng:

```java
for (...)
{
    for (...)
    {
        ...
    }
}
```

Độ phức tạp:

```text
O(N²)
```

Khi:

```text
N = 10.000
```

số lần so sánh có thể đạt:

```text
≈ 50.000.000
```

Điều này làm tăng đáng kể thời gian xử lý.

---

### Đề xuất tối ưu

1. Dùng HashMap<String, List<Transaction>>

```java
cardId -> danh sách giao dịch
```

2. Sắp xếp từng nhóm theo thời gian.

3. Chỉ kiểm tra:

```text
giao dịch hiện tại
và
giao dịch liền trước
```

trong cùng card.

---

### Độ phức tạp mới

```text
O(N log N)
```

---

### Mã nguồn tối ưu

```java
import java.time.Duration;
import java.util.*;
import java.util.stream.Collectors;

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        Set<Transaction> suspicious = new HashSet<>();

        Map<String, List<Transaction>> grouped =
                transactions.stream()
                        .filter(Objects::nonNull)
                        .filter(t -> t.getCardId() != null)
                        .collect(Collectors.groupingBy(
                                Transaction::getCardId
                        ));

        for (Transaction tx : transactions) {

            if (tx == null) {
                continue;
            }

            if (tx.getAmount() > 100_000_000L) {
                suspicious.add(tx);
            }
        }

        for (List<Transaction> cardTransactions : grouped.values()) {

            cardTransactions.sort(
                    Comparator.comparing(
                            Transaction::getTransactionTime
                    )
            );

            for (int i = 1; i < cardTransactions.size(); i++) {

                Transaction prev =
                        cardTransactions.get(i - 1);

                Transaction curr =
                        cardTransactions.get(i);

                if (prev.getLocation() == null ||
                    curr.getLocation() == null) {
                    continue;
                }

                long minutes =
                        Duration.between(
                                prev.getTransactionTime(),
                                curr.getTransactionTime()
                        ).toMinutes();

                if (minutes < 10 &&
                        !prev.getLocation()
                                .equals(curr.getLocation())) {

                    suspicious.add(prev);
                    suspicious.add(curr);
                }
            }
        }

        return new ArrayList<>(suspicious);
    }
}
```

---

# Kết luận

Quy trình 2 bước giúp:

1. Sinh mã nguồn đúng nghiệp vụ.
2. Kiểm chứng độc lập hiệu năng.
3. Phát hiện điểm nghẽn O(N²).
4. Tối ưu xuống O(N log N).
5. Mô phỏng quy trình Code Review và AI Verification trong dự án FinTech thực tế.
