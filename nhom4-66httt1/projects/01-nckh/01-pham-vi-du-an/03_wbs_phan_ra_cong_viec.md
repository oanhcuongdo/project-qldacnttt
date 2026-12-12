# 03. CẤU TRÚC PHÂN RÃ CÔNG VIỆC (WBS) VÀ TỪ ĐIỂN WBS

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Task 01 – Xác định phạm vi dự án *(Thành phần cốt lõi của Đường cơ sở phạm vi – Scope Baseline)*
- **Người phụ trách tệp:** Nguyễn Đăng Quyền (Thành viên, DEV1) – MSV `2451160818`
- **Tài liệu tham chiếu & kế thừa:**
  - `nhom4-66httt1/danhsachnhom.md` (Thông tin thành viên, vai trò, tỷ lệ đóng góp 20%/người và cấu trúc thư mục bàn giao)
  - `01_tong_quan_va_muc_tieu.md` (Bối cảnh bài toán, 05 mục tiêu SMART `MT1`–`MT5`, lộ trình 12 tuần và rủi ro ban đầu)
  - `02_tuyen_bo_pham_vi.md` (Phân hệ `F1`–`F9`, Out-of-Scope, 07 nhóm Deliverables, giả định `GĐ-01`–`GĐ-07`, tiêu chí nghiệm thu)
  - `04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI cho 28 gói công việc `1.1.1`–`1.5.4` và quy trình kiểm soát thay đổi CR)
  - `05_kiem_soat_thay_doi_pham_vi.md` (Kiểm soát thay đổi phạm vi dưới góc nhìn kiểm thử QA/Tester)
- **Phiên bản tài liệu:** `v1.1 – Dự thảo (Draft)` *(Đồng bộ 1–1 với `02_tuyen_bo_pham_vi.md`, `04_raci_va_kiem_soat_pham_vi.md` và `05_kiem_soat_thay_doi_pham_vi.md` bản `v1.1`)*
- **Ngày cập nhật:** 09/12/2026

---

## MỤC LỤC

1. [Mục đích và nguyên tắc xây dựng WBS](#1-mục-đích-và-nguyên-tắc-xây-dựng-wbs)
2. [Cấu trúc phân rã công việc (WBS 3 cấp)](#2-cấu-trúc-phân-rã-công-việc-wbs-3-cấp)
   - [2.1. Sơ đồ trực quan (Mermaid)](#21-sơ-đồ-trực-quan-mermaid)
   - [2.2. Sơ đồ cây phân cấp chi tiết (WBS Tree)](#22-sơ-đồ-cây-phân-cấp-chi-tiết-wbs-tree)
   - [2.3. Bảng phân rã công việc 3 cấp (Cấp 1 → Cấp 2 → Cấp 3)](#23-bảng-phân-rã-công-việc-3-cấp-cấp-1--cấp-2--cấp-3)
3. [Bảng Từ điển WBS (WBS Dictionary)](#3-bảng-từ-điển-wbs-wbs-dictionary)
4. [Ma trận truy xuất Phạm vi – Sản phẩm bàn giao – WBS](#4-ma-trận-truy-xuất-phạm-vi--sản-phẩm-bàn-giao--wbs)
5. [Xác nhận rà soát và phê duyệt tài liệu](#5-xác-nhận-rà-soát-và-phê-duyệt-tài-liệu)

---

## 1. Mục đích và nguyên tắc xây dựng WBS

### 1.1. Mục đích

Tài liệu **Cấu trúc phân rã công việc (Work Breakdown Structure – WBS)** và **Bảng Từ điển WBS** hợp thành **Đường cơ sở phạm vi (Scope Baseline)** cùng với `02_tuyen_bo_pham_vi.md`, nhằm:

1. **Chuyển hóa 100% phạm vi dự án** từ `02_tuyen_bo_pham_vi.md` thành các gói công việc (Work Packages) cụ thể, có thể lập lịch, phân công và nghiệm thu.
2. **Làm chuẩn đối chiếu thống nhất** cho Ma trận RACI (`04_raci_va_kiem_soat_pham_vi.md`), kiểm soát thay đổi dưới góc nhìn kiểm thử (`05_kiem_soat_thay_doi_pham_vi.md`), kế hoạch tiến độ (Gantt) và Sổ đăng ký rủi ro.
3. **Ngăn ngừa trôi phạm vi (Scope Creep) và Gold Plating:** Mọi hạng mục ngoài 28 gói công việc trong cây WBS chỉ được thực hiện khi có Phiếu yêu cầu thay đổi (CR) được phê duyệt.

### 1.2. Nguyên tắc xây dựng và quy ước phân cấp

- **Quy tắc 100%:** Bao phủ trọn vẹn 09 phân hệ chức năng (`F1`–`F9`), 05 mục tiêu (`MT1`–`MT5`), 07 nhóm sản phẩm bàn giao và quy chuẩn nộp bài `README.md`; loại trừ hoàn toàn các mục **Out-of-Scope** (Mục 5 tệp `02`).
- **Cấu trúc phân rã 3 cấp:**
  - **Cấp 1 (`1.0`) – Dự án:** *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*.
  - **Cấp 2 (`1.1` – `1.5`) – Giai đoạn / Hạng mục:** 05 giai đoạn theo lộ trình 12 tuần đã nêu tại Mục 3.3 tệp `01_tong_quan_va_muc_tieu.md`.
  - **Cấp 3 (`1.x.y`) – Gói công việc (Work Packages):** **28 gói công việc** (`1.1.1`–`1.5.4`), mỗi gói có mô tả phạm vi và đầu ra dự kiến rõ ràng, khớp 1–1 với Ma trận RACI tại Mục 3 tệp `04`.
- **Ký hiệu nhân sự thống nhất:** `PM` *(Nguyễn Huy Hoàng)*, `BA` *(Nguyễn Thị Ngọc Khánh)*, `DEV1` *(Nguyễn Đăng Quyền)*, `DEV2` *(Nguyễn Duy Kiên)*, `QA` *(Nguyễn Thùy Dương)*, `GVHD` *(Đỗ Oanh Cường)*.

---

## 2. Cấu trúc phân rã công việc (WBS 3 cấp)

### 2.1. Sơ đồ trực quan (Mermaid)

```mermaid
flowchart TD
    W10["Cấp 1 - 1.0 Dự án: Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay"]

    W10 --> W11["Cấp 2 - 1.1 Khởi tạo & Xác định phạm vi (Tuần 1-2)"]
    W10 --> W12["Cấp 2 - 1.2 Khảo sát, Phân tích & Thiết kế (Tuần 3-4)"]
    W10 --> W13["Cấp 2 - 1.3 Dữ liệu mẫu, Xây dựng & Tích hợp (Tuần 5-8)"]
    W10 --> W14["Cấp 2 - 1.4 Kiểm thử & Chạy thử nghiệm (Tuần 9-10)"]
    W10 --> W15["Cấp 2 - 1.5 Hoàn thiện tài liệu & Bàn giao (Tuần 11-12)"]

    W11 --> W11_list["1.1.1 Thiết lập nhóm & nhánh Git\n1.1.2 Tổng quan & Mục tiêu SMART\n1.1.3 Tuyên bố phạm vi dự án\n1.1.4 WBS 3 cấp & Từ điển WBS\n1.1.5 Ma trận RACI & Kiểm soát CR\n1.1.6 Tiến độ Gantt, Rủi ro & Baseline"]
    W12 --> W12_list["1.2.1 Khảo sát & Chốt giả định GĐ-01..07\n1.2.2 Đặc tả SRS & Use Case F1-F9\n1.2.3 Chốt công nghệ & Thiết bị/SDK\n1.2.4 Kiến trúc tổng thể & Bảo mật\n1.2.5 Thiết kế CSDL (ERD)\n1.2.6 Thiết kế Wireframe/UI Flow"]
    W13 --> W13_list["1.3.1 Thu thập mẫu có đồng thuận\n1.3.2 Môi trường dev & Khởi tạo CSDL\n1.3.3 Module nhận diện khuôn mặt F5\n1.3.4 Module vân tay & Simulator F6\n1.3.5 Backend/API F1-F4, F7-F9\n1.3.6 Giao diện GV & Quản trị viên\n1.3.7 Tích hợp hệ thống & Code Review"]
    W14 --> W14_list["1.4.1 Test Plan, Test Cases & Data\n1.4.2 Test chức năng F1-F4, F7-F9 & RBAC\n1.4.3 Đo độ chính xác MT1 & MT2\n1.4.4 Sửa lỗi & Kiểm thử hồi quy\n1.4.5 Chạy thử nghiệm mẫu (Pilot Test)"]
    W15 --> W15_list["1.5.1 Tài liệu cài đặt & HDSD\n1.5.2 Báo cáo tổng kết & Slide\n1.5.3 Kiểm chuẩn GitHub & Mở PR\n1.5.4 Demo, Bảo vệ & Nghiệm thu"]
```

### 2.2. Sơ đồ cây phân cấp chi tiết (WBS Tree)

```text
1.0 [Cấp 1 - Dự án] Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay
├── 1.1 [Cấp 2 - Giai đoạn 1] Khởi tạo & Xác định phạm vi dự án (Tuần 1–2)
│   ├── 1.1.1 [Cấp 3 - WP] Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh nhom4-66httt1
│   ├── 1.1.2 [Cấp 3 - WP] Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART
│   ├── 1.1.3 [Cấp 3 - WP] Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Tiêu chí nghiệm thu)
│   ├── 1.1.4 [Cấp 3 - WP] Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS
│   ├── 1.1.5 [Cấp 3 - WP] Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi
│   └── 1.1.6 [Cấp 3 - WP] Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline
├── 1.2 [Cấp 2 - Giai đoạn 2] Khảo sát, Phân tích yêu cầu & Thiết kế hệ thống (Tuần 3–4)
│   ├── 1.2.1 [Cấp 3 - WP] Khảo sát quy trình điểm danh thực tế & xác nhận các giả định (GĐ-01–GĐ-07)
│   ├── 1.2.2 [Cấp 3 - WP] Soạn thảo Đặc tả yêu cầu phần mềm (SRS), Use Case & luồng nghiệp vụ (F1–F9)
│   ├── 1.2.3 [Cấp 3 - WP] Đánh giá & chốt công nghệ (AI/CV, Backend, Frontend, CSDL) và thiết bị/SDK vân tay
│   ├── 1.2.4 [Cấp 3 - WP] Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học
│   ├── 1.2.5 [Cấp 3 - WP] Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu)
│   └── 1.2.6 [Cấp 3 - WP] Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên
├── 1.3 [Cấp 2 - Giai đoạn 3] Chuẩn bị dữ liệu, Xây dựng & Tích hợp hệ thống (Tuần 5–8)
│   ├── 1.3.1 [Cấp 3 - WP] Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận, lưu nội bộ)
│   ├── 1.3.2 [Cấp 3 - WP] Thiết lập môi trường phát triển, khởi tạo lược đồ CSDL & dữ liệu danh mục mẫu
│   ├── 1.3.3 [Cấp 3 - WP] Phát triển Module nhận diện khuôn mặt (F5: đăng ký mẫu, trích xuất đặc trưng, check-in)
│   ├── 1.3.4 [Cấp 3 - WP] Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (F6: tích hợp SDK)
│   ├── 1.3.5 [Cấp 3 - WP] Phát triển Backend/API nghiệp vụ (F1–F4, F7–F9: sinh viên, lớp, RBAC, buổi học, báo cáo)
│   ├── 1.3.6 [Cấp 3 - WP] Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (F1–F9)
│   └── 1.3.7 [Cấp 3 - WP] Tích hợp toàn hệ thống (Camera + Vân tay + Backend + Frontend + CSDL), Code Review & tối ưu
├── 1.4 [Cấp 2 - Giai đoạn 4] Kiểm thử & Chạy thử nghiệm (Tuần 9–10)
│   ├── 1.4.1 [Cấp 3 - WP] Lập Kế hoạch kiểm thử (Test Plan), kịch bản kiểm thử (Test Cases) & dữ liệu test
│   ├── 1.4.2 [Cấp 3 - WP] Kiểm thử chức năng các phân hệ nghiệp vụ (F1–F4, F7–F9) & phân quyền RBAC
│   ├── 1.4.3 [Cấp 3 - WP] Kiểm thử đo độ chính xác khuôn mặt (F5, MT1 ≥ 90%) & tỷ lệ xác thực vân tay (F6, MT2 ≥ 95%)
│   ├── 1.4.4 [Cấp 3 - WP] Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy (Regression Testing)
│   └── 1.4.5 [Cấp 3 - WP] Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu & lập biên bản
└── 1.5 [Cấp 2 - Giai đoạn 5] Hoàn thiện tài liệu & Bàn giao đồ án (Tuần 11–12)
    ├── 1.5.1 [Cấp 3 - WP] Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD cho GV, QTV, SV)
    ├── 1.5.2 [Cấp 3 - WP] Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình
    ├── 1.5.3 [Cấp 3 - WP] Kiểm tra quy chuẩn kho GitHub (.gitignore, bảo mật dữ liệu) & mở Pull Request nộp bài
    └── 1.5.4 [Cấp 3 - WP] Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn
```

### 2.3. Bảng phân rã công việc 3 cấp (Cấp 1 → Cấp 2 → Cấp 3)

| Cấp | Mã WBS | Hạng mục / Gói công việc (Work Package) | Thời gian | Chịu trách nhiệm (`A`) | Thực hiện chính (`R`) | Liên kết Phạm vi (`01`/`02`) |
| :-: | :-: | :--- | :-: | :-: | :--- | :-: |
| **Cấp 1** | **`1.0`** | **Dự án: Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay** | **Tuần 1–12** | **PM** | **Cả nhóm (`nhom4-66httt1`)** | **`MT1`–`MT5`, `F1`–`F9`** |
| **Cấp 2** | **`1.1`** | **Giai đoạn 1: Khởi tạo & Xác định phạm vi dự án** | **Tuần 1–2** | **PM** | **PM, BA, DEV1, DEV2, QA** | **Scope Baseline** |
| Cấp 3 | `1.1.1` | Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh `nhom4-66httt1` | Tuần 1 | PM | PM | Quy chuẩn `README.md` |
| Cấp 3 | `1.1.2` | Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | Tuần 1 | PM | PM | `MT1`–`MT5` |
| Cấp 3 | `1.1.3` | Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Tiêu chí nghiệm thu) | Tuần 1–2 | PM | BA | `F1`–`F9`, `MT1`–`MT5` |
| Cấp 3 | `1.1.4` | Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | Tuần 2 | PM | DEV1 | Toàn bộ `1.0` |
| Cấp 3 | `1.1.5` | Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi | Tuần 2 | PM | DEV2 *(cùng QA)* | Kiểm soát phạm vi & CR |
| Cấp 3 | `1.1.6` | Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline | Tuần 2 | PM | PM, BA | Rủi ro #1–#4, Baseline |
| **Cấp 2** | **`1.2`** | **Giai đoạn 2: Khảo sát, Phân tích yêu cầu & Thiết kế hệ thống** | **Tuần 3–4** | **PM / BA / DEV** | **BA, DEV1, DEV2** | **Phân tích & Thiết kế** |
| Cấp 3 | `1.2.1` | Khảo sát quy trình điểm danh thực tế & xác nhận các giả định (`GĐ-01`–`GĐ-07`) | Tuần 3 | PM | BA | `GĐ-01`–`GĐ-07` |
| Cấp 3 | `1.2.2` | Soạn thảo Đặc tả yêu cầu phần mềm (SRS), Use Case & luồng nghiệp vụ (`F1`–`F9`) | Tuần 3–4 | BA | BA | `F1`–`F9` |
| Cấp 3 | `1.2.3` | Đánh giá & chốt công nghệ (AI/CV, Backend, Frontend, CSDL) và thiết bị/SDK vân tay | Tuần 3 | PM | DEV1, DEV2 | `GĐ-02`, `GĐ-06`, `MT1`–`MT2` |
| Cấp 3 | `1.2.4` | Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học | Tuần 4 | DEV1 | DEV1, DEV2 | `F5`, `F6`, Bảo mật |
| Cấp 3 | `1.2.5` | Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | Tuần 4 | DEV2 | DEV2 | `MT3`, `F1`–`F9` |
| Cấp 3 | `1.2.6` | Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên | Tuần 4 | BA | BA, DEV2 | `MT4`, `F1`–`F9` |
| **Cấp 2** | **`1.3`** | **Giai đoạn 3: Chuẩn bị dữ liệu, Xây dựng & Tích hợp hệ thống** | **Tuần 5–8** | **PM / DEV1 / DEV2** | **DEV1, DEV2, BA, QA** | **Xây dựng sản phẩm** |
| Cấp 3 | `1.3.1` | Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận, lưu nội bộ) | Tuần 5 | PM | BA, QA | `GĐ-04`, `MT1`–`MT2` |
| Cấp 3 | `1.3.2` | Thiết lập môi trường phát triển, khởi tạo lược đồ CSDL & dữ liệu danh mục mẫu | Tuần 5 | DEV2 | DEV2 | `MT3`, `F1`–`F4` |
| Cấp 3 | `1.3.3` | Phát triển Module nhận diện khuôn mặt (`F5`: đăng ký mẫu, trích xuất đặc trưng, check-in) | Tuần 5–7 | DEV1 | DEV1 | `MT1`, `F5` |
| Cấp 3 | `1.3.4` | Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (`F6`: tích hợp SDK) | Tuần 6–7 | DEV1 | DEV1 | `MT2`, `F6` |
| Cấp 3 | `1.3.5` | Phát triển Backend/API nghiệp vụ (`F1`–`F4`, `F7`–`F9`: sinh viên, lớp, RBAC, buổi học, báo cáo) | Tuần 5–7 | DEV2 | DEV2 | `MT3`, `F1`–`F4`, `F7`–`F9` |
| Cấp 3 | `1.3.6` | Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (`F1`–`F9`) | Tuần 6–8 | DEV2 | DEV2 | `MT4`, `F1`–`F9` |
| Cấp 3 | `1.3.7` | Tích hợp toàn hệ thống (Camera + Vân tay + Backend + Frontend + CSDL), Code Review & tối ưu | Tuần 8 | DEV1 | DEV1, DEV2 | Toàn bộ `F1`–`F9` |
| **Cấp 2** | **`1.4`** | **Giai đoạn 4: Kiểm thử & Chạy thử nghiệm** | **Tuần 9–10** | **QA / PM** | **QA, DEV1, DEV2, BA** | **Chất lượng & `MT5`** |
| Cấp 3 | `1.4.1` | Lập Kế hoạch kiểm thử (Test Plan), kịch bản kiểm thử (Test Cases) & dữ liệu test | Tuần 8–9 | QA | QA | `MT5`, `F1`–`F9` |
| Cấp 3 | `1.4.2` | Kiểm thử chức năng các phân hệ nghiệp vụ (`F1`–`F4`, `F7`–`F9`) & phân quyền RBAC | Tuần 9 | QA | QA | `MT3`, `MT4`, `F1`–`F4`, `F7`–`F9` |
| Cấp 3 | `1.4.3` | Kiểm thử đo độ chính xác khuôn mặt (`F5`, `MT1` ≥ 90%) & tỷ lệ xác thực vân tay (`F6`, `MT2` ≥ 95%) | Tuần 9 | QA | QA | `MT1`, `MT2`, `F5`, `F6` |
| Cấp 3 | `1.4.4` | Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy (Regression Testing) | Tuần 9–10 | PM | DEV1, DEV2, QA | Toàn bộ `F1`–`F9` |
| Cấp 3 | `1.4.5` | Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu & lập biên bản | Tuần 10 | PM | BA, DEV1, DEV2, QA | `MT5` |
| **Cấp 2** | **`1.5`** | **Giai đoạn 5: Hoàn thiện tài liệu & Bàn giao đồ án** | **Tuần 11–12** | **BA / PM** | **Toàn nhóm** | **Bàn giao & Nghiệm thu** |
| Cấp 3 | `1.5.1` | Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD cho GV, QTV, SV) | Tuần 11 | BA | BA | `MT4`, Deliverable #7 |
| Cấp 3 | `1.5.2` | Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình | Tuần 11–12 | PM | BA, DEV1, DEV2, QA, PM | Deliverable #7 |
| Cấp 3 | `1.5.3` | Kiểm tra quy chuẩn kho GitHub (`.gitignore`, bảo mật dữ liệu) & mở Pull Request nộp bài | Tuần 12 | PM | PM | Quy chuẩn `README.md` |
| Cấp 3 | `1.5.4` | Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn | Tuần 12 | PM | BA, DEV1, DEV2, QA | `MT1`–`MT5` |

---

## 3. Bảng Từ điển WBS (WBS Dictionary)

Bảng dưới đây mô tả chi tiết từng gói công việc (Work Package) cấp 3 từ `1.1.1` đến `1.5.4`, làm căn cứ thực thi và kiểm chứng đầu ra cho toàn nhóm `nhom4-66httt1`:

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :-: | :--- | :--- | :--- |
| **`1.1.1`** | Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh `nhom4-66httt1` | Thống nhất đề tài NCKH và phân công 05 vai trò (`PM`, `BA`, `DEV1`, `DEV2`, `QA`) với tỷ lệ đóng góp 20%/người; nhóm trưởng Fork kho gốc `oanhcuongdo/project-qldacnttt`, tạo nhánh riêng `nhom4-66httt1`, mời các thành viên làm Collaborator, hướng dẫn cấu hình Git cục bộ và điền đầy đủ bảng thông tin thành viên theo mẫu `_template_nhom/danhsachnhom.md`. *(Phụ trách: `A/R: PM`)* | `nhom4-66httt1/danhsachnhom.md` hoàn chỉnh và nhánh Git `nhom4-66httt1` hoạt động đúng chuẩn `README.md`. |
| **`1.1.2`** | Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | Phân tích bất cập của điểm danh thủ công (tốn thời gian, điểm danh hộ, dữ liệu rời rạc, khó thống kê); đề xuất giải pháp kết hợp khuôn mặt + vân tay; xác định 05 mục tiêu SMART (`MT1`–`MT5`), lộ trình dự kiến 12 tuần, sản phẩm cốt lõi, danh sách 06 bên liên quan và 04 rủi ro ban đầu. *(Phụ trách: `A/R: PM`)* | Tệp `01_tong_quan_va_muc_tieu.md` trong `projects/01-nckh/01-pham-vi-du-an/`. |
| **`1.1.3`** | Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Tiêu chí nghiệm thu) | Tách bạch Product Scope và Project Scope; chi tiết hóa 09 phân hệ cốt lõi `F1`–`F9` và yêu cầu phi chức năng; xác lập ranh giới Out-of-Scope (không làm Mobile App, cổng SV, CCTV toàn phòng, 3D Liveness, tích hợp LMS/SSO/cửa từ...); liệt kê 07 nhóm Deliverables, 06 ràng buộc, 07 giả định `GĐ-01`–`GĐ-07` và tiêu chí nghiệm thu cụ thể. *(Phụ trách: `A: PM`, `R: BA`)* | Tệp `02_tuyen_bo_pham_vi.md` hoàn chỉnh. |
| **`1.1.4`** | Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | Phân rã 100% phạm vi dự án thành cấu trúc 3 cấp (`1.0` → 05 giai đoạn `1.1`–`1.5` → 28 gói công việc `1.1.1`–`1.5.4`); lập sơ đồ cây, bảng phân rã, bảng Từ điển WBS (mô tả công việc & đầu ra dự kiến cho từng gói) và ma trận truy xuất phạm vi – sản phẩm bàn giao. *(Phụ trách: `A: PM`, `R: DEV1`)* | Tệp `03_wbs_phan_ra_cong_viec.md` đồng bộ 1–1 với tệp `02` và `04`. |
| **`1.1.5`** | Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi | Lập Ma trận RACI cho đủ 28 gói công việc (`1.1.1`–`1.5.4`), kiểm tra tính hợp lệ (`1 A`, `≥1 R`) và cân bằng tải; xây dựng cơ chế chống Scope Creep/Gold Plating, phân tầng CCB (Mức 1/2/3), quy trình CR 06 bước, biểu mẫu CR và Change Log; đồng bộ thêm góc nhìn kiểm thử QA Gate, Regression Matrix và Code Freeze tại tệp `05`. *(Phụ trách: `A: PM`, `R: DEV2`; `QA` chủ trì tệp `05`)* | Tệp `04_raci_va_kiem_soat_pham_vi.md` và tài liệu bổ trợ góc nhìn QA `05_kiem_soat_thay_doi_pham_vi.md`. |
| **`1.1.6`** | Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline | Dựa trên 28 gói công việc WBS để ước lượng thời lượng, thiết lập phụ thuộc và vẽ biểu đồ Gantt 12 tuần; lập Sổ đăng ký rủi ro (Risk Register) từ 04 rủi ro ban đầu; tổ chức họp nhóm rà soát chéo toàn bộ hồ sơ `01`–`05` và trình GVHD góp ý để chốt Đường cơ sở phạm vi (Scope Baseline). *(Phụ trách: `A/R: PM`, `R: BA`)* | Kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro (Risk Register) và Scope Baseline được thông qua. |
| **`1.2.1`** | Khảo sát quy trình điểm danh thực tế & xác nhận các giả định (`GĐ-01`–`GĐ-07`) | Khảo sát quy trình điểm danh lớp học thực tế (tình huống đi muộn, có phép, sửa ngoại lệ, mẫu báo cáo chuyên cần); họp nhóm chốt toàn bộ 07 giả định tại Mục 8 tệp `02` (`GĐ-01` nền tảng Web/Desktop cục bộ, `GĐ-02` thiết bị vân tay, `GĐ-03` SV không đăng nhập, `GĐ-04` nguồn tập mẫu, `GĐ-05` Check-in 1 lượt, `GĐ-06` tech stack, `GĐ-07` lịch 12 tuần và phạm vi tính năng *Đề xuất*). *(Phụ trách: `A: PM`, `R: BA`)* | Biên bản khảo sát nghiệp vụ & xác nhận chốt 07 giả định `GĐ-01`–`GĐ-07` *(kèm CR nếu có điều chỉnh Baseline)*. |
| **`1.2.2`** | Soạn thảo Đặc tả yêu cầu phần mềm (SRS), Use Case & luồng nghiệp vụ (`F1`–`F9`) | Đặc tả đầy đủ yêu cầu chức năng, phi chức năng, điều kiện biên và quy tắc nghiệp vụ cho 09 phân hệ `F1`–`F9`; xây dựng sơ đồ Use Case cho 02 vai trò (*Quản trị viên*, *Giảng viên*) và sơ đồ hoạt động (Activity Diagram) cho luồng đăng ký sinh trắc học, điểm danh khuôn mặt/vân tay, xử lý ngoại lệ và xuất báo cáo. *(Phụ trách: `A/R: BA`)* | Tài liệu Đặc tả yêu cầu phần mềm (SRS) kèm bộ sơ đồ Use Case và Activity Diagram. |
| **`1.2.3`** | Đánh giá & chốt công nghệ (AI/CV, Backend, Frontend, CSDL) và thiết bị/SDK vân tay | So sánh và lựa chọn thư viện nhận diện khuôn mặt mã nguồn mở, framework Backend/Frontend, hệ quản trị CSDL phù hợp năng lực của `DEV1`/`DEV2` (`GĐ-06`); lựa chọn camera và đầu đọc vân tay USB có SDK tương thích, kiểm tra tài liệu SDK và chốt phương án dự phòng Simulator (`GĐ-02`). *(Phụ trách: `A: PM`, `R: DEV1, DEV2`)* | Báo cáo lựa chọn công nghệ (Tech Stack) và danh mục cấu hình phần cứng/SDK thử nghiệm. |
| **`1.2.4`** | Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học | Thiết kế kiến trúc các lớp (UI, Backend/API, Module AI khuôn mặt, Adapter/Simulator vân tay, CSDL); định nghĩa giao diện trừu tượng `FingerprintProvider` để tách lớp phần cứng; thiết kế giải pháp bảo mật (băm mật khẩu, lưu đặc trưng/mã hóa dữ liệu sinh trắc học, không xuất thô và không đưa dữ liệu thật lên GitHub). *(Phụ trách: `A/R: DEV1`, `R: DEV2`)* | Tài liệu Thiết kế kiến trúc hệ thống (SAD) và thiết kế giao tiếp phần cứng/bảo mật. |
| **`1.2.5`** | Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | Thiết kế ERD và lược đồ quan hệ cho toàn bộ thực thể: Tài khoản/Vai trò, Sinh viên, Dữ liệu sinh trắc học & trạng thái đồng thuận, Môn học, Lớp học phần, Danh sách lớp, Buổi học, Kết quả điểm danh (kèm lý do sửa ngoại lệ), Tham số cấu hình và Audit Log *(nếu chốt)*; lập Từ điển dữ liệu và ràng buộc chống trùng lặp. *(Phụ trách: `A/R: DEV2`)* | Tài liệu Thiết kế CSDL gồm ERD, lược đồ quan hệ và Từ điển dữ liệu. |
| **`1.2.6`** | Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên | Thiết kế Wireframe/Mockup và luồng chuyển màn hình (UI Flow) cho toàn bộ màn hình vận hành của Quản trị viên và Giảng viên bao phủ `F1`–`F9`, đảm bảo thao tác trực quan, không cần kiến thức kỹ thuật (`MT4`). *(Phụ trách: `A/R: BA`, `R: DEV2`)* | Bộ Wireframe và sơ đồ luồng màn hình (UI Flow) cho `F1`–`F9`. |
| **`1.3.1`** | Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận, lưu nội bộ) | Lập biểu mẫu xác nhận đồng thuận; thu thập ảnh khuôn mặt mẫu từ sinh viên tình nguyện/thành viên nhóm trong nhiều điều kiện ánh sáng, góc nhìn (giảm Rủi ro #1) và mẫu vân tay thử nghiệm; lưu trữ nội bộ có kiểm soát truy cập, tuyệt đối không commit dữ liệu sinh trắc học thật lên GitHub. *(Phụ trách: `A: PM`, `R: BA, QA`)* | Bộ dữ liệu mẫu thử nghiệm lưu nội bộ (Dataset) và danh sách xác nhận đồng thuận. |
| **`1.3.2`** | Thiết lập môi trường phát triển, khởi tạo lược đồ CSDL & dữ liệu danh mục mẫu | Dựng cấu trúc thư mục mã nguồn trong `nhom4-66httt1/src/` (`backend/`, `frontend/`, `database/`), tệp `.env.example`, kiểm tra `.gitignore`; viết script DDL tạo bảng/khóa ngoại theo `1.2.5` và Seed Data (tài khoản mẫu, môn học, lớp, danh sách sinh viên giả lập an toàn). *(Phụ trách: `A/R: DEV2`)* | Script DDL và dữ liệu mẫu khởi tạo (Seed Data) trong `nhom4-66httt1/src/database/`. |
| **`1.3.3`** | Phát triển Module nhận diện khuôn mặt (`F5`: đăng ký mẫu, trích xuất đặc trưng, check-in) | Lập trình luồng đăng ký ảnh/camera (kiểm tra 1 khuôn mặt rõ nét, trích xuất vector đặc trưng); lập trình luồng nhận diện từ camera trong buổi học đang mở, đối chiếu với danh sách sinh viên của lớp theo ngưỡng tin cậy cấu hình, trả kết quả điểm danh hoặc gợi ý chuyển vân tay khi thất bại. *(Phụ trách: `A/R: DEV1`)* | Mã nguồn Module nhận diện khuôn mặt hoàn chỉnh (đạt thử nghiệm đơn vị hướng tới `MT1`). |
| **`1.3.4`** | Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (`F6`: tích hợp SDK) | Lập trình lớp giao tiếp thiết bị đọc vân tay thật qua SDK (đăng ký mẫu và đối chiếu 1–N hoặc 1–1 theo SDK) và cài đặt chế độ mô phỏng dự phòng (Simulator) hỗ trợ các kịch bản khớp/không khớp/lỗi kết nối để không chặn tiến độ tích hợp nếu chậm phần cứng. *(Phụ trách: `A/R: DEV1`)* | Mã nguồn Module xác thực vân tay và Simulator trong thư mục mã nguồn nhóm. |
| **`1.3.5`** | Phát triển Backend/API nghiệp vụ (`F1`–`F4`, `F7`–`F9`: sinh viên, lớp, RBAC, buổi học, báo cáo) | Lập trình API/dịch vụ nghiệp vụ: xác thực & phân quyền RBAC (`F3`), quản lý sinh viên/nhập CSV *(nếu chốt)* (`F1`), môn học/lớp học phần (`F2`), buổi học & ngưỡng đi muộn (`F4`), ghi nhận chống trùng & sửa ngoại lệ có lý do (`F7`), thống kê & xuất báo cáo `.xlsx`/`.csv`/`.pdf` (`F8`) và cấu hình/Audit Log (`F9`). *(Phụ trách: `A/R: DEV2`)* | Mã nguồn Backend/API hoàn chỉnh trong `nhom4-66httt1/src/backend/`. |
| **`1.3.6`** | Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (`F1`–`F9`) | Lập trình giao diện đồ họa theo Wireframe `1.2.6` kết nối Backend/API (`1.3.5`), gồm màn hình đăng nhập, quản trị danh mục/sinh viên/đăng ký sinh trắc học, màn hình điểm danh camera + fallback vân tay theo thời gian thực, xử lý ngoại lệ và xem/xuất báo cáo. *(Phụ trách: `A/R: DEV2`)* | Mã nguồn Giao diện người dùng trong `nhom4-66httt1/src/frontend/` *(hoặc module UI Desktop)*. |
| **`1.3.7`** | Tích hợp toàn hệ thống (Camera + Vân tay + Backend + Frontend + CSDL), Code Review & tối ưu | Ghép nối khép kín luồng Camera + Vân tay/Simulator + Frontend + Backend + CSDL; thực hiện Code Review chéo giữa `DEV1` và `DEV2`, rà loại bỏ tính năng ngoài phạm vi (nếu có), tối ưu tốc độ xử lý và đóng gói bản dựng bàn giao sang Giai đoạn 4 (Code Freeze cuối Tuần 8). *(Phụ trách: `A/R: DEV1`, `R: DEV2`)* | Bản dựng tích hợp hoàn chỉnh (Integrated Build) vận hành thông suốt End-to-End. |
| **`1.4.1`** | Lập Kế hoạch kiểm thử (Test Plan), kịch bản kiểm thử (Test Cases) & dữ liệu test | Xây dựng Test Plan (phạm vi, chiến lược kiểm thử, tiêu chí đạt/không đạt, môi trường test); viết bộ Test Cases bao phủ 100% phân hệ `F1`–`F9`, các ca biên, ngoại lệ và tiêu chí nghiệm thu Mục 9 tệp `02`; chuẩn bị bộ dữ liệu test độc lập. *(Phụ trách: `A/R: QA`)* | Tài liệu Test Plan và Bộ kịch bản kiểm thử (Test Cases). |
| **`1.4.2`** | Kiểm thử chức năng các phân hệ nghiệp vụ (`F1`–`F4`, `F7`–`F9`) & phân quyền RBAC | Thực thi Test Cases trên bản dựng tích hợp cho các nghiệp vụ quản lý, chuyển trạng thái buổi học, phân quyền Admin/Giảng viên, băm mật khẩu, sửa ngoại lệ bắt buộc lý do và đối khớp 100% số liệu báo cáo xuất ra với CSDL; kiểm tra sai lệch phạm vi (`[SCOPE-DEVIATION]`). *(Phụ trách: `A/R: QA`)* | Nhật ký chạy Test chức năng (Test Execution Log) và Danh sách lỗi (Bug Log). |
| **`1.4.3`** | Kiểm thử đo độ chính xác khuôn mặt (`F5`, `MT1` ≥ 90%) & tỷ lệ xác thực vân tay (`F6`, `MT2` ≥ 95%) | Chạy kịch bản đánh giá độ chính xác nhận diện khuôn mặt trên tập dữ liệu kiểm thử đa điều kiện (`MT1 ≥ 90%`) và kiểm thử xác thực vân tay trên thiết bị thật (`MT2 ≥ 95%`), kiểm tra luồng fallback từ `F5` sang `F6` và chống ghi trùng lượt điểm danh. *(Phụ trách: `A/R: QA`)* | Báo cáo đo độ chính xác sinh trắc học (Accuracy Report) với số liệu định lượng. |
| **`1.4.4`** | Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy (Regression Testing) | `DEV1`/`DEV2` khắc phục các lỗi trong Bug Log (`1.4.2`, `1.4.3`) và tối ưu hiệu năng theo kỷ luật Code Freeze; `QA` kiểm thử lại lỗi đã sửa (Retest) và chạy Kiểm thử Hồi quy các phân hệ phụ thuộc cho đến khi hết lỗi Blocker/Critical. *(Phụ trách: `A: PM`, `R: DEV1, DEV2, QA`)* | Mã nguồn đã sửa lỗi ổn định và Báo cáo kết quả Kiểm thử Hồi quy (Regression Report). |
| **`1.4.5`** | Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu & lập biên bản | Tổ chức chạy thử nghiệm quy trình buổi học hoàn chỉnh với tối thiểu 01 lớp/nhóm sinh viên mẫu (`MT5`): đăng ký mẫu có đồng thuận → mở buổi → điểm danh khuôn mặt/vân tay → kiểm tra danh sách → xuất báo cáo; ghi nhận kết quả và phản hồi sử dụng. *(Phụ trách: `A: PM`, `R: BA, DEV1, DEV2, QA`)* | Biên bản chạy thử nghiệm thực tế (Pilot Test Report). |
| **`1.5.1`** | Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD cho GV, QTV, SV) | Cập nhật Mục 4 của `nhom4-66httt1/danhsachnhom.md` (môi trường, thư viện, CSDL, các bước cài đặt và chạy demo); biên soạn Hướng dẫn sử dụng chi tiết kèm hình ảnh minh họa cho Quản trị viên, Giảng viên và quy trình phối hợp của Sinh viên. *(Phụ trách: `A/R: BA`)* | Tài liệu Hướng dẫn sử dụng (HDSD) và tệp `danhsachnhom.md` đã hoàn thiện mục hướng dẫn thực thi. |
| **`1.5.2`** | Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình | Biên tập Báo cáo tổng kết đồ án (`baocao_doan.pdf`) tổng hợp hồ sơ quản lý dự án (Phạm vi, WBS, RACI, Gantt, Change Log, Risk Register), thiết kế, cài đặt, kết quả kiểm thử/Pilot và hướng phát triển; thiết kế Slide thuyết trình bảo vệ đồ án. *(Phụ trách: `A/R: PM`, `R: Cả nhóm`)* | Tệp `nhom4-66httt1/docs/baocao_doan.pdf` và Slide thuyết trình nhóm. |
| **`1.5.3`** | Kiểm tra quy chuẩn kho GitHub (`.gitignore`, bảo mật dữ liệu) & mở Pull Request nộp bài | Kiểm tra đủ 7 tiêu chí Checklist Mục 8 `README.md` (100% tệp trong `nhom4-66httt1/`, đúng nhánh `nhom4-66httt1`, không sửa tệp ngoài thư mục nhóm, không dính `node_modules/`, `venv/`, `.env`, `~$*` và tuyệt đối không chứa ảnh/mẫu vân tay thật); đẩy commit và tạo Pull Request về `oanhcuongdo/project-qldacnttt` (`main`). *(Phụ trách: `A/R: PM`)* | Pull Request hợp lệ trên GitHub với tiêu đề `[Nộp bài] nhom4-66httt1 - Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay`. |
| **`1.5.4`** | Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn | Kiểm tra phần cứng demo (camera, đầu đọc vân tay, dữ liệu test dự phòng), chạy tổng duyệt kịch bản trình diễn và phân công trả lời phản biện; thực hiện Demo, bảo vệ đồ án và tiếp nhận nghiệm thu từ GVHD Đỗ Oanh Cường. *(Phụ trách: `A: PM`, `R: BA, DEV1, DEV2, QA`)* | Buổi Demo, bảo vệ đồ án thành công và kết quả nghiệm thu học phần QLDACNTT. |

---

## 4. Ma trận truy xuất Phạm vi – Sản phẩm bàn giao – WBS

Bảng đối chiếu dưới đây xác nhận **Quy tắc 100%**: mọi nhóm sản phẩm bàn giao (Deliverables 1–7 tại Mục 6 tệp `02`), 09 phân hệ `F1`–`F9` và 05 mục tiêu `MT1`–`MT5` đều được ánh xạ đầy đủ vào 28 gói công việc WBS:

| STT (theo tệp `02`) | Nhóm sản phẩm bàn giao | Phân hệ / Mục tiêu liên kết | Các mã WBS tương ứng |
| :-: | :--- | :--- | :--- |
| **1** | **Tài liệu quản lý & phân tích yêu cầu** | Nền tảng QLDA, `F1`–`F9`, `GĐ-01`–`GĐ-07` | `1.1.1`, `1.1.2`, `1.1.3`, `1.1.4`, `1.1.5`, `1.1.6`, `1.2.1`, `1.2.2`, `1.2.3` |
| **2** | **Tài liệu thiết kế hệ thống** | Kiến trúc, Bảo mật, `MT3`, `MT4`, `F1`–`F9` | `1.2.4`, `1.2.5`, `1.2.6` |
| **3** | **Cơ sở dữ liệu** | `MT3`, `F1`–`F4`, `F7`–`F9` | `1.2.5`, `1.3.2`, `1.4.2`, `1.4.4` |
| **4** | **Mã nguồn ứng dụng (AI, Vân tay, Backend)** | `MT1`, `MT2`, `MT3`, `F1`–`F9` | `1.3.1`, `1.3.3`, `1.3.4`, `1.3.5`, `1.3.7`, `1.4.4` |
| **5** | **Giao diện hệ thống (GV & QTV)** | `MT4`, `F1`–`F9` | `1.2.6`, `1.3.6`, `1.3.7`, `1.4.2`, `1.4.4` |
| **6** | **Tài liệu kiểm thử & Biên bản chạy thử** | `MT1`, `MT2`, `MT5` | `1.3.1`, `1.4.1`, `1.4.2`, `1.4.3`, `1.4.4`, `1.4.5` |
| **7** | **Tài liệu HDSD, Báo cáo tổng kết & Nộp bài** | `MT1`–`MT5`, Quy chuẩn `README.md` | `1.5.1`, `1.5.2`, `1.5.3`, `1.5.4` |

> **Xác nhận loại trừ Out-of-Scope:** Không có gói công việc nào trong `1.1.1`–`1.5.4` bao gồm các hạng mục ngoài phạm vi (Mobile App, cổng sinh viên, CCTV toàn phòng, 3D Liveness, tích hợp LMS/SSO/cửa từ, SMS/Zalo OA hay triển khai Cloud dài hạn).

---

## 5. Xác nhận rà soát và phê duyệt tài liệu

### 5.1. Nhật ký phiên bản tài liệu

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi | Trạng thái |
| :-: | :-: | :--- | :--- | :--- |
| `v1.0` | 09/12/2026 | Nguyễn Đăng Quyền (DEV1 – MSV `2451160818`) | Khởi tạo tài liệu WBS 3 cấp (05 giai đoạn, 28 gói công việc `1.1.1`–`1.5.4`), Từ điển WBS và Ma trận truy xuất phạm vi – sản phẩm bàn giao. | Đã cập nhật lên `v1.1` |
| `v1.1` | 09/12/2026 | Nguyễn Đăng Quyền (DEV1 – MSV `2451160818`) | Hoàn thiện bảng phân rã công việc đủ 3 cấp (`Cấp 1: 1.0` → `Cấp 2: 1.1–1.5` → `Cấp 3: 1.1.1–1.5.4`), chuẩn hóa bảng Từ điển WBS 4 cột (`Mã WBS`, `Tên gói công việc`, `Mô tả công việc`, `Đầu ra dự kiến`) và đồng bộ với các tệp `01`, `02`, `04`, `05`. | **Dự thảo (Draft)** – *Chờ nhóm rà soát & xác nhận* |

### 5.2. Bảng xác nhận rà soát nội bộ nhóm `nhom4-66httt1`

| STT | Họ và tên | MSV | Vai trò | Trạng thái rà soát | Ngày xác nhận | Nội dung rà soát chính |
| :-: | :--- | :-: | :-: | :-: | :-: | :--- |
| 1 | Nguyễn Huy Hoàng | `2451160780` | PM | *[Chờ xác nhận]* | — | Phê duyệt cây WBS 3 cấp làm đầu vào lập Gantt & chốt Scope Baseline |
| 2 | Nguyễn Thị Ngọc Khánh | `2451160797` | BA | *[Chờ xác nhận]* | — | Đối chiếu bao phủ 100% phân hệ `F1`–`F9` và 07 nhóm Deliverables theo tệp `02` |
| 3 | Nguyễn Đăng Quyền | `2451160818` | DEV1 | **Đã hoàn thiện bản thảo** | 09/12/2026 | Người soạn thảo chính tệp `03` (gói `1.1.4`) |
| 4 | Nguyễn Duy Kiên | `2451160799` | DEV2 | *[Chờ xác nhận]* | — | Đối chiếu khớp 28 mã WBS và vai trò `A`/`R` với Ma trận RACI tại tệp `04` |
| 5 | Nguyễn Thùy Dương | `2451160764` | QA | *[Chờ xác nhận]* | — | Rà soát các gói dữ liệu, kiểm thử (`1.4.1`–`1.4.5`) và đồng bộ QA Gate tệp `05` |
| 6 | Đỗ Oanh Cường | — | GVHD | *[Chờ góp ý/duyệt]* | — | Tham chiếu và phê duyệt Scope Baseline của nhóm |
