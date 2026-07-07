# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa (Dạng Phân tích)

## 1. Đáp án phương án được chọn
**Phương án B** là phương án tối ưu nhất.
*(Khởi tạo workspace trong Antigravity, index toàn bộ thư mục Guai-api. Sử dụng prompt: "Act as a System Analyst. Đọc toàn bộ luồng xử lý từ API endpoint /api/v1/checkout...)*

## 2. Phân tích lý do chọn và lý do loại trừ

### Lý do chọn Phương án B (Antigravity Workspace Indexing):
- **Hiểu biết ngữ cảnh toàn cục (Global Context Awareness):** Antigravity có khả năng index toàn bộ codebase, cho phép nó tự động truy vết luồng dữ liệu (Data Flow) từ `Controller` -> `Service` -> `Repository` và các `Security Filter` mà không cần con người mớm từng đoạn.
- **Tính chính xác và Toàn vẹn:** Việc AI tự đọc các file giúp tránh sai sót do con người (như copy thiếu file, copy nhầm thứ tự), đảm bảo tài liệu SRS tổng hợp phản ánh chính xác 100% logic hiện tại của hệ thống.
- **Tiết kiệm thời gian (Automation):** Thay vì thao tác thủ công, chỉ cần một Mega-Prompt với vai trò rõ ràng, Antigravity sẽ tự động hóa hoàn toàn quy trình phân tích và viết tài liệu.

### Lý do loại trừ Phương án A (VSCode + Copilot Chat):
- **Phân mảnh ngữ cảnh (Context Fragmentation):** Copilot khi được yêu cầu "Giải thích đoạn code này" qua bôi đen sẽ chỉ có ngữ cảnh cục bộ (Local Context). Nó không biết các thành phần khác tương tác với đoạn mã đó như thế nào.
- **Lắp ghép thủ công dễ sai sót:** Việc con người phải đọc 5-10 phản hồi rời rạc của Copilot và tự tổng hợp lại thành một luồng thanh toán hoàn chỉnh tiềm ẩn rủi ro sai sót logic nghiệp vụ rất cao.

### Lý do loại trừ Phương án C (Copy Paste thủ công vào Web LLM):
- **Rủi ro tràn cửa sổ ngữ cảnh (Context Limit / Token Limit):** Copy 5 file Java cùng lúc có thể khiến nội dung quá dài. Các mô hình LLM trên web có thể bị trôi ngữ cảnh, dẫn đến hiện tượng "hallucination" (ảo giác) - bịa ra logic không có trong code hoặc quên mất các hàm ở phần đầu.
- **Rủi ro rò rỉ dữ liệu (Data Privacy):** Copy mã nguồn của công ty dán vào các công cụ public web AI tiềm ẩn nguy cơ bảo mật. Trong khi đó, dùng Antigravity trong môi trường Workspace có khả năng kiểm soát dữ liệu tốt hơn.
- **Thiếu cập nhật (Static Snapshot):** Nếu trong quá trình viết tài liệu có một file code thay đổi, bạn phải copy lại từ đầu. Workspace của Antigravity đồng bộ trực tiếp với file trên ổ cứng.
