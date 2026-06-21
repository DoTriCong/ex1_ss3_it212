# BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

**Đáp án lựa chọn:** **B**

---

## Phân tích chi tiết phương án B
Phương án B là tối ưu nhất vì nó áp dụng đầy đủ **5 thành phần cốt lõi của Prompt**:

- **Role (Vai trò):** "Hãy đóng vai trò là một Java Developer chuyên nghiệp" → xác định rõ AI phải hành xử như một lập trình viên có chuyên môn.
- **Goal (Mục tiêu):** "Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)" → mục tiêu cụ thể, rõ ràng.
- **Context (Ngữ cảnh):** "Dự án sử dụng Spring Boot 3.x và Java 17" → cung cấp bối cảnh công nghệ chính xác để AI sinh code phù hợp.
- **Constraint (Ràng buộc):** "Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder" → ràng buộc nghiệp vụ và kỹ thuật chi tiết.
- **Format (Định dạng):** "Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước" → định dạng đầu ra rõ ràng, dễ đọc và dễ hiểu.

Nhờ có đủ 5 thành phần, AI sẽ sinh ra mã nguồn chuẩn xác ngay từ lần đầu, hạn chế việc phải chỉnh sửa thủ công.

---

## Tại sao phương án A chưa đạt chuẩn
- **Role:** Không xác định rõ vai trò AI.
- **Goal:** Mục tiêu mơ hồ ("xử lý đăng ký tài khoản").
- **Context:** Không nêu rõ phiên bản Java/Spring Boot.
- **Constraint:** Chỉ nhắc chung chung "mã hóa mật khẩu" và "kiểm tra email tồn tại", thiếu chi tiết về cách thực hiện và ngoại lệ.
- **Format:** Không yêu cầu định dạng cụ thể, dễ dẫn đến code thiếu chú thích hoặc không chuẩn cấu trúc.

→ Hệ quả: AI có thể sinh code sơ sài, thiếu chi tiết, cần chỉnh sửa nhiều.

---

## Tại sao phương án C chưa đạt chuẩn
- **Role:** Không xác định vai trò AI.
- **Goal:** Mục tiêu chỉ là "tạo hàm đăng ký tài khoản", chưa rõ class, chưa rõ cấu trúc.
- **Context:** Không nêu rõ môi trường công nghệ (Java 17, Spring Boot 3.x).
- **Constraint:** Có ràng buộc kiểm tra email và ném lỗi, nhưng thiếu yêu cầu mã hóa mật khẩu.
- **Format:** Chỉ yêu cầu "code Java", không có hướng dẫn về chú thích hay cấu trúc OOP.

→ Hệ quả: AI có thể sinh code thiếu nghiệp vụ quan trọng (mã hóa mật khẩu), không có chú thích, không chuẩn OOP.

---

## Kết luận
Phương án B là lựa chọn đúng đắn nhất vì nó **áp dụng đầy đủ 5 thành phần Prompt (Role, Goal, Context, Constraint, Format)**, đảm bảo AI sinh mã nguồn chuẩn xác, đầy đủ nghiệp vụ và dễ hiểu ngay từ lần đầu.
