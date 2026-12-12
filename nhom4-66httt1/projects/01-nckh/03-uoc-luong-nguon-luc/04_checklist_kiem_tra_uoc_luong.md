# 04. CHECKLIST TỰ KIỂM TRA ƯỚC LƯỢNG NGUỒN LỰC (15 TIÊU CHÍ C01–C15)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Task 03 – Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH
- **Người phụ trách tệp:** Nguyễn Duy Kiên (Thành viên, DEV2) – MSV `2451160799`
- **Tài liệu được kiểm tra (Audit Scope):**
  - `nhom4-66httt1/danhsachnhom.md`
  - `01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md` – `05_kiem_soat_thay_doi_pham_vi.md` (Scope Baseline Task 01)
  - `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` *(Đã có – `v1.1`)*
  - `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` *(Đã có – `v1.1`)*
  - `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md` *(Chưa push – Đợt 3, PM Hoàng)*
  - `03-uoc-luong-nguon-luc/05_du_toan_chi_phi_va_ha_tang.md` *(Đã có – `v1.0`)*
- **Phiên bản tài liệu:** `v1.0 – Tự kiểm tra Đợt 4 (Sơ bộ trước khi có tệp 03)`
- **Ngày kiểm tra:** 12/12/2026

> **Nguyên tắc tự kiểm tra trung thực (No Rubber-Stamping):** Tuân thủ yêu cầu của Nhiệm vụ 03 (*"không đánh dấu hình thức"*), bảng Checklist dưới đây chỉ đánh dấu `[x]` đối với các tiêu chí đã có **bằng chứng xác thực** trên các tệp đã đẩy lên nhánh `nhom4-66httt1` tại thời điểm `12/12/2026`. Các tiêu chí phụ thuộc tệp `03_danh_gia_va_can_bang_nguon_luc.md`, đồng bộ GitHub Projects hoặc commit còn thiếu của thành viên được giữ nguyên `[ ]` kèm danh sách đầu việc cần khắc phục rõ ràng.

---

## MỤC LỤC

1. [Tổng quan kết quả tự kiểm tra (Self-Audit Summary)](#1-tổng-quan-kết-quả-tự-kiểm-tra-self-audit-summary)
2. [Checklist 15 tiêu chí kiểm tra ước lượng nguồn lực (C01–C15)](#2-checklist-15-tiêu-chí-kiểm-tra-ước-lượng-nguồn-lực-c01c15)
   - [Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng](#nhóm-a--kiểm-tra-phạm-vi-và-độ-bao-phủ-ước-lượng)
   - [Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu](#nhóm-b--kiểm-tra-phương-pháp-và-độ-tin-cậy-số-liệu)
   - [Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực](#nhóm-c--kiểm-tra-đánh-giá-năng-lực-thực-tế-và-cân-bằng-nguồn-lực)
   - [Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git](#nhóm-d--kiểm-tra-tính-đồng-bộ-với-github-projects-và-kỷ-luật-git)
3. [Bảng tổng hợp minh chứng & kiểm tra chéo số liệu](#3-bảng-tổng-hợp-minh-chứng--kiểm-tra-chéo-số-liệu)
4. [Bằng chứng kỷ luật Git và tỷ lệ tham gia cá nhân (`C14`, `C15`)](#4-bằng-chứng-kỷ-luật-git-và-tỷ-lệ-tham-gia-cá-nhân-c14-c15)
5. [Kế hoạch khắc phục để đạt 15/15 tiêu chí trước khi nộp bài](#5-kế-hoạch-khắc-phục-để-đạt-1515-tiêu-chí-trước-khi-nộp-bài)
6. [Xác nhận rà soát và nhật ký phiên bản](#6-xác-nhận-rà-soát-và-nhật-ký-phiên-bản)

---

## 1. Tổng quan kết quả tự kiểm tra (Self-Audit Summary)

| Nhóm tiêu chí | Mã tiêu chí | Đã đạt (`[x]`) | Chưa hoàn tất / Đạt một phần (`[ ]`) | Trạng thái nhóm |
| :--- | :---: | :---: | :---: | :--- |
| **Nhóm A – Phạm vi & Độ bao phủ** | `C01`–`C04` | **4 / 4** | 0 | **Đạt** *(lưu ý đồng bộ thêm số liệu sang tệp `05` & `#Issue`)* |
| **Nhóm B – Phương pháp & Độ tin cậy** | `C05`–`C08` | **4 / 4** | 0 | **Đạt 100%** |
| **Nhóm C – Năng lực & Cân bằng tải** | `C09`–`C12` | **1 / 4** | **3** (`C10`, `C11`, `C12`) | **Chờ tệp `03` (Hoàng) & bổ sung cấu hình laptop ở tệp `01`** |
| **Nhóm D – Đồng bộ GitHub & Kỷ luật Git** | `C13`–`C15` | **1 / 3** | **2** (`C13`, `C14`) | **Chờ đồng bộ GitHub Projects & commit `[task03]` của PM Hoàng** |
| **TỔNG CỘNG** | **`C01`–`C15`** | **10 / 15** | **5 / 15** | **Sẵn sàng đóng nốt 5 mục ngay sau Đợt 3** |

---

## 2. Checklist 15 tiêu chí kiểm tra ước lượng nguồn lực (C01–C15)

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng

- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - **Minh chứng / Vị trí đối chiếu:** `02_bang_uoc_luong_pert_wbs.md` (Mục `1.2`, `2.2`, `2.3`, `2.5`, `2.6`) bao phủ đủ **28/28 gói WBS Cấp 3 (`1.1.1`–`1.5.4`)** khớp 1–1 với `03_wbs_phan_ra_cong_viec.md` và **28 Issue (`ISSUE-WP-1.1.1`–`ISSUE-WP-1.5.4`)**, tổng `E = 112.33 h`.
  - **Ghi chú theo dõi:** Cột `GitHub #` đang để `#TBD`; sẽ cập nhật số `#Issue` thật khi hoàn tất đồng bộ GitHub Projects tại `C13`.

- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - **Minh chứng / Vị trí đối chiếu:** `02_bang_uoc_luong_pert_wbs.md` (Mục `4.1`–`4.4`) liệt kê và lượng hóa đủ **08 nhóm việc ẩn (`HW-1`–`HW-8`)** với tổng **`23.5 h`** (`20.9%` Baseline): họp & điều phối (`HW-1: 8.0 h`), làm sạch dữ liệu (`HW-2: 2.5 h`), tích hợp & glue code (`HW-3: 3.0 h`), kiểm thử & test data (`HW-4: 3.0 h`), sửa lỗi & rework (`HW-5: 2.5 h`), viết báo cáo & minh chứng (`HW-6: 2.0 h`), slide & tổng duyệt (`HW-7: 1.5 h`), quản trị Git/PR (`HW-8: 1.0 h`). Đã có cơ chế chống cộng trùng (nhúng vào `M`, không cộng chồng lên `112.33 h`) tại Mục `4.4`.

- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - **Minh chứng / Vị trí đối chiếu:** Đối chiếu Mục `5` của `02_tuyen_bo_pham_vi.md` với `02_bang_uoc_luong_pert_wbs.md` (Mục `1.2`, `2.3`, `2.5`) và `05_du_toan_chi_phi_va_ha_tang.md` (Mục `2.4`): **0/28 gói PERT** và **0 khoản dự toán** có Mobile App iOS/Android, cổng sinh viên, CCTV toàn phòng, 3D Liveness, tích hợp LMS/ERP/SSO/cửa từ, SMS/Zalo OA hay thuê Cloud Server dài hạn.

- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - **Minh chứng / Vị trí đối chiếu:**
    - `01_co_cau_va_nang_luc_nguon_luc.md` (Mục `2.1`–`2.2`): Đủ 04 nhóm `RBS-1` (Nhân lực – `person-hours`), `RBS-2` (Hạ tầng & thiết bị – `GB RAM / Giờ GPU / Số thiết bị`), `RBS-3` (Phần mềm, công cụ & dữ liệu – `Tài khoản / GB / Bộ mẫu`), `RBS-4` (Ngân sách & dự phòng – `VNĐ`).
    - `02_bang_uoc_luong_pert_wbs.md` (Mục `1.3`, `2.3`, `2.6`, `6.1`–`6.3`): Dùng thống nhất `person-hours` cho nhân lực và tổng hợp riêng tài nguyên phi nhân sự + quy đổi dự toán (`C = 6.577.250 VNĐ`, `BAC` KB1/KB2).
    - `05_du_toan_chi_phi_va_ha_tang.md` (Mục `2`, `3`, `4`): Tách bạch chi phí thực chi tiền mặt (`Out-of-Pocket`) và chi phí nhân công quy đổi giả định (`Imputed Labor Cost`).
  - **Ghi chú theo dõi:** Cần cập nhật các con số `C = 6.577.250 VNĐ` và `BAC` từ Mục `6.2`–`6.3` tệp `02` sang Mục `3.2` & `4.3` tệp `05` để xóa thẻ `[Chờ tệp 02 PERT]`.

---

### Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu

- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - **Minh chứng / Vị trí đối chiếu:** `02_bang_uoc_luong_pert_wbs.md` (Mục `1.4`, `2.3`, `2.5`, `3.1`, `8.2`). Đã kiểm chứng tự động toàn bộ **28/28 dòng**: `100%` thỏa `0 < O ≤ M ≤ P`; tổng cộng dồn 05 Milestone (`21.17 + 21.00 + 36.00 + 20.08 + 14.08`) = **`112.33 h`**, `Σσ² = 7.4444`, `σ = 2.73 h`, `P90 = 115.83 h` — sai số công thức bằng `0`.

- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - **Minh chứng / Vị trí đối chiếu:** `02_bang_uoc_luong_pert_wbs.md` (Mục `2.3` cột `P−O (h)` & `Cảnh báo rủi ro`; Mục `5.3`): Đã gắn cờ trực tiếp cho cả 28 gói, đánh dấu rõ **06 gói mức `🔴 Cao`** (`σ ≥ 0.67 h` / `P−O ≥ 4.0 h`: `1.3.3`, `1.3.4`, `1.3.5`, `1.3.6`, `1.3.7`, `1.5.2`), **08 gói mức `🟡 Trung bình`** và phân tích nguyên nhân rủi ro chính (Skill gap `K4`, phụ thuộc phần cứng `GĐ-02`, chất lượng dữ liệu `GĐ-04`).

- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
  - **Minh chứng / Vị trí đối chiếu:** `02_bang_uoc_luong_pert_wbs.md` (Mục `2.4`): Có đủ **28/28 dòng Basis of Estimates** ghi rõ phương pháp ước lượng (tham số / tương tự / chuyên gia / ba điểm), khối lượng định lượng (số phân hệ, số màn hình ~12, số test cases ~40, số tình nguyện viên 20–30, số vòng review), nhóm việc ẩn nhúng kèm và mức độ tin cậy.

- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - **Minh chứng / Vị trí đối chiếu:**
    - `01_co_cau_va_nang_luc_nguon_luc.md` (Mục `4.1`–`4.3`): Áp dụng thống nhất **`Focus Factor = 0.75`** cho 05 thành viên (tổng quỹ khả dụng `130.95 h`).
    - `02_bang_uoc_luong_pert_wbs.md` (Mục `1.6`, `3.2`, `3.4`, `6.3`) & `05_du_toan_chi_phi_va_ha_tang.md` (Mục `4.2`–`4.3`): Tách riêng dòng **`Contingency Reserve = 15%`** = **`16.85 h`** (tương ứng `986.588 VNĐ` nhân công quy đổi và `15% × A` chi phí trực tiếp), nâng tổng nỗ lực có dự phòng lên `129.18 h` (`98.7%` quỹ giờ).

---

### Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực

- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - **Minh chứng / Vị trí đối chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md` (Mục `4.2`–`4.3`): Cả 05 thành viên đã khai báo tách riêng giờ rảnh tuần bình thường (`3.0–3.5 h/tuần`) và giờ rảnh tuần thi/bận (`1.0–1.8 h/tuần`) sau khi trừ lịch học/bận cá nhân, phân bổ 02 tuần thi (Tuần 6 GĐ3 và Tuần 12 GĐ5) ra quỹ khả dụng từng giai đoạn (`PM: 25.05 h`, `BA: 27.75 h`, `DEV1: 26.70 h`, `DEV2: 26.70 h`, `QA: 24.75 h`, tổng `130.95 h`).
  - **Ghi chú theo dõi:** Khi có lịch thi chính thức của trường, nhóm xác nhận lại số thứ tự 02 tuần thi đang tạm giả định (Tuần 6 & Tuần 12).

- [ ] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - **Trạng thái hiện tại:** **Chưa đạt – Chờ tệp `03_danh_gia_va_can_bang_nguon_luc.md` (Đợt 3 – PM Hoàng).**
  - **Minh chứng đối chiếu trước cân bằng:** Theo `02_bang_uoc_luong_pert_wbs.md` (Mục `5.2`):
    - Toàn dự án trước cân bằng: **`DEV2` quá tải `108.9%`** (`29.07 h / 26.70 h`, vượt `2.37 h`), `DEV1` sát trần `98.8%`, trong khi `PM` `62.8%` và `QA` `71.8%` → chênh lệch Max–Min là **`46.1%`** (`> 20%`).
    - Theo từng giai đoạn: quá tải cục bộ nặng ở GĐ `1.3` (`DEV2: 208.5%`, `DEV1: 180.1%`), GĐ `1.4` (`QA: 311.5%`), GĐ `1.1` (`PM: 208.4%`), GĐ `1.2` (`BA: 200.2%`, `DEV2: 127.4%`), GĐ `1.5` (`BA: 178.3%`, `PM: 111.6%`).
  - **Điều kiện đóng `[x]`:** PM hoàn thiện tệp `03` kèm bảng so sánh Trước – Sau cân bằng (`Resource Leveling` / `Resource Smoothing` / san tải RACI) bảo đảm 5/5 thành viên `≤ 100%` và chênh lệch `≤ 20%`.

- [ ] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - **Trạng thái hiện tại:** **Đạt một phần (70%) – Chờ xác nhận `DEV1` ở tệp `01` và phương án khắc phục chi tiết ở tệp `03`.**
  - **Phần đã có minh chứng:** `01_co_cau_va_nang_luc_nguon_luc.md` (Mục `3.2`–`3.3`) đã hoàn thành bảng `Skill Matrix` 10 kỹ năng (`K1`–`K10`) × 05 thành viên (thang 1–5), chỉ rõ **Skill Gap nghiêm trọng ở `K4` (SDK vân tay – TB `2.30/5`, `DEV1`/`DEV2` đều `2.0/5`)** và đánh giá rủi ro `SPOF` ở `K3`, `K6`.
  - **Phần còn thiếu để đóng `[x]`:** (1) Nguyễn Đăng Quyền (`DEV1`) xác nhận lại cột điểm trong `01_co_cau...` Mục `3.2` (đang gắn cờ `[chờ xác nhận]`); (2) chốt kế hoạch `Pair Work` / `Backup` / quỹ giờ tự học SDK cụ thể cho từng gói bị ảnh hưởng trong `03_danh_gia_va_can_bang_nguon_luc.md`.

- [ ] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - **Trạng thái hiện tại:** **Đạt một phần (75%) – Chờ bổ sung cấu hình laptop thật ở tệp `01` và tổng hợp đánh giá khả thi ở tệp `03`.**
  - **Phần đã có minh chứng:** `05_du_toan_chi_phi_va_ha_tang.md` (Mục `2.1`–`2.4`, `4.1`–`4.3`) và `02_bang_uoc_luong_pert_wbs.md` (Mục `6.1`, `6.3`) đã lập yêu cầu phần cứng tối thiểu/khuyến nghị, kiểm soát nguồn dữ liệu tự thu thập có đồng thuận (`< 1 GB`, lưu nội bộ), dự trù phương án dự phòng `0 VNĐ` (100% mã nguồn mở, Colab/Kaggle Free Tier, Fingerprint Simulator theo `GĐ-02`, KB1 mượn thiết bị `92k–287.5k VNĐ`).
  - **Phần còn thiếu để đóng `[x]`:** (1) 05 thành viên điền thông số laptop thật (CPU/RAM/GPU/HĐH) vào `01_co_cau...` Mục `5.1` (hiện đang `[Chờ bổ sung]`); (2) tổng hợp kết luận đánh giá khả thi hạ tầng – dữ liệu – ngân sách trong tệp `03`.

---

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git

- [ ] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - **Trạng thái hiện tại:** **Chưa đạt – Phụ thuộc kết quả cân bằng tải ở tệp `03` (Đợt 3).**
  - **Minh chứng hiện trạng:** Cột `GitHub #` tại `02_bang_uoc_luong_pert_wbs.md` (Mục `2.2`) đang để `#TBD`; GitHub Projects (`https://github.com/users/nhh110906/projects/18`) chưa được đồng bộ ngược giá trị `Estimate` (theo `E` PERT) và `Start Date`/`Target Date` sau cân bằng tải.
  - **Điều kiện đóng `[x]`:** PM (Hoàng) cập nhật `Estimate`, `Start Date`, `Target Date` trên 28 Issues của GitHub Projects sau khi xong tệp `03`, đồng bộ số `#Issue` thật vào tệp `02` và gắn ảnh/link đối chiếu vào mục này.

- [ ] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - **Trạng thái hiện tại:** **4 / 5 thành viên đã đạt (`80%`) – Còn chờ commit `[task03]` của PM Nguyễn Huy Hoàng (Đợt 3).**
  - **Minh chứng đối chiếu:** Xem chi tiết lịch sử commit tại **Mục 4.1** bên dưới (Khánh `9a4c509`/`941002c`, Dương `5a9950e`, Quyền `f618d6c`, Kiên `1f19b7a` + commit tệp `04` này).

- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - **Minh chứng / Vị trí đối chiếu:** Kiểm tra trực tiếp bằng Git ngày `12/12/2026` (chi tiết Mục `4.2`):
    - Nhánh làm việc hiện tại: `nhom4-66httt1` (đúng quy chuẩn viết thường, nhánh `main` sạch).
    - `git diff --name-only main...HEAD`: **100% tệp thay đổi** nằm trong thư mục `nhom4-66httt1/`, **0 tệp gốc** bị chỉnh sửa.
    - Quét đệ quy thư mục `nhom4-66httt1/`: **0 tệp rác** (`~$*`, `*.zip`, `node_modules/`, `.env`, `venv/`).

---

## 3. Bảng tổng hợp minh chứng & kiểm tra chéo số liệu

Bảng dưới đây đối chiếu tính nhất quán số liệu xuyên suốt giữa các tệp của Task 01 và Task 03 đã phát hành:

| Hạng mục đối chiếu | Tệp `01` *(RBS & Capacity)* | Tệp `02` *(PERT 28 gói)* | Tệp `05` *(Chi phí & Hạ tầng)* | Kết quả đối chiếu |
| :--- | :---: | :---: | :---: | :---: |
| Số gói WBS Cấp 3 / Giai đoạn | 28 gói / 5 GĐ | 28 gói / 5 GĐ | 28 gói / 5 GĐ | **Khớp 100%** |
| Đơn vị đo nhân lực | `person-hours` | `person-hours` | `person-hours` | **Khớp 100%** |
| Hệ số hiệu suất (`Focus Factor`) | `0.75` | `0.75` | Kế thừa `01` | **Khớp 100%** |
| Tổng quỹ giờ khả dụng (`Available Hours`) | `130.95 h` | `130.95 h` | Kế thừa `01` | **Khớp 100%** |
| Tổng nỗ lực Baseline (`P50` / `ΣE`) | — | `112.33 h` (`85.8%`) | `[Chờ điền từ tệp 02]` | **Cần đồng bộ sang tệp `05`** |
| Tỷ lệ dự phòng rủi ro (`Contingency Reserve`) | `10%–20%` (`RBS-4.3`) | `15%` (`16.85 h`) | `15%` (`15% × A`, `15% × C`) | **Khớp 100%** |
| Tổng nỗ lực có dự phòng (`Baseline + 15%`) | Trần `130.95 h` | `129.18 h` (`98.7%`) | `1.15 × C` | **Khớp (sát trần, dư `1.77 h`)** |
| Đơn giá giờ công quy đổi (`PM/BA/DEV1/DEV2/QA`) | Tham chiếu `05` | `60k/55k/65k/60k/50k` | `60k/55k/65k/60k/50k` | **Khớp 100%** (`C = 6.577.250 đ`) |
| Loại trừ Out-of-Scope (Mục 5 tệp `02` Task 01) | Có | Có (0 gói ngoài) | Có (Mục `2.4`) | **Khớp 100%** |

---

## 4. Bằng chứng kỷ luật Git và tỷ lệ tham gia cá nhân (`C14`, `C15`)

### 4.1. Thống kê commit mang mã `[task03]` theo thành viên (`git log --grep="task03"`)

| STT | Thành viên (`danhsachnhom.md`) | Vai trò | MSV | Commit `[task03]` đã ghi nhận | Tệp phụ trách | Trạng thái `C14` |
| :-: | :--- | :---: | :-: | :--- | :--- | :-: |
| 1 | Nguyễn Huy Hoàng | **PM** | `2451160780` | *Chưa có commit `[task03]`* | `03_danh_gia_va_can_bang_nguon_luc.md` *(Đợt 3)* | ⏳ Chờ Đợt 3 |
| 2 | Nguyễn Thị Ngọc Khánh | **BA** | `2451160797` | `9a4c509`, `941002c` *(09/12/2026)* | `01_co_cau_va_nang_luc_nguon_luc.md` | ✅ Đạt |
| 3 | Nguyễn Đăng Quyền | **DEV1** | `2451160818` | `f618d6c` *(11/12/2026)* | `02_bang_uoc_luong_pert_wbs.md` *(Đợt 1)* | ✅ Đạt |
| 4 | Nguyễn Duy Kiên | **DEV2** | `2451160799` | `1f19b7a` *(12/12/2026)* + commit tệp `04` | `02_bang_uoc_luong_pert_wbs.md` *(Đợt 2)* & `04_checklist...` | ✅ Đạt |
| 5 | Nguyễn Thùy Dương | **QA** | `2451160764` | `5a9950e` *(09/12/2026)* | `05_du_toan_chi_phi_va_ha_tang.md` | ✅ Đạt |

### 4.2. Kiểm tra tính toàn vẹn kho GitHub (`C15`)

- **Nhánh hiện tại:** `nhom4-66httt1` *(chữ thường, đúng định dạng `<ten-nhom>-<ten-lop>`, không commit vào `main`)*.
- **Phạm vi tệp thay đổi (`git diff --name-only main...HEAD`):** 100% nằm trong `nhom4-66httt1/` (`danhsachnhom.md`, `01-pham-vi-du-an/01..05`, `03-uoc-luong-nguon-luc/01, 02, 05` và tệp `04` này).
- **Tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`):** Nguyên vẹn, `0` thay đổi.
- **Tệp rác bị cấm (`~$*`, `*.zip`, `node_modules/`, `.env`, `venv/`):** `0` tệp phát hiện.

---

## 5. Kế hoạch khắc phục để đạt 15/15 tiêu chí trước khi nộp bài

Để nâng kết quả từ **`10/15`** lên **`15/15`** và đạt trọn vẹn thang điểm `10.0` của Nhiệm vụ 03, nhóm thực hiện 05 hành động sau theo thứ tự ưu tiên:

| Ưu tiên | Tiêu chí liên quan | Công việc cần hoàn thiện | Người phụ trách | Trạng thái |
| :-: | :-: | :--- | :---: | :-: |
| **P1** | `C10`, `C11`, `C12`, `C14` | Hoàn thiện và push tệp `03_danh_gia_va_can_bang_nguon_luc.md` (cân bằng tải đưa `DEV2` từ `108.9%` về `≤ 100%`, giảm chênh lệch Max–Min từ `46.1%` về `≤ 20%`, lập phương án xử lý Skill Gap `K4` / SPOF và đánh giá khả thi hạ tầng/dữ liệu) bằng commit `[task03]`. | **PM** *(Hoàng)* | `[ ]` |
| **P2** | `C13`, `C01` | Cập nhật `Estimate` (`E` PERT) và `Start Date`/`Target Date` sau cân bằng lên 28 Issues trên GitHub Projects (`66httt1-nhom4`); điền số `#Issue` thật thay cho `#TBD` tại Mục `2.2` tệp `02`. | **PM** *(Hoàng)* | `[ ]` |
| **P3** | `C11`, `C12`, `C09` | Cả 05 thành viên bổ sung cấu hình laptop thật (CPU/RAM/GPU) và xác nhận tuần thi vào Mục `4.2` & `5.1` tệp `01`; `DEV1` (Quyền) xác nhận lại cột điểm Skill Matrix ở Mục `3.2` tệp `01`. | **Cả nhóm** *(BA Khánh tổng hợp)* | `[ ]` |
| **P4** | `C04` | Điền bảng giờ công PERT theo 5 giai đoạn × 5 vai trò (`C = 6.577.250 VNĐ`, dự phòng `986.588 VNĐ`, `BAC` KB1/KB2) từ Mục `6.2`–`6.3` tệp `02` sang Mục `3.2` & `4.3` tệp `05` để xóa thẻ `[Chờ tệp 02 PERT]`. | **QA** *(Dương)* | `[ ]` |
| **P5** | `C10`–`C14` | Sau khi P1–P4 hoàn tất, rà soát lại tệp `04_checklist_kiem_tra_uoc_luong.md` lên bản **`v1.1`**, cập nhật đủ `[x]` cho `15/15` tiêu chí kèm mã commit `[task03]` của PM và ảnh/link minh chứng GitHub Projects. | **DEV2** *(Kiên)* | `[ ]` |

---

## 6. Xác nhận rà soát và nhật ký phiên bản

### 6.1. Nhật ký phiên bản tài liệu

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi | Trạng thái |
| :-: | :-: | :--- | :--- | :--- |
| `v1.0` | 12/12/2026 | Nguyễn Duy Kiên (DEV2 – MSV `2451160799`) | Khởi tạo bản tự kiểm tra 15 tiêu chí Checklist (`C01`–`C15`) dựa trên hiện trạng thực tế các tệp `01`, `02`, `05` và lịch sử Git (`10/15` đạt, `5/15` ghi rõ tồn đọng chờ Đợt 3 & đồng bộ GitHub Projects). | **Sơ bộ Đợt 4** – *Chờ cập nhật `v1.1` sau khi PM push tệp `03`* |

### 6.2. Xác nhận rà soát nội bộ nhóm

| STT | Họ và tên | Vai trò | MSV | Trạng thái rà soát | Ngày xác nhận | Ghi chú |
| :-: | :--- | :---: | :-: | :-: | :-: | :--- |
| 1 | Nguyễn Huy Hoàng | PM | `2451160780` | *[Chờ hoàn thiện P1, P2]* | — | Hoàn thiện tệp `03` & đồng bộ GitHub Projects |
| 2 | Nguyễn Thị Ngọc Khánh | BA | `2451160797` | *[Chờ hoàn thiện P3]* | — | Cập nhật cấu hình laptop & xác nhận `DEV1` tại tệp `01` |
| 3 | Nguyễn Đăng Quyền | DEV1 | `2451160818` | *[Chờ xác nhận P3]* | — | Xác nhận cột Skill Matrix & cấu hình máy tại tệp `01` |
| 4 | Nguyễn Duy Kiên | DEV2 | `2451160799` | **Đã lập bản tự kiểm tra `v1.0`** | 12/12/2026 | Người phụ trách chính tệp `04` (sẽ chốt `v1.1` sau Đợt 3) |
| 5 | Nguyễn Thùy Dương | QA | `2451160764` | *[Chờ hoàn thiện P4]* | — | Đồng bộ số liệu nhân công `6.577.250 đ` từ tệp `02` sang tệp `05` |
