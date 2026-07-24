# 02 - Deep Dive Report

## 1. Thông tin nhóm
- Tên nhóm: Gemini
- Thành viên: Nguyễn Đăng Đức
- Ngày thực hiện: 24/07/2026

## 2. Quyết định lựa chọn bài toán
Nhóm chọn bài toán: Xanh SM — hỗ trợ điều phối xử lý sự cố pin khẩn cấp của tài xế.

### Vì sao chọn bài toán này?
- Đây là vấn đề có tác động trực tiếp đến trải nghiệm khách hàng và hiệu suất vận hành thực tế.
- Quy trình hiện tại có nhiều bước thủ công, dễ gây chậm trễ và sai sót.
- Nếu giải quyết tốt, lợi ích kinh doanh rõ ràng: giảm thời gian xử lý, giảm áp lực cho điều phối viên, tăng tỷ lệ xe tiếp tục phục vụ kịp thời.

### Vì sao không chọn các ý tưởng khác?
- Vinhomes: có nhiều rủi ro liên quan đến tranh chấp và quy trình hành chính phức tạp.
- Vinmec: đòi hỏi mức độ chính xác và tuân thủ cao, vượt quá phạm vi lab ban đầu.
- VinFast: bài toán có tiềm năng, nhưng cần dữ liệu telemetry và hệ thống tích hợp nhiều hơn so với phạm vi hiện tại.

## 3. Problem Statement (6-field)

| Field | Nội dung |
|---|---|
| 1. Actor / Operator | Điều phối viên trung tâm điều vận Xanh SM. |
| 2. Current Workflow | Khi tài xế báo sự cố pin khẩn cấp, điều phối viên phải thủ công định vị xe, tra cứu trạm sạc phù hợp, soạn tin nhắn hướng dẫn và quyết định có cần cứu hộ hay không. |
| 3. Bottleneck | Bước tra cứu trạm sạc và soạn tin nhắn mất nhiều thời gian, dễ sai lệch về vị trí, loại cổng sạc và ngôn ngữ hướng dẫn. |
| 4. Business Impact | Mỗi ngày có nhiều trường hợp xảy ra, làm đội ngũ điều phối tăng tải, kéo dài thời gian chờ của tài xế và làm giảm doanh thu do xe bị gián đoạn. |
| 5. Success Metric | Giảm thời gian xử lý sự cố từ khoảng 15 phút xuống dưới 3 phút; tỷ lệ đề xuất trạm sạc đúng đạt trên 98%. |
| 6. Operational Boundary | AI chỉ được dùng để đề xuất thông tin và soạn bản nháp; không được tự ý gửi tin mà không có xác nhận của con người. |

## 4. Future-State Flow & AI Fit

### Mức AI Fit
- Chọn: LLM Feature
- Lý do: quy trình có cấu trúc rõ ràng, nhưng cần khả năng diễn giải ngôn ngữ tự nhiên và soạn nội dung hướng dẫn linh hoạt. Đây là nơi LLM có giá trị tốt nhất, trong khi vẫn giữ kiểm soát bằng con người.

### Quy trình tương lai
```text
Tài xế báo sự cố
   ↓
Hệ thống lấy dữ liệu GPS và trạng thái trạm sạc
   ↓
AI đề xuất trạm phù hợp và soạn tin nhắn nháp
   ↓
Điều phối viên xem lại và xác nhận gửi
   ↓
Nếu hợp lệ → gửi tin cho tài xế
   ↓
Nếu AI không tự tin hoặc lỗi → Fallback: điều phối viên tự xử lý thủ công
```

### Các điểm cần chú ý
- AI Step: đề xuất trạm sạc và soạn draft message.
- Human Step: điều phối viên kiểm tra và nhấn gửi.
- Fallback: khi kết quả AI không đáng tin cậy, quay về quy trình thủ công.

## 5. Đánh giá tính khả thi (EVALUATE)

### AI Readiness Checklist
1. [x] Có dữ liệu mẫu về vị trí xe, trạng thái trạm sạc và lịch sử sự cố để test.
2. [x] Rủi ro khi AI sai có thể kiểm soát bằng Human-in-the-Loop và cơ chế fallback.
3. [x] Stakeholder sẵn sàng thay đổi quy trình để giảm tải cho đội điều vận.

### Quyết định cuối cùng
- [x] GO
- Lý do: bài toán rõ ràng, giá trị kinh doanh thực tế, rủi ro có thể kiểm soát và chi phí triển khai phù hợp với phạm vi prototype.

### Justification
Dự án có tiềm năng mang lại hiệu quả ngay từ giai đoạn thử nghiệm vì nó giải quyết một pain point thật trong vận hành. Vai trò của AI không phải thay thế con người, mà là hỗ trợ nhanh và chính xác hơn ở giai đoạn đầu tiên. Với thiết kế ràng buộc an toàn và bắt buộc có người phê duyệt, mô hình có thể triển khai một cách an toàn và tiết kiệm chi phí.
