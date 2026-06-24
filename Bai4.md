# BÀI 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

## 1. Đáp án lựa chọn

**Chọn: Phương án B**

---

# 2. Phân tích chi tiết tại sao phương án B là tối ưu nhất

Phương án B là prompt tốt nhất vì cung cấp đầy đủ ngữ cảnh, vai trò, yêu cầu kỹ thuật và các trường hợp kiểm thử biên (Edge Cases), giúp AI sinh ra bộ Unit Test có độ bao phủ cao và sát yêu cầu nghiệp vụ.

Prompt này đáp ứng đầy đủ các thành phần của một Prompt Engineering chất lượng cao.

---

## 2.1. Role (Vai trò)

Prompt yêu cầu AI:

```text
Hãy đóng vai trò là một chuyên gia kiểm thử phần mềm
(Senior QA Engineer)
```

Điều này giúp AI:

* Tư duy theo hướng kiểm thử chuyên nghiệp.
* Ưu tiên độ bao phủ test.
* Tập trung vào Edge Cases.
* Tạo test case sát thực tế hơn.

---

## 2.2. Context (Ngữ cảnh)

Prompt mô tả rõ:

```text
Kiểm thử class PasswordValidator
```

với các quy tắc:

* Độ dài từ 8 đến 20 ký tự.
* Có ít nhất một chữ hoa.
* Có ít nhất một chữ thường.
* Có ít nhất một chữ số.
* Có ít nhất một ký tự đặc biệt.

AI hiểu chính xác nghiệp vụ cần kiểm tra.

---

## 2.3. Task (Nhiệm vụ)

Prompt yêu cầu:

```text
Viết Unit Test bằng JUnit 5
```

và:

```text
Sử dụng Assertions
```

AI biết chính xác framework và kỹ thuật cần dùng.

---

## 2.4. Constraint (Ràng buộc)

Đây là điểm mạnh nhất của phương án B.

Prompt yêu cầu:

```text
Sử dụng Parameterized Test
```

cụ thể:

```java
@ParameterizedTest
@ValueSource
```

Điều này giúp:

* Tránh lặp code.
* Dễ mở rộng test.
* Đúng chuẩn JUnit 5.

---

Prompt còn yêu cầu bao phủ toàn bộ Edge Cases:

### Null

```java
null
```

### Chuỗi rỗng

```java
""
```

### Chứa khoảng trắng

```java
"Password 123@"
```

### Quá ngắn

```java
"Abc1@xy"
```

(7 ký tự)

### Quá dài

```java
"Abcdefghijklmnopqrstu1@"
```

(21 ký tự)

### Thiếu chữ hoa

```java
"password1@"
```

### Thiếu chữ thường

```java
"PASSWORD1@"
```

### Thiếu số

```java
"Password@"
```

### Thiếu ký tự đặc biệt

```java
"Password1"
```

=> Bao phủ gần như toàn bộ không gian lỗi.

---

## 2.5. Output Format

Prompt yêu cầu:

```text
Trình bày dưới dạng mã nguồn Java JUnit 5 hoàn chỉnh
```

và:

```text
Giải thích bằng tiếng Việt
```

Kết quả đầu ra dễ sử dụng và dễ đánh giá.

---

# 3. Vai trò của Parameterized Test

Thay vì viết:

```java
@Test
void test1(){}

@Test
void test2(){}

@Test
void test3(){}
```

Ta có thể viết:

```java
@ParameterizedTest
@ValueSource(...)
```

Ưu điểm:

* Giảm lặp code.
* Dễ bảo trì.
* Dễ bổ sung test case mới.
* Đúng chuẩn kiểm thử hiện đại.

---

# 4. Phân tích lý do loại trừ các phương án còn lại

## Phương án A

### Nội dung

```text
Hãy viết unit test cho class PasswordValidator của tôi,
test các trường hợp mật khẩu hợp lệ và không hợp lệ.
```

### Nhược điểm

#### Thiếu vai trò

Không chỉ định:

```text
Senior QA Engineer
```

AI có thể suy nghĩ như lập trình viên thay vì kiểm thử viên.

---

#### Thiếu Edge Cases

Không yêu cầu kiểm tra:

* Null
* Empty
* Quá ngắn
* Quá dài
* Khoảng trắng

AI rất dễ bỏ sót.

---

#### Không yêu cầu Parameterized Test

AI có thể sinh:

```java
@Test
@Test
@Test
```

lặp lại nhiều code.

---

#### Không quy định JUnit 5

AI có thể dùng:

```java
JUnit 4
```

hoặc framework khác.

---

### Kết luận

Prompt A quá chung chung và không đảm bảo độ bao phủ kiểm thử.

---

## Phương án C

### Nội dung

```text
Hãy viết lại hàm PasswordValidator sử dụng regex ngắn hơn
để tôi không phải viết unit test.
```

### Nhược điểm

#### Sai mục tiêu bài toán

Đề bài yêu cầu:

```text
Viết Unit Test
```

Prompt C lại yêu cầu:

```text
Không cần Unit Test
```

---

#### Vi phạm nguyên tắc kiểm thử

Dù regex có tốt đến đâu vẫn phải kiểm thử.

Không có kiểm thử đồng nghĩa:

* Không phát hiện lỗi hồi quy.
* Không xác minh nghiệp vụ.
* Không đảm bảo chất lượng.

---

#### Không tạo ra bộ Test Case

Không đáp ứng yêu cầu đề bài.

---

### Kết luận

Prompt C hoàn toàn không phù hợp.

---

# 5. Mã nguồn JUnit 5 Test Class do AI sinh ra

## PasswordValidatorTest.java

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator validator =
            new PasswordValidator();

    // =========================
    // VALID PASSWORDS
    // =========================

    @ParameterizedTest
    @ValueSource(strings = {
            "Password1@",
            "Admin123#",
            "Welcome9$",
            "Java2025%",
            "StrongPass1@"
    })
    void shouldAcceptValidPasswords(
            String password
    ) {
        assertTrue(
                validator.isValid(password)
        );
    }

    // =========================
    // NULL & EMPTY
    // =========================

    @ParameterizedTest
    @NullAndEmptySource
    void shouldRejectNullOrEmptyPasswords(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    // =========================
    // TOO SHORT
    // =========================

    @ParameterizedTest
    @ValueSource(strings = {
            "Ab1@xyz"
    })
    void shouldRejectTooShortPassword(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    // =========================
    // TOO LONG
    // =========================

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefghijklmnopqrstu1@"
    })
    void shouldRejectTooLongPassword(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    // =========================
    // MISSING UPPERCASE
    // =========================

    @ParameterizedTest
    @ValueSource(strings = {
            "password1@",
            "welcome9#"
    })
    void shouldRejectPasswordWithoutUppercase(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    // =========================
    // MISSING LOWERCASE
    // =========================

    @ParameterizedTest
    @ValueSource(strings = {
            "PASSWORD1@",
            "ADMIN123#"
    })
    void shouldRejectPasswordWithoutLowercase(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    // =========================
    // MISSING DIGIT
    // =========================

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@",
            "Welcome#"
    })
    void shouldRejectPasswordWithoutDigit(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    // =========================
    // MISSING SPECIAL CHARACTER
    // =========================

    @ParameterizedTest
    @ValueSource(strings = {
            "Password1",
            "Welcome99"
    })
    void shouldRejectPasswordWithoutSpecialCharacter(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    // =========================
    // CONTAINS WHITESPACE
    // =========================

    @ParameterizedTest
    @ValueSource(strings = {
            "Password 1@",
            "Admin 123#",
            " Welcome1@"
    })
    void shouldRejectPasswordContainingWhitespace(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    // =========================
    // EDGE CASES
    // =========================

    @Test
    void shouldAcceptPasswordLengthExactly8() {

        assertTrue(
                validator.isValid("Abcd1@xy")
        );
    }

    @Test
    void shouldAcceptPasswordLengthExactly20() {

        assertTrue(
                validator.isValid("Abcdefghijklmnop1@X")
        );
    }
}
```

---

# 6. Kết luận

Phương án B là lựa chọn tối ưu nhất vì:

* Xác định rõ vai trò QA Engineer.
* Chỉ định JUnit 5.
* Bắt buộc dùng Parameterized Test.
* Bao phủ đầy đủ Edge Cases.
* Có yêu cầu định dạng đầu ra rõ ràng.
* Giúp AI sinh ra bộ Unit Test có độ bao phủ cao và sát thực tế phát triển phần mềm doanh nghiệp.

Vì vậy, **đáp án chính xác là Phương án B**.
