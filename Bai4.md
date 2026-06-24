BÀI 4: PHÂN TÍCH & LỰA CHỌN (PROMPT YÊU CẦU THÊM TEST CASE, KIỂM THỬ LOGIC)

1. Đáp án lựa chọn

Chọn: Phương án B

2. Phân tích lý do lựa chọn

Phương án B là tối ưu nhất vì chứa đầy đủ các thành phần quan trọng của một prompt kiểm thử:

Vai trò (Role): Chuyên gia kiểm thử phần mềm (Senior QA Engineer).
Mục tiêu (Goal): Viết unit test cho PasswordValidator.
Ràng buộc kỹ thuật: Sử dụng JUnit 5, Assertions, Parameterized Test.
Edge Cases rõ ràng: null, rỗng, khoảng trắng, quá ngắn, quá dài, thiếu chữ hoa, thiếu số, thiếu ký tự đặc biệt.
Định dạng đầu ra: Mã nguồn Java hoàn chỉnh kèm giải thích.

Prompt mô tả chi tiết các trường hợp biên nên giúp AI tạo bộ test đầy đủ, tăng độ bao phủ (Test Coverage) và giảm nguy cơ bỏ sót lỗi logic.

3. Lý do loại trừ các phương án khác
   Phương án A
   Quá chung chung.
   Không yêu cầu Parameterized Test.
   Không chỉ rõ các trường hợp biên cần kiểm thử.
   AI dễ sinh ra bộ test thiếu hoặc không đầy đủ.
   Phương án C
   Né tránh mục tiêu kiểm thử.
   Việc tối ưu regex không thay thế được Unit Test.
   Không đảm bảo chất lượng và độ tin cậy của mã nguồn.
4. Mã nguồn JUnit 5 Test Class
   import org.junit.jupiter.params.ParameterizedTest;
   import org.junit.jupiter.params.provider.NullAndEmptySource;
   import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.\*;

public class PasswordValidatorTest {

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@123",
            "Admin#2024",
            "Test$Pass1",
            "Secure%123A"
    })
    void shouldReturnTrueForValidPasswords(String password) {
        assertTrue(PasswordValidator.isValid(password));
    }

    @ParameterizedTest
    @NullAndEmptySource
    void shouldReturnFalseForNullOrEmptyPasswords(String password) {
        assertFalse(PasswordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Pass 123@",
            "Admin @123"
    })
    void shouldReturnFalseForPasswordsContainingSpaces(String password) {
        assertFalse(PasswordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Aa1@abc"
    })
    void shouldReturnFalseForTooShortPasswords(String password) {
        assertFalse(PasswordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Aa1@abcdefghijklmnopq"
    })
    void shouldReturnFalseForTooLongPasswords(String password) {
        assertFalse(PasswordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "password@123"
    })
    void shouldReturnFalseWhenMissingUppercase(String password) {
        assertFalse(PasswordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "PASSWORD@123"
    })
    void shouldReturnFalseWhenMissingLowercase(String password) {
        assertFalse(PasswordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@"
    })
    void shouldReturnFalseWhenMissingDigit(String password) {
        assertFalse(PasswordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password123"
    })
    void shouldReturnFalseWhenMissingSpecialCharacter(String password) {
        assertFalse(PasswordValidator.isValid(password));
    }

}
