🔍 Phase 1 — SCAN (Cá nhân)
Danh sách 5 bài toán/bottleneck thực tế hoàn toàn mới áp dụng 4 Lenses:

#	Subsidiary	Lens	Mô tả ngắn bài toán
1	VinFast	Repetitive (Lặp lại)	Tự động phân loại & định tuyến thông báo cảnh báo suy giảm sức khỏe pin (Battery SOH Alert) từ dữ liệu telemetry xe điện VinFast về Xưởng dịch vụ phù hợp.
2	Xanh SM	Time-consuming (Tốn thời gian)	Thẩm định và tự động phân xử khiếu nại chênh lệch cước phí / phạt hủy chuyến sai quy định do lỗi định vị GPS hoặc kẹt xe bất khả kháng.
3	Vinhomes	Stakeholder Pain (Pain từ người khác)	Trợ lý ghi nhận vi phạm trật tự đô thị (đỗ xe sai vị trí, tiếng ồn đêm, xả rác), hỗ trợ Đội An ninh lập biên bản nhắc nhở tự động.
4	Vinmec	AI-upgrade (Nâng cấp AI)	Trợ lý AI cá nhân hóa hướng dẫn chuẩn bị trước phẫu thuật/xét nghiệm và theo dõi chỉ số sinh hiệu sau khi ra viện cho bệnh nhân.
5	Vinpearl / VinWonders	Time-consuming (Tốn thời gian)	Tự động tiếp nhận & xử lý hàng loạt yêu cầu đổi lịch phòng/hoàn vé VinWonders do thiên tai, bão lũ hoặc sự kiện thời tiết bất lợi.
🃏 Phase 2 — QUICK-ASSESS (Cá nhân)
QUICK PROBLEM CARD #1: VinFast — Dự đoán & Định tuyến Bảo trì Pin EV
text


┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1                                       │
│                                                             │
│ Bài toán: Tự động trích xuất lỗi Telemetry pin xe điện,      │
│ đánh giá mức độ rủi ro pin và đặt lịch bảo trì tại Xưởng.   │
│ Công ty thành viên: [x] VinFast                             │
│                                                             │
│ Ai đang đau (Actor)? Chủ xe VF (lo lắng), Kỹ thuật viên Xưởng│
│                                                             │
│ Workflow thủ công hiện tại (5 bước):                        │
│   1. Xe gửi cảnh báo SOH Pin về Server                      │
│   ──> 2. Nhân viên tổng đài đọc dữ liệu thô (DTC log)        │
│   ──> 3. Gọi điện cảnh báo cho chủ xe                       │
│   ──> 4. Kiểm tra lịch trống của Xưởng dịch vụ gần nhất     │
│   ──> 5. Tạo lịch hẹn bảo trì trên phần mềm CRM             │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2-4 (⏱ 18 phút/xe)    │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-4              │
│ (Đọc DTC Log -> Đánh giá mức ưu tiên -> Gợi ý Xưởng & Lịch) │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                        │
│ Giảm thời gian xử lý cảnh báo pin từ 18 phút ──> dưới 2 phút;│
│ Tự động định tuyến đúng Xưởng dịch vụ đạt 95%.              │
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘
QUICK PROBLEM CARD #2: Xanh SM — Thẩm định Tranh chấp Cước phí & Hủy chuyến
text


┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2                                       │
│                                                             │
│ Bài toán: Tự động đối soát GPS/Log chuyến đi để xử lý khiếu  │
│ nại cước phí & tiền phạt hủy chuyến của Khách hàng/Tài xế.  │
│ Công ty thành viên: [x] Xanh SM (GSM)                       │
│                                                             │
│ Ai đang đau (Actor)? Tài xế Xanh SM, Điện thoại viên CSKH   │
│                                                             │
│ Workflow thủ công hiện tại (4 bước):                        │
│   1. Tiếp nhận Ticket khiếu nại cước/phạt từ App           │
│   ──> 2. CSKH mở phần mềm tra cứu bản đồ hành trình GPS     │
│   ──> 3. Tính toán thủ công quãng đường phát sinh do kẹt xe │
│   ──> 4. Ra quyết định hoàn tiền hoặc giữ nguyên cước       │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2-3 (⏱ 15 phút/vé)    │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-3              │
│ (Trích xuất log GPS -> Phân tích lý do -> Đề xuất phương án)│
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                        │
│ Xử lý tự động 75% khiếu nại cước phí dưới 30 giây;           │
│ Giảm thời gian giải quyết tranh chấp từ 15 min ──> under 2min│
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘
QUICK PROBLEM CARD #3: Vinpearl — Xử lý Đổi lịch & Bồi thường do Thời tiết
text


┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3                                       │
│                                                             │
│ Bài toán: Tự động hóa tiếp nhận & xử lý yêu cầu đổi ngày    │
│ đặt phòng / vé VinWonders do ảnh hưởng bão lũ khẩn cấp.     │
│ Công ty thành viên: [x] Vinpearl / VinWonders               │
│                                                             │
│ Ai đang đau (Actor)? Du khách (lo lắng), CSKH Vinpearl      │
│                                                             │
│ Workflow thủ công hiện tại (4 bước):                        │
│   1. Du khách gửi email/yêu cầu hủy/đổi lịch do bão         │
│   ──> 2. CSKH tra cứu xác minh thông tin dự báo thời tiết    │
│   ──> 3. Kiểm tra điều kiện chính sách bồi hoàn thiên tai   │
│   ──> 4. Soạn phản hồi & thay đổi ngày trên Opera PMS       │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2-3 (⏱ 25 phút/yêu cầu)│
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-3              │
│ (Đối chiếu dữ liệu bão -> Áp dụng policy -> Dự thảo phản hồi)│
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                        │
│ Rút ngắn thời gian xử lý yêu cầu đổi lịch từ 25 min -> 3 min;│
│ Tự động giải tỏa 80% lượt nghẽn tổng đài mùa bão lũ.        │
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘