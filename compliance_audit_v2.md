# Compliance Audit v2 — Công nợ SME + AI tin Zalo (MVP)

**Date:** 08/05/2026  
**Owner:** Nguyễn Thành Nam  
**Inputs đã dùng:** PRD Day 17 (Version A, 23/04/2026) + giả định tech stack (OpenAI API) + luồng dữ liệu MVP  

## 0) Tóm tắt phạm vi sản phẩm
- **Sản phẩm:** Web app giúp **SME theo dõi công nợ**, dùng **AI viết tin Zalo nhắc khách**; sau này có thể **gửi Zalo tự động** qua OA.  
- **Khách hàng:** **SMB B2B** (kế toán/chủ doanh nghiệp) — theo PRD.  
- **AI:** Sinh **nội dung tin nhắc nhắc nợ**; PRD nêu **GPT-4 / model tốt nhất** và **phụ thuộc OpenAI API**.  
- **Kênh:** MVP ưu tiên **copy tin**; roadmap **Zalo OA tự động** (scope còn lỏng).  

## 1) Tài liệu bằng chứng (trích nguyên văn từ PRD Day 17)

### 1.1. Ý tưởng & giả định rủi ro
> “**Product idea (1 câu):** Web app giúp SME theo dõi công nợ, dùng AI viết tin Zalo nhắc khách, và sau này có thể gửi Zalo tự động.”

> “**Riskiest Assumption:** Người dùng sẽ thích dùng AI vì AI ‘thông minh’.”

### 1.2. Phạm vi MVP & Zalo OA
> “**In-Scope (nháp):** … **AI viết tin nhắn nhắc nợ** — test: người ta có copy dùng không. … *(Ghi thêm)* **Tích hợp Zalo OA gửi tin tự động** — nếu kịp trong tuần *(scope lỏng — dễ trở thành scope creep)*.”

### 1.3. Metric & giả thuyết (dễ thành claim bán hàng)
> “**Success metrics — Primary:** người dùng cảm thấy **dễ hơn ~50%** so với trước *(metric cảm giác — khó falsifiable)*.”

> “**H1:** Thêm AI sẽ làm user hài lòng.”

### 1.4. AI model & dữ liệu & fallback
> “**AI — Model — Model:** GPT-4 / model tốt nhất. **Lý do:** AI mạnh.”

> “**Data:** Dữ liệu từ user.”

> “**Dependencies:** cần OpenAI API.”

> “**Fallback khi AI sai:** Hiện **thông báo lỗi**; user thử lại.”

### 1.5. Data flow (mô tả kiến trúc — bổ sung cho audit)
File công nợ + danh bạ đối tác (upload) → **lưu trữ app** (chưa rõ region) → **prompt + dữ liệu** gửi **OpenAI API** → **sinh tin nhắc** → user **copy** / *(sau này)* **Zalo OA gửi** → đối tác nhận trên Zalo.  

### 1.6. Tech stack / vendor (theo PRD + giả định hợp lý)
- **LLM/API:** OpenAI API (GPT-4x — cần ghi đúng model ID khi triển khai).  
- **Vector DB:** Không nêu trong PRD — coi là **chưa có / không bắt buộc MVP**.  
- **Hosting/Cloud region:** **Chưa nêu** trong PRD → rủi ro PDPL/CTIA chưa đóng.  
- **Payment:** Chưa nêu.  
- **Logging/Monitoring:** Chưa nêu (rủi ro Luật AI & điều tra nội bộ).  

---

## 2) Danh sách vi phạm / thiếu sót tuân thủ (≥7, đủ 4 loại)

VI PHẠM 1: Marketing metric “dễ hơn ~50%” không có căn cứ đo
- **Luật áp dụng:** BLHS  
- **Điều:** **Điều 198** (Lừa dối khách hàng) — rủi ro khi đưa ra thương mại hóa  
- **Bằng chứng trong sản phẩm:** “**Success metrics — Primary:** người dùng cảm thấy **dễ hơn ~50%** so với trước *(metric cảm giác — khó falsifiable)*.”  
- **Pattern khớp với:** **Kera** (claim không gắn evidence, dễ thổi phồng công dụng)  
- **Hành động sửa (1 tuần):**
  1. Xóa/replace mọi public copy có **% cải thiện** cho đến khi có baseline.  
  2. Đặt metric đo được: **thời gian soạn tin**, **tỷ lệ copy**, **tỷ lệ chỉnh sửa**.  
  3. Lưu **bảng đo** (10–20 phiên) như evidence nội bộ.  
- **Deadline:** Trước khi mở đăng ký public / trả phí.  

VI PHẠM 2: Bán ý “AI thông minh” trong khi PRD xác nhận đây là giả định rủi ro nhất
- **Luật áp dụng:** BLHS  
- **Điều:** **Điều 198**  
- **Bằng chứng trong sản phẩm:** “**Riskiest Assumption:** Người dùng sẽ thích dùng AI vì AI ‘thông minh’.”  
- **Pattern khớp với:** **Kera** (biết rõ là giả định chưa kiểm chứng nhưng dễ biến thành quảng cáo nếu ra thị trường)  
- **Hành động sửa (1 tuần):**
  1. Tách **nội bộ** vs **marketing**: không dùng “thông minh” như promise.  
  2. UI: “**Gợi ý bởi AI** — cần kiểm tra trước khi gửi”.  
  3. Viết **kịch bản test** 5 người để bác/bỏ giả định.  
- **Deadline:** Cùng sprint MVP demo.  

VI PHẠM 3: Claim kỹ thuật “GPT-4 / model tốt nhất / AI mạnh” dễ hiểu nhầm là cam kết chất lượng đầu ra
- **Luật áp dụng:** BLHS  
- **Điều:** **Điều 198**  
- **Bằng chứng trong sản phẩm:** “**Model:** GPT-4 / model tốt nhất. **Lý do:** AI mạnh.”  
- **Pattern khớp với:** **Kera**  
- **Hành động sửa (1 tuần):**
  1. Thay bằng mô tả trung thực: provider + **model version** + **giới hạn**.  
  2. Thêm disclaimer: output có thể sai; user chịu trách nhiệm nội dung gửi đối tác.  
  3. Lưu **prompt policy** + phiên bản model theo release.  
- **Deadline:** Trước bản build có người dùng ngoài.  

VI PHẠM 4: Xử lý dữ liệu cá nhân chỉ mô tả “Dữ liệu từ user” — thiếu ROPA/DPIA/CTIA và kiểm soát thiết kế
- **Luật áp dụng:** PDPL **91/2025/QH15**  
- **Điều:** **Điều 30** (AI / dữ liệu lớn / đám mây — yêu cầu kiểm soát bảo mật, auditable, DPIA trong 60 ngày, DPO theo lộ trình)  
- **Bằng chứng trong sản phẩm:** “**Data:** Dữ liệu từ user.”  
- **Pattern khớp với:** **CIC** (thiếu kiểm soát & tài liệu hóa luồng dữ liệu nhạy cảm)  
- **Hành động sửa (1 tuần):**
  1. Lập **bảng xử lý dữ liệu** (loại dữ liệu, mục đích, căn cứ pháp lý, retention, subprocessors).  
  2. Khởi tạo **DPIA** + **CTIA** cho OpenAI.  
  3. Cấm quy trình debug kiểu paste lên ChatGPT consumer.  
- **Deadline:** **60 ngày** kể từ ngày bắt đầu xử lý DL cá nhân thật (theo handbook PDPL).  

VI PHẠM 5: Chuyển dữ liệu cá nhân (file công nợ + nội dung nhắc nợ) sang OpenAI nhưng PRD chưa có CTIA & biện pháp chuyển giao
- **Luật áp dụng:** PDPL  
- **Điều:** **Điều 30** (kèm hành lang chuyển dữ liệu xuyên biên giới — thực hiện CTIA theo quy trình)  
- **Bằng chứng trong sản phẩm:** “**Dependencies:** cần OpenAI API.” + ngữ cảnh MVP xử lý **SĐT/Zalo/tên** trong file nợ.  
- **Pattern khớp với:** **CIC**  
- **Hành động sửa (1 tuần):**
  1. Xác định **region lưu trữ** app + region xử lý OpenAI.  
  2. Ký/khoá điều khoản xử lý dữ liệu với OpenAI (DPA) và lưu hồ sơ.  
  3. Áp dụng **tối thiểu hóa dữ liệu** trong prompt (mask cột không cần).  
- **Deadline:** Trước khi chạy DL thật qua API.  

VI PHẠM 6: Hệ thống AI sinh nội dung + kênh Zalo — chưa phân loại tầng & chưa có nhãn/giám sát theo Luật AI VN
- **Luật áp dụng:** Luật AI Việt Nam **134/2025/QH15**  
- **Điều:** **Điều 9** (phân loại rủi ro)  
- **Bằng chứng trong sản phẩm:** “dùng **AI viết tin Zalo nhắc khách**” + “**gửi Zalo tự động**” (roadmap).  
- **Pattern khớp với:** **CIC** *(coi là thiếu khung quản trị triển khai AI an toàn — tương tự thiếu kiểm soát trong hệ thống dữ liệu lớn)*  
- **Hành động sửa (1 tuần):**
  1. Ghi nhận phân loại **Tầng trung bình** + lý do (gen nội dung, dễ nhầm lẫn).  
  2. UI: nhãn **AI-generated suggestion** + khuyến nghị **human review** trước gửi.  
  3. Lưu log: **prompt template version**, model, user chỉnh sửa trước gửi.  
- **Deadline:** Theo **âm hạn 12 tháng** (không phải y tế/giáo dục/tài chính theo mô tả hiện tại) — vẫn làm sớm để giảm rủi ro.  

VI PHẠM 7: Cung cấp khả năng gửi tin hàng loạt qua Zalo OA — thiếu abuse monitoring & quy trình khi có dấu hiệu lạm dụng
- **Luật áp dụng:** BLHS  
- **Điều:** **Điều 324** (khi có dấu hiệu khách dùng hạ tầng cho hành vi phạm tội / rửa tiền — pattern “biết mà vẫn tiếp tục”) — nhánh **rủi ro điều tra** nếu có report nghiêm trọng  
- **Bằng chứng trong sản phẩm:** “**Tích hợp Zalo OA gửi tin tự động** — nếu kịp trong tuần *(scope lỏng)*.”  
- **Pattern khớp với:** **Pips / Shark Bình** (cung cấp hạ tầng giao dịch/truyền tin khi có dấu hiệu lạm dụng)  
- **Hành động sửa (1 tuần):**
  1. Viết **AUP**: cấm quấy rối, đe dọa, lừa đảo, nhắn tin sai sự thật.  
  2. Thiết lập **kênh report abuse** + SLA xử lý.  
  3. Giới hạn tốc độ gửi + cờ **review bắt buộc** khi vượt ngưỡng.  
- **Deadline:** Trước khi bật **auto-send** production.  

VI PHẠM 8: Fallback “báo lỗi thử lại” chưa đủ cho rủi ro sai nội dung nhắc nợ (thiệt hại uy tín/pháp lý)
- **Luật áp dụng:** BLHS (có thể liên quan **Điều 198** nếu nội dung sai làm đối tác tin và hành động) + PDPL (nguyên tắc chính xác)  
- **Điều:** **Điều 198**; PDPL (nguyên tắc xử lý — cần map chi tiết khi có vụ cụ thể)  
- **Bằng chứng trong sản phẩm:** “**Fallback khi AI sai:** Hiện **thông báo lỗi**; user thử lại.”  
- **Pattern khớp với:** **Kera** (thiếu kiểm soát chất lượng tuyên bố đưa ra thị trường)  
- **Hành động sửa (1 tuần):**
  1. Thêm bước **so sánh** số tiền/hạn với dữ liệu bảng trước khi hiển thị tin.  
  2. Bắt buộc **xác nhận** (“Tôi đã đọc và chỉnh sửa”) trước copy/send.  
  3. Lưu **phiên bản tin đã gửi** để truy vết.  
- **Deadline:** Trước pilot với DL thật.  

---

## 3) TOP 5 vi phạm / rủi ro nghiêm trọng nhất
1. **VP4 + VP5** (PDPL Điều 30 — thiếu DPIA/CTIA + chuyển OpenAI) — *dễ bị hỏi truy vết nhất với sản phẩm có SĐT/Zalo/file nợ.*  
   - **3 actions:** (1) Hoàn thành ROPA + DPIA skeleton, (2) CTIA cho OpenAI + chọn region, (3) DPA + minimization prompt.  
2. **VP1** (Điều 198 — “dễ hơn ~50%”) — *claim không đo được.*  
   - **3 actions:** (1) Gỡ khỏi mọi kênh public, (2) thay metric đo được, (3) lưu bảng evidence 2 tuần.  
3. **VP7** (Điều 324 — Zalo OA auto thiếu abuse control) — *rủi ro hạ tầng tin nhắn.*  
   - **3 actions:** (1) AUP + report channel, (2) rate limit + review gate, (3) đừng ship auto-send khi chưa có log.  
4. **VP6** (Luật AI Điều 9 — chưa phân loại/ nhãn/ log) — *bắt buộc theo lộ trình VN.*  
   - **3 actions:** (1) Biên bản phân loại tầng TB, (2) UI label AI, (3) audit log model/prompt.  
5. **VP2** (Điều 198 — “AI thông minh” là risky assumption) — *nếu marketing hóa sẽ rất xấu.*  
   - **3 actions:** (1) Rewrite messaging, (2) user test 5 người, (3) gắn evidence vào `marketing_claims_audit.md`.  

## 4) Checklist đạt rubric (tick)
- [x] Có ≥7 vi phạm (đủ 4 loại: marketing/PDPL/Luật AI/vendor-abuse)  
- [x] Mỗi vi phạm có điều luật cụ thể  
- [x] Mỗi vi phạm có trích nguyên văn bằng chứng  
- [x] Mỗi vi phạm khớp pattern **Kera / Pips / CIC**  
- [x] TOP 5 có 3 hành động sửa mỗi cái  
- [x] Output 100% tiếng Việt  
