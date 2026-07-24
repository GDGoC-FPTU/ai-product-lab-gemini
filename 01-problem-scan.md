# 🔍 Phase 1 — SCAN (Cá nhân, 20 min)

Hãy sử dụng **4 Lenses** dưới đây để quét qua hoạt động vận hành của các công ty thành viên Vingroup. Ghi lại **ít nhất 5 bài toán/bottleneck** thực tế.

### 4 Lenses tìm bài toán AI cho Vingroup:
1. **Lặp lại (Repetitive):** Tác vụ lặp đi lặp lại nhiều lần hằng ngày.
2. **Tốn thời gian (Time-consuming):** Tác vụ ngốn thời gian xử lý thủ công của nhân viên.
3. **AI có thể tốt hơn (AI-upgrade):** Dịch vụ khách hàng hiện tại còn chậm hoặc phản hồi rập khuôn.
4. **Pain từ người khác (Stakeholder Pain):** Bottleneck khiến khách hàng hoặc nhân viên thực địa phàn nàn.

### 📝 List bài toán của tôi:
| # | Subsidiary | Lens | Mô tả ngắn bài toán |
|---|------------|------|---------------------|
| 1 | VinFast | Lặp lại (Repetitive) | Kiểm định ngoại quan (Visual Inspection) bằng mắt thường tại xưởng sơn và lắp ráp dễ sót lỗi do mệt mỏi. |
| 2 | VinFast | Tốn thời gian (Time-consuming) | Kỹ thuật viên Xưởng dịch vụ mất quá nhiều thời gian tra cứu hàng ngàn trang tài liệu PDF kỹ thuật để xử lý mã lỗi (DTC). |
| 3 | VinFast | AI có thể tốt hơn (AI-upgrade) | Thẩm định thủ công hồ sơ và hình ảnh bảo hành (Warranty Claims) từ đại lý, dễ rò rỉ chi phí do duyệt nhầm hoặc gian lận hình ảnh. |
| 4 | VinFast | Pain từ người khác (Stakeholder Pain) | Phân bổ linh kiện thay thế (Spare Parts) sai lệch, khiến khách hàng phải để xe nằm xưởng nhiều tuần chờ vật tư. |
| 5 | VinFast | Lặp lại / Tốn thời gian | Lập lịch bảo trì thiết bị trong xưởng sản xuất theo lịch cố định thay vì theo dõi tình trạng thực tế, gây rủi ro downtime dây chuyền. |

---

# 🃏 Phase 2 — QUICK-ASSESS (Cá nhân, 30 min)

Chọn **top 3 bài toán** từ danh sách trên và hoàn thiện **3 Quick Problem Cards** dưới đây.

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #1: Visual Inspection                    │
│                                                             │
│ Bài toán (1 câu): Tự động phát hiện lỗi bề mặt (xước, bụi   │
│ sơn, khe hở) trên xe tại xưởng bằng Computer Vision.        │
│                                                             │
│ Công ty thành viên: [x] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [ ] Khác (Ghi rõ)________  │
│                                                             │
│ Ai đang đau (Actor)? Công nhân KCS (Kiểm tra chất lượng).   │
│                                                             │
│ Workflow thủ công hiện tại (3-5 bước):                      │
│   1. Xe vào trạm ──> 2. KCS dùng đèn soi ──> 3. Đánh dấu lỗi│
│   ──> 4. Ghi nhận hệ thống ──> 5. Đẩy đi sửa.               │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Soi bằng mắt (⏱ 3-5 p/xe)  │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2 & 3. Trạm      │
│ camera dùng Vision Transformers (ViT) quét toàn bộ xe       │
│ realtime và highlight vị trí lỗi trên màn hình.             │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│   Giảm thời gian soi lỗi từ 5 min ──> under 30 seconds/xe.  │
│   Tỷ lệ lọt lỗi (False Negative) giảm xuống < 1%.           │
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [ ] LLM  [x] Agent │
└─────────────────────────────────────────────────────────────┘
```

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2: Agentic RAG cho Tài liệu kỹ thuật    │
│                                                             │
│ Bài toán (1 câu): Rút ngắn thời gian tra cứu tài liệu sửa   │
│ chữa cho KTV thông qua trợ lý ảo truy xuất dữ liệu động.    │
│                                                             │
│ Công ty thành viên: [x] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [ ] Khác (Ghi rõ)________  │
│                                                             │
│ Ai đang đau (Actor)? Kỹ thuật viên tại xưởng & Cố vấn từ xa.│
│                                                             │
│ Workflow thủ công hiện tại (3-5 bước):                      │
│   1. Đọc mã DTC ──> 2. Mở kho PDF ──> 3. Tìm dòng xe ──>    │
│   4. Đọc, đối chiếu sơ đồ ──> 5. Thực hiện sửa chữa.        │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Tìm file và mò trang       │
│ tài liệu (⏱ 10-15 phút/lượt).                               │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2 & 3.           │
│ Hệ thống Agentic RAG sẽ nhận query, tự động đọc, trích      │
│ xuất sơ đồ/quy trình chính xác từ kho tài liệu khổng lồ.    │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│   Giảm thời gian tra cứu từ 15 min ──> under 1 min/lượt.    │
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [ ] LLM  [x] Agent │
└─────────────────────────────────────────────────────────────┘
```

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #3: Multimodal Warranty Claims           │
│                                                             │
│ Bài toán (1 câu): Thẩm định tự động tính hợp lệ của hồ sơ   │
│ và hình ảnh bảo hành để chống gian lận và tăng tốc duyệt.   │
│                                                             │
│ Công ty thành viên: [x] VinFast  [ ] Xanh SM  [ ] Vinhomes  │
│                     [ ] Vinmec   [ ] Khác (Ghi rõ)________  │
│                                                             │
│ Ai đang đau (Actor)? Nhân viên duyệt bảo hành (hội sở).     │
│                                                             │
│ Workflow thủ công hiện tại (3-5 bước):                      │
│   1. Nhận case ──> 2. Đọc text báo cáo ──> 3. Soi ảnh hỏng  │
│   ──> 4. Check policy ──> 5. Phê duyệt / Từ chối.           │
│                                                             │
│ Bước nào tốn thời gian/lỗi nhất? Đọc text & đối chiếu       │
│ ảnh để tìm dấu hiệu gian lận (⏱ 5-7 phút/hồ sơ).            │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2, 3 & 4.        │
│ AI Multimodal trích xuất NLP từ text và dùng CV kiểm tra    │
│ ảnh (độ trùng lặp, logic hư hỏng), cờ báo nếu có anomaly.   │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│   Auto-approve 60% case rõ ràng dưới 10 giây.               │
│   Giảm Turnaround Time (TAT) duyệt hồ sơ từ 3-7 ngày ──> 1h.│
│                                                             │
│ Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [x] Agent │
└─────────────────────────────────────────────────────────────┘