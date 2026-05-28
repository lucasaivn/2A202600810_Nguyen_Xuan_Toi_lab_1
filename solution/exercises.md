# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Với temperature 0.0, em thử chạy nhiều lần thì câu trả lời gần như giống y nhau, thường lặp lại vài fact phổ biến kiểu phở hoặc vịnh Hạ Long. Lên 0.5 và 1.0 thì các câu đa dạng hơn, chủ đề rộng hơn (ẩm thực, lịch sử, văn hoá...) và cách diễn đạt cũng tự nhiên hơn. Tới 1.5 thì câu trả lời lung tung, đôi khi bịa thông tin sai và câu từ kỳ cục.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Em sẽ để temperature thấp, khoảng 0.2. Vì chatbot hỗ trợ khách hàng cần trả lời đúng và đồng nhất — cùng một câu hỏi thì nhiều khách phải nhận câu trả lời gần giống nhau. Temperature thấp giúp giảm rủi ro bot trả lời sai chính sách công ty hoặc bịa thông tin.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Tổng số token một ngày: 10.000 × 3 × 350 = 10.500.000 token (tức 10.500 đơn vị 1K-token).
>
> - GPT-4o: 10.500 × $0.010 = **$105 / ngày**
> - GPT-4o-mini: 10.500 × $0.0006 = **$6.3 / ngày**
>
> So với mini, GPT-4o đắt hơn khoảng **~16,7 lần**.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> **GPT-4o đáng tiền** khi cần câu trả lời chất lượng cao, ví dụ viết code phức tạp hoặc phân tích vấn đề khó. Mấy việc này nếu AI trả lời sai thì hậu quả lớn hơn chi phí gọi API rất nhiều.
>
> **GPT-4o-mini hợp hơn** với các tác vụ đơn giản và lượng request lớn, ví dụ phân loại email vào các nhóm, tóm tắt tin nhắn ngắn, hay làm chatbot trả lời câu hỏi thường gặp (FAQ). Câu hỏi dễ thì mini đủ dùng mà tiết kiệm 16 lần tiền.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng khi có người dùng ngồi chờ trực tiếp, ví dụ chatbot hoặc trợ lý AI. Vì thấy chữ chạy ra ngay đỡ cảm giác bị treo, thay vì phải đợi 5-10 giây mới thấy kết quả. Ngược lại, non-streaming phù hợp hơn khi xử lý hàng loạt ở backend, không có người ngồi nhìn — ví dụ cần lấy kết quả đầy đủ để bóc tách dữ liệu rồi chuyển sang bước tiếp theo, lúc đó nhận từng đoạn nhỏ không có ý nghĩa.


## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định
