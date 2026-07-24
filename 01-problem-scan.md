# 01 — Problem Scan (Bài cá nhân)

**Họ và tên:** _____________________
**MSSV:** _____________________

> File này thể hiện tư duy tìm kiếm bài toán cá nhân trước khi thảo luận nhóm, dựa trên **Phase 1 (SCAN)** và **Phase 2 (QUICK-ASSESS)** của `01-worksheet.md`.

---

# 🔍 Phase 1 — SCAN

Dùng **4 Lenses** (Lặp lại / Tốn thời gian / AI-upgrade / Stakeholder Pain) để quét qua hoạt động vận hành của các công ty thành viên Vingroup.

| # | Subsidiary | Lens | Mô tả ngắn bài toán |
|---|------------|------|---------------------|
| 1 | **Xanh SM (GSM)** | Stakeholder Pain | Khi pin xe điện xuống mức nguy cấp (< 5%), điều phối viên phải tự tra cứu thủ công trạm sạc gần nhất và quyết định có điều xe cứu hộ pin di động hay không — tài xế thường xuyên phàn nàn vì bị chỉ dẫn đến trạm quá xa trong lúc khẩn cấp. |
| 2 | **VinFast** | Lặp lại | Nhân viên hậu mãi phải đối chiếu thủ công log lỗi pin/BMS gửi về từ xe với danh sách lỗi đã biết (known-issues) để quyết định có cần triệu hồi kiểm tra hay không, lặp lại hàng trăm lần/ngày. |
| 3 | **Vinhomes** | Tốn thời gian | Bộ phận CSKH tòa nhà phải đọc và phân loại thủ công hàng trăm phản ánh/ngày trên App Vinhomes Resident (rò rỉ nước, ồn, gửi xe) trước khi route đến đúng bộ phận kỹ thuật xử lý, mất trung bình 10–15 phút/phản ánh. |
| 4 | **Vinmec** | AI-upgrade | Tổng đài đặt lịch khám hiện trả lời theo kịch bản cố định, không tự động gợi ý bác sĩ/khung giờ phù hợp với triệu chứng bệnh nhân mô tả, khiến bệnh nhân phải gọi lại nhiều lần để đổi lịch. |
| 5 | **Vinpearl / VinWonders** | Tốn thời gian | Nhân viên vận hành phải tổng hợp thủ công feedback khách hàng từ nhiều kênh (app, khảo sát giấy, mạng xã hội) sau mỗi ngày vận hành công viên để báo cáo lên quản lý, mất 1–2 tiếng cuối ca. |

---

# 🃏 Phase 2 — QUICK-ASSESS: 3 Quick Problem Cards

Top 3 bài toán được chọn từ bảng SCAN: **#1 (Xanh SM — Điều xe sạc pin khẩn cấp), #3 (Vinhomes — Phân loại phản ánh cư dân), #4 (Vinmec — Gợi ý lịch khám thông minh).**

## Card #1 — Xanh SM: Điều phối xe sạc pin khẩn cấp

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1                                        │
│                                                                │
│ Bài toán: Điều phối viên phải quyết định thủ công khi tài xế │
│ báo pin nguy cấp — chọn trạm sạc gần hay điều xe cứu hộ pin   │
│ di động.                                                      │
│ Công ty thành viên: [x] Xanh SM  [ ] VinFast  [ ] Vinhomes    │
│                      [ ] Vinmec  [ ] Khác_______________      │
│                                                                │
│ Ai đang đau (Actor)? Tài xế (lo lắng, chờ đợi) và Điều phối   │
│ viên (quá tải giờ cao điểm)                                   │
│                                                                │
│ Workflow thủ công hiện tại (4 bước):                          │
│   1. Tài xế gọi báo pin nguy cấp ──> 2. Điều phối viên tra    │
│   bản đồ tìm trạm sạc gần nhất ──> 3. Ước lượng khoảng cách   │
│   bằng mắt/kinh nghiệm ──> 4. Soạn tin nhắn chỉ đường hoặc    │
│   gọi đội cứu hộ pin di động                                  │
│                                                                │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2-3 (⏱ 8 phút/lượt,     │
│ dễ chỉ nhầm trạm quá xa so với mức pin còn lại)                │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-4 (tự động kiểm  │
│ tra ngưỡng pin, tính khoảng cách trạm, soạn draft tin nhắn/    │
│ lệnh điều xe cứu hộ)                                           │
│                                                                │
│ Đo thành công bằng gì (Metric có số)?                          │
│ Giảm thời gian ra quyết định điều phối từ 8 phút ──> dưới 1   │
│ phút, giảm 100% trường hợp chỉ dẫn trạm > 5km khi pin < 5%.   │
│                                                                │
│ Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent   │
└─────────────────────────────────────────────────────────────┘
```

## Card #2 — Vinhomes: Phân loại & định tuyến phản ánh cư dân

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2                                        │
│                                                                │
│ Bài toán: Phản ánh của cư dân trên App Vinhomes Resident bị   │
│ đọc và phân loại thủ công trước khi chuyển đến đúng bộ phận.  │
│ Công ty thành viên: [ ] VinFast  [ ] Xanh SM  [x] Vinhomes    │
│                      [ ] Vinmec  [ ] Khác_______________      │
│                                                                │
│ Ai đang đau (Actor)? Nhân viên CSKH tòa nhà (quá tải) và cư   │
│ dân (chờ phản hồi lâu)                                        │
│                                                                │
│ Workflow thủ công hiện tại (4 bước):                          │
│   1. Cư dân gửi phản ánh trên app ──> 2. Nhân viên CSKH đọc   │
│   và phân loại thủ công theo mức độ ưu tiên ──> 3. Tra cứu    │
│   đúng bộ phận kỹ thuật phụ trách ──> 4. Chuyển ticket và     │
│   soạn phản hồi xác nhận cho cư dân                            │
│                                                                │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2-3 (⏱ 12 phút/ticket,  │
│ hay phân loại sai mức độ ưu tiên vào giờ cao điểm)             │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-3 (tự động phân   │
│ loại mức độ ưu tiên + đúng bộ phận, soạn draft phản hồi)       │
│                                                                │
│ Đo thành công bằng gì (Metric có số)?                          │
│ Giảm thời gian xử lý ticket từ 12 phút ──> dưới 3 phút, tăng  │
│ tỷ lệ phân loại đúng bộ phận ngay từ lần đầu lên trên 90%.    │
│                                                                │
│ Quick Architecture: [ ] No AI  [x] Rule  [ ] LLM  [ ] Agent   │
└─────────────────────────────────────────────────────────────┘
```

## Card #3 — Vinmec: Gợi ý lịch khám thông minh

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3                                        │
│                                                                │
│ Bài toán: Tổng đài đặt lịch khám không tự gợi ý đúng          │
│ chuyên khoa/bác sĩ dựa trên mô tả triệu chứng của bệnh nhân.  │
│ Công ty thành viên: [ ] VinFast  [ ] Xanh SM  [ ] Vinhomes    │
│                      [x] Vinmec  [ ] Khác_______________      │
│                                                                │
│ Ai đang đau (Actor)? Nhân viên tổng đài (phải hỏi lại nhiều)  │
│ và bệnh nhân (phải gọi lại để đổi lịch)                        │
│                                                                │
│ Workflow thủ công hiện tại (4 bước):                          │
│   1. Bệnh nhân gọi mô tả triệu chứng ──> 2. Nhân viên tra     │
│   cứu thủ công chuyên khoa phù hợp ──> 3. Kiểm tra lịch trống │
│   của bác sĩ theo kinh nghiệm cá nhân ──> 4. Xác nhận lịch,   │
│   nhiều trường hợp bệnh nhân gọi lại đổi vì chọn sai khoa      │
│                                                                │
│ Bước nào tốn thời gian/lỗi nhất? Bước 2 (⏱ 5 phút/cuộc gọi,   │
│ tỷ lệ chọn sai chuyên khoa ước tính ~15%)                      │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2 (gợi ý chuyên     │
│ khoa/bác sĩ phù hợp dựa trên mô tả triệu chứng, có con người   │
│ xác nhận trước khi chốt lịch)                                 │
│                                                                │
│ Đo thành công bằng gì (Metric có số)?                          │
│ Giảm tỷ lệ đổi lịch do sai chuyên khoa từ 15% ──> dưới 5%,    │
│ giảm thời gian tư vấn chọn khoa từ 5 phút ──> dưới 2 phút.    │
│                                                                │
│ Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent   │
└─────────────────────────────────────────────────────────────┘
```
