# Danh Sách Nhóm Và Phân Công Nhiệm Vụ

## 1. Thông Tin Chung

- **Tên nhóm:** `nhom11-66httt2`
- **Tên lớp học phần:** `CSE392` - Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Tên đề tài / dự án:** Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường

---

## 2. Danh Sách Thành Viên

| STT | Họ và Tên             | Mã Sinh Viên | Lớp Sinh Hoạt | Vai Trò Trong Dự Án                                | Nhiệm Vụ Phân Công (Dự án 01 - Nhiệm vụ 01)                                                                              | Tỷ Lệ Đóng Góp (%) | Email                     |
| :-: | :-------------------- | :----------: | :-----------: | :------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------- | :----------------: | :------------------------ |
|  1  | Phạm Quốc Cường       |  2451160751  |    66HTTT2    | Nhóm trưởng (PM / System & AI Integration Lead)    | Hoàn thiện `danhsachnhom.md`; chủ trì `01_tong_quan_va_muc_tieu.md`; điều phối Git/nhánh nhóm và tích hợp dự án          |        100%        | phamcuong4869@gmail.com   |
|  2  | Nguyễn Thành Đô       |  2451160757  |    66HTTT2    | Thành viên (AI Agent & Backend Developer)          | Xây dựng `03_wbs_phan_ra_cong_viec.md` (cây WBS 3 cấp & Từ điển WBS); phụ trách lõi AI Agent (RAG + Tool-calling)        |        100%        | thdo130106@gmail.com      |
|  3  | Phạm Huỳnh Đăng Dương |  2451160765  |    66HTTT2    | Thành viên (Data Engineer & Market Analytics)      | Xây dựng `04_raci_va_kiem_soat_pham_vi.md` (ma trận RACI ánh xạ WBS & khung kiểm soát phạm vi); phụ trách CSDL chuẩn hóa |        100%        | phamdangduong06@gmail.com |
|  4  | Tăng Thùy Trâm        |  2451160838  |    66HTTT2    | Thành viên (Frontend & UI/UX Developer)            | Xây dựng `05_kiem_soat_thay_doi_pham_vi.md` (quy trình Change Request, đánh giá tác động & Change Log); phụ trách UX/UI  |        100%        | Tramjk01@gmail.com        |
|  5  | Lê Yến Vi             |  2451160851  |    66HTTT2    | Thành viên (Business Analyst / QA & Documentation) | Xây dựng `02_tuyen_bo_pham_vi.md` (Deliverables, Acceptance Criteria, In-Scope/Out-of-Scope, Giả định & Ràng buộc)       |        100%        | leyenvi1046@gmail.com     |

---

## 3. Cấu Trúc Thư Mục Và Danh Mục Bàn Giao (Deliverables)

Toàn bộ hồ sơ quản lý dự án, tài liệu NCKH và sản phẩm của nhóm được tổ chức thống nhất trong thư mục `nhom11-66httt2/` trên nhánh `nhom11-66httt2`:

```text
nhom11-66httt2/
├── danhsachnhom.md                                  # Thông tin thành viên, vai trò và phân công nhiệm vụ
└── projects/                                        # Ngăn chứa toàn bộ các dự án của học phần
    └── 01-nckh/                                     # Dự án 01: Đề tài NCKH của nhóm
        └── 01-pham-vi-du-an/                        # Hồ sơ nộp bài Nhiệm vụ 01 (Xác định phạm vi dự án)
            ├── 01_tong_quan_va_muc_tieu.md          # Tổng quan, bài toán, mục tiêu SMART, sản phẩm cốt lõi, Stakeholders
            ├── 02_tuyen_bo_pham_vi.md               # Tuyên bố phạm vi, Deliverables, tiêu chí nghiệm thu, In/Out-of-Scope
            ├── 03_wbs_phan_ra_cong_viec.md          # Sơ đồ cây WBS 3 cấp và Từ điển WBS
            ├── 04_raci_va_kiem_soat_pham_vi.md      # Ma trận RACI ánh xạ WBS và khung kiểm soát phạm vi
            ├── 05_kiem_soat_thay_doi_pham_vi.md     # Quy trình đề xuất, đánh giá tác động và phê duyệt Change Request
            └── tai_lieu_nckh_goc/                   # (Tùy chọn) Đề cương/bài báo NCKH đầu vào (PDF/DOCX)
```

---

## 4. Hướng Dẫn Mở Tài Liệu Và Thực Thi Mã Nguồn

### 4.1. Công cụ và môi trường yêu cầu

- **Công cụ quản lý dự án & soạn thảo:** Git, GitHub, Visual Studio Code (hỗ trợ xem trước Markdown và sơ đồ Mermaid), Excel / Draw.io (khi mở rộng biểu đồ tiến độ ở các nhiệm vụ sau).
- **Môi trường hệ thống sản phẩm (dự kiến cho giai đoạn phát triển MVP):**
  - Hệ điều hành: Windows 10/11 hoặc Linux (Ubuntu 22.04+).
  - Frontend / Backend & AI Service: Ứng dụng Web Responsive + REST/Streaming API kết nối LLM API (kèm Vector Store cho RAG và lớp Rate Limiting phía máy chủ).
  - Cơ sở dữ liệu: CSDL quan hệ chuẩn hóa ngành nghề, bộ kỹ năng, xu hướng tuyển dụng và phiên tư vấn.

### 4.2. Các bước kiểm tra tài liệu và cộng tác qua Git

1. Chuyển sang đúng nhánh nhóm và kéo bản mới nhất từ kho Fork (`origin`):
   ```bash
   git checkout nhom11-66httt2
   git pull origin nhom11-66httt2
   ```
2. Mở các tệp `.md` trong `nhom11-66httt2/projects/01-nckh/01-pham-vi-du-an/` bằng VS Code (`Ctrl + Shift + V` để xem trước cả bảng và sơ đồ Mermaid) hoặc xem trực tiếp trên GitHub.
3. Khi đóng góp phần việc cá nhân, chỉ stage thư mục nhóm bằng `git add nhom11-66httt2/` và commit theo cú pháp `docs(nhom11-66httt2): [task01] <mo-ta-ngan-gon>`.
