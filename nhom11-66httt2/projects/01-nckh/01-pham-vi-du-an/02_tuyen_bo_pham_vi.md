# 02. Tuyên Bố Phạm Vi Dự Án (Project Scope Statement)

- **Học phần:** CSE392 - Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom11-66httt2` (Nhóm 11)
- **Đề tài NCKH:** **Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên**
- **Thành viên phụ trách chính tệp tài liệu:** Lê Yến Vi (`2451160851` - BA / QA & Documentation)
- **Tài liệu liên quan:** [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md)

---

## 1. Mục Đích Và Nguyên Tắc Chốt Phạm Vi

Tài liệu này xác lập đường cơ sở phạm vi (*Scope Baseline*) cho phiên bản Web MVP của đề tài NCKH, làm căn cứ kiểm soát khối lượng công việc trong 10 tuần, xác định tiêu chí nghiệm thu từng sản phẩm bàn giao và ngăn ngừa phình to phạm vi (*Scope Creep*).

Toàn bộ yêu cầu kỹ thuật của hệ thống được phân loại theo phương pháp **MoSCoW** (`HM-01` đến `HM-22`):
- **Must have (9 hạng mục — Bắt buộc cho MVP):** `HM-02`, `HM-05`, `HM-07`, `HM-09`, `HM-10`, `HM-11`, `HM-15`, `HM-16`, `HM-17`.
- **Should have (5 hạng mục — Ưu tiên cao, triển khai sau lõi MVP):** `HM-01`, `HM-03`, `HM-06`, `HM-08`, `HM-14`.
- **Could have (3 hạng mục — Vùng đệm nếu còn thời gian):** `HM-04` (trắc nghiệm Holland/RIASEC), `HM-12` (xuất PDF), `HM-13` (đọc CV PDF & gợi ý khóa học).
- **Won't have (5 hạng mục — Ngoài phạm vi giai đoạn hiện tại):** `HM-18`..`HM-22`.

---

## 2. Danh Mục Sản Phẩm Bàn Giao (Deliverables) Và Tiêu Chí Nghiệm Thu

| Mã SP | Nhóm / Sản phẩm bàn giao (Deliverable) | Ánh xạ WBS & HM | Tiêu chí nghiệm thu cụ thể (Acceptance Criteria) |
| :---: | :--- | :---: | :--- |
| **DEL-01** | **Bộ tài liệu Quản lý phạm vi, WBS, RACI & Kiểm soát thay đổi** | `1.1`, `1.2`, `1.3`, `1.4` | Đủ 5 tệp chuẩn cấu trúc trong `nhom11-66httt2/projects/01-nckh/01-pham-vi-du-an/` và `danhsachnhom.md` thông tin thật; **100%** thành viên có commit `[task01]` hợp lệ trên nhánh `nhom11-66httt2`. |
| **DEL-02** | **Hồ sơ đặc tả User Stories, Wireframe, Kiến trúc & ERD** | `2.1`, `2.2`, `2.3`, `2.4` | Danh sách User Stories (`US-01`..`US-11`) bao phủ **100%** hạng mục *Must have*; có bộ Wireframe luồng THPT/SV/Dashboard/Chat, sơ đồ kiến trúc Web–API–RAG–LLM và lược đồ ERD chuẩn hóa. |
| **DEL-03** | **CSDL chuẩn hóa ngành nghề – kỹ năng & Seed Script** | `3.1` (`HM-05`) | Chứa tối thiểu **15–20 ngành/vị trí** đại diện tại Việt Nam với đủ trường: tên ngành, mô tả, kỹ năng cốt lõi, tốc độ tăng trưởng, dải thu nhập tham khảo, năm cập nhật và tên/URL nguồn; **0** bản ghi thiếu nguồn hoặc sai kiểu dữ liệu; *seed script* chạy lại thành công từ đầu. |
| **DEL-04** | **Kho tri thức RAG (Vector Store) & Bộ Tool truy vấn / Skill Gap** | `3.2`, `3.3` (`HM-09`, `HM-11`) | AI Agent thực hiện truy xuất Vector Store/Tool CSDL trước khi tổng hợp câu trả lời; trả về được danh sách **3–5 nhóm ngành** cho THPT hoặc phân tích đủ **3 phần** *(Đã đáp ứng / Skill Gap phân loại Cốt lõi – Nên bổ sung / Lộ trình ngắn–trung hạn)* cho Sinh viên; tự động thông báo giới hạn dữ liệu khi câu hỏi nằm ngoài kho tri thức và ghi log Tool/tài liệu đã gọi. |
| **DEL-05** | **System Prompt phân vai, Cơ chế Source Citation & AI Disclaimer** | `3.4` (`HM-15`) | Tách biệt giọng văn giải thích phù hợp cho học sinh THPT và sinh viên; **100%** câu trả lời có số liệu từ RAG hiển thị khối **"Nguồn tham khảo"** (tên tài liệu/nguồn + mốc thời gian) và hiển thị cố định thông báo miễn trừ trách nhiệm (*AI Disclaimer*). |
| **DEL-06** | **Backend API Hồ sơ, Hội thoại & Lớp bảo mật / Rate Limiting** | `4.1`, `4.2` (`HM-02`, `HM-10`, `HM-16`) | API tiếp nhận cấu trúc JSON hồ sơ THPT/SV, duy trì ngữ cảnh hội thoại nhiều lượt; **0** khóa API/secret lộ trên Frontend hoặc lịch sử Git; input rỗng/vượt **> 2.000 ký tự**/chứa mã độc trả HTTP `400`; vượt ngưỡng tần suất (ví dụ **> 15 request/phút** vào endpoint AI) trả HTTP `429`. |
| **DEL-07** | **Frontend Web Responsive: Form hồ sơ, Chat UI & Dashboard xu hướng** | `4.3`, `4.4` (`HM-02`, `HM-07`, `HM-10`, `HM-11`, `HM-15`) | Form tách rõ trường dữ liệu THPT (lớp 10–12, môn thế mạnh, tổ hợp, sở thích) và Sinh viên (chuyên ngành, năm học, kỹ năng multi-select + thêm tự do, vị trí mục tiêu), chặn gửi rỗng; Chat UI có trạng thái *loading/streaming*, khóa gửi trùng lặp và thông báo thân thiện khi timeout; Dashboard có tối thiểu **2 biểu đồ** trực quan, bộ lọc phản hồi **< 2 giây**, hiển thị tốt trên laptop & điện thoại. |
| **DEL-08** | **Gói tính năng mở rộng *(Should have)*** | `3.5`, `4.5` (`HM-01`, `HM-03`, `HM-06`, `HM-08`, `HM-14`) | Chỉ nghiệm thu nếu phần lõi MVP (`DEL-01`..`DEL-07`) đã đóng băng đúng tiến độ: Đăng ký/đăng nhập, lưu lịch sử phiên chat, so sánh song song 2–3 ngành, script đồng bộ dữ liệu định kỳ và Admin Portal quản trị dữ liệu. |
| **DEL-09** | **Bộ Test Case, Kịch bản đánh giá AI & Báo cáo kiểm thử** | `5.1`, `5.2` (`HM-17`) | Bộ Test Case bao phủ **100%** `US-01`..`US-10` (luồng chuẩn + ngoại lệ); bộ **15–20 câu hỏi chuẩn** (*Golden Evaluation Set*) gồm câu hỏi THPT, Sinh viên, ngoài phạm vi và gài bẫy số liệu; **0 lỗi Critical/High** còn tồn đọng trước khi bảo vệ. |
| **DEL-10** | **Bản triển khai Demo trực tuyến, Tài liệu hướng dẫn & Hồ sơ bảo vệ** | `5.3`, `5.4` | URL Demo chạy thử ổn định; tệp hướng dẫn cài đặt & khởi chạy tái lập được; hoàn tất Báo cáo đồ án cuối kỳ và Slide thuyết trình nhóm. |

---

## 3. Phân Định Tường Minh Trong Phạm Vi (In-Scope) Và Ngoài Phạm Vi (Out-of-Scope)

| Hạng mục / Khía cạnh | Trong phạm vi (In-Scope) | Ngoài phạm vi (Out-of-Scope) |
| :--- | :--- | :--- |
| **Nền tảng triển khai** | Ứng dụng Web tương thích đa thiết bị (*Responsive Web App* cho desktop & mobile browser). | Phát triển ứng dụng di động native riêng biệt trên iOS (Swift) và Android (Kotlin/Java). |
| **Đối tượng & Luồng nghiệp vụ** | Phân tách rõ luồng khảo sát & phân tích cho **Học sinh THPT** và **Sinh viên Cao đẳng/Đại học**; hỗ trợ quản trị dữ liệu cơ bản cho **Admin**. | Xây dựng sàn giao dịch việc làm, hệ thống đăng tin tuyển dụng hoặc cổng nộp CV ứng tuyển trực tiếp tới doanh nghiệp (`HM-19`). |
| **Nguồn dữ liệu thị trường** | Chuẩn hóa dữ liệu ngành nghề, kỹ năng, xu hướng tuyển dụng từ các nguồn công khai/báo cáo hợp lệ, có ghi rõ tên/URL nguồn và thời điểm cập nhật. | Thu thập dữ liệu trái phép, cào dữ liệu vượt cơ chế bảo vệ chống bot hoặc vi phạm điều khoản sử dụng (*Terms of Service*) của bên thứ ba. |
| **Công nghệ trí tuệ nhân tạo** | Sử dụng **LLM API bên thứ ba** kết hợp kiến trúc **RAG** (Vector Store) và **Tool-calling** trên dữ liệu chuẩn hóa của nhóm. | Tự huấn luyện (*pre-train*) hoặc thuê cụm GPU *fine-tune* mô hình ngôn ngữ lớn độc lập từ đầu (`HM-20`). |
| **Mô hình dịch vụ & Thanh toán** | Hệ thống phục vụ mục tiêu NCKH, học thuật và hỗ trợ định hướng miễn phí cho học sinh/sinh viên. | Tích hợp cổng thanh toán trực tuyến (VNPAY, MoMo, thẻ quốc tế) và quản lý gói thuê bao trả phí (`HM-21`). |
| **Tư vấn chuyên sâu** | Đưa ra gợi ý định hướng, phân tích *Skill Gap*, lộ trình học tập tham khảo kèm trích dẫn nguồn và *AI Disclaimer*. | Thay thế chuyên gia tư vấn tâm lý/hướng nghiệp hoặc xây dựng hệ thống đặt lịch và gọi video tư vấn 1-1 (`HM-22`). |
| **Tính năng bổ sung linh hoạt** | Các mục *Should have* (`HM-01`, `03`, `06`, `08`, `14`) và *Could have* (`HM-04`, `12`, `13`) chỉ thực hiện khi phần *Must have* đã ổn định. | Mở rộng thêm các module không nằm trong danh sách `HM-01`..`HM-17` nếu chưa được phê duyệt qua Change Request. |

---

## 4. Các Giả Định (Assumptions)

1. **Giả định về hạ tầng LLM API:** Các LLM API bên thứ ba hoạt động ổn định trong suốt 10 tuần đồ án và hạn mức gói miễn phí/sinh viên đủ phục vụ quá trình phát triển, kiểm thử *Golden Evaluation Set* và buổi bảo vệ demo.
2. **Giả định về dữ liệu đầu vào:** Có thể tổng hợp và đối chiếu đủ dữ liệu công khai hợp lệ (báo cáo thị trường lao động IT/kinh tế/kỹ thuật, khung năng lực tuyển dụng phổ biến tại Việt Nam) để chuẩn hóa tối thiểu 15–20 ngành/vị trí trước tuần 5.
3. **Giả định về phối hợp nhân sự:** Cả 5 thành viên Nhóm 11 tham gia đầy đủ các buổi họp Sprint hàng tuần, hoàn thành công việc theo đúng lịch trình và tuân thủ quy trình Git trên nhánh nhóm `nhom11-66httt2`.
4. **Giả định về môi trường người dùng:** Học sinh THPT và sinh viên thử nghiệm sản phẩm sử dụng trình duyệt Web hiện đại (Chrome, Edge, Safari) có kết nối Internet ổn định.

---

## 5. Các Ràng Buộc (Constraints)

1. **Ràng buộc về thời gian:** Toàn bộ dự án gói gọn trong **1 học kỳ (~10 tuần)** chia làm 4 Sprint (*Sprint 0: Tuần 1–2; Sprint 1: Tuần 3–5; Sprint 2: Tuần 6–8; Sprint 3: Tuần 9–10*), bắt buộc đóng băng tính năng MVP (*Feature Freeze*) vào cuối Tuần 8 để dành 2 tuần cuối kiểm thử và hoàn thiện hồ sơ bảo vệ.
2. **Ràng buộc về nhân lực:** Cố định **5 thành viên** Nhóm 11 làm việc song song theo 5 mảng chuyên trách (*PM/System Lead, AI/Backend, Data Engineer, Frontend/UI-UX, BA/QA*), không bổ sung nhân sự ngoài nhóm.
3. **Ràng buộc về ngân sách:** Chi phí dự án tối ưu ở mức sinh viên (ưu tiên thư viện/CSDL mã nguồn mở, nền tảng deploy miễn phí/student tier), bắt buộc áp dụng *Rate Limiting* và giới hạn độ dài input (`<= 2.000` ký tự) để không vượt hạn mức gọi LLM API.
4. **Ràng buộc về công nghệ & độ tin cậy AI:**
   - Khóa API và thông tin cấu hình nhạy cảm chỉ nằm ở biến môi trường máy chủ (`.env`), tuyệt đối không commit lên GitHub.
   - Hệ thống không được tự bịa số liệu thống kê; mọi khuyến nghị nghề nghiệp phải đi kèm trích dẫn nguồn và thông báo miễn trừ trách nhiệm (*AI Disclaimer*).
***
