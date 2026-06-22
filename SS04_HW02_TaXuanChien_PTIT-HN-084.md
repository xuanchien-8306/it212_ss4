# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## 1. Prompt sau khi tối ưu

Hãy đóng vai trò là một **Java Debugger (Chuyên gia gỡ lỗi Java)**.

Tôi đang gặp lỗi khi chạy chương trình Java. Hãy phân tích mã nguồn và Stack Trace dưới đây.

### Mã nguồn gây lỗi

```java
import java.util.List;

public class UserManager {
    private List<String> users; // Lỗi: Danh sách chưa được khởi tạo (null)

    public void addUser(String user) {
        users.add(user); // Dòng gây lỗi NullPointerException
    }
}
```

### Stack Trace

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)
```

### Yêu cầu

1. Phân tích Stack Trace và xác định chính xác vị trí phát sinh lỗi.
2. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi NullPointerException.
3. Giải thích tại sao lỗi xảy ra dựa trên trạng thái của đối tượng trong bộ nhớ.
4. Đề xuất cách sửa chữa an toàn nhất theo nguyên tắc OOP.
5. Không được phá vỡ tính bao đóng (Encapsulation).
6. Khởi tạo danh sách bằng ArrayList.
7. Giữ nguyên kiểu dữ liệu List<String>.
8. Trả về mã nguồn Java hoàn chỉnh sau khi sửa.
9. Giải thích ngắn gọn lý do lựa chọn giải pháp.

### Định dạng đầu ra

* Phần 1: Phân tích lỗi.
* Phần 2: Root Cause.
* Phần 3: Mã nguồn Java đã sửa trong khối code markdown.
* Phần 4: Giải thích giải pháp.

````

---

## 2. Mã nguồn Java hoàn chỉnh và an toàn

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {

    private final List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        users.add(user);
    }

    public List<String> getUsers() {
        return new ArrayList<>(users);
    }
}
````

### Giải thích

* `users` được khởi tạo trong constructor bằng `new ArrayList<>()`, tránh trạng thái `null`.
* Sử dụng `private` để đảm bảo tính bao đóng.
* Khai báo `final` giúp tránh việc tham chiếu danh sách bị gán lại ngoài ý muốn.
* Phương thức `getUsers()` trả về một bản sao (`new ArrayList<>(users)`) thay vì trả về trực tiếp danh sách nội bộ, giúp bảo vệ dữ liệu bên trong đối tượng.
* Khi gọi `addUser()`, danh sách đã được khởi tạo nên không còn phát sinh `NullPointerException`.
