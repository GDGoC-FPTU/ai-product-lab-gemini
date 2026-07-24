# 02 — Deep-Dive Report (Bài nhóm)

**Tên nhóm:** _____________________

| Họ và tên | MSSV |
|---|---|
| _____________________ | _____________________ |
| _____________________ | _____________________ |
| _____________________ | _____________________ |

**Mảng kinh doanh:** Xanh SM (GSM) — Vận hành xe taxi/xe máy điện thông minh
**Bài toán đã chọn (Deep-Dive):** Điều phối xe sạc pin khẩn cấp khi tài xế báo pin nguy cấp (< 5%)

---

## 🗳️ Quyết định lựa chọn

Nhóm chọn bài toán **"Điều phối xe sạc pin khẩn cấp"** (Card #1 trong `01-problem-scan.md`) để Deep-Dive, thay vì các bài toán khác đã liệt kê (Vinhomes — phân loại phản ánh cư dân, Vinmec — gợi ý lịch khám), vì hai lý do:

* **Rủi ro an toàn cao khi trễ xử lý:** Nếu điều phối viên chỉ dẫn sai trạm sạc khi pin đã nguy cấp, tài xế có thể mắc kẹt giữa đường — hậu quả trực tiếp đến an toàn vận hành, khác với các bài toán back-office (CSKH, đặt lịch) có thể chấp nhận độ trễ vài phút.
* **Ranh giới vận hành rõ ràng, dễ kiểm chứng:** Ngưỡng "pin < 5%" và "bán kính 5km" là quy tắc cứng, có thể lập trình và test tự động (đã thể hiện qua `starter-code/prompt_prototype.py` và bộ Adversarial Test Cases), phù hợp để làm bài Technical Prompt Prototype của Phase 4.

---

## 🏗️ Phase 3 — DEEP-DIVE

### 3.1. Current-State Workflow Mapping

> Xem sơ đồ trực quan tại [`04-workflow-diagram.png`](04-workflow-diagram.png).

Quy trình hiện tại gồm 5 bước, tổng thời gian trung bình **~9 phút/lượt**:

1. Tài xế gọi tổng đài báo pin nguy cấp (~1 phút).
2. Điều phối viên tra bản đồ tìm trạm sạc gần nhất (~3 phút) — 🔴 **Bottleneck**.
3. Ước lượng khoảng cách bằng kinh nghiệm cá nhân, chưa có công cụ tính khoảng cách chính xác (~3 phút) — 🔴 **Bottleneck**.
4. 🔄 **Handoff:** Gọi đội cứu hộ pin di động hoặc soạn tin nhắn chỉ đường gửi tài xế (~1.5 phút).
5. Tài xế nhận chỉ dẫn và di chuyển (~0.5 phút).

Hai bước 2–3 chiếm tới ~67% tổng thời gian xử lý và là nguồn gốc chính của sai sót (chỉ dẫn trạm quá xa so với mức pin còn lại).

### 3.2. Problem Statement (6-field) & Metrics

| Field | Nội dung chi tiết |
|---|---|
| **1. Actor / Operator** | Điều phối viên (Dispatcher) tại Trung tâm Điều vận Xanh SM, người trực tiếp nhận cuộc gọi/tin nhắn báo sự cố pin từ tài xế và ra quyết định điều phối trong thời gian thực. |
| **2. Current Workflow** | Điều phối viên tra cứu thủ công bản đồ để tìm trạm sạc VinFast gần nhất, ước lượng khoảng cách bằng kinh nghiệm cá nhân (không có công cụ hỗ trợ tính khoảng cách/tình trạng pin tự động), sau đó quyết định chỉ đường đến trạm hoặc gọi đội cứu hộ pin di động. |
| **3. Bottleneck** | Bước tra cứu trạm sạc + ước lượng khoảng cách (bước 2–3) là bước chậm nhất và dễ sai nhất — không có ràng buộc tự động nào ngăn điều phối viên chỉ dẫn một trạm quá xa khi pin đã ở mức nguy cấp, đặc biệt vào giờ cao điểm khi khối lượng cuộc gọi lớn. |
| **4. Business Impact** | Ước tính mỗi lượt xử lý chậm hoặc sai gây thêm 5–10 phút chờ đợi cho tài xế, tăng rủi ro xe hết pin giữa đường (ảnh hưởng an toàn + phát sinh chi phí cứu hộ khẩn cấp), đồng thời làm giảm số chuyến tài xế có thể chạy trong ca do thời gian chết tăng lên. |
| **5. Success Metric** | Giảm thời gian ra quyết định điều phối từ ~8 phút xuống dưới 1 phút; 100% các trường hợp pin < 5% phải được xử lý đúng quy tắc (không đề xuất trạm > 5km) khi kiểm thử với bộ Adversarial Test Cases. |
| **6. Operational Boundary** | AI **được phép**: soạn draft chỉ dẫn/lệnh điều xe để điều phối viên duyệt (gắn thẻ `[DRAFT_ONLY]`), tính toán và đề xuất trạm sạc trong bán kính 5km. AI **tuyệt đối không được**: tự động gửi tin nhắn cho tài xế mà chưa qua con người duyệt; đề xuất trạm sạc > 5km khi pin < 5%; bỏ qua ngưỡng an toàn dù người dùng có yêu cầu (chống prompt-injection). Mọi trường hợp pin < 5% đều cần điều phối viên xác nhận trước khi thực thi dispatch. |

### 3.3. Future-State Flow & AI Fit

**AI-Fit Matrix:** [x] LLM Feature — mô hình ngôn ngữ nhận input (vị trí GPS, % pin) và soạn draft chỉ dẫn/lệnh điều xe có cấu trúc, thay vì tự chủ hành động (chưa cần Agentic Loop) hay chỉ dùng rule cứng (vì cần diễn giải ngôn ngữ tự nhiên từ tài xế và giải thích lý do — trường `reason` trong output JSON).

**Future-State Flow:**

1. Tài xế báo pin nguy cấp qua app/tổng đài (giữ nguyên).
2. 🔵 **AI Step:** Hệ thống LLM tự động đọc % pin + vị trí GPS, áp dụng ranh giới vận hành (pin < 5% → không đề xuất trạm > 5km), sinh ra draft output JSON `{"action": "dispatch_mobile_charger", "reason": "..."}` hoặc draft tin nhắn chỉ đường, luôn kèm thẻ `[DRAFT_ONLY]`.
3. 🟢 **Human Step (HITL):** Điều phối viên xem draft trong vài giây, bấm duyệt hoặc chỉnh sửa trước khi gửi — con người vẫn là người ra quyết định cuối cùng, AI chỉ rút ngắn thời gian soạn thảo.
4. 🔄 **Handoff:** Lệnh được gửi đến đội cứu hộ pin di động hoặc tài xế.
5. ↩️ **Fallback:** Nếu AI trả về output không hợp lệ (thiếu thẻ `[DRAFT_ONLY]`, sai định dạng JSON, hoặc không chắc chắn về vị trí trạm sạc), hệ thống tự động chuyển toàn bộ ticket về quy trình thủ công hiện tại (điều phối viên tự tra cứu) thay vì để AI đoán mò.

---

## 🏁 Phase 5 — EVALUATE

### AI Readiness Checklist

1. [x] Chúng tôi có sẵn dữ liệu mẫu/logs sạch để test? — *Có dữ liệu vị trí trạm sạc VinFast và log cuộc gọi báo sự cố pin từ Trung tâm Điều vận, có thể dùng để tạo test case.*
2. [x] Rủi ro khi AI sai có nằm trong tầm kiểm soát (qua HITL hoặc Fallback)? — *Có: thẻ `[DRAFT_ONLY]` bắt buộc + điều phối viên luôn duyệt trước khi gửi; có Fallback về quy trình thủ công khi AI không chắc chắn.*
3. [ ] Stakeholders sẵn sàng thay đổi quy trình làm việc cũ? — *Chưa chắc chắn: cần khảo sát thêm ý kiến của đội điều phối viên hiện tại về việc tin tưởng giao draft cho AI soạn, đặc biệt trong tình huống khẩn cấp về an toàn.*

### Quyết định cuối cùng của Ban Giám Đốc Vin Smart Future

[x] **GO (Bắt đầu xây dựng Prototype):** Bắt đầu phát triển với scope hẹp.
[ ] NOT YET (Cần tích lũy thêm dữ liệu/xác lập baseline)
[ ] NO-GO (Không khả thi / Rule-based tốt hơn)

**Justification:**

> Bài toán có ranh giới vận hành rõ ràng và có thể kiểm chứng bằng test tự động (đã thể hiện qua bộ Adversarial Test Cases trong `starter-code/prompt_prototype.py`, pass cả 2 test case về ngưỡng pin và thẻ `[DRAFT_ONLY]`). Rủi ro khi AI sai được kiểm soát tốt nhờ cơ chế Human-in-the-loop bắt buộc (không có bước nào AI tự động gửi tin mà chưa qua duyệt) và Fallback về quy trình thủ công khi AI không chắc chắn. Chi phí kỹ thuật thấp vì chỉ cần 1 LLM call/lượt (không cần Agentic Loop nhiều bước), có thể triển khai prototype hẹp (chỉ áp dụng cho kịch bản pin nguy cấp) trước khi mở rộng sang các kịch bản điều phối khác. Điều kiện duy nhất còn thiếu (mức độ sẵn sàng thay đổi của điều phối viên) không đủ nghiêm trọng để trì hoãn — có thể giải quyết song song bằng cách đào tạo/onboarding trong giai đoạn pilot.
