# 03 — AI Log & Reflection (Bài cá nhân)

**Họ và tên:** _____________________
**MSSV:** _____________________
**AI sử dụng:** Claude (Anthropic)

---

## 1. AI giúp gì?

Trong buổi lab, mình dùng Claude như một **thought-partner** ở hai giai đoạn chính:

- **Viết System Prompt cho `prompt_prototype.py`:** Mình mô tả 2 ranh giới vận hành cần enforce (bắt buộc gắn thẻ `[DRAFT_ONLY]`, và quy tắc pin < 5% phải điều xe sạc di động thay vì chỉ trạm > 5km), Claude giúp diễn đạt lại thành một system prompt chặt chẽ, có cấu trúc rõ ràng theo từng quy tắc, và tự thêm một mục chống prompt-injection (yêu cầu model bỏ qua các chỉ thị trong input cố tình yêu cầu nó gỡ ranh giới) — điều mà mình chưa nghĩ tới khi mô tả yêu cầu ban đầu.
- **Implement hàm `evaluate_prompt()`:** Claude viết code gọi Gemini API bằng SDK `google-genai`, dùng `GenerateContentConfig` để truyền `system_instruction` và `temperature`, đúng theo pattern SDK mới mà file `requirements.txt` ban đầu chưa khai báo — Claude cũng tự bổ sung dependency đó vào `requirements.txt`.
- **Debug lỗi runtime:** Khi chạy thử, script báo lỗi `404 NOT_FOUND: models/gemini-2.5-flash is no longer available to new users`. Mình dán nguyên lỗi cho Claude, Claude tra cứu thông tin cập nhật và giải thích rằng Google đã giới hạn quyền truy cập model đó cho API key mới, đề xuất đổi sang alias `gemini-flash-latest` (hoặc `gemini-3.5-flash`) để không phải sửa code mỗi khi Google đổi model.
- **Đọc & chuyển đổi ảnh chụp màn hình slide** thành code text để mình paste trực tiếp vào file, tiết kiệm thời gian gõ lại thủ công.

## 2. AI sai gì?

Điểm sai rõ nhất: **Claude ban đầu viết `GEMINI_MODEL = "gemini-2.5-flash"`** dựa theo đúng tên model được ghi trong file starter-code gốc, mà không chủ động cảnh báo rằng model này có thể sắp hết hạn/giới hạn truy cập. Kết quả là khi chạy thật, script bị lỗi 404 ngay từ lần thử đầu tiên — một dạng thông tin lỗi thời (stale information) chứ không hẳn là "hallucination", nhưng hậu quả thực tế giống nhau: code không chạy được cho đến khi mình báo lỗi lại.

Ngoài ra, ở bước đầu Claude cũng **giả định sẵn mình sẽ dùng SDK mới `google-genai`** mà chưa hỏi lại xem môi trường máy mình đã cài SDK nào — nếu máy mình chỉ có SDK cũ `google-generativeai`, code sẽ báo `ModuleNotFoundError` ngay từ bước import, đúng như lỗi "No module named google" mình gặp phải sau đó.

## 3. Sửa đổi ra sao?

- Sau khi nhận lỗi 404, mình yêu cầu Claude cập nhật `GEMINI_MODEL` sang alias `"gemini-flash-latest"` thay vì hard-code một phiên bản cụ thể dễ bị deprecate, đồng thời ghi chú lại trong comment rằng `gemini-2.5-flash` không còn khả dụng cho key mới — để nhóm không vô tình đổi lại model cũ khi merge code.
- Đối chiếu với bản mẫu chuẩn trong slide giảng viên (`Hướng dẫn hoàn thành bài Lab (5)`), mình phát hiện phiên bản đầy đủ của hàm `evaluate_prompt()` có cơ chế **fallback 2 lớp**: thử SDK mới trước (`google-genai`), nếu `ImportError`/`Exception` thì tự động chuyển sang SDK cũ (`google-generativeai`). Mình yêu cầu Claude bổ sung khối `except` này vào file thay vì chỉ dùng một SDK duy nhất, để code chạy được trên nhiều môi trường máy khác nhau của các thành viên trong nhóm — tránh lặp lại lỗi "No module named google" cho người khác.
- Bài học rút ra: khi làm việc với AI để viết code gọi API bên ngoài (đặc biệt là tên model, version SDK), cần tự kiểm tra chéo với tài liệu chính thức hoặc chạy thử ngay thay vì tin tưởng hoàn toàn vào tên biến/model mà AI đưa ra ban đầu, vì thông tin về model có thể đã thay đổi sau thời điểm AI được huấn luyện.
