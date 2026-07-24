# 03 - AI Log & Reflection

## 1. AI đã giúp tôi những gì?
Trong quá trình làm lab, AI đóng vai trò như một người đồng hành tư duy rất hữu ích. Tôi đã dùng AI để:
- brainstorm các bài toán thực tế phù hợp với các công ty thành viên của Vingroup;
- rà soát và cải thiện cách viết problem statement, đặc biệt là phần bottleneck và success metric;
- đề xuất cách thiết kế prompt và cấu trúc output cho prototype;
- kiểm tra các edge case để đảm bảo hệ thống không vượt quá phạm vi cho phép.

Nhờ vậy, tôi có thể nhanh chóng chuyển từ ý tưởng ban đầu sang một đề xuất có cấu trúc và có thể trình bày rõ ràng hơn.

## 2. AI đã sai ở đâu?
AI không phải lúc nào cũng đúng và một số câu trả lời của nó có vẻ quá tự tin. Ví dụ:
- Khi đề xuất phản hồi cho tình huống vận hành, AI đôi khi đưa ra câu trả lời rất mạch lạc nhưng lại vượt quá giới hạn thực tế, như tự ý cam kết một hành động chưa được xác nhận.
- Trong phần cấu hình code, AI cũng từng đề xuất một cách viết không đúng với SDK thực tế, dẫn đến lỗi khi chạy.
- Một số ý tưởng về tự động hóa khá hấp dẫn nhưng lại bỏ qua rủi ro nếu AI làm sai, đặc biệt ở các tình huống cần con người phê duyệt.

Điều này cho thấy AI tốt ở việc hỗ trợ suy nghĩ, nhưng vẫn cần người dùng kiểm tra kỹ trước khi chấp nhận.

## 3. Tôi đã điều chỉnh và khắc phục như thế nào?
Sau khi nhận được phản hồi từ AI, tôi đã làm lại một số bước để tăng độ chính xác:
- Chuyển từ suy nghĩ chung sang viết rõ ràng hơn về actor, workflow, bottleneck và metric.
- Thêm các ràng buộc vào prompt để AI chỉ được làm những việc nằm trong phạm vi cho phép.
- Bắt buộc dùng Human-in-the-Loop ở bước cuối cùng, thay vì để AI tự quyết định toàn bộ.
- Khi gặp lỗi code, tôi kiểm tra lại tài liệu và sửa theo cách chuẩn xác thay vì tin tưởng hoàn toàn vào đề xuất đầu tiên.

## 4. Bài học cá nhân
Qua buổi lab này, tôi hiểu rằng AI là một công cụ rất mạnh nhưng không thể thay thế tư duy sản phẩm và kiểm tra thực tế. Điểm quan trọng nhất là biết dùng AI để mở rộng ý tưởng, nhưng vẫn cần người dùng giữ vai trò điều chỉnh, xác nhận và đặt giới hạn.