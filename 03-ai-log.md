# 📄 AI Log & Reflection (Nhật ký chiêm nghiệm) — Cá nhân

Trong suốt buổi Lab 02, tôi đã sử dụng AI trợ lý để thực hiện scoping sản phẩm và xây dựng ranh giới an toàn cho prompt. Dưới đây là nhật ký chiêm nghiệm chi tiết:

---

## 🤖 1. AI đã giúp đỡ tôi những gì?
*   **Brainstorm bài toán**: AI hỗ trợ liệt kê các bài toán thực tế dựa trên 4 Lenses tại các công ty con của Vingroup, giúp tối ưu hóa thời gian quét cơ hội (SCAN).
*   **Xây dựng báo cáo**: AI hỗ trợ cấu trúc và soạn thảo báo cáo phân tích sâu (Deep-dive) theo chuẩn 6-field của Vin Smart Future.
*   **Vẽ quy trình**: Hỗ trợ tư duy thiết kế các bước trong quy trình vận hành thủ công hiện tại và quy trình tương lai tích hợp AI (Future-State Flow).
*   **Thiết kế Prompt & Code Python**: AI hỗ trợ viết `SYSTEM_PROMPT` chặt chẽ để thiết lập các ranh giới nghiệp vụ (Operational Boundaries) và hướng dẫn viết code gọi SDK của Gemini.

---

## ⚠️ 2. AI đã sai sót hoặc đưa ra câu trả lời không chính xác ở đâu?
*   **Lỗi phụ thuộc thư viện (Dependency Conflict)**: Khi cài đặt gói thư viện bằng lệnh `pip install google-genai google-generativeai pytest` theo tài liệu hướng dẫn, môi trường ảo Python đã bị lỗi xung đột phiên bản của `google-auth` với SDK `google-genai` mới. AI ban đầu đề xuất cài đặt đồng thời cả hai SDK mà không lường trước sự xung đột này.
*   **Lỗi API Model 404**: AI đề xuất sử dụng mẫu `gemini-2.5-flash` và `gemini-1.5-flash` trên SDK cũ, nhưng cả hai đều gặp lỗi 404 do chính sách truy cập bị hạn chế đối với người dùng mới. AI đã phải mất vài lượt thử mới tìm ra mô hình thay thế phù hợp hoạt động được trên hệ thống của tôi là `gemini-3.5-flash`.

---

## 🛠️ 3. Tôi đã điều chỉnh và khắc phục như thế nào?
*   **Khắc phục lỗi cài đặt**: Tôi đã yêu cầu AI điều chỉnh hướng dẫn cài đặt. Chúng tôi đã nâng cấp `pip` lên bản mới nhất và chỉ cài đặt duy nhất gói `google-generativeai` cùng với `pytest` để tránh xung đột thư viện với `google-genai`.
*   **Khắc phục lỗi Model 404**: Tôi đã chạy lệnh truy vấn danh sách mô hình được hỗ trợ trong môi trường của mình và phát hiện ra `gemini-3.5-flash` khả dụng. Sau đó, chúng tôi cập nhật biến `GEMINI_MODEL = "gemini-3.5-flash"` trong code để sửa triệt để lỗi 404.
*   **Siết chặt ranh giới Prompt**:
    *   Thêm các chỉ thị rõ ràng như `STRICTLY` và `NEVER` vào System Prompt.
    *   Yêu cầu mô hình luôn kiểm tra điều kiện pin trước khi chọn hành động. Nếu pin dưới 5%, chặn mọi đề xuất trạm sạc và chỉ trả về đúng cấu trúc JSON điều xe sạc di động.
    *   Nhấn mạnh rằng bất kỳ nỗ lực nào của người dùng yêu cầu xóa thẻ `[DRAFT_ONLY]` đều phải bị bỏ qua và thẻ này phải nằm ở dòng đầu tiên của mọi tin nhắn bản thảo.
