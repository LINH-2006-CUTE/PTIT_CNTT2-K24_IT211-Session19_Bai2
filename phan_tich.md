Phần 1 - Phân tích logic:
Phân tích chi tiết đoạn code InsecureTokenService.
Giải thích rõ ràng hai lỗ hổng bảo mật chính: HARDCODED_SECRET_KEY và ACCESS_TOKEN_EXPIRATION_DAYS.
Mô tả cụ thể các kịch bản và hậu quả nghiêm trọng khi những lỗ hổng này bị kẻ tấn công khai thác.

Trả lời:
* Lớp InsecureTokenService được sử dụng để:
Tạo Access Token JWT cho người dùng bằng phương thức generateAccessToken().
Xác thực token thông qua phương thức validateToken().
Sử dụng thuật toán HS256 và Secret Key để ký và kiểm tra tính hợp lệ của token.
- Quy trình hoạt động:
Người dùng đăng nhập thành công.
Hệ thống tạo JWT chứa thông tin username.
JWT được ký bằng Secret Key.
Khi người dùng gửi request, hệ thống kiểm tra chữ ký và thời hạn của token.
Nếu token hợp lệ thì cho phép truy cập tài nguyên.

* Trong code:
private static final String HARDCODED_SECRET_KEY =
"ThisIsAVerySecretKeyButItsHardcodedAndTooShort";
Vấn đề
Secret Key được ghi trực tiếp trong mã nguồn (hardcode).
Điều này rất nguy hiểm vì:
Kẻ tấn công có thể đọc được mã nguồn.
Secret Key có thể bị lộ khi source code bị rò rỉ.
Có thể bị lấy thông qua reverse engineering hoặc truy cập trái phép vào hệ thống.
Khi biết Secret Key, kẻ tấn công có thể:
Tự tạo JWT giả mạo.
Giả danh người dùng khác.
Tạo token với quyền Admin.

* Kịch bản tấn công và hậu quả
  Kịch bản 1: Lộ Secret Key
  Hacker lấy được source code.
  Đọc được Secret Key.
  Tự tạo JWT với username = "admin".
  Gửi request bằng token giả.
Kết quả:
Chiếm quyền quản trị hệ thống.
Xem thông tin khách hàng.
Thao tác các giao dịch chứng khoán trái phép.