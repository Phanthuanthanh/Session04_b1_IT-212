# BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế prompt tối ưu hóa mã nguồn)

**Đáp án lựa chọn:** Phương án B

### 1. Phân tích chi tiết tại sao Phương án B là tối ưu nhất
Phương án B là một prompt hoàn hảo vì nó áp dụng đầy đủ và chặt chẽ cấu trúc 5 thành phần cốt lõi, giúp giới hạn không gian sáng tạo của AI để bám sát mục tiêu kỹ thuật:
* **Role (Vai trò):** *"Đóng vai trò là một Java Senior Developer"* - Thiết lập tiêu chuẩn đầu ra khắt khe, hướng AI sử dụng tư duy tối ưu hóa của kỹ sư bậc cao.
* **Goal (Mục tiêu):** *"Tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp... thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)"* - Định hướng rõ ràng giải pháp kỹ thuật cần sử dụng thay vì nói chung chung.
* **Context & Constraint (Ngữ cảnh & Ràng buộc):** *"Giữ nguyên logic nghiệp vụ ban đầu, không thay đổi kiểu dữ liệu, sử dụng Java 11"* - Đây là "chốt chặn" an toàn cực kỳ quan trọng, đảm bảo hàm sau khi sửa vẫn tương thích ngược 100% với hệ thống cũ và không sinh ra lỗi biên dịch hay lỗi logic Runtime.
* **Format (Định dạng):** *"Khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt"* - Giúp đầu ra rõ ràng, lập trình viên có thể copy ngay vào IDE và hiểu được ý đồ refactor của AI.

### 2. Phân tích lý do loại trừ các phương án còn lại
* **Phương án A (Quá mơ hồ):** Prompt này thiếu vắng hoàn toàn các thành phần ràng buộc. Từ "đẹp hơn" là một khái niệm mang tính chủ quan. AI có thể hiểu sai ý, dẫn đến việc chỉ căn lề lại code (format/indentation) hoặc tự ý viết lại theo một design pattern phức tạp không cần thiết, làm mất thời gian review của lập trình viên.
* **Phương án C (Sai lệch kỹ thuật / Định hướng ảo giác):** Phương án này mắc lỗi nghiêm trọng về mặt chuyên môn. **Java Stream API** được thiết kế để xử lý các luồng tập hợp dữ liệu (Collections, Arrays...), hoàn toàn không phù hợp để xử lý các biểu thức điều kiện toán học (boolean/arithmetic) đơn lẻ như trong bài. Việc ép AI dùng Stream API ở đây sẽ khiến mô hình bị "ảo giác" (hallucination), cố gắng nhồi nhét tạo ra một đoạn code vô lý, cồng kềnh, làm giảm hiệu năng hệ thống hoặc thậm chí không thể biên dịch được.