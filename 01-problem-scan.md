# Phase 1 — SCAN & Phase 2 — QUICK-ASSESS

## 🔍 Phase 1 — SCAN (Cá nhân)

Dưới đây là danh sách 5 bài toán/bottleneck thực tế được phát hiện thông qua việc sử dụng **4 Lenses** quét qua hoạt động vận hành của các công ty thành viên Vingroup.

| # | Subsidiary | Lens | Mô tả ngắn bài toán |
|---|------------|------|---------------------|
| 1 | **Xanh SM** | Lặp lại | So khớp và phân bổ lại cuốc xe khi khách hàng yêu cầu thay đổi điểm đến giữa chừng. |
| 2 | **Xanh SM** | Tốn thời gian | Điều phối viên xử lý thủ công các phản hồi khẩn cấp từ tài xế về sự cố sạc pin hoặc va chạm thực địa (mất 15-20 min/lượt). |
| 3 | **VinFast** | Lặp lại | So khớp hóa đơn sạc điện và đối chiếu số liệu trạm sạc đối tác hằng tuần. |
| 4 | **Vinhomes** | AI-upgrade | Hệ thống phân loại và route tự động các phản hồi/khiếu nại của cư dân trên App Vinhomes Resident (CSKH phản hồi rập khuôn, mất 12 tiếng). |
| 5 | **Vinmec** | Pain từ người khác | Bác sĩ mất quá nhiều thời gian viết tóm tắt hồ sơ xuất viện (mất 20-30 phút/bệnh nhân, bác sĩ phàn nàn vì quá tải). |

---

## 🃏 Phase 2 — QUICK-ASSESS (Cá nhân)

Hoàn thiện **3 Quick Problem Cards** cho top 3 bài toán tiềm năng nhất từ danh sách quét trên.

### QUICK PROBLEM CARD #1: Xanh SM Xử lý sự cố sạc pin thực địa

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1                                       │
│                                                             │
│ Bài toán: Tài xế Xanh SM báo cáo sự cố sạc pin / hết pin    │
│ giữa đường cần điều phối cứu hộ hoặc trạm sạc gần nhất.     │
│ Công ty thành viên: [x] Xanh SM (GSM)                       │
│                                                             │
│ Ai đang đau (Actor)? Tài xế (chờ đợi), Điều phối viên        │
│                                                             │
│ Workflow thủ công hiện tại (5 bước):                        │
│   1. Tài xế gọi tổng đài điều vận báo hết pin               │
│   ──> 2. Điều phối viên tra cứu vị trí xe trên bản đồ       │
│   ──> 3. Tra cứu trạm sạc VinFast còn trụ trống             │
│   ──> 4. Soạn tin nhắn chỉ dẫn/đường đi gửi qua App tài xế  │
│   ──> 5. Liên hệ đội xe cứu hộ nếu xe đã cạn kiệt pin (<5%) │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 3-4 (⏱ 12 phút/lượt)  │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 3-4              │
│ (Tự động hóa lấy vị trí -> Tra cứu trạm trống -> Draft tin) │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                        │
│ Giảm thời gian xử lý sự cố từ 15 phút ──> dưới 3 phút.      │
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘
```

---

### QUICK PROBLEM CARD #2: Vinhomes Phân loại & Điều hướng phản ánh cư dân

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2                                       │
│                                                             │
│ Bài toán: Cư dân gửi khiếu nại qua App Vinhomes Resident    │
│ mất nhiều thời gian phân loại và điều phối thủ công.        │
│ Công ty thành viên: [x] Vinhomes                            │
│                                                             │
│ Ai đang đau (Actor)? Ban quản lý tòa nhà, cư dân Vinhomes   │
│                                                             │
│ Workflow thủ công hiện tại (4 bước):                        │
│   1. Cư dân gửi khiếu nại/yêu cầu lên App                   │
│   ──> 2. Nhân viên CSKH trung tâm đọc và phân loại thủ công │
│   ──> 3. Điều hướng yêu cầu về Ban quản lý tòa nhà cụ thể   │
│   ──> 4. Kỹ thuật viên/CSKH tòa nhà tiếp nhận và xử lý      │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2-3 (⏱ 30 phút/yêu cầu)│
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-3              │
│ (Phân loại tự động nội dung và gán nhãn phòng ban cần xử lý)│
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                        │
│ Tự động route chính xác 90% khiếu nại trong vòng dưới 1 phút.│
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘
```

---

### QUICK PROBLEM CARD #3: Vinmec Tự động hóa tóm tắt hồ sơ xuất viện

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3                                       │
│                                                             │
│ Bài toán: Bác sĩ tốn nhiều thời gian soạn thảo tóm tắt bệnh  │
│ án và hướng dẫn điều trị tại nhà cho bệnh nhân xuất viện.    │
│ Công ty thành viên: [x] Vinmec                              │
│                                                             │
│ Ai đang đau (Actor)? Bác sĩ (quá tải), Bệnh nhân (chờ lâu)  │
│                                                             │
│ Workflow thủ công hiện tại (4 bước):                        │
│   1. Bác sĩ tổng hợp kết quả lâm sàng, xét nghiệm trên EMR  │
│   ──> 2. Bác sĩ tự viết tóm tắt bệnh án xuất viện bằng tay   │
│   ──> 3. Viết đơn thuốc và hướng dẫn sinh hoạt/tái khám     │
│   ──> 4. In hồ sơ và ký xác nhận chuyển cho bệnh nhân       │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2-3 (⏱ 20 phút/lượt)   │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-3              │
│ (Trích xuất dữ liệu thô và sinh bản tóm tắt tự động)         │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                        │
│ Giảm thời gian soạn hồ sơ xuất viện từ 25 phút -> dưới 5 phút.│
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent │
└─────────────────────────────────────────────────────────────┘
```
