# 04. PHÂN CÔNG TRÁCH NHIỆM (RACI) VÀ KIỂM SOÁT PHẠM VI DỰ ÁN

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** 01 – Đề tài NCKH: *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Task 01 – Xác định phạm vi dự án
- **Người phụ trách tệp:** Nguyễn Duy Kiên (Thành viên, DEV) – MSV `2451160799`
- **Tài liệu tham chiếu:**
  - `nhom4-66httt1/danhsachnhom.md`
  - `nhom4-66httt1/projects/01-nckh/01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md`
  - `nhom4-66httt1/projects/01-nckh/01-pham-vi-du-an/02_tuyen_bo_pham_vi.md`
  - `nhom4-66httt1/projects/01-nckh/01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md`
- **Phiên bản tài liệu:** `v1.1 – Dự thảo (Draft)` *(Đã đối chiếu, đồng bộ với `02_tuyen_bo_pham_vi.md` bản `v1.1`)*
- **Ngày lập:** 07/12/2026



---

## MỤC LỤC

1. [Mục đích và cơ sở phân công trách nhiệm](#1-mục-đích-và-cơ-sở-phân-công-trách-nhiệm)
2. [Quy ước vai trò trong Ma trận RACI và nhân sự dự án](#2-quy-ước-vai-trò-trong-ma-trận-raci-và-nhân-sự-dự-án)
3. [Ma trận trách nhiệm RACI theo cấu trúc WBS](#3-ma-trận-trách-nhiệm-raci-theo-cấu-trúc-wbs)
4. [Kiểm tra tính hợp lệ và phân tích cân bằng tải công việc](#4-kiểm-tra-tính-hợp-lệ-và-phân-tích-cân-bằng-tải-công-việc)
5. [Cơ chế kiểm soát phạm vi dự án (Scope Control)](#5-cơ-chế-kiểm-soát-phạm-vi-dự-án-scope-control)
6. [Quy trình quản lý yêu cầu thay đổi phạm vi (Change Request – CR)](#6-quy-trình-quản-lý-yêu-cầu-thay-đổi-phạm-vi-change-request--cr)
7. [Biểu mẫu Yêu cầu thay đổi (CR Form) và Nhật ký thay đổi (Change Log)](#7-biểu-mẫu-yêu-cầu-thay-đổi-cr-form-và-nhật-ký-thay-đổi-change-log)
8. [Xác nhận rà soát và phê duyệt tài liệu](#8-xác-nhận-rà-soát-và-phê-duyệt-tài-liệu)

---

## 1. Mục đích và cơ sở phân công trách nhiệm

Tài liệu này phục vụ hai mục tiêu cốt lõi trong quản lý phạm vi dự án **Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay**:

1. **Minh bạch hóa trách nhiệm (RACI):** Ánh xạ tường minh từng gói công việc (Work Package) trong cấu trúc phân rã công việc (WBS) với từng thành viên của nhóm `nhom4-66httt1`, đảm bảo không có công việc nào bị bỏ sót, không chồng chéo quyền quyết định và phân bổ hợp lý tỷ lệ đóng góp **20%/thành viên** theo `danhsachnhom.md`.
2. **Thiết lập kỷ luật kiểm soát phạm vi (Scope Control & Change Request):** Cụ thể hóa quy trình đề xuất, phân tích tác động, thẩm định và phê duyệt mọi thay đổi đối với Đường cơ sở phạm vi (Scope Baseline), ngăn chặn tình trạng phình to phạm vi (*Scope Creep*) hoặc tự ý thêm tính năng ngoài cam kết (*Gold Plating*) trong khung thời gian học phần 12 tuần.

---

## 2. Quy ước vai trò trong Ma trận RACI và nhân sự dự án

### 2.1. Định nghĩa các ký hiệu RACI

| Ký hiệu | Thuật ngữ tiếng Anh | Ý nghĩa trong dự án | Quy tắc bắt buộc |
| :-: | :--- | :--- | :--- |
| **R** | **Responsible** *(Người thực hiện)* | Thành viên trực tiếp thực hiện công việc để tạo ra đầu ra (Deliverable) của gói công việc. | Mỗi gói công việc phải có **ít nhất 01 người giữ vai trò `R`**. Có thể có nhiều `R` cùng phối hợp nếu khối lượng lớn. |
| **A** | **Accountable** *(Người chịu trách nhiệm giải trình / phê duyệt cuối)* | Thành viên chịu trách nhiệm cao nhất về chất lượng, tiến độ và kết quả bàn giao của gói công việc; có quyền xác nhận hoàn thành. | Mỗi gói công việc chỉ có **duy nhất 01 người giữ vai trò `A`** trong nhóm dự án để tránh đùn đẩy hoặc chồng chéo trách nhiệm. Có thể kiêm nhiệm `A/R`. |
| **C** | **Consulted** *(Người được tham vấn)* | Thành viên có chuyên môn liên quan, được hỏi ý kiến và phản biện (giao tiếp hai chiều) **trước khi** chốt hoặc hoàn thành công việc. | Tham gia đóng góp ý kiến kỹ thuật/nghiệp vụ/kiểm thử trước khi nghiệm thu đầu ra. |
| **I** | **Informed** *(Người được thông báo)* | Thành viên cần được cập nhật tiến độ hoặc kết quả (giao tiếp một chiều) **sau khi** công việc hoàn thành hoặc có quyết định mới. | Không trực tiếp thực hiện hay phê duyệt nhưng cần nắm thông tin để đồng bộ công việc liên quan. |

### 2.2. Danh sách nhân sự ánh xạ trong Ma trận RACI

| Ký hiệu cột | Họ và tên | Mã sinh viên | Vai trò dự án | Trọng tâm phụ trách theo `danhsachnhom.md` | Tỷ lệ đóng góp |
| :-: | :--- | :-: | :--- | :--- | :-: |
| **PM** | Nguyễn Huy Hoàng | `2451160780` | Nhóm trưởng (PM) | Lập Project Charter, WBS, quản lý tiến độ, quản lý rủi ro và điều phối nhóm | 20% |
| **BA** | Nguyễn Thị Ngọc Khánh | `2451160797` | Thành viên (BA) | Phân tích yêu cầu, phân tích phạm vi, viết tài liệu đặc tả (SRS), xây dựng tài liệu HDSD | 20% |
| **DEV1** | Nguyễn Đăng Quyền | `2451160818` | Thành viên (DEV – Giải pháp kỹ thuật & Sinh trắc học) | Thiết kế giải pháp kỹ thuật, lập trình module nhận diện khuôn mặt & tích hợp vân tay, review/tối ưu code, triển khai và xử lý sự cố | 20% |
| **DEV2** | Nguyễn Duy Kiên | `2451160799` | Thành viên (DEV – Backend, CSDL & Giao diện) | Phát triển chức năng phần mềm, xây dựng giao diện, xử lý Backend, kết nối CSDL, kiểm thử đơn vị và sửa lỗi theo phân công | 20% |
| **QA** | Nguyễn Thùy Dương | `2451160764` | Thành viên (QA) | Lập kế hoạch kiểm thử, viết kịch bản kiểm thử (Test Cases), chuẩn bị dữ liệu test, thực thi kiểm thử và đánh giá độ chính xác | 20% |
| **GVHD** *(Tham chiếu ngoài nhóm)* | Đỗ Oanh Cường | — | Giảng viên hướng dẫn | Hướng dẫn học thuật, góp ý định hướng, phê duyệt các mốc lớn/thay đổi phạm vi trọng yếu và nghiệm thu đồ án | — |



---

## 3. Ma trận trách nhiệm RACI theo cấu trúc WBS

Cấu trúc phân rã công việc (WBS) được tổ chức thành **3 cấp**:
- **Cấp 1 (`1.0`):** Dự án *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*.
- **Cấp 2 (`1.1` – `1.5`):** 05 giai đoạn thực hiện dự án tương ứng lộ trình Tuần 1–12.
- **Cấp 3 (`1.x.y`):** 28 gói công việc (Work Packages) ánh xạ trực tiếp tới 05 thành viên nhóm.

### 3.1. Giai đoạn 1 (`1.1`): Khởi tạo & Xác định phạm vi dự án *(Tuần 1–2)*

| Mã WBS | Gói công việc (Work Package) | Đầu ra chính (Deliverable) | PM *(Hoàng)* | BA *(Khánh)* | DEV1 *(Quyền)* | DEV2 *(Kiên)* | QA *(Dương)* | GVHD *(Cường)* |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| **1.1.1** | Thành lập nhóm, phân vai, thiết lập kho Fork và nhánh `nhom4-66httt1` | `danhsachnhom.md`, nhánh Git chuẩn | **A/R** | C | C | C | C | I |
| **1.1.2** | Xây dựng Tổng quan, bối cảnh bài toán và Mục tiêu SMART | `01_tong_quan_va_muc_tieu.md` | **A/R** | C | C | I | I | I |
| **1.1.3** | Xây dựng Tuyên bố phạm vi (In-Scope, Out-of-Scope, Tiêu chí nghiệm thu) | `02_tuyen_bo_pham_vi.md` | **A** | **R** | C | C | C | C |
| **1.1.4** | Xây dựng Cấu trúc phân rã công việc WBS 3 cấp & Từ điển WBS | `03_wbs_phan_ra_cong_viec.md` | **A** | C | **R** | C | C | I |
| **1.1.5** | Xây dựng Ma trận RACI & Quy trình kiểm soát thay đổi phạm vi | `04_raci_va_kiem_soat_pham_vi.md` | **A** | C | C | **R** | C | I |
| **1.1.6** | Lập kế hoạch tiến độ (Gantt), Sổ đăng ký rủi ro & Chốt Scope Baseline | Kế hoạch tiến độ, Risk Register, Baseline được duyệt | **A/R** | R | C | C | C | C *(Duyệt)* |

### 3.2. Giai đoạn 2 (`1.2`): Khảo sát, Phân tích yêu cầu & Thiết kế hệ thống *(Tuần 3–4)*

| Mã WBS | Gói công việc (Work Package) | Đầu ra chính (Deliverable) | PM *(Hoàng)* | BA *(Khánh)* | DEV1 *(Quyền)* | DEV2 *(Kiên)* | QA *(Dương)* | GVHD *(Cường)* |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| **1.2.1** | Khảo sát quy trình điểm danh thực tế & xác nhận các giả định (`GĐ-01`–`GĐ-07`) | Biên bản chốt yêu cầu & giả định | **A** | **R** | C | C | C | C |
| **1.2.2** | Soạn thảo Đặc tả yêu cầu phần mềm (SRS), Use Case & luồng nghiệp vụ (`F1`–`F9`) | Tài liệu SRS, sơ đồ Use Case/Activity | I | **A/R** | C | C | C | I |
| **1.2.3** | Đánh giá & chốt công nghệ (AI/CV, Backend, Frontend, CSDL) và thiết bị/SDK vân tay | Báo cáo lựa chọn công nghệ & thiết bị | **A** | I | **R** | R | C | C |
| **1.2.4** | Thiết kế kiến trúc tổng thể & giải pháp bảo mật dữ liệu sinh trắc học | Tài liệu kiến trúc hệ thống (SAD) | I | C | **A/R** | R | C | I |
| **1.2.5** | Thiết kế Cơ sở dữ liệu (ERD, lược đồ quan hệ, từ điển dữ liệu) | Tài liệu thiết kế CSDL (ERD) | I | C | C | **A/R** | I | I |
| **1.2.6** | Thiết kế giao diện mẫu (Wireframe/UI Flow) cho Giảng viên & Quản trị viên | Bộ Wireframe màn hình `F1`–`F9` | I | **A/R** | I | R | C | I |

### 3.3. Giai đoạn 3 (`1.3`): Chuẩn bị dữ liệu, Xây dựng & Tích hợp hệ thống *(Tuần 5–8)*

| Mã WBS | Gói công việc (Work Package) | Đầu ra chính (Deliverable) | PM *(Hoàng)* | BA *(Khánh)* | DEV1 *(Quyền)* | DEV2 *(Kiên)* | QA *(Dương)* | GVHD *(Cường)* |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| **1.3.1** | Thu thập bộ ảnh khuôn mặt & mẫu vân tay thử nghiệm (có đồng thuận, lưu nội bộ) | Bộ dữ liệu mẫu (Dataset) & bản đồng thuận | **A** | R | C | I | **R** | I |
| **1.3.2** | Thiết lập môi trường phát triển, khởi tạo lược đồ CSDL & dữ liệu danh mục mẫu | Script DDL, Seed Data trong `src/database/` | I | C | C | **A/R** | I | I |
| **1.3.3** | Phát triển Module nhận diện khuôn mặt (`F5`: đăng ký mẫu, trích xuất đặc trưng, check-in) | Mã nguồn Module khuôn mặt | I | C | **A/R** | C | I | I |
| **1.3.4** | Phát triển Module xác thực vân tay & chế độ mô phỏng dự phòng (`F6`: tích hợp SDK) | Mã nguồn Module vân tay / Simulator | I | C | **A/R** | C | I | I |
| **1.3.5** | Phát triển Backend/API nghiệp vụ (`F1`–`F4`, `F7`–`F9`: sinh viên, lớp, RBAC, buổi học, báo cáo) | Mã nguồn Backend/API trong `src/backend/` | I | C | C | **A/R** | I | I |
| **1.3.6** | Phát triển Giao diện người dùng cho Giảng viên & Quản trị viên (`F1`–`F9`) | Mã nguồn Giao diện trong `src/frontend/` *(hoặc module UI nếu dùng Desktop App)* | I | C | I | **A/R** | C | I |
| **1.3.7** | Tích hợp toàn hệ thống (Camera + Vân tay + Backend + Frontend + CSDL), Code Review & tối ưu | Bản dựng tích hợp (Integrated Build) | I | I | **A/R** | R | I | I |

### 3.4. Giai đoạn 4 (`1.4`): Kiểm thử & Chạy thử nghiệm *(Tuần 9–10)*

| Mã WBS | Gói công việc (Work Package) | Đầu ra chính (Deliverable) | PM *(Hoàng)* | BA *(Khánh)* | DEV1 *(Quyền)* | DEV2 *(Kiên)* | QA *(Dương)* | GVHD *(Cường)* |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| **1.4.1** | Lập Kế hoạch kiểm thử (Test Plan), kịch bản kiểm thử (Test Cases) & dữ liệu test | Tài liệu Test Plan & Bộ Test Cases | I | C | C | C | **A/R** | I |
| **1.4.2** | Kiểm thử chức năng các phân hệ nghiệp vụ (`F1`–`F4`, `F7`–`F9`) & phân quyền RBAC | Nhật ký chạy Test chức năng & Bug Log | I | C | I | I | **A/R** | I |
| **1.4.3** | Kiểm thử đo độ chính xác khuôn mặt (`F5`, `MT1` ≥ 90%) & tỷ lệ xác thực vân tay (`F6`, `MT2` ≥ 95%) | Báo cáo đo độ chính xác (Accuracy Report) | I | I | C | C | **A/R** | I |
| **1.4.4** | Sửa lỗi (Bug Fixing), tối ưu hiệu năng và kiểm thử hồi quy (Regression Testing) | Mã nguồn đã sửa lỗi & Kết quả Regression | **A** | I | **R** | **R** | R | I |
| **1.4.5** | Chạy thử nghiệm thực tế (Pilot Test) với tối thiểu 01 lớp/nhóm SV mẫu & lập biên bản | Biên bản chạy thử nghiệm (Pilot Report) | **A** | R | R | R | **R** | I |

### 3.5. Giai đoạn 5 (`1.5`): Hoàn thiện tài liệu & Bàn giao đồ án *(Tuần 11–12)*

| Mã WBS | Gói công việc (Work Package) | Đầu ra chính (Deliverable) | PM *(Hoàng)* | BA *(Khánh)* | DEV1 *(Quyền)* | DEV2 *(Kiên)* | QA *(Dương)* | GVHD *(Cường)* |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| **1.5.1** | Biên soạn Tài liệu hướng dẫn cài đặt & Hướng dẫn sử dụng (HDSD cho GV, QTV, SV) | Tài liệu HDSD & cập nhật `danhsachnhom.md` | I | **A/R** | C | C | C | I |
| **1.5.2** | Tổng hợp Báo cáo kiểm thử, Báo cáo tổng kết đồ án & Slide thuyết trình | `baocao_doan.pdf` & Slide trình bày | **A/R** | R | R | R | R | I |
| **1.5.3** | Kiểm tra quy chuẩn kho GitHub (`.gitignore`, bảo mật dữ liệu) & mở Pull Request nộp bài | Pull Request hợp lệ trên nhánh `nhom4-66httt1` | **A/R** | I | C | C | C | I |
| **1.5.4** | Chuẩn bị Demo, bảo vệ đồ án và nghiệm thu với Giảng viên hướng dẫn | Buổi Demo & Kết quả nghiệm thu | **A** | **R** | **R** | **R** | **R** | C *(Nghiệm thu)* |

---

## 4. Kiểm tra tính hợp lệ và phân tích cân bằng tải công việc

### 4.1. Kiểm tra chéo theo hàng (Horizontal Verification)

Tất cả **28 gói công việc** (`1.1.1` đến `1.5.4`) đều đã được kiểm định đạt 100% quy tắc chuẩn của RACI:
- **Không có hàng nào thiếu `R`:** Mọi gói công việc đều có ít nhất một người trực tiếp thực hiện.
- **Không có hàng nào có 0 hoặc ≥ 2 `A`:** Mỗi gói công việc chỉ có **duy nhất 01 người chịu trách nhiệm giải trình (`A`)** trong nội bộ nhóm dự án.
- **Tách bạch vai trò kiểm thử và phát triển:** Các gói kiểm thử (`1.4.1`–`1.4.3`) do `QA` giữ `A/R` độc lập với đội ngũ `DEV` (`DEV1`, `DEV2`) để đảm bảo tính khách quan về chất lượng.

### 4.2. Phân tích phân bổ tải theo cột (Vertical Distribution)

| Thành viên | Vai trò | Số gói `A` *(Chịu trách nhiệm chính)* | Số gói `R` *(Trực tiếp thực hiện)* | Số gói `C` *(Tham vấn)* | Số gói `I` *(Được thông báo)* | Nhận xét mức độ cân bằng |
| :--- | :---: | :-: | :-: | :-: | :-: | :--- |
| **Nguyễn Huy Hoàng** | PM | 14 | 5 | 0 | 14 | Tập trung cao vào quản lý, điều phối, chốt Baseline, quản lý tiến độ và nghiệm thu; không bị quá tải công việc kỹ thuật. |
| **Nguyễn Thị Ngọc Khánh** | BA | 3 | 10 | 13 | 5 | Chủ trì phân tích nghiệp vụ, phạm vi, SRS, giao diện mẫu và HDSD; tham vấn xuyên suốt pha DEV/QA. |
| **Nguyễn Đăng Quyền** | DEV1 | 4 | 10 | 15 | 3 | Chủ trì kiến trúc kỹ thuật, AI khuôn mặt, SDK vân tay, tích hợp hệ thống và hỗ trợ review/sửa lỗi. |
| **Nguyễn Duy Kiên** | DEV2 | 4 | 13 | 12 | 3 | Chủ trì CSDL, Backend/API, Giao diện người dùng, đồng thời thực hiện tài liệu RACI & kiểm soát phạm vi. |
| **Nguyễn Thùy Dương** | QA | 3 | 8 | 13 | 7 | Độc lập lập kế hoạch, kịch bản test, đo độ chính xác sinh trắc học và chủ trì chạy thử nghiệm mẫu. |

*(Lưu ý: Một gói công việc có giá trị `A/R` được đếm đồng thời ở cả cột `A` và cột `R`. Tổng cộng 28 gói công việc có đúng 28 lượt `A`, khớp 1–1.)*

### 4.3. Nguyên tắc phối hợp và dự phòng (Backup Rules)

Để hạn chế rủi ro chậm tiến độ nếu một thành viên bận lịch thi hoặc gặp sự cố kỹ thuật (giả định `GĐ-07` tại tệp 02):
- **Cặp dự phòng kỹ thuật (`DEV1` ↔ `DEV2`):** `DEV1` và `DEV2` thực hiện code review chéo định kỳ hàng tuần và dùng chung tài liệu thiết kế kiến trúc/CSDL để có thể hỗ trợ nhau khi quá tải ở Tuần 5–8.
- **Cặp dự phòng quản lý & tài liệu (`PM` ↔ `BA`):** `BA` hỗ trợ cập nhật tài liệu phạm vi/WBS/biên bản họp khi `PM` tập trung điều phối tiến độ hoặc làm việc với GVHD.
- **Cặp đảm bảo chất lượng (`QA` ↔ `BA`):** `QA` dựa trên SRS và tiêu chí nghiệm thu của `BA` để xây dựng Test Cases sớm ngay từ Giai đoạn 2–3, tránh dồn việc sang Tuần 9–10.

---

## 5. Cơ chế kiểm soát phạm vi dự án (Scope Control)

### 5.1. Đường cơ sở phạm vi (Scope Baseline)

Sau khi hoàn thành Nhiệm vụ 01 và được nhóm thống nhất cùng Giảng viên hướng dẫn góp ý/xác nhận, **Đường cơ sở phạm vi (Scope Baseline)** bao gồm bộ 03 thành phần bất biến (chỉ thay đổi qua quy trình Change Request):
1. **Tuyên bố phạm vi dự án** (`02_tuyen_bo_pham_vi.md`) – quy định ranh giới In-Scope, Out-of-Scope và Tiêu chí nghiệm thu.
2. **Cấu trúc phân rã công việc (WBS)** (`03_wbs_phan_ra_cong_viec.md`) – danh sách toàn bộ gói công việc nhóm phải thực hiện.
3. **Từ điển WBS** (trong `03_wbs_phan_ra_cong_viec.md`) – mô tả phạm vi chi tiết và đầu ra cho từng gói công việc.

### 5.2. Nguyên tắc kiểm soát chống trôi phạm vi (Anti-Scope Creep)

1. **Không có CR – Không thực hiện thay đổi:** Mọi yêu cầu bổ sung tính năng mới (ví dụ: thêm ứng dụng di động, tích hợp cổng sinh viên, chống giả mạo 3D, điểm danh 2 lượt Check-in/Check-out), thay đổi ngưỡng nghiệm thu (MT1–MT5) hoặc lược bỏ phân hệ đã cam kết đều **bắt buộc** đi qua Phiếu yêu cầu thay đổi (CR).
2. **Cấm "Gold Plating":** Thành viên `DEV` không tự ý lập trình thêm các chức năng ngoài phạm vi (Out-of-Scope) khi chưa được phê duyệt, kể cả khi cho rằng tính năng đó "hay" hoặc "dễ làm", vì có thể kéo theo thời gian kiểm thử, lỗi phát sinh và vỡ tiến độ 12 tuần.
3. **Kiểm tra phạm vi định kỳ (Scope Verification):** Cuối mỗi giai đoạn (Tuần 2, 4, 8, 10, 12), `PM` và `BA` đối chiếu sản phẩm hoàn thành với WBS và Tiêu chí nghiệm thu tại tệp 02 trước khi chuyển sang giai đoạn tiếp theo.
4. **Kiểm soát chặt dữ liệu sinh trắc học:** Mọi thay đổi liên quan đến cách thu thập, lưu trữ hoặc kiểm thử ảnh khuôn mặt/mẫu vân tay bắt buộc phải đánh giá lại rủi ro quyền riêng tư (tuyệt đối không đẩy dữ liệu sinh trắc học thật lên GitHub).

### 5.3. Phân loại thay đổi và thẩm quyền phê duyệt (Change Control Board – CCB)

Hội đồng kiểm soát thay đổi của dự án (**CCB nội bộ**) gồm đủ 05 vai trò cốt lõi: **PM (Chủ tọa)**, **BA**, **DEV1**, **DEV2** và **QA**. Mức thẩm quyền quyết định được phân tầng theo mức độ tác động:

| Cấp độ thay đổi | Tiêu chí nhận diện | Ví dụ minh họa trong dự án | Thẩm quyền phê duyệt | Thời hạn xử lý (SLA) |
| :--- | :--- | :--- | :--- | :-: |
| **Mức 1 – Nhỏ (Minor)** | Điều chỉnh nhỏ về giao diện, câu chữ, định dạng báo cáo; **không** thay đổi mục tiêu MT1–MT5, **không** trễ mốc giai đoạn (> 1 ngày) và **không** thêm phần cứng/công nghệ mới. | Bổ sung cột lọc theo trạng thái "Đi muộn" trên bảng điểm danh; đổi định dạng xuất báo cáo từ `.csv` sang `.xlsx`. | **PM phê duyệt** sau khi tham vấn nhanh `BA`, `DEV`/`QA` liên quan. | ≤ 24 giờ |
| **Mức 2 – Trung bình (Moderate)** | Thay đổi thiết kế kỹ thuật nội bộ, điều chỉnh luồng nghiệp vụ trong 9 phân hệ `F1`–`F9`, làm thay đổi nỗ lực từ **2–5 ngày công** hoặc ảnh hưởng lịch nội bộ giữa các tuần nhưng **giữ nguyên hạn nộp học phần và MT1–MT5**. | Chuyển cơ chế xác thực vân tay từ 1–N sang 1–1 (nhập MSV trước khi quét) do giới hạn SDK thiết bị; kích hoạt chế độ mô phỏng vân tay ở Giai đoạn 3. | **Hội đồng CCB nhóm họp biểu quyết** (tối thiểu 4/5 thành viên đồng thuận, có `PM` phê duyệt); **thông báo** cho GVHD. | ≤ 48 giờ |
| **Mức 3 – Lớn (Major)** | Thêm/bớt phân hệ cốt lõi, đưa hạng mục từ **Out-of-Scope** vào **In-Scope**, thay đổi ngưỡng độ chính xác MT1/MT2, không có thiết bị vân tay thật đến tận lúc nghiệm thu, hoặc làm trễ hạn bàn giao cuối kỳ. | Yêu cầu bổ sung cổng đăng nhập riêng cho sinh viên (`GĐ-03`); yêu cầu điểm danh 2 lượt đầu–cuối giờ (`GĐ-05`); rút gọn hoàn toàn phần cứng vân tay sang mô phỏng khi bảo vệ. | **Hội đồng CCB đề xuất** + **Giảng viên hướng dẫn (Đỗ Oanh Cường) phê duyệt chính thức**. | ≤ 3–5 ngày làm việc |

---

## 6. Quy trình quản lý yêu cầu thay đổi phạm vi (Change Request – CR)

Quy trình dưới đây mở rộng và chi tiết hóa **04 bước khung** đã nêu tại **Mục 10.2** của `02_tuyen_bo_pham_vi.md` thành **06 bước tác nghiệp khép kín** từ lúc đề xuất đến khi kiểm chứng đóng thay đổi.

### 6.1. Sơ đồ luồng quy trình xử lý Change Request

```mermaid
flowchart TD
    A["Bước 1: Đề xuất & Ghi nhận CR\n(Bất kỳ thành viên / GVHD)"] --> B["Bước 2: Sàng lọc sơ bộ\n(PM & BA kiểm tra hợp lệ)"]
    B --> C{"CR hợp lệ & cần thiết?"}
    C -- "Không (Trùng lặp / Không rõ)" --> Z1["Từ chối / Trả lại bổ sung thông tin\n(Cập nhật Change Log)"]
    C -- "Có" --> D["Bước 3: Đánh giá tác động đa chiều\n(BA + DEV1/DEV2 + QA)"]
    D --> E{"Phân loại mức độ tác động"}
    E -- "Mức 1 (Nhỏ)" --> F1["Bước 4a: PM thẩm định & quyết định"]
    E -- "Mức 2 (Trung bình)" --> F2["Bước 4b: Họp CCB nhóm biểu quyết"]
    E -- "Mức 3 (Lớn)" --> F3["Bước 4c: CCB đánh giá & Trình GVHD phê duyệt"]
    F1 --> G{"Kết quả phê duyệt?"}
    F2 --> G
    F3 --> G
    G -- "Từ chối / Hoãn lại" --> Z2["Thông báo lý do & Ghi nhận Change Log\n(Đóng CR)"]
    G -- "Chấp thuận" --> H["Bước 5: Cập nhật Scope Baseline\n(Tệp 02, WBS 03, RACI 04, Gantt, Risk)\n& Triển khai thay đổi"]
    H --> I["Bước 6: Kiểm chứng đầu ra (QA & BA)\n& Đóng CR trong Change Log (PM)"]
```

### 6.2. Mô tả chi tiết từng bước và phân công RACI cho quy trình CR

| Bước | Tên bước | Mô tả công việc chi tiết | Vai trò thực hiện (RACI) | Đầu ra / Minh chứng |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Đề xuất & Ghi nhận (Submit & Log)** | Người đề xuất (thành viên nhóm hoặc GVHD) điền **Phiếu Yêu cầu Thay đổi (Mẫu CR tại Mục 7.1)** nêu rõ: hạng mục WBS/phân hệ bị ảnh hưởng, mô tả hiện trạng vs đề xuất mới, lý do và mức độ ưu tiên. `PM` cấp mã `CR-xxx` và ghi nhận vào **Change Log** ở trạng thái `Mới tạo (Open)`. | **R:** Người đề xuất<br>**A:** PM<br>**I:** Toàn nhóm | Phiếu `CR-xxx`, dòng ghi nhận trong Change Log |
| **2** | **Sàng lọc sơ bộ (Initial Screening)** | `PM` và `BA` rà soát tính rõ ràng, đối chiếu với mục **Out-of-Scope** (Mục 5 tệp 02) và kiểm tra xem CR có trùng lặp với yêu cầu trước đó hay không. Nếu thiếu thông tin thì trả lại yêu cầu bổ sung; nếu hợp lệ thì chuyển sang trạng thái `Đang phân tích (Analyzing)`. | **A:** PM<br>**R:** BA<br>**I:** Người đề xuất | Xác nhận hợp lệ hoặc phản hồi trả lại |
| **3** | **Đánh giá tác động (Impact Analysis)** | Nhóm chuyên môn phân tích định lượng tác động của `CR-xxx` trên 05 khía cạnh (xem Mục 6.3):<br>- **BA:** Đánh giá tác động đến phạm vi nghiệp vụ (`F1`–`F9`), SRS và HDSD.<br>- **DEV1 & DEV2:** Đánh giá độ khả thi kỹ thuật, tác động kiến trúc, CSDL, thiết bị phần cứng và ước lượng số giờ/ngày công phát sinh.<br>- **QA:** Đánh giá tác động đến bộ Test Cases, dữ liệu test, ngưỡng MT1/MT2 và nguy cơ phát sinh lỗi hồi quy.<br>- **PM:** Tổng hợp tác động lên lịch trình Tuần 1–12 và rủi ro dự án, đề xuất mức độ (Mức 1/2/3). | **A:** PM<br>**R:** BA, DEV1, DEV2, QA | Phần *Báo cáo đánh giá tác động* trong phiếu `CR-xxx` |
| **4** | **Thẩm định & Phê duyệt (Review & Decision)** | Căn cứ phân loại Mức 1/2/3 ở Mục 5.3, cấp có thẩm quyền ra một trong 04 quyết định:<br>1. **Chấp thuận (Approved):** Cho phép cập nhật Baseline và thực hiện.<br>2. **Chấp thuận có điều kiện (Approved with Conditions):** Chỉ làm sau khi thỏa điều kiện cắt giảm/đánh đổi phạm vi tương đương.<br>3. **Hoãn lại (Deferred):** Đưa vào danh sách nâng cấp cho phiên bản sau học phần.<br>4. **Từ chối (Rejected):** Không thực hiện và ghi rõ lý do. | **Mức 1:** PM (`A/R`)<br>**Mức 2:** PM (`A`), CCB (`R`), GVHD (`I`)<br>**Mức 3:** PM (`A`), CCB (`R`), GVHD (`C – Phê duyệt`) | Biên bản/quyết định phê duyệt ghi trên phiếu `CR-xxx` |
| **5** | **Cập nhật Baseline & Triển khai (Update & Execute)** | Nếu CR được chấp thuận:<br>- `BA` cập nhật `02_tuyen_bo_pham_vi.md` (tăng phiên bản tài liệu, ví dụ `v1.1` → `v1.2`).<br>- Người phụ trách cập nhật `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md` (nếu thêm/bớt gói công việc), Kế hoạch tiến độ và Sổ đăng ký rủi ro.<br>- `PM` thông báo toàn nhóm đồng bộ bản mới; `DEV`/`BA`/`QA` triển khai phần việc theo phân công RACI cập nhật. | **A:** PM<br>**R:** BA, DEV1/DEV2 *(tùy gói việc)*<br>**C/I:** Toàn nhóm | Tài liệu Baseline phiên bản mới, commit Git gắn mã `CR-xxx` |
| **6** | **Kiểm chứng & Đóng CR (Verify & Close)** | `QA` và `BA` kiểm tra đầu ra thực tế so với nội dung đã duyệt trong `CR-xxx` (chạy kiểm thử chức năng/hồi quy nếu có thay đổi mã nguồn). Khi đạt tiêu chí nghiệm thu, `PM` chuyển trạng thái trong **Change Log** thành `Đã hoàn thành (Closed)` và lưu trữ hồ sơ phục vụ báo cáo tổng kết đồ án. | **A:** PM<br>**R:** QA, BA<br>**I:** DEV1, DEV2, GVHD | Kết quả kiểm chứng & Change Log cập nhật `Closed` |

### 6.3. Bộ tiêu chí đánh giá tác động thay đổi (Impact Assessment Matrix)

Tại Bước 3, mọi CR đều được chấm mức ảnh hưởng theo 05 chiều dưới đây để có cơ sở khách quan cho việc ra quyết định (tránh quyết định cảm tính):

| Chiều đánh giá | Mức Thấp (1 điểm) | Mức Trung bình (2 điểm) | Mức Cao (3 điểm) |
| :--- | :--- | :--- | :--- |
| **1. Phạm vi chức năng** | Chỉnh sửa nhỏ trong 01 phân hệ có sẵn; không đổi luồng nghiệp vụ chính. | Thay đổi luồng nghiệp vụ hoặc giao diện liên quan 2–3 phân hệ. | Thêm/bớt phân hệ cốt lõi hoặc kéo hạng mục từ Out-of-Scope vào In-Scope. |
| **2. Tiến độ (Tuần 1–12)** | Không ảnh hưởng mốc giai đoạn (≤ 1 ngày công). | Cần điều chỉnh lịch nội bộ (2–5 ngày công), vẫn kịp mốc nộp cuối kỳ. | Làm trễ mốc kiểm thử (Tuần 9–10) hoặc vượt hạn nộp học phần (> 5 ngày công). |
| **3. Kỹ thuật & Phần cứng** | Không đổi kiến trúc, CSDL hay thiết bị ngoại vi. | Cần sửa lược đồ CSDL, API hoặc chuyển chế độ kết nối/mô phỏng phần cứng. | Đòi hỏi đổi công nghệ/framework, mua thêm phần cứng mới hoặc vượt năng lực kỹ thuật hiện có. |
| **4. Chất lượng & Kiểm thử** | Chỉ cần kiểm thử cục bộ trên tính năng sửa đổi. | Phải viết bổ sung Test Cases và kiểm thử tích hợp một phần. | Ảnh hưởng trực tiếp ngưỡng MT1 (≥ 90%), MT2 (≥ 95%) hoặc phải chạy lại toàn bộ hồi quy & Pilot Test. |
| **5. Rủi ro & Bảo mật dữ liệu** | Không phát sinh rủi ro mới; không đụng tới dữ liệu sinh trắc học. | Phát sinh rủi ro kỹ thuật/tiến độ mức trung bình nhưng có phương án giảm thiểu rõ. | Nguy cơ lộ lọt dữ liệu sinh trắc học cá nhân, vi phạm quy chuẩn kho GitHub hoặc có nguy cơ làm dự án không thể demo. |

**Quy tắc quy đổi đề xuất:**
- **Tổng 5–7 điểm** *(và không có chiều nào đạt 3 điểm)* → Đề xuất xếp **Mức 1 (Nhỏ)**.
- **Tổng 8–11 điểm** *(tối đa 01 chiều đạt 3 điểm không liên quan hạn nộp cuối kỳ/bảo mật)* → Đề xuất xếp **Mức 2 (Trung bình)**.
- **Tổng 12–15 điểm** *(hoặc bất kỳ chiều nào làm vượt hạn học phần / ảnh hưởng MT1–MT5 / vi phạm bảo mật sinh trắc học)* → Bắt buộc xếp **Mức 3 (Lớn)** và xin ý kiến Giảng viên hướng dẫn.

---

## 7. Biểu mẫu Yêu cầu thay đổi (CR Form) và Nhật ký thay đổi (Change Log)

### 7.1. Biểu mẫu Phiếu Yêu cầu Thay đổi Phạm vi (Change Request Form)

Nhóm sao chép biểu mẫu dưới đây mỗi khi phát sinh yêu cầu thay đổi sau khi chốt Scope Baseline:

```markdown
### PHIẾU YÊU CẦU THAY ĐỔI PHẠM VI (CHANGE REQUEST)

- **Mã CR:** CR-XXX
- **Ngày đề xuất:** DD/MM/YYYY
- **Người đề xuất:** [Họ và tên – Vai trò]
- **Tên thay đổi:** [Tiêu đề ngắn gọn của yêu cầu]
- **Mức độ khẩn cấp:** [ ] Thấp   [ ] Trung bình   [ ] Cao
- **Mã WBS / Phân hệ bị ảnh hưởng:** [Ví dụ: 1.3.4 / F6 – Xác thực bằng vân tay]

#### 1. Mô tả yêu cầu thay đổi
- **Hiện trạng theo Baseline:** [Mô tả những gì đang được quy định trong tệp 02/03]
- **Nội dung đề xuất thay đổi:** [Mô tả cụ thể phần thêm mới / chỉnh sửa / loại bỏ]
- **Lý do và lợi ích thay đổi:** [Vì sao cần thay đổi? Điều gì xảy ra nếu không thay đổi?]

#### 2. Kết quả đánh giá tác động (BA, DEV, QA thực hiện)
| Khía cạnh | Mức độ (1–3) | Phân tích chi tiết |
| :--- | :-: | :--- |
| Phạm vi chức năng | | |
| Tiến độ & Nỗ lực (giờ/ngày công) | | |
| Kỹ thuật, CSDL & Thiết bị | | |
| Kiểm thử & Tiêu chí nghiệm thu | | |
| Rủi ro & Bảo mật sinh trắc học | | |
- **Tổng điểm / Phân loại đề xuất:** [ ] Mức 1 (Nhỏ)  [ ] Mức 2 (Trung bình)  [ ] Mức 3 (Lớn)
- **Phương án thay thế / đánh đổi phạm vi (nếu có):** [...]

#### 3. Quyết định phê duyệt
- **Quyết định:** [ ] Chấp thuận  [ ] Chấp thuận có điều kiện  [ ] Hoãn lại  [ ] Từ chối
- **Cấp phê duyệt:** [PM / CCB nhóm / Giảng viên hướng dẫn]
- **Ngày quyết định:** DD/MM/YYYY
- **Ghi chú / Điều kiện đi kèm:** [...]
- **Tài liệu Baseline cần cập nhật:** [ ] Tệp 02  [ ] Tệp 03 (WBS)  [ ] Tệp 04 (RACI)  [ ] Gantt  [ ] Risk Register
```

### 7.2. Ví dụ minh họa áp dụng Phiếu CR *(Tình huống giả định phục vụ tham khảo)*

> **Ghi chú:** Dưới đây là **01 ví dụ minh họa** cách nhóm vận hành biểu mẫu CR với rủi ro đã nhận diện ở Mục 6 của tệp 01 và giả định `GĐ-02` của tệp 02 *(chưa phải CR thực tế phát sinh)*.

- **Mã CR:** `CR-000 (Minh họa)`
- **Người đề xuất:** Nguyễn Đăng Quyền (DEV1)
- **Tên thay đổi:** Kích hoạt chế độ mô phỏng đầu đọc vân tay (Fingerprint Simulator) trong Giai đoạn 3 và chốt phương thức so khớp sang 1–1 theo MSV
- **Mã WBS / Phân hệ bị ảnh hưởng:** `1.2.3`, `1.3.4`, `1.4.3` / Phân hệ `F6 – Xác thực bằng vân tay`
- **Lý do:** Thiết bị đọc vân tay vật lý đặt mua bị giao trễ 02 tuần so với kế hoạch Tuần 5; cần kích hoạt chế độ mô phỏng dự phòng đã tách lớp phần cứng để `DEV2` và `QA` không bị tắc nghẽn tiến độ tích hợp và viết Test Cases.
- **Đánh giá tác động:**
  - *Phạm vi (1 điểm):* Không làm thay đổi chức năng cốt lõi của `F6`, giữ nguyên khả năng gắn thiết bị thật ngay khi có hàng.
  - *Tiến độ (2 điểm):* Tốn thêm ~2 ngày công của `DEV1` để viết lớp Adapter/Simulator, nhưng giúp bảo vệ mốc Tuần 8 của toàn nhóm.
  - *Kỹ thuật (2 điểm):* Cần định nghĩa interface chuẩn `FingerprintProvider` cho cả thiết bị thật và Simulator.
  - *Kiểm thử (2 điểm):* `QA` tách riêng kịch bản kiểm thử logic (trên Simulator) và kịch bản đo tỷ lệ MT2 ≥ 95% (khi có thiết bị thật).
  - *Rủi ro & Bảo mật (1 điểm):* Dữ liệu mô phỏng là dữ liệu giả lập nên an toàn cho kho GitHub.
  - → **Tổng 8 điểm – Xếp Mức 2 (Trung bình)** → Thuộc thẩm quyền **CCB nhóm biểu quyết**, thông báo cho GVHD.
- **Quyết định mẫu:** *Chấp thuận có điều kiện* — Yêu cầu `DEV1` vẫn phải hoàn tất tích hợp thiết bị vật lý thật trước Tuần 9 để đảm bảo nghiệm thu MT2; nếu đến Tuần 9 vẫn chưa có thiết bị thật thì bắt buộc lập `CR` **Mức 3** báo cáo Giảng viên hướng dẫn.

### 7.3. Sổ Nhật ký Thay đổi Phạm vi (Scope Change Log)

Mọi yêu cầu thay đổi chính thức của dự án sau khi chốt Scope Baseline sẽ được `PM` ghi nhận tập trung tại bảng dưới đây:

| Mã CR | Ngày đề xuất | Người đề xuất | Tóm tắt nội dung thay đổi | Mã WBS ảnh hưởng | Phân loại | Trạng thái | Cấp phê duyệt | Ngày đóng | Phiên bản Baseline |
| :-: | :-: | :--- | :--- | :-: | :-: | :-: | :--- | :-: | :-: |
| *(Chưa phát sinh)* | — | — | *Baseline đang ở giai đoạn khởi tạo (Task 01); chưa có yêu cầu thay đổi chính thức sau chốt phạm vi.* | — | — | — | — | — | `v1.0` |

---

## 8. Xác nhận rà soát và phê duyệt tài liệu

### 8.1. Nhật ký phiên bản tài liệu

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi | Trạng thái |
| :-: | :-: | :--- | :--- | :--- |
| `v1.0` | 07/12/2026 | Nguyễn Duy Kiên (DEV2 – MSV `2451160799`) | Khởi tạo tài liệu Ma trận trách nhiệm RACI (28 gói công việc WBS theo 5 giai đoạn) và Quy trình kiểm soát thay đổi phạm vi (Change Request 06 bước, phân tầng CCB, biểu mẫu CR và Change Log). | **Dự thảo (Draft)** |
| `v1.1` | 07/12/2026 | Nguyễn Duy Kiên (DEV2 – MSV `2451160799`) | Đối chiếu và đồng bộ với `02_tuyen_bo_pham_vi.md` (`v1.1`): thống nhất ký hiệu phân hệ `F1`–`F9`, danh mục giả định `GĐ-01`–`GĐ-07`, tham chiếu quy trình CR 04 bước tại Mục 10.2 và tình huống minh họa chế độ mô phỏng `F6`. | **Dự thảo (Draft)** – *Chờ đồng bộ mã WBS với tệp 03 và cả nhóm xác nhận* |

### 8.2. Bảng xác nhận rà soát nội bộ nhóm `nhom4-66httt1`

| STT | Họ và tên | MSV | Vai trò | Trạng thái rà soát | Ngày xác nhận | Ghi chú |
| :-: | :--- | :-: | :-: | :-: | :-: | :--- |
| 1 | Nguyễn Huy Hoàng | `2451160780` | PM | *[Chờ xác nhận]* | — | Rà soát phân bổ RACI & quy trình phê duyệt CCB |
| 2 | Nguyễn Thị Ngọc Khánh | `2451160797` | BA | *[Chờ xác nhận]* | — | Đối chiếu tính nhất quán với `02_tuyen_bo_pham_vi.md` |
| 3 | Nguyễn Đăng Quyền | `2451160818` | DEV1 | *[Chờ xác nhận]* | — | Đối chiếu khớp mã WBS với `03_wbs_phan_ra_cong_viec.md` |
| 4 | Nguyễn Duy Kiên | `2451160799` | DEV2 | **Đã hoàn thiện bản thảo** | 07/12/2026 | Người soạn thảo chính tệp 04 |
| 5 | Nguyễn Thùy Dương | `2451160764` | QA | *[Chờ xác nhận]* | — | Rà soát các gói kiểm thử & bước kiểm chứng đóng CR |
