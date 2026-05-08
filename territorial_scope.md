# Territorial Scope — Công nợ SME + AI tin Zalo (MVP)

**Date:** 08/05/2026  
**Owner:** Nguyễn Thành Nam  

## Câu hỏi 1: User EU?
- Có user EU hiện tại: **0**  
- Kế hoạch mở rộng EU 12 tháng: **NO** (MVP tập trung SME Việt Nam; chưa có kế hoạch bán tại EU trong 12 tháng)  
- **Kết luận:** **EU AI Act áp dụng = NO** *(ở thời điểm này)* — vẫn theo dõi nếu có KH EU hoặc marketing nhắm EU.  
- Ghi chú: Nếu sau này có user EU → cần đánh giá GDPR + đại diện EU (nếu áp dụng) + nhánh high-risk EU AI Act theo use case.

## Câu hỏi 2: Dữ liệu Việt Nam?

### Loại dữ liệu cá nhân đang xử lý (liệt kê tối thiểu 5)
1. **Họ tên** nhân sự phía SME (kế toán/chủ) và có thể **tên đối tác nợ** (cá nhân hoặc chủ hộ kinh doanh).  
2. **Số điện thoại / Zalo** dùng để nhắc nợ (thường là DL liên lạc cá nhân).  
3. **Email đăng ký / liên hệ** của người dùng doanh nghiệp.  
4. **Nội dung tin nhắn** do AI gợi ý và log thao tác (có thể chứa thông tin nhận diện đối tác).  
5. **File upload công nợ** (CSV/Excel): có thể chứa **địa chỉ, MST, ghi chú**, hoặc lỡ lẫn **CCCD** nếu người dùng nhập tay — cần coi là rủi ro thực tế.  
6. *(Bổ sung)* **Nhật ký kỹ thuật:** IP, user-agent, session (xác định thiết bị).

### Có chuyển dữ liệu ra nước ngoài?
- Dùng vendor AI nước ngoài (**OpenAI API** theo PRD): **YES**  
- Cloud đặt ngoài VN (AWS/Azure/GCP region ngoài VN): **CHƯA XÁC ĐỊNH** *(PRD chưa ghi region — mặc định phải làm rõ trong kiến trúc)*  
- **Kết luận:** **PDPL áp dụng = YES**  
- **CTIA (đánh giá tác động chuyển dữ liệu xuyên biên giới):** **YES** *(khi gửi/lưu dữ liệu cá nhân liên quan đối tác nợ + nội dung tin nhắc tới OpenAI)*  
- Ghi chú rủi ro nhanh: PRD chỉ ghi **“Dữ liệu từ user”** — thiếu phân loại & kiểm soát → dễ lặp pattern **engineer paste lên ChatGPT công cộng** nếu team debug không quy trình.

## Câu hỏi 3: Tầng rủi ro Luật AI VN (Điều 9)
- Phân loại: **Trung bình**  
- Lập luận (1 câu): Sản phẩm dùng **AI tạo nội dung** (tin nhắc) có thể **gây nhầm lẫn** nếu người nhận tưởng là người soạn tay hoặc tưởng có hiệu lực pháp lý; đồng thời có kênh **Zalo** (giao tiếp với người nhận).  
- Nghĩa vụ tương ứng (tóm tắt):  
  - **Dán nhãn / thông báo “đây là nội dung do AI gợi ý”** trong UI trước khi copy/gửi.  
  - **Thông báo Bộ KH&CN** theo quy định cho hệ thống **tầng trung bình** (khi triển khai thương mại, theo lộ trình/âm hạn).  
  - Chuẩn bị **log** phiên bản model/prompt chính (tối thiểu nội bộ) để giải trình.

## 4 deadlines đã note vào Notion/Calendar
- [x] 01/01/2026 — PDPL hiệu lực (đã qua)  
- [x] 01/03/2026 — Luật AI VN hiệu lực (đã qua)  
- [ ] 02/08/2026 — EU AI Act high-risk hiệu lực đầy đủ *(dự phòng nếu mở EU)*  
- [ ] 01/03/2027 — Hết ân hạn cho startup non-health/edu/finance  
