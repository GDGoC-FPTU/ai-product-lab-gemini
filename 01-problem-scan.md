# 01 - Problem Scan

## 1. Mục tiêu của phần này
Phần này ghi lại quá trình quét vấn đề thực tế tại các công ty thành viên của Vingroup, sau đó chọn ra 3 bài toán có tiềm năng phù hợp nhất để phát triển thành sản phẩm AI.

## 2. Bảng quét cơ hội (SCAN)

| # | Công ty thành viên | Lens | Mô tả ngắn bài toán |
|---|---|---|---|
| 1 | VinFast | Repetitive | Tự động phân loại và định tuyến cảnh báo suy giảm sức khỏe pin từ dữ liệu telemetry xe điện về xưởng dịch vụ phù hợp. |
| 2 | Xanh SM | Time-consuming | Xử lý thủ công các khiếu nại về cước phí và hủy chuyến do lỗi định vị GPS hoặc tình trạng kẹt xe. |
| 3 | Vinhomes | Stakeholder Pain | Hỗ trợ đội an ninh ghi nhận vi phạm trật tự đô thị và soạn nhắc nhở tự động. |
| 4 | Vinmec | AI-upgrade | Tạo trợ lý hỗ trợ bệnh nhân chuẩn bị trước phẫu thuật và theo dõi chỉ số sinh hiệu sau khi ra viện. |
| 5 | Vinpearl / VinWonders | Time-consuming | Tự động tiếp nhận và xử lý yêu cầu đổi lịch phòng hoặc hoàn vé khi có thiên tai hoặc điều kiện bất lợi. |

## 3. 3 Quick Problem Cards

### Quick Problem Card #1 — VinFast
- Bài toán: Tự động trích xuất lỗi từ dữ liệu telemetry pin và đề xuất lịch bảo trì phù hợp.
- Công ty thành viên: [x] VinFast
- Actor: Chủ xe, kỹ thuật viên xưởng dịch vụ
- Workflow thủ công hiện tại:
  1. Xe gửi cảnh báo về server.
  2. Nhân viên tổng đài đọc dữ liệu thô.
  3. Gọi điện cho chủ xe và xác nhận tình trạng.
  4. Tìm xưởng dịch vụ gần nhất còn trống.
  5. Tạo lịch hẹn trên hệ thống CRM.
- Bước tốn thời gian/lỗi nhất: Bước 2-4, khoảng 15-20 phút cho mỗi trường hợp.
- AI có thể hỗ trợ ở bước nào: Đọc dữ liệu telemetry, đánh giá mức độ ưu tiên và đề xuất xưởng phù hợp.
- Metric thành công: Giảm thời gian xử lý từ 18 phút xuống dưới 2 phút; đạt tỷ lệ định tuyến đúng xưởng trên 95%.
- Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent

### Quick Problem Card #2 — Xanh SM
- Bài toán: Tự động đối soát dữ liệu GPS và log chuyến đi để xử lý tranh chấp cước phí và phạt hủy chuyến.
- Công ty thành viên: [x] Xanh SM (GSM)
- Actor: Tài xế Xanh SM, điện thoại viên CSKH
- Workflow thủ công hiện tại:
  1. Tiếp nhận ticket khiếu nại từ ứng dụng.
  2. Mở bản đồ hành trình GPS để kiểm tra.
  3. Tính toán thủ công quãng đường và nguyên nhân phát sinh.
  4. Ra quyết định hoàn tiền hoặc giữ nguyên cước.
- Bước tốn thời gian/lỗi nhất: Bước 2-3, khoảng 10-15 phút mỗi ticket.
- AI có thể hỗ trợ ở bước nào: Trích xuất thông tin từ log GPS, phân tích nguyên nhân và đề xuất phương án xử lý.
- Metric thành công: Xử lý 75% khiếu nại dưới 30 giây; giảm thời gian giải quyết trung bình từ 15 phút xuống còn dưới 2 phút.
- Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent

### Quick Problem Card #3 — Vinpearl / VinWonders
- Bài toán: Tự động tiếp nhận và xử lý đơn đổi lịch phòng hoặc vé khi có thiên tai hoặc sự kiện bất lợi.
- Công ty thành viên: [x] Vinpearl / VinWonders
- Actor: Du khách, nhân viên CSKH
- Workflow thủ công hiện tại:
  1. Khách gửi yêu cầu đổi lịch hoặc hủy vé.
  2. Nhân viên tra cứu chính sách và dữ liệu thời tiết.
  3. Kiểm tra điều kiện hoàn tiền hoặc đổi lịch.
  4. Soạn phản hồi và cập nhật hệ thống.
- Bước tốn thời gian/lỗi nhất: Bước 2-3, khoảng 20-25 phút mỗi yêu cầu.
- AI có thể hỗ trợ ở bước nào: Đối chiếu chính sách, tóm tắt nội dung và đề xuất phản hồi chuẩn.
- Metric thành công: Rút ngắn thời gian xử lý từ 25 phút xuống còn 3 phút; giảm tải cho tổng đài trong mùa cao điểm.
- Quick Architecture: [ ] No AI  [ ] Rule  [x] LLM  [ ] Agent

## 4. Kết luận ngắn
Trong số các bài toán trên, vấn đề về xử lý sự cố khẩn cấp trong vận hành Xanh SM có vẻ phù hợp nhất để đi sâu vì nó có dữ liệu rõ ràng, quy trình có cấu trúc, và mức độ rủi ro có thể kiểm soát bằng Human-in-the-Loop.