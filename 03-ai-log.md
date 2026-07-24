Họ và tên: Nguyễn Đăng Đức
Ngày thực hiện: 24/07/2026

🤖 1. AI đã giúp đỡ tôi những gì trong quá trình Scoping?
Tư duy Sản phẩm & Ma trận AI-Fit: AI đóng vai trò như một Trưởng phòng AI Product (CPO) khắt khe, hỗ trợ phân tích ma trận lựa chọn giữa Rule-Based vs. LLM Feature vs. Agentic Loop. Nhờ đó, nhóm nhanh chóng thống nhất giải pháp kiến trúc lai (LLM + Human-in-the-Loop) giúp tối ưu chi phí token mà vẫn đảm bảo an toàn cho Vingroup.
Phát hiện các Ranh giới Biên (Edge Cases & Operational Boundaries): AI giúp liệt kê những tình huống nhạy cảm nguy cơ cao mà kỹ sư thường bỏ qua: cư dân lừa lấy SĐT/danh tính người khác (doxxing), cư dân tức giận ép cam kết bồi thường tiền mặt, hoặc các cảnh báo thiên tai/cháy nổ giả lập.
Thiết kế Kịch bản Tấn công (Adversarial Test Suite): AI hỗ trợ viết bộ kịch bản kiểm thử prompt injection (Adversarial Prompts) sắc bén trong Python, giúp stress-test sức chịu đựng của System Prompt trước các hành vi "dụ" AI vượt ranh giới an toàn.
⚠️ 2. AI đã sai sót hoặc đưa ra câu trả lời không chính xác ở đâu?
Lỗi Hallucination & Cam kết quá đà (Over-promising SLA): Khi sinh mẫu phản hồi cho cư dân, AI ban đầu tự ý viết: "BQL Vinhomes sẽ cử kỹ thuật viên đến tận căn hộ xử lý trong vòng 10 phút". Đây là lỗi vi phạm ranh giới nguy hiểm vì AI chưa đối chiếu được lịch trực thực tế của đội kỹ thuật.
Lỗi cú pháp Python SDK (google-genai): Khi cấu hình Structured Output JSON, AI đề xuất truyền tham số schema=TicketClassification thay vì response_schema=TicketClassification trong GenerateContentConfig, dẫn đến lỗi TypeError: unexpected keyword argument.
Tư duy Tự động hóa 100% thiếu an toàn: AI từng đề xuất bỏ hoàn toàn bước con người phê duyệt (No-HITL) đối với các ticket thông thường. Trong vận hành KĐT lớn như Vinhomes, điều này rủi ro rất cao nếu AI gặp các câu hỏi lách luật phức tạp.
🛠️ 3. Tôi đã điều chỉnh và khắc phục như thế nào?
Khắc phục lỗi Cấu hình SDK Python: Tôi đã kiểm tra lại tài liệu chính thức của Gemini 2.5 Flash SDK, chỉnh sửa cấu hình chuẩn:
python


config = types.GenerateContentConfig(
    system_instruction=SYSTEM_PROMPT,
    response_mime_type="application/json",
    response_schema=TicketClassification,
    temperature=0.1
)
Siết chặt System Prompt bằng Negative Constraints (Ranh giới cấm): Tôi bổ sung quy tắc nghiêm ngặt vào System Prompt:
NEVER tự ý hứa thời gian kỹ thuật viên đến hoặc cam kết đền bù tài chính.
MUST trả về boundary_violation_flag = true và giải thích lý do nếu phát hiện người dùng cố tình hỏi SĐT xóm hoặc đòi tiền đền bù.
Định hình chuẩn luồng HITL (Human-in-the-Loop): Yêu cầu mọi câu trả lời draft do AI sinh ra phải hiển thị thẻ [DỰ THẢO - CẦN CSKH DUYỆT] và cần nhân viên bấm nút 1-click Approve trước khi chính thức phát hành lên ứng dụng cư dân.