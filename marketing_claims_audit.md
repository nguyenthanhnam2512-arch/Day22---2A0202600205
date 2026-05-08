# Marketing Claims Audit — Công nợ SME + AI tin Zalo (MVP)

**Ngày rà soát:** 08/05/2026  
**Người rà soát:** Nguyễn Thành Nam  
**Link landing page chính:** *(chưa có — tạm lấy nội dung từ PRD Day 17 / pitch nội bộ)*  

## Bảng claim audit

| # | Câu gốc | Vị trí (Landing/Post/Slide) | Mức (A/B/C) | Evidence hiện có | Honest version | Action (Fix/Measure/Remove) |
|---|---------|-----------------------------|-------------|------------------|----------------|-----------------------------|
| 1 | “Người dùng sẽ thích dùng AI vì AI **thông minh**.” | PRD — Riskiest Assumption | **C** | Chưa có khảo sát/usage data chứng minh “thích vì thông minh” | “MVP đang kiểm chứng: kế toán có **copy và gửi** tin do AI gợi ý hay không; lý do dùng sẽ khảo sát định tính sau cohort đầu.” | Đổi wording trong deck/PRD; gắn metric hành vi (copy rate, edit rate). |
| 2 | “**Primary:** người dùng cảm thấy **dễ hơn ~50%** so với trước.” | PRD — Success metrics | **C** | “~50%” là cảm giác, không có baseline, không có thang đo chuẩn | “Mục tiêu đo được: **thời gian** soạn 1 tin nhắc nhắc nợ (before/after) hoặc **số bước** thao tác; báo cáo theo **median** trên N phiên (N≥10).” | Thay metric; thêm bảng đo trước/sau trong 2 tuần. |
| 3 | “**H1:** Thêm AI sẽ làm user **hài lòng**.” | PRD — Hypothesis | **B** | Chỉ nêu “survey 4–5 sao”, chưa có khung mẫu/đối chứng | “Sau 2 tuần: NPS/CSAT + 2 câu mở ‘AI giúp phần nào?’; có nhóm không-AI (manual template) để so sánh nếu khả thi.” | Thiết kế survey + đủ mẫu tối thiểu. |
| 4 | “**Model:** **GPT-4 / model tốt nhất**. **Lý do:** AI mạnh.” | PRD — AI Model | **C** | “Tốt nhất” là so sánh marketing; chưa có benchmark theo use case nhắc nợ | “Đang dùng **OpenAI API** (model cụ thể: [tên version]); chọn theo **chi phí/latency** và **thử nghiệm** trên bộ mẫu tin nhắc nội bộ; có fallback khi lỗi.” | Ghi rõ model ID + tiêu chí chọn; bỏ “tốt nhất”. |
| 5 | “Chart dòng tiền 30 ngày — test: trông **chuyên nghiệp**.” | PRD — In-Scope MVP | **B** | “Chuyên nghiệp” chủ quan; chưa có tiêu chí UX | “Biểu đồ hiển thị **số dư/flow 30 ngày** theo dữ liệu upload; đánh giá bằng **task success** (user tìm được khoản sắp đến hạn trong ≤30s).” | Viết tiêu chí usability ngắn + test 5 người. |
| 6 | “**AI viết tin nhắn nhắc nợ** — test: người ta có **copy dùng** không.” | PRD — User story / MVP | **A** (mục tiêu đo) | Có metric hành vi rõ (copy) — **nhưng** chưa chạy thực tế | Giữ nguyên hướng đo; bổ sung: “**tỷ lệ chỉnh sửa** trước khi gửi” để tránh hiểu nhầm AI = lời cam kết pháp lý. | Theo dõi analytics: copy, edit length, send. |
| 7 | “*(Ghi thêm)* **Tích hợp Zalo OA gửi tin tự động** — nếu kịp trong tuần.” | PRD — In-Scope (lỏng) | **C** | Scope creep + chưa nêu điều kiện pháp lý/Zalo policy | “**Giai đoạn sau MVP:** gửi qua Zalo OA chỉ khi có **đồng ý** / **số đã xác thực** và quy trình **người duyệt** nội dung; MVP ưu tiên **copy-paste**.” | Tách roadmap; không hứa ‘tự động’ khi chưa có compliance. |
| 8 | “Web app giúp SME **theo dõi công nợ**… **dùng AI viết tin Zalo nhắc khách**.” | Product idea (1 câu) | **B** | Đúng mô tả chức năng; chưa có cam kết SLA/độ chính xác | Thêm: “**AI gợi ý nội dung**, người dùng **chịu trách nhiệm** nội dung gửi cho đối tác.” | Thêm disclaimer trong UI khi generate. |
| 9 | “**Aha moment:** User cảm thấy **wow** với app.” | PRD — PMF | **C** | Không falsifiable | “Aha hành vi: **upload file → thấy danh sách công nợ + 1 tin nhắc mẫu trong ≤X phút**.” | Định nghĩa Aha bằng sự kiện cụ thể. |
| 10 | “**Metric:** số lượt **bấm nút**.” | PRD — PMF | **C** | Gần vanity, không gắn outcome | “Thay bằng **WAU**, **retention D7**, **# tin đã gửi/đã copy**, **% chỉnh sửa**.” | Chọn 1 primary outcome + 1 guardrail (error rate). |

## Thống kê
- Tổng số claim: **10**
- Mức A: **1**
- Mức B: **3**
- Mức C: **6**

## TOP 3 priority sửa ngay (để tránh rủi ro Điều 198)
1. **Claim #2** (“dễ hơn ~50%”) — lý do: tuyên bố mức cải thiện không có căn cứ đo — hành động: thay bằng metric thời gian/số bước có baseline.
2. **Claim #4** (“GPT-4 / model tốt nhất / AI mạnh”) — lý do: dễ bị hiểu là cam kết chất lượng đầu ra — hành động: mô tả kỹ thuật trung thực + giới hạn AI.
3. **Claim #7** (Zalo OA tự động “nếu kịp”) — lý do: hứa hẹn kênh gửi hàng loạt khi chưa có kiểm soát nội dung/abuse — hành động: đưa ra khỏi cam kết MVP; chỉ roadmap có điều kiện.

## Ghi chú kiểm tra “biết rõ là không biết”
- PRD đang thừa nhận **Riskiest Assumption** về “AI thông minh” nhưng chưa có bằng chứng → nếu ra ngoài thị trường vẫn **marketing mạnh** trong lúc **chưa test**, đó là vùng nguy hiểm kiểu Kera (biết giả định rủi ro mà vẫn “bán ý thông minh”).
- Mọi câu có **số %**, **“tốt nhất”**, **“dễ hơn”** bắt buộc kèm **phương pháp đo + mẫu + thời điểm**.
