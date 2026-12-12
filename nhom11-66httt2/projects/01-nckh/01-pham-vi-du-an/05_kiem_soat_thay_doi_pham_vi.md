# 05. Quy Trình Kiểm Soát Thay Đổi Phạm Vi (Change Request Control)

- **Học phần:** CSE392 - Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom11-66httt2` (Nhóm 11)
- **Đề tài NCKH:** **Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên**
- **Thành viên phụ trách chính tệp tài liệu:** Tăng Thùy Trâm (`2451160838` - Frontend & UI/UX Developer)
- **Tài liệu liên quan:**
  - [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md)
  - [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md)
  - [04_raci_va_kiem_soat_pham_vi.md](./04_raci_va_kiem_soat_pham_vi.md)

---

## 1. Mục Đích Và Nguyên Tắc Vận Hành

Tài liệu này quy định chi tiết quy trình đề xuất, đánh giá tác động, phê duyệt và lưu vết mọi yêu cầu thay đổi phạm vi (**Change Request - CR**) phát sinh trong suốt 10 tuần triển khai dự án. Mục tiêu cốt lõi là bảo vệ mốc đóng băng tính năng MVP (*Feature Freeze* cuối Tuần 8), kiểm soát chi phí gọi LLM API và giữ đồng bộ tài liệu – mã nguồn của cả 5 thành viên trên nhánh `nhom11-66httt2`.

### Nguyên tắc bắt buộc
1. Mọi thay đổi tác động tới **Scope Baseline** (Tuyên bố phạm vi, MoSCoW, WBS, RACI hoặc tiêu chí nghiệm thu) đều phải lập phiếu **CR** trước khi chỉnh sửa mã nguồn/CSDL.
2. Không chấp nhận thay đổi thuộc danh mục **Out-of-Scope / Won't have** (`HM-18`..`HM-22`) nếu không có chỉ đạo trực tiếp từ Giảng viên hướng dẫn.
3. Thay đổi lớn sau mốc *Feature Freeze* (Tuần 8) mặc định bị từ chối hoặc hoãn sang phiên bản kế tiếp, trừ lỗi nghiêm trọng (*Critical/High*) hoặc yêu cầu bắt buộc phục vụ bảo vệ đồ án.

---

## 2. Phân Loại Mức Độ Yêu Cầu Thay Đổi (CR Levels)

| Cấp độ CR | Phạm vi ảnh hưởng | Ví dụ thực tế trong dự án | Thẩm quyền phê duyệt (CCB) |
| :---: | :--- | :--- | :--- |
| **Loại 1 (Nhỏ)** | Thay đổi chi tiết UI/UX, tối ưu câu chữ prompt hoặc cấu trúc nội bộ không đổi đầu ra/tiến độ Sprint. | Đổi bố cục card gợi ý ngành trên màn hình Chat; tinh chỉnh câu văn *AI Disclaimer* dễ đọc hơn. | **PM** (Phạm Quốc Cường) + **Thành viên phụ trách mảng liên quan** |
| **Loại 2 (Trung bình)** | Thêm/bớt hạng mục giữa *Should have* và *Could have*, đổi thư viện biểu đồ/Vector Store, hoặc điều chỉnh schema CSDL/API. | Nâng hạng mục `HM-12` (Xuất PDF) vào Sprint 2 nếu xong sớm; hoặc hoãn `HM-08` (So sánh ngành) sang sau khi xong MVP. | **Hội đồng thay đổi nhóm (CCB Nhóm 11 - 5 thành viên)** họp và PM ký duyệt |
| **Loại 3 (Lớn)** | Thay đổi mục tiêu đề tài, phạm vi *Must have*, đối tượng sử dụng chính hoặc dời mốc nghiệm thu cuối kỳ. | Đổi đề tài NCKH; thu hẹp nhóm đối tượng khỏi THPT/Sinh viên; thay đổi tiêu chí nghiệm thu cuối kỳ. | **Giảng viên hướng dẫn** (Đỗ Oánh Cường) phê duyệt trên cơ sở đề xuất của nhóm |

---

## 3. Quy Trình 6 Bước Xử Lý Thay Đổi Phạm Vi

```mermaid
flowchart TD
    S1["1. De xuat Change Request (Tao phieu CR)"]
    S2["2. Sang loc so bo va doi chieu Scope Baseline"]
    D1{"Thuoc Out-of-Scope\nhoac trung lap?"}
    R1["Tu choi nhanh va ghi ly do"]
    S3["3. Danh gia tac dong (Scope - Time - API Cost - Quality - RACI)"]
    S4{"4. Phe duyet theo cap\n(PM / CCB Nhom / GVHD)"}
    R2["Tu choi hoac Hoan (Deferred)"]
    S5["5. Cap nhat Scope Baseline (Scope, WBS, RACI, Change Log)"]
    S6["6. Thuc thi, kiem thu lai va dong CR tren Git"]

    S1 --> S2 --> D1
    D1 -- "Co" --> R1
    D1 -- "Khong" --> S3 --> S4
    S4 -- "Reject / Defer" --> R2
    S4 -- "Approved" --> S5 --> S6
```

### Diễn giải trách nhiệm từng bước
1. **Bước 1 — Đề xuất CR:** Bất kỳ thành viên nào (hoặc theo góp ý của Giảng viên/Người dùng thử nghiệm) ghi nhận đề xuất vào biểu mẫu CR (mục 5) kèm lý do, mô tả trạng thái hiện tại và trạng thái mong muốn.
2. **Bước 2 — Sàng lọc sơ bộ:** BA (Lê Yến Vi) và PM (Phạm Quốc Cường) kiểm tra đối chiếu với [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md). Nếu yêu cầu rơi vào *Out-of-Scope* hoặc phá vỡ mục tiêu *Must have*, loại bỏ ngay để tiết kiệm thời gian.
3. **Bước 3 — Đánh giá tác động đa chiều:** Nhóm chuyên môn liên quan (AI/BE, Data, FE, QA) chấm mức độ tác động dựa trên Ma trận ở mục 4.
4. **Bước 4 — Xem xét & Phê duyệt:** Căn cứ cấp độ CR (Loại 1, 2 hoặc 3), cấp có thẩm quyền ra một trong 3 quyết định: **Approved** (Phê duyệt thực hiện), **Deferred** (Hoãn sang sau MVP / phiên bản 2.0) hoặc **Rejected** (Từ chối).
5. **Bước 5 — Cập nhật tài liệu nền tảng (*Baseline Update*):** Nếu được *Approved*, cập nhật đồng bộ tài liệu Tuyên bố phạm vi, Từ điển WBS, Ma trận RACI và ghi nhận vào **Nhật ký thay đổi phạm vi (Change Log)** trước khi lập trình.
6. **Bước 6 — Triển khai & Đóng CR:** Thành viên phụ trách thực hiện commit lên nhánh `nhom11-66httt2`, QA kiểm thử nghiệm thu lại theo *Acceptance Criteria* mới và chuyển trạng thái CR sang **Closed**.

---

## 4. Ma Trận Tiêu Chí Đánh Giá Tác Động

Mỗi CR hợp lệ trước khi duyệt phải được đánh giá đủ 5 chiều sau:

| Chiều tác động | Câu hỏi thẩm định bắt buộc | Ngưỡng cảnh báo (Cần cân nhắc hoãn/từ chối) |
| :--- | :--- | :--- |
| **1. Phạm vi (Scope)** | CR có ảnh hưởng đến 9 hạng mục *Must have* hoặc tạo thêm gói WBS mới không? | Phát sinh > 1 gói công việc mới hoặc làm giảm độ bao phủ *Must have*. |
| **2. Tiến độ (Schedule)** | Cần thêm bao nhiêu giờ/ngày công? Có làm trễ mốc `M1`–`M4` hoặc *Feature Freeze* Tuần 8 không? | Làm trễ mốc Sprint hiện tại > 3 ngày hoặc chạm vào Tuần 9–10 (tuần kiểm thử). |
| **3. Chi phí / Quota AI** | Có làm tăng số lần gọi LLM API trên mỗi lượt chat, tăng kích thước prompt/token hoặc phát sinh phí dịch vụ mới không? | Phát sinh chi phí ngoài gói miễn phí/sinh viên hoặc vượt ngưỡng *Rate Limiting*. |
| **4. Kỹ thuật & Dữ liệu** | Có phải sửa lược đồ CSDL chuẩn hóa (`2.4`), re-index Vector Store (`3.2`) hoặc thay đổi cấu trúc API contract (`2.3`) không? | Đòi hỏi viết lại nhiều module đã ổn định ở Sprint trước. |
| **5. Chất lượng & Rủi ro** | Có cần viết bổ sung Test Case mới và cập nhật *Golden Evaluation Set* (`5.1`) không? Có phát sinh rủi ro bảo mật/hallucination không? | Làm tăng nguy cơ bịa số liệu hoặc bỏ sót kiểm thử trước nghiệm thu. |

---

## 5. Biểu Mẫu Đề Xuất Thay Đổi Phạm Vi (CR Template)

```markdown
### Phiếu Yêu Cầu Thay Đổi Phạm Vi — CR-XXX
- **Ngày đề xuất:** YYYY-MM-DD
- **Người đề xuất:** <Họ tên - Vai trò>
- **Phân loại dự kiến:** <Loại 1 - Nhỏ | Loại 2 - Trung bình | Loại 3 - Lớn>
- **Tài liệu / Gói WBS chịu ảnh hưởng:** <Ví dụ: DEL-04, WBS 3.3, US-08>

1. **Mô tả thay đổi & Lý do phát sinh:**
   - Hiện trạng (*As-Is*): ...
   - Đề xuất mới (*To-Be*): ...
   - Lý do cần thiết: ...

2. **Đánh giá tác động:**
   - Phạm vi / WBS: ...
   - Tiến độ Sprint: ...
   - Chi phí / Quota LLM API: ...
   - Kỹ thuật / Dữ liệu / RACI: ...
   - Kiểm thử & Rủi ro: ...

3. **Quyết định phê duyệt:**
   - Trạng thái: <Approved | Deferred | Rejected>
   - Người phê duyệt & Ngày duyệt: ...
   - Ghi chú hành động tiếp theo: ...
```

---

## 6. Nhật Ký Thay Đổi Phạm Vi (Change Log)

| Mã CR | Ngày | Người đề xuất | Nội dung tóm tắt | Cấp độ | Tác động chính | Trạng thái | Người duyệt |
| :---: | :---: | :--- | :--- | :---: | :--- | :---: | :--- |
| **CR-000** | 2026-12-05 | Phạm Quốc Cường | Thiết lập và đóng gói đường cơ sở phạm vi `v1.0` cho Dự án 01 (`01-nckh`) theo quy chuẩn cấu trúc `nhom11-66httt2/projects/01-nckh/01-pham-vi-du-an/`. | Khởi tạo | Chốt 9 mục *Must have*, 21 gói WBS cấp 3, Ma trận RACI 5 thành viên và Quy trình CR. | **Approved (Baseline v1.0)** | Nhóm 11 *(Chốt nội bộ)* |
