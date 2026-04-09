# Reflection — Xanh SM AI Support Chatbot

## 1. Bối cảnh & Mục tiêu

Trong bài toán hỗ trợ khách hàng của Xanh SM, nhóm nhận thấy hệ thống hiện tại (website, hotline 1900 2088, mạng xã hội) tuy đầy đủ thông tin nhưng **phân mảnh, khó tra cứu và không phân loại theo từng nhóm user**. Điều này gây quá tải hotline và làm trải nghiệm hỗ trợ trở nên kém hiệu quả, đặc biệt với các câu hỏi lặp đi lặp lại về giá cước, khu vực phục vụ và chính sách.

Mục tiêu của nhóm không phải là xây dựng một chatbot “nói hay”, mà là **một AI Support Chatbot đủ tin cậy để thay thế hotline cho các câu hỏi thông thường**, đồng thời vẫn giữ được khả năng chuyển sang con người khi cần.

---

## 2. Quá trình hình thành ý tưởng

Nhóm bắt đầu bằng việc **xác định 4 nhóm user chính trong hệ sinh thái Xanh SM**:
- Hành khách  
- Tài xế Taxi  
- Tài xế Bike  
- Nhà hàng đối tác  

Từ đó, nhóm nhận ra pain point cốt lõi không nằm ở thiếu thông tin, mà nằm ở:
- Thông tin **không được phân loại theo vai trò**
- Người dùng phải **chuyển qua nhiều kênh** để tìm câu trả lời
- AI (nếu có) rất dễ **trả lời sai giá/chính sách** — rủi ro cao về trust

Điều này dẫn đến quyết định thiết kế sản phẩm theo hướng **augmentation**, không tự động hóa hoàn toàn.

---

## 3. Thiết kế sản phẩm & SPEC

Nhóm đã viết **SPEC hoàn chỉnh** cho sản phẩm, bao gồm:
- **AI Product Canvas** (Value – Trust – Feasibility)
- **User Stories theo 4 paths** (Happy / Low-confidence / Failure / Correction)
- **Eval metrics & threshold** (precision-first)
- **Top failure modes** (đặc biệt là failure “AI trả lời sai nhưng user không biết”)
- **ROI 3 kịch bản**
- **Mini AI spec** (tóm tắt kiến trúc và data flywheel)

Một điểm quan trọng là **Trust được đặt ngang hàng với Value**. Thay vì cố gắng trả lời mọi câu hỏi, AI được phép:
- Nói “không chắc”
- Hiển thị disclaimer
- Escalate sang hotline khi cần

---

## 4. Xây dựng tool & data pipeline(phần cá nhân đã làm)

### 4.1 Tool “Báo sai” & feedback loop
Nhóm thiết kế và implement cơ chế **user feedback thông qua 👍 / 👎 (Chainlit data layer)**:
- 👎 Dislike được ghi log kèm câu hỏi & câu trả lời
- Dữ liệu được lưu vào file `feedback.jsonl`
- Đây là nguồn **human-judgment signal** để content team review và cập nhật knowledge base

Tool này đóng vai trò trung tâm trong **data flywheel**, giúp hệ thống cải thiện theo thời gian mà không cần tự động “sửa sai” nguy hiểm.

---

## 5. Prototype & Implementation

Nhóm triển khai prototype với các thành phần chính:
- **RAG pipeline** trên ChromaDB (dual-search theo user role và fallback unfiltered)
- **Query rewriter** để cải thiện câu hỏi trước khi retrieve
- **Tool calling** cho các tác vụ xác định (ví dụ tra cứu giá cước theo tỉnh/dịch vụ)
- **Intent classifier** để phát hiện 3 tình huống đặc biệt:
  - Đăng ký tài xế (guided form)
  - Human escalation (AI không giải quyết được)
  - Câu hỏi thông thường

Prototype ưu tiên:
- Streaming response (&lt;3s)
- Minh bạch nguồn
- Có lối thoát rõ ràng cho user

---

## 6. Bài học rút ra

1. **AI Support không thể chỉ tối ưu accuracy**  
   Precision, trust và khả năng recover khi sai quan trọng hơn việc “trả lời được nhiều”.

2. **User feedback là tài sản quan trọng nhất**  
   👎 Dislike + “Báo sai” tạo ra data có marginal value cao hơn mọi log khác.

3. **Automation toàn phần là rủi ro**  
   Với các domain liên quan đến tiền và chính sách, augmentation là lựa chọn an toàn và thực tế hơn.

4. **Spec tốt giúp code đúng hướng**  
   Việc viết spec chi tiết từ đầu giúp team không bị trôi sang việc xây chatbot chung chung.

---

## 7. Hướng phát triển tiếp theo

Nếu có thêm thời gian/nguồn lực, nhóm sẽ:
- Tự động hóa pipeline phát hiện FAQ stale
- Xây dashboard cho content team review feedback
- Mở rộng personalization theo lịch sử tương tác
- Chuẩn hóa escalation workflow giữa AI và agent người thật

---

## 8. Kết luận

Xanh SM AI Support Chatbot không chỉ là một chatbot, mà là **một hệ thống hỗ trợ dựa trên trust, human-in-the-loop và data flywheel**. Giá trị lớn nhất của sản phẩm không nằm ở model, mà nằm ở cách thiết kế trải nghiệm, kiểm soát rủi ro và học từ người dùng thật.
``