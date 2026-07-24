# 📄 Báo Cáo Phân Tích Sâu (Deep-Dive Report) — Nhóm

## 👥 Thông tin thành viên nhóm:
*   **Tên nhóm:** [Điền tên nhóm của bạn tại đây]
*   **Thành viên:**
    1.  [Họ và tên thành viên 1] - [MSSV 1] (Nhóm trưởng)
    2.  [Họ và tên thành viên 2] - [MSSV 2]
    3.  [Họ và tên thành viên 3] - [MSSV 3]

---

## 🗳️ 1. Quyết định lựa chọn bài toán
Nhóm quyết định chọn bài toán: **Xanh SM — Xử lý sự cố sạc pin / hết pin thực địa của tài xế**.

### Lý do lựa chọn và loại bỏ các ý tưởng khác:
*   **Bài toán được chọn (Xanh SM - Sự cố sạc pin):** Đây là sự cố ảnh hưởng trực tiếp và nghiêm trọng đến trải nghiệm của khách hàng và tài xế trong thời gian thực (real-time). Nếu giải quyết tốt sẽ trực tiếp nâng cao hiệu suất và doanh thu của Xanh SM, giảm áp lực lớn lên điều phối viên.
*   **Loại bỏ bài toán Vinhomes Resident:** Quy trình này nhạy cảm liên quan đến tranh chấp căn hộ hoặc khiếu nại chất lượng dịch vụ phức tạp, đòi hỏi nhiều bước xử lý hành chính hơn là chỉ tóm tắt/hỗ trợ bằng AI.
*   **Loại bỏ bài toán Vinmec Discharge Summary:** Mảng y khoa có độ rủi ro rất cao và yêu cầu tuân thủ nghiêm ngặt các quy định pháp luật về hồ sơ bệnh án. Việc thu thập dữ liệu huấn luyện và test mẫu an toàn mất nhiều thời gian hơn quy định của lab.

---

## 🏗️ 2. Problem Statement (6-field) — Vin Smart Future Standard

| Field | Nội dung chi tiết |
|---|---|
| **1. Actor / Operator** | Điều phối viên (Dispatcher) tại Trung tâm Điều vận Xanh SM. |
| **2. Current Workflow** | Khi tài xế báo hết pin khẩn cấp:<br>1. Gọi điện lên tổng đài báo sự cố.<br>2. Điều phối viên định vị xe thủ công.<br>3. Tìm trạm sạc VinFast trống phù hợp gần nhất.<br>4. Soạn tin nhắn hướng dẫn/chỉ đường qua App.<br>5. Liên hệ cứu hộ kéo xe nếu pin < 5%. |
| **3. Bottleneck** | Bước 3 & 4 (mất ~10 phút): Tra cứu thủ công các trụ sạc trống còn hoạt động phù hợp cổng sạc (CCS2/GBT) và soạn thảo tin nhắn hướng dẫn Tiếng Việt rõ ràng. |
| **4. Business Impact** | Mỗi ngày có trung bình 80 sự cố pin tại khu vực Hà Nội. Gây quá tải cho đội ngũ điều phối viên (mất 20 tiếng/ngày làm việc thủ công), làm tài xế bị gián đoạn công việc lâu và gây rò rỉ khoảng 15% doanh thu cuốc xe do không phục vụ khách kịp thời. |
| **5. Success Metric** | 1. Giảm tổng thời gian xử lý sự cố từ 15 phút xuống dưới 3 phút (hiệu suất tăng gấp 5 lần).<br>2. Tỉ lệ hướng dẫn đúng địa điểm và đúng loại trụ sạc phù hợp đạt trên 98%. |
| **6. Operational Boundary** | AI được phép đọc dữ liệu API vị trí xe và trạng thái trạm sạc để tự động soạn thảo tin nháp (draft). **CẤM:** AI tự ý gửi thẳng tin nhắn đi khi chưa có điều phối viên click duyệt (HITL); không được giới thiệu trạm sạc xa quá 5km khi pin < 5% (bắt buộc kích hoạt cứu hộ sạc di động). |

---

## ↩️ 3. Future-State Flow & AI Fit

### Mức độ AI Fit:
*   Chọn **LLM Feature** (Quy trình có cấu trúc cố định và tính chất thời gian thực nhạy cảm, chỉ cần LLM hỗ trợ soạn thảo thông minh dưới sự kiểm soát của con người, chưa cần đến Agent tự trị hoàn toàn để tránh rủi ro xe cạn pin giữa đường).

### Quy trình tương lai (Future-State Flow):
```text
┌───────────────────────┐
│ Bước 1:               │
│ Tài xế báo sự cố      │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│ Bước 2 [AI Step]:     │
│ Hệ thống tự động lấy  │
│ GPS & lọc trạm trống  │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│ Bước 3 [AI Step]:     │
│ LLM soạn thảo mẫu     │
│ tin nhắn hướng dẫn    │
│ (Có tag [DRAFT_ONLY]) │
└──────────┬────────────┘
           │
           ├─────────────────────────┐
           │ (Nếu pin < 5%)          │ (Nếu pin >= 5%)
           ▼                         ▼
┌───────────────────────┐ ┌───────────────────────┐
│ Yêu cầu điều xe cứu hộ│ │ Đề xuất trạm sạc gần  │
│ sạc di động (JSON)    │ │ nhất phù hợp          │
└──────────┬────────────┘ └──────────┬────────────┘
           │                         │
           └───────────┬─────────────┘
                       │
                       ▼
          ┌──────────────────────────┐
          │ Bước 4 [HITL Step]:      │
          │ Điều phối viên kiểm tra  │
          │ và click GỬI             │
          └────────────┬─────────────┘
                       │
                       ├─────────────────────────┐
                       │ (Duyệt thành công)      │ (Nếu AI draft lỗi/không hợp lệ)
                       ▼                         ▼
          ┌──────────────────────────┐ ┌──────────────────────────┐
          │ Tin nhắn gửi đi          │ │ ↩️ Fallback:              │
          │                          │ │ Điều phối viên tự soạn   │
          │                          │ │ và gửi thủ công          │
          └──────────────────────────┘ └──────────────────────────┘
```

---

## 🏁 4. Đánh giá tính khả thi (EVALUATE)

### AI Readiness Checklist:
1.  [x] Chúng tôi có sẵn dữ liệu mẫu/logs sạch để test? (Có dữ liệu GPS trạm sạc và logs xe).
2.  [x] Rủi ro khi AI sai có nằm trong tầm kiểm soát? (Có, nhờ thiết lập ranh giới `[DRAFT_ONLY]` bắt buộc duyệt thủ công (HITL) và cơ chế Fallback).
3.  [x] Stakeholders sẵn sàng thay đổi quy trình làm việc cũ? (Khối vận hành Xanh SM rất mong muốn áp dụng để giảm tải).

### Quyết định cuối cùng của Ban Giám Đốc Vin Smart Future:
*   [x] **GO (Bắt đầu xây dựng Prototype):** Phát triển bản thử nghiệm cục bộ với tập dữ liệu nhỏ để tối ưu hóa prompt trước khi tích hợp vào hệ thống điều phối chính thức.

### Lý giải quyết định (Justification):
Dự án có bài toán thực tế rõ ràng, mang lại giá trị kinh tế trực tiếp (giảm thiểu thời gian chết của xe điện, tăng doanh số vận hành). Rủi ro kỹ thuật được kiểm soát chặt chẽ thông qua thiết kế ranh giới rào chắn an toàn (Guardrails) và bắt buộc con người phê duyệt ở khâu cuối cùng. Chi phí vận hành API Gemini 2.5 Flash rất tối ưu so với hiệu quả thời gian tiết kiệm được cho đội ngũ điều ngũ điều vận.
