# Reflection — Xanh SM AI Support Chatbot

## 1. Role cụ thể trong nhóm

Trong nhóm, tôi đảm nhiệm **AI Product Owner / Tech‑Product hybrid**, chịu trách nhiệm chính về **thiết kế sản phẩm AI (product spec), kiến trúc trust & feedback**, và **hiện thực hóa prototype RAG + feedback loop**. Tôi đứng giữa product mindset (định nghĩa vấn đề, failure, metric) và technical execution (tool, data pipeline, prompt).

---

## 2. Phần phụ trách chính (có output rõ ràng)

1. **Viết và hoàn thiện SPEC đầy đủ cho AI Product**
   - Output: `spec-final.md`, `canvas-final.md`
   - Bao gồm: AI Product Canvas, User Stories 4 paths, Eval metrics, Failure modes, ROI, Mini AI spec.
   - Trọng tâm: precision-first, augmentation, human-in-the-loop.

2. **Thiết kế và hiện thực hoá hệ thống feedback (“Báo sai”)**
   - Output: `LocalFeedbackDataLayer` (Chainlit)
   - Lưu feedback 👍/👎 kèm câu hỏi – câu trả lời vào `data/feedback.jsonl`, tạo human-judgment signal cho data flywheel.


---

## 3. SPEC: phần mạnh nhất & yếu nhất

- **Phần mạnh nhất:** *Failure modes + Trust design*  
  SPEC tập trung rõ vào failure nguy hiểm nhất: *AI trả lời sai nhưng user không biết*. Cách xử lý (timestamp, disclaimer, escalation, feedback loop) giúp sản phẩm an toàn để triển khai thực tế, không chỉ là demo.

- **Phần yếu nhất:** *ROI định lượng chi tiết*  
  ROI hiện mang tính ước lượng (assumption-based), chưa có số liệu lịch sử hotline hoặc chi phí vận hành thực tế để validate. Nếu có thêm thời gian, cần validate bằng data nội bộ hoặc benchmark ngành.

---

## 4. Đóng góp khác ngoài mục 2

- Debug các lỗi **Python import path / Windows environment** để prototype chạy được (`python -m ...`).
- Test prompt cho các tình huống **low-confidence / escalation**, đảm bảo bot không “bịa” khi thiếu thông tin.
- Hỗ trợ nhóm định hình **demo flow 3 phút** (happy → failure → correction).

---

## 5. Một điều học được trong hackathon

Trước hackathon, tôi nghĩ AI product thành công là làm model “thông minh hơn”.  
Sau hackathon, tôi học được rằng **AI product tốt là AI biết giới hạn của mình**, biết *khi nào dừng, khi nào nhường quyền cho con người*. Trust và recovery quan trọng hơn accuracy tuyệt đối.

---

## 6. Nếu làm lại, tôi sẽ đổi gì?

Tôi sẽ **thiết kế feedback taxonomy ngay từ đầu** (phân loại lỗi: pricing, stale, scope, policy) thay vì chỉ lưu raw dislike. Điều này giúp content team update knowledge base nhanh và có hệ thống hơn, tránh feedback bị “chết” trong log.

---

## 7. AI giúp gì? AI sai/mislead ở đâu?

- **AI giúp:**  
  - Tăng tốc viết SPEC, brainstorming failure modes và user stories.
  - Gợi ý prompt và structure cho RAG + tool calling.
  - Hỗ trợ debug nhanh các lỗi logic phổ biến.

- **AI sai / có thể gây hiểu nhầm:**  
  - Đôi lúc **tự tin trả lời giá/chính sách khi data chưa đủ hoặc đã cũ**.
  - Có xu hướng “overhelp” nếu không bị ràng buộc bởi guardrail (confidence check, escalation rule).

     Điều này củng cố quyết định của tôi: **AI phải được đặt trong khung augmentation + feedback**, không thể để tự hành động hoàn toàn trong domain nhạy cảm như giá cước và chính sách.
