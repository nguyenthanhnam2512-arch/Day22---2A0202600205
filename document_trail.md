# Document Trail — Công nợ SME + AI tin Zalo (MVP)

**Date:** 08/05/2026  
**Owner:** Nguyễn Thành Nam  

## Bảng đối chiếu 5 loại hồ sơ (bảo vệ founder cá nhân)

| # | Loại | Status (✓/✗) | Link/Path | Deadline build |
|---|------|--------------|----------|----------------|
| 1 | Nhật ký kiểm thử claim AI (chống Điều 198 kiểu Kera) | **✓** *(bản đầu)* | `marketing_claims_audit.md` (cùng thư mục Day 22) | Cập nhật lại sau mỗi đợt marketing mới |
| 2 | Hồ sơ rà soát điều khoản vendor (AI/Cloud/Payment) | **✗** | Lưu khi có: OpenAI Data Processing Addendum + ToS | 15/05/2026 |
| 3 | Nhật ký giám sát giao dịch bất thường / abuse monitoring (chống Điều 324 kiểu Pips) | **✗** | *(áp dụng mạnh khi bật Zalo OA gửi hàng loạt)* | 30/05/2026 |
| 4 | DPIA / CTIA đã nộp (PDPL Điều 30) | **✗** | *(sẽ lưu tại Notion/Drive nội bộ — chưa có link)* | Trong **60 ngày** kể từ ngày bắt đầu xử lý DL cá nhân thật |
| 5 | Phê duyệt nội dung marketing (founder ký trước launch/livestream) | **✗** | Template ký: PRD + 1 trang landing khi có | Trước lần **public beta** đầu tiên |

## TOP 1 ưu tiên
**Loại:** **#4 — DPIA / CTIA**  
**Lý do:** PRD xác định phụ thuộc **OpenAI API** và xử lý **file công nợ + Zalo/SĐT**; đây là điểm có **chuyển dữ liệu xuyên biên giới** + dữ liệu nhạy cảm kinh doanh, nhưng PRD chưa có khung tuân thủ → dễ lộ “biết rõ là không biết” nếu bị hỏi truy vết.  

## Template build trong 1 tuần

### Người chịu trách nhiệm
- **Name:** Nguyễn Thành Nam  
- **Role:** Founder / Product  

### Tần suất cập nhật
- **DPIA/CTIA:** 1 lần bản đầu + cập nhật khi **đổi luồng dữ liệu** (thêm Zalo OA, đổi region cloud, đổi model/provider).  

### Sample 3–5 dòng (copy/paste để bắt đầu dùng ngay)
**Ngày:** 08/05/2026  
**Hạng mục:** CTIA — OpenAI API cho tính năng “AI viết tin nhắc nhắc nợ”  
**Phạm vi dữ liệu:** File upload công nợ (cột tên/SĐT/Zalo/số tiền/hạn) + prompt người dùng  
**Biện pháp giảm thiểu:** Ẩn/minh họa cột nhạy cảm nếu có; không dùng ChatGPT consumer cho DL thật; logging nội bộ  
**Kết luận:** **Đang thiếu** bản CTIA hoàn chỉnh — **Fail** cho đến khi có tài liệu và phê duyệt nội bộ  
**Hành động tiếp theo:** Nam hoàn thành skeleton DPIA/CTIA + checklist vendor OpenAI trước 15/05/2026  
