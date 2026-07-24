# 03-ai-log.md: Nhật ký chiêm nghiệm tương tác với AI 

**Người viết:** Nguyễn Duy Lâm  
**Vai trò của AI trong phiên làm việc:** Trợ lý đồng hành (Thought-partner) & Kỹ sư hỗ trợ lập trình (Code Assistant).

---

## 1. AI đã giúp tôi làm gì?

Trong suốt quá trình làm việc, tôi đã sử dụng AI (đóng vai trò là Thought-partner) để giải quyết hai luồng công việc chính:

*   **Brainstorm và định hình bài toán vận hành:** Tôi đã sử dụng AI để phân tích các "pain point" trong vận hành của VinFast. Nhờ khả năng tổng hợp dữ liệu, AI đã giúp tôi nhanh chóng phác thảo được 3 "Quick Problem Cards" rất sát với thực tế ngành công nghiệp ô tô, bao gồm việc ứng dụng Vision Transformers (ViT) cho kiểm định ngoại quan và xây dựng kiến trúc Agentic RAG cho việc tra cứu hàng ngàn trang tài liệu kỹ thuật sửa chữa.
*   **Hỗ trợ kỹ thuật & Setup môi trường:** Tôi dùng AI để hỗ trợ viết các file cấu hình khi triển khai hạ tầng dữ liệu và cụm lưu trữ cục bộ. AI giúp tôi tiết kiệm thời gian gõ boilerplate code và thiết lập nhanh các thông số cơ bản.

## 2. AI đã sai lệch (Hallucination / Lỗi logic) ở đâu?

Mặc dù hỗ trợ rất tốt ở khâu lên ý tưởng, nhưng khi đi vào triển khai kỹ thuật sâu, AI bộc lộ những điểm yếu rõ rệt, tiêu biểu là lỗi sai cú pháp cấu hình và xu hướng làm phức tạp hóa vấn đề:

*   **Lỗi cú pháp (Syntax Error / Hallucination trong Code):** Khi tôi yêu cầu AI viết cấu hình YAML cho Docker Compose để setup hệ thống có chứa service Redis, AI đã đưa ra đoạn code thoạt nhìn rất hoàn hảo. Tuy nhiên, khi chạy thực tế, hệ thống trả về lỗi `additional properties 'redis' not allowed`. Nguyên nhân là AI đã hallucinate/lỗi logic ở phần căn lề (indentation) — nó đặt khối cấu hình của `redis` ngang hàng với block `services` thay vì thụt lề vào trong như một service con.
*   **Đề xuất Rule-based quá phức tạp:** Khi thảo luận về bước tiền xử lý dữ liệu PDF cho hệ thống Agentic RAG, AI ban đầu đề xuất một loạt các đoạn code dùng Regex (Regular Expression) cực kỳ phức tạp để bóc tách thủ công từng mã lỗi DTC (Diagnostic Trouble Code). Cách tiếp cận rule-based này quá cứng nhắc, dễ gãy (brittle) và đi ngược lại với triết lý sử dụng embedding/semantic search của một hệ thống RAG hiện đại.

## 3. Tôi đã điều chỉnh Prompt và sửa đổi ra sao?

Để ép AI đi đúng hướng và trả về kết quả chuẩn xác, tôi đã phải thay đổi chiến thuật prompting:

*   **Xử lý lỗi Docker Compose (Sử dụng Error Log Prompting):** Thay vì tự ngồi sửa lại file YAML, tôi dùng chính lỗi của hệ thống để ép AI tự nhận thức. Tôi ném trực tiếp dòng log lỗi vào prompt với yêu cầu gắt gao hơn: 
    > *"Hệ thống báo lỗi `additional properties 'redis' not allowed`. Mày đang cấu hình sai indentation, Redis đang bị hiểu là root property thay vì nằm trong block `services`. Hãy kiểm tra lại strict indentation và viết lại toàn bộ file YAML, không giải thích dài dòng."*
    Kết quả: AI lập tức nhận ra lỗi sai lề, đẩy khối `redis:` vào đúng vị trí và file Compose đã chạy thành công.
*   **Điều chỉnh tư duy thiết kế (Context Constraints):** Đối với luồng xử lý RAG, tôi đã thêm các ranh giới an toàn và ràng buộc về mặt kiến trúc vào prompt:
    > *"Bỏ qua các phương pháp bóc tách bằng Regex. Hãy thiết kế luồng xử lý dựa trên giả định rằng các file PDF đã được chunking theo semantic và được vector hóa bằng mô hình embedding. Trình bày lại luồng truy xuất của Agent."*
    Nhờ constraint này, AI đã ngừng đề xuất các đoạn code rule-based vô bổ và tập trung vào kiến trúc LLM đúng như mong đợi.

**👉 Bài học rút ra:** 
AI là một trợ lý đắc lực để lên khung ý tưởng (zero-to-one), nhưng không thể tin tưởng 100% vào code sinh ra, đặc biệt là với các ngôn ngữ nhạy cảm về định dạng như YAML. Kỹ sư phải luôn giữ vai trò "người phán xử", đọc hiểu error log và biết cách dùng prompt cứng rắn, có tính ràng buộc kỹ thuật cao để đưa AI về đúng quỹ đạo.