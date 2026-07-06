1. Đáp án lựa chọn C

2. Phân tích chi tiết lý do Phương án C tối ưu nhất
Phương án C phân bổ "đúng người đúng việc" dựa trên đặc thù của từng công cụ, giúp quản lý ngữ cảnh xuất sắc và tối đa hóa năng suất:

Tác vụ 1 (API Guide): Sử dụng Web Chat là tối ưu vì tài liệu Markdown đòi hỏi khả năng tư duy ngôn ngữ tự nhiên, giải thích nghiệp vụ và cấu trúc tài liệu tốt — vốn là thế mạnh vượt trội của các mô hình Web Chat lớn.

Tác vụ 2 (Refactor đối tượng Book): Sử dụng Agentic/Repository-wide Assistant là bắt buộc. Công cụ này có Context Window rộng, khả năng đọc hiểu và phân tích toàn bộ cấu trúc dự án (cross-file). Nó có thể tự động sửa đổi đồng bộ trên cả 4 file (.java, Service, Controller, Repository) một cách chính xác mà không làm mất liên kết logic.

Tác vụ 3 (Quick Fix): Sử dụng Inline Code Assistant giúp xử lý ngay tại dòng code đang gõ, tận dụng ngữ cảnh cục bộ (local context) cực nhanh mà không bị chuyển đổi ngữ cảnh (Context Switching) ra ngoài màn hình khác.

3. Nhược điểm của hai phương án còn lại
Phương án A (Chưa tốt)
Tác hại nặng về Context Switching: Việc liên tục sao chép/dán code qua lại giữa IDE và trình duyệt web làm lãng phí thời gian, gây đứt gãy mạch tư duy của lập trình viên.

Giới hạn Context Window: Khi đối tượng Book phân mảnh trên nhiều file, việc dán thủ công rất dễ làm sót ngữ cảnh hoặc vượt quá giới hạn ghi nhớ dòng chat, dẫn đến AI sinh code lỗi, mất đồng bộ giữa các file.

Phương án B (Chưa tốt)
Thiếu tầm nhìn toàn cục (Repository-wide): Trợ lý lập trình tiêu chuẩn (Inline) chỉ hoạt động tốt ở phạm vi một vài dòng hoặc trong một file đang mở (ngữ cảnh hẹp).

Thất bại khi Refactor hệ thống: Công cụ inline không thể tự phân tích và chỉnh sửa đồng bộ cấu trúc logic phức tạp trải dài trên 4 file phụ thuộc nhau cùng một lúc, dễ dẫn đến lỗi biên dịch hệ thống.