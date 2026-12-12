# 03. Cấu Trúc Phân Rã Công Việc (WBS) Và Từ Điển WBS

- **Học phần:** CSE392 - Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom11-66httt2` (Nhóm 11)
- **Đề tài NCKH:** **Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên**
- **Thành viên phụ trách chính tệp tài liệu:** Nguyễn Thành Đô (`2451160757` - AI Agent & Backend Developer)
- **Tài liệu liên quan:**
  - [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md)
  - [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md)

---

## 1. Quy Ước Cấu Trúc WBS 3 Cấp

Cấu trúc phân rã công việc (**Work Breakdown Structure - WBS**) của dự án được thiết kế chuẩn **3 cấp** bám sát đường cơ sở phạm vi:
- **Cấp 1 — Dự án (`0.0`):** Toàn bộ dự án *Hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên*.
- **Cấp 2 — Giai đoạn / Hạng mục lớn (`1.0` – `5.0`):** 5 nhóm hạng mục vòng đời dự án (Quản lý dự án; Phân tích & Thiết kế; Dữ liệu & Lõi AI Agent; Phát triển Web & Tích hợp; Kiểm thử, Đánh giá & Bàn giao).
- **Cấp 3 — Gói công việc / Work Packages (`1.1` – `5.4`):** **21 gói công việc** độc lập, có thể gán trách nhiệm RACI rõ ràng, ước lượng tiến độ và nghiệm thu đầu ra cụ thể.

> **Quy ước mức ưu tiên:** `(M)` = *Must have* (bắt buộc hoàn thành cho bản Web MVP); `(S)` = *Should have* (triển khai bổ sung sau khi hoàn thành lõi MVP).

---

## 2. Sơ Đồ Cây WBS 3 Cấp

```mermaid
flowchart TD
    ROOT["0.0 Hệ thống AI Agent phân tích xu hướng ngành nghề"]

    W1["1.0 Khởi tạo & Quản lý dự án"]
    W2["2.0 Phân tích & Thiết kế hệ thống"]
    W3["3.0 Dữ liệu thị trường & Lõi AI Agent"]
    W4["4.0 Phát triển Web & Tích hợp"]
    W5["5.0 Kiểm thử, Đánh giá & Bàn giao"]

    ROOT --> W1
    ROOT --> W2
    ROOT --> W3
    ROOT --> W4
    ROOT --> W5

    W1 --> W1_1["1.1 Tổng quan, Mục tiêu & Phạm vi"]
    W1 --> W1_2["1.2 WBS, RACI & Kiểm soát thay đổi"]
    W1 --> W1_3["1.3 Thiết lập GitHub & Quy trình nhóm"]
    W1 --> W1_4["1.4 Theo dõi tiến độ, Rủi ro & Họp Sprint"]

    W2 --> W2_1["2.1 Khảo sát nhu cầu & User Stories"]
    W2 --> W2_2["2.2 Thiết kế luồng UX/UI & Wireframe"]
    W2 --> W2_3["2.3 Kiến trúc tổng thể Web-API-RAG-LLM"]
    W2 --> W2_4["2.4 Thiết kế lược đồ CSDL chuẩn hóa"]

    W3 --> W3_1["3.1 CSDL & Bộ dữ liệu mẫu (HM-05)"]
    W3 --> W3_2["3.2 Vector Store & Index RAG (HM-09)"]
    W3 --> W3_3["3.3 Tool truy vấn & Skill Gap (HM-09, HM-11)"]
    W3 --> W3_4["3.4 Prompt, Citation & Disclaimer (HM-15)"]
    W3 --> W3_5["3.5 Pipeline cập nhật định kỳ (Should - HM-06)"]

    W4 --> W4_1["4.1 Backend API Hồ sơ & Chat (HM-02, HM-10)"]
    W4 --> W4_2["4.2 Bảo mật API & Rate Limit (HM-16)"]
    W4 --> W4_3["4.3 Frontend Hồ sơ & Chat UI (HM-02, 10, 11, 15)"]
    W4 --> W4_4["4.4 Dashboard xu hướng (HM-07)"]
    W4 --> W4_5["4.5 Tài khoản, So sánh & Admin (Should)"]

    W5 --> W5_1["5.1 Test Case & Golden Eval Set (HM-17)"]
    W5 --> W5_2["5.2 Kiểm thử tích hợp & Sửa lỗi (HM-16, 17)"]
    W5 --> W5_3["5.3 Triển khai Demo & Tài liệu chạy"]
    W5 --> W5_4["5.4 Báo cáo tổng kết & Slide bảo vệ"]
```

---

## 3. Bảng Từ Điển WBS (WBS Dictionary) — Chi Tiết 21 Gói Công Việc Cấp 3

### Giai đoạn `1.0`: Khởi tạo & Quản lý dự án

| Mã WBS | Tên gói công việc (Cấp 3) | Mô tả công việc chi tiết | Đầu ra dự kiến (Deliverable) | Ưu tiên |
| :---: | :--- | :--- | :--- | :---: |
| **1.1** | Xác định tổng quan, mục tiêu SMART & tuyên bố phạm vi | Chuyển hóa đề tài NCKH thành mục tiêu SMART, danh sách Stakeholders, bảng Deliverables + Acceptance Criteria và ranh giới In/Out-of-Scope theo MoSCoW (`HM-01`..`HM-22`). | `01_tong_quan_va_muc_tieu.md` và `02_tuyen_bo_pham_vi.md` đã phê duyệt nội bộ. | **M** |
| **1.2** | Xây dựng WBS 3 cấp, ma trận RACI & quy trình Change Control | Phân rã toàn bộ dự án thành 3 cấp (`0.0` -> `1.0`..`5.0` -> `1.1`..`5.4`), lập Từ điển WBS, ánh xạ RACI 5 thành viên và ban hành quy trình kiểm soát thay đổi phạm vi (CR). | `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, `05_kiem_soat_thay_doi_pham_vi.md`. | **M** |
| **1.3** | Thiết lập kho Git, chuẩn nhánh nhóm & quy ước làm việc | Cấu hình kho Fork `project-qldacnttt`, chuẩn hóa nhánh `nhom11-66httt2`, hoàn thiện `danhsachnhom.md` với thông tin thật và quy ước commit `[task01]`..`[taskN]`. | Repository chuẩn cấu trúc thư mục `nhom11-66httt2/`, 100% thành viên tham gia push hợp lệ. | **M** |
| **1.4** | Theo dõi tiến độ Sprint, quản lý rủi ro & điều phối họp tuần | Tổ chức họp Sprint hàng tuần (Tuần 1–10), cập nhật tiến độ thực hiện các mốc `M1`–`M4`, nhận diện rủi ro (API timeout, thiếu dữ liệu, trễ deadline) và lưu nhật ký thay đổi. | Biên bản họp tuần, Bảng theo dõi tiến độ Sprint và Sổ theo dõi rủi ro. | **M** |

### Giai đoạn `2.0`: Phân tích nghiệp vụ & Thiết kế hệ thống

| Mã WBS | Tên gói công việc (Cấp 3) | Mô tả công việc chi tiết | Đầu ra dự kiến (Deliverable) | Ưu tiên |
| :---: | :--- | :--- | :--- | :---: |
| **2.1** | Khảo sát nhu cầu THPT/Sinh viên & đặc tả User Stories | Tổng hợp câu hỏi thường gặp của học sinh THPT và sinh viên; viết đầy đủ User Stories (`US-01`..`US-11`) kèm *Acceptance Criteria* dạng Given–When–Then ánh xạ 100% mục *Must have*. | Tài liệu đặc tả User Stories + Ma trận truy vết (`HM` -> `US` -> `WBS`). | **M** |
| **2.2** | Thiết kế luồng trải nghiệm người dùng (UX) & Wireframe UI | Thiết kế luồng điều hướng cho 2 nhóm đối tượng (THPT / Sinh viên) trên Desktop và Mobile: màn hình chọn vai trò & nhập hồ sơ, Dashboard biểu đồ và khung Chat AI Agent. | Bộ Wireframe / Mockup giao diện cho Form hồ sơ, Dashboard và Chat UI. | **M** |
| **2.3** | Thiết kế kiến trúc tổng thể (Web – API – RAG – LLM) | Xác định kiến trúc thành phần hệ thống, đặc tả các endpoint REST/Streaming API, luồng xử lý RAG + Tool-calling, cơ chế quản lý phiên và lớp bảo mật server-side. | Sơ đồ kiến trúc hệ thống, đặc tả API contract và luồng dữ liệu AI Agent. | **M** |
| **2.4** | Thiết kế lược đồ CSDL chuẩn hóa ngành nghề & phiên chat | Thiết kế các bảng thực thể (Ngành nghề, Nhóm ngành, Kỹ năng, Xu hướng thị trường theo năm, Nguồn trích dẫn, Hồ sơ phiên, Lịch sử hội thoại) đảm bảo toàn vẹn khóa ngoại. | Sơ đồ ERD và tài liệu đặc tả bảng dữ liệu chuẩn hóa. | **M** |

### Giai đoạn `3.0`: Dữ liệu thị trường & Lõi AI Agent

| Mã WBS | Tên gói công việc (Cấp 3) | Mô tả công việc chi tiết | Đầu ra dự kiến (Deliverable) | Ưu tiên |
| :---: | :--- | :--- | :--- | :---: |
| **3.1** | Thu thập, làm sạch & nạp bộ dữ liệu mẫu ngành nghề/kỹ năng | Tổng hợp dữ liệu từ nguồn công khai hợp lệ cho tối thiểu 15–20 ngành/vị trí tại Việt Nam (`HM-05`); làm sạch, chuẩn hóa đơn vị/dải thu nhập và gắn siêu dữ liệu nguồn trích dẫn cho mọi bản ghi. | Bộ dữ liệu chuẩn hóa + *Seed script* tái tạo dữ liệu sạch không lỗi kiểm tra ràng buộc. | **M** |
| **3.2** | Xây dựng kho tri thức Vector Store / Index phục vụ RAG | Xây dựng pipeline phân đoạn văn bản (*chunking*), tạo vector embedding và lưu chỉ mục tìm kiếm ngữ nghĩa cho mô tả ngành nghề, kỹ năng và báo cáo xu hướng (`HM-09`). | Module Vector Store/Index hoạt động ổn định, trả về top-k đoạn văn bản kèm metadata nguồn. | **M** |
| **3.3** | Xây dựng công cụ truy vấn xu hướng & phân tích *Skill Gap* | Lập trình các hàm Tool-calling để AI Agent truy vấn số liệu xu hướng thật từ CSDL, gợi ý 3–5 nhóm ngành cho THPT và đối chiếu tính *Skill Gap* 3 phần cho Sinh viên (`HM-09`, `HM-11`). | Bộ Tool/Function cho AI Agent kèm log ghi nhận công cụ đã gọi phục vụ kiểm chứng. | **M** |
| **3.4** | Tinh chỉnh System Prompt, *Source Citation* & *AI Disclaimer* | Thiết kế System Prompt phân vai THPT (ngôn ngữ phổ thông dễ hiểu) và Sinh viên (phân tích chuyên sâu), ép Agent trích dẫn nguồn từ RAG/Tool và báo giới hạn khi thiếu dữ liệu (`HM-15`). | Bộ System Prompt chuẩn hóa + cơ chế định dạng khối *"Nguồn tham khảo"* & *AI Disclaimer*. | **M** |
| **3.5** | Xây dựng pipeline tự động cập nhật dữ liệu định kỳ | Viết job/script thu thập và chuẩn hóa cập nhật định kỳ số liệu từ nguồn công khai/API hợp lệ vào CSDL và re-index RAG (`HM-06`). *(Thực hiện sau khi xong phần lõi MVP).* | Script/Pipeline đồng bộ dữ liệu theo lịch kèm tài liệu cấu hình. | **S** |

### Giai đoạn `4.0`: Phát triển Ứng dụng Web & Tích hợp

| Mã WBS | Tên gói công việc (Cấp 3) | Mô tả công việc chi tiết | Đầu ra dự kiến (Deliverable) | Ưu tiên |
| :---: | :--- | :--- | :--- | :---: |
| **4.1** | Xây dựng Backend API tiếp nhận hồ sơ & điều phối hội thoại | Cài đặt các API endpoint lưu hồ sơ THPT/Sinh viên theo phiên, chuyển tiếp hội thoại nhiều lượt tới AI Agent và trả về kết quả kèm nguồn trích dẫn (`HM-02`, `HM-10`). | Hệ thống Backend API hoạt động ổn định, kết nối thông suốt giữa Frontend và AI Agent. | **M** |
| **4.2** | Cài đặt bảo mật API, kiểm tra input & *Rate Limiting* | Ẩn toàn bộ khóa API qua biến môi trường `.env`, cài đặt validation đầu vào (chặn rỗng, > 2.000 ký tự, HTML/mã độc trả HTTP `400`) và *Rate Limiting* (trả HTTP `429`) (`HM-16`). | Middleware bảo mật & Rate Limiting hoạt động đúng chuẩn trên các endpoint AI. | **M** |
| **4.3** | Phát triển giao diện chọn đối tượng, nhập hồ sơ & Chat UI | Lập trình giao diện Web responsive tách form THPT và Sinh viên (kèm tag kỹ năng tự do), màn hình chat nhiều lượt có *loading/streaming*, khóa gửi trùng, khối nguồn trích dẫn và *AI Disclaimer* (`HM-02`, `10`, `11`, `15`). | Giao diện Frontend Form hồ sơ & Chat UI tương thích cả desktop và mobile. | **M** |
| **4.4** | Phát triển Dashboard trực quan hóa xu hướng ngành & kỹ năng | Xây dựng API cung cấp số liệu tổng hợp và màn hình Dashboard hiển thị tối thiểu 2 biểu đồ (tăng trưởng ngành, top kỹ năng) kèm bộ lọc đối tượng/nhóm ngành phản hồi < 2s (`HM-07`). | Màn hình Dashboard trực quan hóa xu hướng tích hợp dữ liệu thật từ CSDL. | **M** |
| **4.5** | Phát triển trang Tài khoản, Lịch sử, So sánh ngành & Admin | Bổ sung các màn hình đăng ký/đăng nhập (`HM-01`), xem lại lịch sử tư vấn (`HM-03`), so sánh song song 2–3 ngành (`HM-08`) và Admin Portal quản lý dữ liệu (`HM-14`). *(Ưu tiên sau lõi MVP).* | Bộ tính năng mở rộng *Should have* tích hợp hoàn chỉnh trên Web. | **S** |

### Giai đoạn `5.0`: Kiểm thử, Đánh giá & Bàn giao

| Mã WBS | Tên gói công việc (Cấp 3) | Mô tả công việc chi tiết | Đầu ra dự kiến (Deliverable) | Ưu tiên |
| :---: | :--- | :--- | :--- | :---: |
| **5.1** | Lập bộ Test Case chức năng & *Golden Evaluation Set* cho AI | Thiết kế Test Case bao phủ 100% `US-01`..`US-10` (luồng thành công & ngoại lệ) và bộ 15–20 câu hỏi chuẩn đánh giá độ bám sát ngữ cảnh, chống bịa số liệu và trích dẫn nguồn của AI Agent (`HM-17`). | Tài liệu Test Case + Rubric & Bộ 15–20 câu hỏi chuẩn (*Golden Evaluation Set*). | **M** |
| **5.2** | Thực thi kiểm thử tích hợp, kiểm tra bảo mật & sửa lỗi | Chạy test chức năng, test giới hạn HTTP `400`/`429`, đánh giá chất lượng phản hồi AI trên bộ câu hỏi chuẩn, ghi nhận log lỗi và kiểm chứng khắc phục toàn bộ lỗi *Critical/High* (`HM-16`, `HM-17`). | Báo cáo kết quả kiểm thử (Test Report) và danh sách lỗi đã đóng. | ***M*** |
| **5.3** | Triển khai môi trường Demo trực tuyến & viết hướng dẫn sử dụng | Cấu hình triển khai bản Web MVP lên môi trường Demo truy cập qua URL, kiểm tra chạy thử từ đầu đến cuối và hoàn thiện `README` hướng dẫn cài đặt/chạy mã nguồn. | Link bản Demo hoạt động ổn định + Tài liệu hướng dẫn cài đặt và sử dụng. | **M** |
| **5.4** | Tổng hợp báo cáo đồ án cuối kỳ & slide thuyết trình bảo vệ | Tổng hợp kết quả nghiên cứu, kiến trúc hệ thống, số liệu kiểm thử, bài học kinh nghiệm quản lý dự án vào báo cáo tổng kết và thiết kế slide bảo vệ nhóm. | Báo cáo đồ án hoàn chỉnh + Bộ Slide thuyết trình bảo vệ trước giảng viên/hội đồng. | ***M*** |
