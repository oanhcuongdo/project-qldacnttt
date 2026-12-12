# 05. DỰ TOÁN CHI PHÍ VÀ HẠ TẦNG CỦA DỰ ÁN

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Task 03 – Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH
- **Phạm vi phụ trách:** Nhóm `nhom4-66httt1` *(Tổng hợp đồng bộ theo RBS-2, RBS-3, RBS-4)*
- **Tài liệu đầu vào & tham chiếu:**
  - `01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md` (Mục tiêu `MT1`–`MT5`, lộ trình 12 tuần, rủi ro #1–#4)
  - `01-pham-vi-du-an/02_tuyen_bo_pham_vi.md` (Phân hệ `F1`–`F9`, Out-of-Scope Mục 5, Giả định `GĐ-01`–`GĐ-07`, Ràng buộc Mục 7)
  - `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` (28 gói công việc `1.1.1`–`1.5.4` theo 05 giai đoạn)
  - `01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md` & `05_kiem_soat_thay_doi_pham_vi.md` (RACI, quy trình CR)
  - `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` (RBS 4 nhóm nguồn lực, quỹ giờ khả dụng và hiện trạng hạ tầng)
- **Phiên bản tài liệu:** `v1.0 – Dự thảo (Draft)` *(Đã hoàn thiện khung dự toán hạ tầng, cấu trúc chi phí trực tiếp, đơn giá quy đổi tham chiếu và quỹ dự phòng; các tổng giờ công PERT từ `02_bang_uoc_luong_pert_wbs.md` và báo giá model phần cứng cụ thể chốt ở gói `1.2.3` đang để trạng thái `[Chờ xác nhận]`)*
- **Ngày lập:** 09/12/2026

> **Nguyên tắc trung thực số liệu:** Tuân thủ đúng tinh thần của `01_co_cau_va_nang_luc_nguon_luc.md`, tài liệu này **tách bạch rõ** giữa:
> 1. **Chi phí thực chi bằng tiền mặt (Out-of-Pocket)** mà sinh viên dự kiến chi trả thực tế (thiết bị đọc vân tay nếu mua, in ấn, chạy thử nghiệm).
> 2. **Chi phí nhân công quy đổi giả định (Imputed Labor Cost)** phục vụ thực hành lập dự toán dự án CNTT theo chuẩn học phần.
> 3. **Số liệu chờ liên kết:** Vì tệp `02_bang_uoc_luong_pert_wbs.md` chưa phát hành và cấu hình/model phần cứng chính thức chốt tại gói `1.2.3` (Tuần 3), các ô phụ thuộc giờ PERT hoặc báo giá nhà cung cấp được giữ ở dạng công thức và mức tham chiếu kèm thẻ `[Chờ số liệu tệp 02]` / `[Chốt ở 1.2.3]`, **không bịa đặt số liệu thực tế**.

---

## MỤC LỤC

1. [Mục đích, phạm vi và nguyên tắc lập dự toán](#1-mục-đích-phạm-vi-và-nguyên-tắc-lập-dự-toán)
2. [Dự toán hạ tầng tính toán, thiết bị, phần mềm và dữ liệu](#2-dự-toán-hạ-tầng-tính-toán-thiết-bị-phần-mềm-và-dữ-liệu)
   - [2.1. Hạ tầng tính toán (Compute Infrastructure – RBS 2.1 & 2.2)](#21-hạ-tầng-tính-toán-compute-infrastructure--rbs-21--22)
   - [2.2. Thiết bị ngoại vi sinh trắc học (Biometric Hardware – RBS 2.3)](#22-thiết-bị-ngoại-vi-sinh-trắc-học-biometric-hardware--rbs-23)
   - [2.3. Hạ tầng phần mềm, công cụ và dữ liệu NCKH (RBS 3.1–3.4)](#23-hạ-tầng-phần-mềm-công-cụ-và-dữ-liệu-nckh-rbs-3134)
   - [2.4. Ranh giới hạ tầng ngoài phạm vi (Out-of-Scope Infrastructure)](#24-ranh-giới-hạ-tầng-ngoài-phạm-vi-out-of-scope-infrastructure)
3. [Dự toán chi phí nhân công quy đổi theo WBS (RBS 4.2)](#3-dự-toán-chi-phí-nhân-công-quy-đổi-theo-wbs-rbs-42)
   - [3.1. Bảng đơn giá giờ công quy đổi giả định theo vai trò](#31-bảng-đơn-giá-giờ-công-quy-đổi-giả-định-theo-vai-trò)
   - [3.2. Khung bảng tổng hợp chi phí nhân công theo 05 giai đoạn WBS](#32-khung-bảng-tổng-hợp-chi-phí-nhân-công-theo-05-giai-đoạn-wbs)
4. [Dự toán chi phí trực tiếp, quỹ dự phòng và tổng ngân sách (RBS 4.1 & 4.3)](#4-dự-toán-chi-phí-trực-tiếp-quỹ-dự-phòng-và-tổng-ngân-sách-rbs-41--43)
   - [4.1. Chi phí trực tiếp bằng tiền mặt (Out-of-Pocket Direct Costs)](#41-chi-phí-trực-tiếp-bằng-tiền-mặt-out-of-pocket-direct-costs)
   - [4.2. Quỹ dự phòng rủi ro (Contingency Reserve: 10%–20%)](#42-quỹ-dự-phòng-rủi-ro-contingency-reserve-1020)
   - [4.3. Bảng tổng hợp Dự toán Ngân sách Dự án (Cost Baseline)](#43-bảng-tổng-hợp-dự-toán-ngân-sách-dự-án-cost-baseline)
5. [Kế hoạch phân bổ hạ tầng, giải ngân theo 12 tuần và kiểm soát chi phí](#5-kế-hoạch-phân-bổ-hạ-tầng-giải-ngân-theo-12-tuần-và-kiểm-soát-chi-phí)
6. [Checklist hoàn thiện Cost Baseline trước khi chốt](#6-checklist-hoàn-thiện-cost-baseline-trước-khi-chốt)

---

## 1. Mục đích, phạm vi và nguyên tắc lập dự toán

Tài liệu này cụ thể hóa hai nhóm nguồn lực **`RBS-2` (Hạ tầng tính toán & Thiết bị)**, **`RBS-3` (Phần mềm, Công cụ & Dữ liệu)** và **`RBS-4` (Ngân sách & Dự phòng)** từ `01_co_cau_va_nang_luc_nguon_luc.md`, phục vụ cho toàn bộ **28 gói công việc WBS (`1.1.1`–`1.5.4`)** trong khung **12 tuần** của dự án `01-nckh`.

### Các giả định nền tảng chi phối dự toán hạ tầng & chi phí

1. **Mô hình triển khai cục bộ / LAN (`GĐ-01`, Mục 5.3 tệp `02`):** Hệ thống chạy thử nghiệm trên **01 máy tính trạm / mạng cục bộ** với **01 camera** và **01 đầu đọc vân tay USB**, không thuê Cloud Server dài hạn và không triển khai diện rộng lên toàn trường.
2. **Ưu tiên công nghệ mã nguồn mở (`Ràng buộc #3` tệp `02`):** Toàn bộ công cụ quản lý dự án, thư viện nhận diện khuôn mặt, framework Backend/Frontend và CSDL đều dùng bản miễn phí / mã nguồn mở (**0 VNĐ bản quyền**).
3. **Phương án thiết bị vân tay linh hoạt (`GĐ-02`, Rủi ro #2 tệp `01`):** Dự toán hỗ trợ cả tình huống mượn được thiết bị sẵn có lẫn tình huống phải tự trang bị đầu đọc vân tay phổ thông, kèm lớp Simulator dự phòng (**0 VNĐ**) ở Giai đoạn 3 nếu thiết bị giao chậm.
4. **Đóng góp công bằng trong nhóm (`danhsachnhom.md`):** Nếu phát sinh chi phí trực tiếp bằng tiền mặt (mua thiết bị thử nghiệm, in ấn), chi phí được chia đều **20%/thành viên** cho 05 thành viên của `nhom4-66httt1` *(trừ khi nhóm thống nhất khác)*.

---

## 2. Dự toán hạ tầng tính toán, thiết bị, phần mềm và dữ liệu

### 2.1. Hạ tầng tính toán (Compute Infrastructure – RBS 2.1 & 2.2)

Dự án tận dụng **05 máy tính cá nhân sẵn có** của các thành viên (chi phí đầu tư mới = **0 VNĐ**). Bảng dưới đây xác định cấu hình yêu cầu tối thiểu/khuyến nghị theo đúng tải công việc WBS của từng vai trò:

| Hạng mục hạ tầng | Thành viên phụ trách | Gói WBS sử dụng chính | Yêu cầu cấu hình tối thiểu *(để chạy được)* | Cấu hình khuyến nghị *(để chạy mượt)* | Chi phí đầu tư mới | Ghi chú đối chiếu `01_co_cau...` |
| :--- | :---: | :--- | :--- | :--- | :---: | :--- |
| **Máy trạm phát triển AI & Tích hợp (`Laptop #3`)** | **DEV1** *(Quyền)* | `1.3.3`, `1.3.4`, `1.3.7`, `1.5.4` | CPU 4 nhân (Intel i5 / Ryzen 5), RAM `8 GB`, còn trống ≥ `20 GB` SSD, cổng USB-A/Type-C cho thiết bị vân tay | CPU 6–8 nhân, RAM `16 GB`, GPU rời NVIDIA ≥ `4 GB VRAM` *(hỗ trợ tăng tốc trích xuất đặc trưng khuôn mặt)* | **0 VNĐ** *(dùng máy cá nhân)* | Chờ điền thông số máy thật ở Mục 5.1 tệp `01` |
| **Máy trạm Backend, CSDL & UI (`Laptop #4`)** | **DEV2** *(Kiên)* | `1.3.2`, `1.3.5`, `1.3.6`, `1.3.7` | CPU 4 nhân, RAM `8 GB`, còn trống ≥ `20 GB` SSD | RAM `16 GB`, SSD còn trống ≥ `40 GB` để chạy đồng thời IDE, CSDL, Backend API và Frontend | **0 VNĐ** *(dùng máy cá nhân)* | Chờ điền thông số máy thật ở Mục 5.1 tệp `01` |
| **Máy trạm Kiểm thử & Pilot (`Laptop #5`)** | **QA** *(Dương)* | `1.4.1`–`1.4.5`, `1.5.4` | RAM `8 GB`, có Webcam tích hợp/cổng USB, chạy được môi trường tích hợp cục bộ | RAM `16 GB` để chạy đồng thời app, ghi log kiểm thử và lưu bộ dữ liệu test nội bộ | **0 VNĐ** *(dùng máy cá nhân)* | Chạy kiểm thử chức năng, độ chính xác & Pilot |
| **Máy tính điều phối & tài liệu (`Laptop #1`, `#2`)** | **PM** *(Hoàng)*, **BA** *(Khánh)* | `1.1.1`–`1.1.6`, `1.2.1`–`1.2.2`, `1.2.6`, `1.5.1`–`1.5.2` | RAM `4–8 GB`, trình duyệt Web, bộ công cụ soạn thảo Markdown/Office/Draw.io | RAM `8 GB`, ổn định kết nối Git/GitHub | **0 VNĐ** *(dùng máy cá nhân)* | Không xử lý AI nặng |
| **Tài nguyên Cloud GPU dự phòng (`RBS 2.2`)** | **DEV1** *(Quyền)* | `1.2.3`, `1.3.3`, `1.4.3` *(nếu cần)* | Tài khoản Google Colab / Kaggle Free Tier (`12–16 GB RAM`, GPU T4 theo phiên) | Chỉ kích hoạt nếu máy cá nhân `DEV1` không đủ hiệu năng khi thử nghiệm model | **0 VNĐ** *(bản miễn phí)* | Không dùng để lưu trữ lâu dài dữ liệu sinh trắc học thật |
| **Hạ tầng mạng thử nghiệm** | Cả nhóm | `1.3.7`, `1.4.5`, `1.5.4` | Mạng Wi-Fi/LAN nội bộ tại phòng học hoặc hotspot cá nhân khi chạy Pilot/Demo | Kết nối ổn định giữa máy trạm demo và thiết bị ngoại vi USB | **0 VNĐ** *(hạ tầng sẵn có)* | Phù hợp giới hạn `GĐ-01` |

### 2.2. Thiết bị ngoại vi sinh trắc học (Biometric Hardware – RBS 2.3)

Theo `02_tuyen_bo_pham_vi.md` (Mục 5.3), hệ thống chỉ cần **01 camera** và **01 đầu đọc vân tay USB** phục vụ phát triển, kiểm thử độ chính xác (`MT1`, `MT2`) và chạy thử nghiệm (`MT5`). Do model phần cứng chính thức sẽ được đánh giá và chốt tại gói **`1.2.3` (Tuần 3)**, bảng dưới đây đưa ra phương án hạ tầng và mức dự toán tham chiếu:

| STT | Thiết bị | Thông số kỹ thuật cần đáp ứng | Nguồn cung cấp dự kiến (3 phương án) | Mức chi phí dự kiến *(Tham chiếu thị trường — chờ báo giá thật ở `1.2.3`)* | Rủi ro & Phương án dự phòng |
| :-: | :--- | :--- | :--- | :---: | :--- |
| **1** | **Camera / Webcam (`01` chiếc)** | Độ phân giải tối thiểu `720p` (`1280×720`), tốc độ ≥ `30 fps`, lấy nét ổn định ở khoảng cách `0.4–1.0 m` trong ánh sáng phòng học. | - **PA1 (Ưu tiên):** Dùng Webcam tích hợp trên laptop `DEV1`/`QA` hoặc `PM`.<br>- **PA2 (Bổ sung nếu webcam mờ):** Mượn hoặc mua 01 USB Webcam phổ thông. | - PA1: **0 VNĐ**<br>- PA2 (nếu mua): *~250.000 – 450.000 VNĐ* *(tham chiếu)* | Nếu webcam laptop góc hẹp hoặc tối, chuẩn bị đèn bàn/chọn phòng đủ sáng khi quay Pilot (`Rủi ro #1`). |
| **2** | **Đầu đọc vân tay USB (`01` bộ)** | Có SDK/API hỗ trợ Windows/Python hoặc C#/Node.js (trích xuất/đối chiếu mẫu vân tay `1–N` hoặc `1–1`), kết nối cổng USB ổn định. | - **PA1 (Tối ưu):** Mượn từ phòng lab khoa / giảng viên / người quen.<br>- **PA2 (Tự trang bị):** Mua 01 đầu đọc vân tay USB thương mại phổ thông (VD dòng ZKTeco SLK20R / ZK4500 hoặc cảm biến quang học R307/AS608 kèm mạch USB-TTL tùy SDK chốt ở `1.2.3`).<br>- **PA3 (Dự phòng phần mềm):** Fingerprint Simulator. | - PA1 / PA3: **0 VNĐ**<br>- PA2 (nếu mua):<br>  + Nhóm cảm biến học tập (R307/AS608 + USB-TTL): *~150.000 – 300.000 VNĐ* *(tham chiếu)*<br>  + Nhóm đầu đọc USB hoàn chỉnh có SDK desktop: *~800.000 – 1.800.000 VNĐ* *(tham chiếu)* | Nếu giao hàng trễ hoặc SDK lỗi trên Windows, kích hoạt `FingerprintProvider` Simulator ở `1.3.4` (`GĐ-02`), tiếp tục đối chiếu phần cứng thật trước Tuần 9. |

> **Lưu ý kiểm soát chọn thiết bị tại gói `1.2.3`:** Trước khi chi tiền mua đầu đọc vân tay, `DEV1` và `DEV2` bắt buộc kiểm tra trước **tài liệu SDK và driver tương thích Windows/ngôn ngữ lập trình** để tránh mua thiết bị không có SDK mở, gây lãng phí ngân sách.

### 2.3. Hạ tầng phần mềm, công cụ và dữ liệu NCKH (RBS 3.1–3.4)

| Nhóm hạ tầng phần mềm / dữ liệu | Công cụ / Giải pháp dự kiến | Mục đích sử dụng trong WBS | Hạn mức & Lưu trữ | Chi phí bản quyền |
| :--- | :--- | :--- | :--- | :---: |
| **Quản lý dự án & Mã nguồn (`RBS 3.1`)** | Git, GitHub (nhánh `nhom4-66httt1`), GitHub Projects, Draw.io, Mermaid, VS Code, Markdown/Office | Quản lý phiên bản hồ sơ/mã nguồn, bảng tiến độ, vẽ ERD/Use Case/Activity, soạn báo cáo | Kho GitHub miễn phí; tuân thủ `.gitignore` | **0 VNĐ** |
| **AI / Thị giác máy tính (`RBS 3.2`)** | Thư viện mã nguồn mở *(chốt ở `1.2.3`: dự kiến Python + OpenCV + InsightFace / dlib / face_recognition)* | Phát hiện khuôn mặt, trích xuất vector đặc trưng (embedding), so khớp ngưỡng (`F5`, `MT1`) | Chạy hoàn toàn offline trên máy trạm, không dùng API tính phí theo lượt gọi | **0 VNĐ** |
| **SDK Vân tay & Simulator (`RBS 3.2`)** | SDK đi kèm đầu đọc vân tay + Module Simulator nội bộ | Đăng ký & đối chiếu mẫu vân tay (`F6`, `MT2`) | Cài cục bộ theo thiết bị được chọn | **0 VNĐ** |
| **Backend, Frontend & CSDL (`RBS 3.3`)** | Stack mã nguồn mở quen thuộc của `DEV1`/`DEV2` *(VD: FastAPI/Flask/Node.js + React/Desktop UI + MySQL/PostgreSQL/SQLite – chốt ở `1.2.3`)* | Nghiệp vụ `F1`–`F4`, `F7`–`F9`, lưu trữ CSDL quan hệ cục bộ (`MT3`, `MT4`) | Dung lượng CSDL thử nghiệm `< 500 MB` trên ổ cứng máy trạm | **0 VNĐ** |
| **Bộ dữ liệu sinh trắc học NCKH (`RBS 3.4`)** | Tự thu thập ảnh khuôn mặt & mẫu vân tay từ nhóm + sinh viên tình nguyện có phiếu đồng thuận (`1.3.1`, `1.4.5`) | Huấn luyện/đối chiếu tập mẫu, đo `MT1 ≥ 90%`, `MT2 ≥ 95%`, chạy Pilot Test (`MT5`) | Dự kiến `< 1 GB` lưu **cục bộ có phân quyền / mã hóa**, tuyệt đối **không đẩy lên GitHub** | **0 VNĐ** |

### 2.4. Ranh giới hạ tầng ngoài phạm vi (Out-of-Scope Infrastructure)

Căn cứ Mục 5.2 và 5.3 của `02_tuyen_bo_pham_vi.md`, **không dự toán chi phí** cho các hạng mục sau:
- Thuê máy chủ Cloud VPS/AWS/Azure, tên miền thương mại, chứng chỉ SSL trả phí hay lưu trữ đám mây dài hạn sau học phần.
- Thi công lắp đặt camera CCTV, đầu đọc gắn tường cố định, cổng barrier/RFID tại giảng đường thực tế.
- Thuê dịch vụ SMS Gateway, Zalo OA, API trả phí hoặc thiết bị kiểm thử phần cứng chuyên dụng cho 3D Liveness / hồng ngoại.

---

## 3. Dự toán chi phí nhân công quy đổi theo WBS (RBS 4.2)

> **Giải thích học thuật:** Dự án NCKH do 05 sinh viên tự thực hiện nên **không phát sinh chi trả tiền lương thực tế**. Tuy nhiên, để đáp ứng yêu cầu quản lý chi phí dự án CNTT (`RBS 4.2`), nhóm thiết lập **đơn giá giờ công quy đổi giả định** theo mức tham chiếu sinh viên thực tập / junior bán thời gian để quy đổi khối lượng công việc (`person-hours`) thành giá trị dự toán tham khảo.

### 3.1. Bảng đơn giá giờ công quy đổi giả định theo vai trò

| Vai trò trong dự án | Thành viên đảm nhận | Trọng tâm công việc chính | Đơn giá quy đổi giả định *(VNĐ / giờ công)* | Cơ sở đề xuất mức quy đổi *(Tham chiếu học phần)* |
| :---: | :--- | :--- | :---: | :--- |
| **PM** | Nguyễn Huy Hoàng | Điều phối, lập kế hoạch, Gantt, quản lý rủi ro, nghiệm thu & nộp PR | `60.000` | Mức tham chiếu điều phối/quản lý nhóm đồ án |
| **BA** | Nguyễn Thị Ngọc Khánh | Khảo sát, phạm vi, SRS, Use Case, Wireframe, HDSD | `55.000` | Mức tham chiếu phân tích nghiệp vụ cấp cơ sở |
| **DEV1** | Nguyễn Đăng Quyền | Kiến trúc hệ thống, AI nhận diện khuôn mặt, SDK vân tay, tích hợp | `65.000` | Mức tham chiếu kỹ thuật AI/tích hợp phần cứng |
| **DEV2** | Nguyễn Duy Kiên | Thiết kế & khởi tạo CSDL, Backend/API, Giao diện người dùng, sửa lỗi | `60.000` | Mức tham chiếu lập trình Full-stack cấp junior/intern |
| **QA** | Nguyễn Thùy Dương | Kế hoạch/kịch bản test, đo độ chính xác sinh trắc học, Regression, Pilot | `50.000` | Mức tham chiếu kiểm thử phần mềm cấp cơ sở |

*(Lưu ý: Đơn giá trên có thể điều chỉnh thống nhất toàn nhóm trước khi chốt bản `v1.1` cùng tệp `02_bang_uoc_luong_pert_wbs.md`.)*

### 3.2. Khung bảng tổng hợp chi phí nhân công theo 05 giai đoạn WBS

Công thức tính cho từng giai đoạn $i \in \{1..5\}$ và vai trò $r$:

$$\text{Chi phí nhân công}_{i, r} = \text{Giờ công kỳ vọng PERT}_{i, r} \times \text{Đơn giá quy đổi}_r$$

Do **tệp `02_bang_uoc_luong_pert_wbs.md` chưa hoàn thiện**, bảng dưới đây thiết lập cấu trúc ánh xạ 1–1 với 05 giai đoạn WBS (`1.1`–`1.5`) và quỹ giờ khả dụng ở `01_co_cau_va_nang_luc_nguon_luc.md`, sẵn sàng điền số liệu ngay khi có `Expected Time (TE)`:

| Giai đoạn WBS | Tuần | Gói công việc chính | `PM` *(60k/h)* | `BA` *(55k/h)* | `DEV1` *(65k/h)* | `DEV2` *(60k/h)* | `QA` *(50k/h)* | Tổng giờ công PERT *(giờ)* | Thành tiền quy đổi *(VNĐ)* |
| :--- | :-: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1 Khởi tạo & Phạm vi** | 1–2 | `1.1.1`–`1.1.6` | `[TE_PM]` | `[TE_BA]` | `[TE_DEV1]` | `[TE_DEV2]` | `[TE_QA]` | **`[Tổng GĐ1]`** | **`[= Σ(TE × Giá)]`** |
| **1.2 Khảo sát & Thiết kế** | 3–4 | `1.2.1`–`1.2.6` | `[TE_PM]` | `[TE_BA]` | `[TE_DEV1]` | `[TE_DEV2]` | `[TE_QA]` | **`[Tổng GĐ2]`** | **`[= Σ(TE × Giá)]`** |
| **1.3 Dữ liệu & Xây dựng** | 5–8 | `1.3.1`–`1.3.7` | `[TE_PM]` | `[TE_BA]` | `[TE_DEV1]` | `[TE_DEV2]` | `[TE_QA]` | **`[Tổng GĐ3]`** | **`[= Σ(TE × Giá)]`** |
| **1.4 Kiểm thử & Pilot** | 9–10 | `1.4.1`–`1.4.5` | `[TE_PM]` | `[TE_BA]` | `[TE_DEV1]` | `[TE_DEV2]` | `[TE_QA]` | **`[Tổng GĐ4]`** | **`[= Σ(TE × Giá)]`** |
| **1.5 Tài liệu & Bàn giao** | 11–12 | `1.5.1`–`1.5.4` | `[TE_PM]` | `[TE_BA]` | `[TE_DEV1]` | `[TE_DEV2]` | `[TE_QA]` | **`[Tổng GĐ5]`** | **`[= Σ(TE × Giá)]`** |
| **Tổng cộng (Baseline chưa dự phòng)** | **1–12** | **28 gói WBS** | **`[Σ PM]`** | **`[Σ BA]`** | **`[Σ DEV1]`** | **`[Σ DEV2]`** | **`[Σ QA]`** | **`[Tổng Giờ]`** | **`[Tổng Tiền Nhân Công]`** |

> **Điều kiện kiểm tra bắt buộc khi điền số từ `02_bang_uoc_luong_pert_wbs.md`:**
> - Với mọi thành viên $r$ ở từng giai đoạn $i$, phải kiểm tra $\text{Giờ công PERT}_{i,r} \le \text{Available Hours}_{i,r}$ (từ Mục 4.3 của `01_co_cau_va_nang_luc_nguon_luc.md`) để đảm bảo không vượt ngưỡng tải (`Utilization ≤ 100%`).

---

## 4. Dự toán chi phí trực tiếp, quỹ dự phòng và tổng ngân sách (RBS 4.1 & 4.3)

### 4.1. Chi phí trực tiếp bằng tiền mặt (Out-of-Pocket Direct Costs)

Đây là phần chi phí **thực sự có thể phát sinh tiền mặt** trong quá trình nhóm thực hiện dự án `01-nckh` trong 12 tuần:

| Mã chi phí | Hạng mục chi phí trực tiếp | Gói WBS liên quan | Kịch bản 1: Tối ưu *(Mượn được thiết bị)* | Kịch bản 2: Tự mua thiết bị phổ thông *(Tham chiếu)* | Ghi chú kiểm soát |
| :-: | :--- | :---: | :---: | :---: | :--- |
| **DC-01** | **Đầu đọc vân tay USB có SDK (`01` bộ)** | `1.2.3`, `1.3.4`, `1.4.3`, `1.4.5` | `0 VNĐ` *(mượn lab/GV/thành viên)* | *~250.000 – 1.200.000 VNĐ* *(tùy chọn module cảm biến USB hoặc đầu đọc thương mại chốt ở `1.2.3`)* | Chốt model + kiểm tra SDK trước khi mua |
| **DC-02** | **Camera / USB Webcam (`01` chiếc)** | `1.3.1`, `1.3.3`, `1.4.3`, `1.4.5` | `0 VNĐ` *(dùng webcam laptop sẵn có)* | `0 VNĐ` *(hoặc ~300.000 VNĐ chỉ khi webcam máy không đạt 720p)* | Khuyến nghị dùng webcam sẵn có |
| **DC-03** | **In ấn phiếu đồng thuận sinh viên & tài liệu kiểm thử** | `1.3.1`, `1.4.5` | *~30.000 – 50.000 VNĐ* | *~30.000 – 50.000 VNĐ* | Có thể dùng biểu mẫu đồng thuận điện tử để giảm in ấn |
| **DC-04** | **In ấn, đóng quyển báo cáo đồ án (`baocao_doan.pdf`)** | `1.5.2`, `1.5.4` | *~50.000 – 100.000 VNĐ* | *~50.000 – 100.000 VNĐ* | Chỉ in nếu quy định nộp bản cứng khi bảo vệ |
| **DC-05** | **Hỗ trợ hậu cần chạy thử nghiệm Pilot Test (`1.4.5`)** *(nước uống/cảm ơn SV mẫu nếu cần)* | `1.4.5` | `0 – 100.000 VNĐ` | `0 – 100.000 VNĐ` | Tùy hình thức tổ chức thử nghiệm lớp mẫu |
| **DC-06** | **Điện năng, Internet cá nhân phục vụ phát triển/demo** | Toàn dự án | Tự túc theo sinh hoạt cá nhân (`0 VNĐ` hạch toán chung) | Tự túc theo sinh hoạt cá nhân (`0 VNĐ` hạch toán chung) | Không thu quỹ nhóm cho điện/Internet tại nhà |
| **Cộng** | **Tổng chi phí trực tiếp cơ sở (chưa dự phòng)** | | **`~80.000 – 250.000 VNĐ`** | **`~330.000 – 1.750.000 VNĐ`** | **Bình quân ~16k–50k (KB1) hoặc ~66k–350k/người (KB2)** |

### 4.2. Quỹ dự phòng rủi ro (Contingency Reserve: 10%–20%)

Theo `RBS-4.3` trong `01_co_cau_va_nang_luc_nguon_luc.md`, nhóm tách riêng **Quỹ dự phòng rủi ro (`Contingency Reserve`) ở mức 10%–20%** thay vì cộng ngầm vào từng gói công việc. Đề xuất áp dụng **mức chuẩn 15%** (nằm giữa dải `10%–20%`) để đối ứng trực tiếp với các rủi ro đã nhận diện:

| Khoản dự phòng | Tỷ lệ áp dụng | Rủi ro kích hoạt sử dụng quỹ dự phòng | Điều kiện sử dụng |
| :--- | :---: | :--- | :--- |
| **Dự phòng chi phí trực tiếp** | **15%** trên Tổng chi phí trực tiếp cơ sở | - Đầu đọc vân tay mua về lỗi phần cứng / SDK không tương thích cần đổi thiết bị hoặc mua thêm mạch chuyển USB-TTL (`Rủi ro #2`, `GĐ-02`).<br>- Phát sinh thêm bản in/phụ kiện (dây nối dài USB, chân đế webcam) khi chạy Pilot Test (`1.4.5`). | Chỉ chi khi có xác nhận của `PM` và `DEV1` kèm hóa đơn/chứng từ thực tế. |
| **Dự phòng nỗ lực & chi phí nhân công quy đổi** | **15%** trên Tổng giờ công / chi phí nhân công PERT | - Thu thập bổ sung tập ảnh khuôn mặt trong điều kiện ánh sáng yếu/góc nghiêng nếu lần đo đầu chưa đạt `MT1 ≥ 90%` (`Rủi ro #1`).<br>- Viết lớp Simulator hoặc xử lý lỗi tương thích SDK vân tay (`Rủi ro #2`, `GĐ-02`).<br>- Phát sinh sửa lỗi hồi quy ở Tuần 9–10 (`1.4.4`) hoặc CR Mức 1–2 đã được CCB phê duyệt (`Rủi ro #4`). | Theo dõi tiêu hao theo từng tuần bởi `PM`; không dùng quỹ này cho tính năng Out-of-Scope (`Gold Plating`). |

### 4.3. Bảng tổng hợp Dự toán Ngân sách Dự án (Cost Baseline)

Bảng tổng hợp dưới đây kết hợp toàn bộ các thành phần `RBS-2`, `RBS-3`, `RBS-4` thành cấu trúc **Ngân sách hoàn thành dự án (BAC – Budget at Completion)**:

| STT | Thành phần ngân sách | Phân loại hạch toán | Công thức / Giá trị hiện tại | Trạng thái số liệu |
| :-: | :--- | :---: | :--- | :---: |
| **A** | **Chi phí trực tiếp (Thiết bị thử nghiệm, in ấn, Pilot)** | Thực chi tiền mặt | Kịch bản 1: `~80.000 – 250.000 VNĐ` \| Kịch bản 2: `~330.000 – 1.750.000 VNĐ` | `[Chốt theo gói 1.2.3]` |
| **B** | **Chi phí hạ tầng phần mềm, Cloud, bản quyền & dữ liệu** | Thực chi tiền mặt | `0 VNĐ` *(100% mã nguồn mở, máy cá nhân, lưu nội bộ)* | **Đã xác nhận** |
| **C** | **Chi phí nhân công quy đổi giả định (28 gói WBS)** | Quy đổi học phần *(không chi tiền mặt)* | `= Σ(Giờ công PERT × Đơn giá vai trò)` | `[Chờ tệp 02 PERT]` |
| **D** | **Quỹ dự phòng rủi ro (Contingency Reserve – 15%)** | Theo dõi tách riêng | - Dự phòng thực chi: `= 15% × A`<br>- Dự phòng nhân công quy đổi: `= 15% × C` | `[Tự động tính sau A, C]` |
| **E1** | **TỔNG THỰC CHI TIỀN MẶT DỰ KIẾN (`A + B + 15%×A`)** | **Tiền mặt nhóm chi trả** | - **KB1:** `~92.000 – 287.500 VNĐ` *(~18k–58k/người)*<br>- **KB2:** `~379.500 – 2.012.500 VNĐ` *(~76k–403k/người)* | `[Chốt sau 1.2.3]` |
| **E2** | **TỔNG GIÁ TRỊ DỰ TOÁN QUY ĐỔI (`BAC = A + B + C + D`)** | **Tổng BAC dự án CNTT** | `= E1 + 1.15 × C` | `[Chốt sau tệp 02 PERT]` |

---

## 5. Kế hoạch phân bổ hạ tầng, giải ngân theo 12 tuần và kiểm soát chi phí

### 5.1. Lộ trình chuẩn bị hạ tầng và giải ngân theo 5 giai đoạn

| Giai đoạn | Tuần | Nhu cầu hạ tầng cần sẵn sàng | Khoản chi trực tiếp dự kiến | Mốc kiểm soát |
| :--- | :-: | :--- | :---: | :--- |
| **1.1 Khởi tạo & Phạm vi** | 1–2 | 05 Laptop cá nhân, Git/GitHub (`nhom4-66httt1`), công cụ soạn tài liệu & sơ đồ | `0 VNĐ` | Chốt `01`–`05` Scope Baseline (`1.1.6`) |
| **1.2 Khảo sát & Thiết kế** | 3–4 | Chốt Tech Stack & **model đầu đọc vân tay / webcam** (`1.2.3`); kiểm tra SDK mẫu | **Giải ngân mua thiết bị `DC-01`/`DC-02`** *(nếu áp dụng KB2, sau khi xác nhận SDK chạy được)* | Báo cáo chốt công nghệ & thiết bị (`1.2.3`) |
| **1.3 Dữ liệu & Xây dựng** | 5–8 | Thiết bị vân tay thật (hoặc Simulator dự phòng), Webcam, môi trường Python/Backend/CSDL trên `Laptop #3, #4`, bộ nhớ nội bộ lưu Dataset (`< 1 GB`) | In phiếu đồng thuận `DC-03` *(nếu dùng bản giấy)* | Đóng băng tính năng cuối Tuần 8 (`1.3.7`) |
| **1.4 Kiểm thử & Pilot** | 9–10 | `Laptop #5 (QA)` + bản dựng tích hợp + Camera + Đầu đọc vân tay thật để đo `MT1`, `MT2` và chạy Pilot (`1.4.5`) | Chi phí hậu cần nhỏ cho Pilot `DC-05` *(nếu có)* | Biên bản Accuracy & Pilot Report (`1.4.5`) |
| **1.5 Tài liệu & Bàn giao** | 11–12 | Bộ thiết bị demo hoạt động ổn định cho buổi bảo vệ (`1.5.4`); kiểm tra sạch dữ liệu sinh trắc trên GitHub (`1.5.3`) | In báo cáo `DC-04` *(nếu nộp bản cứng)* | Nghiệm thu đồ án với GVHD (`1.5.4`) |

### 5.2. Quy tắc kiểm soát chi phí và thay đổi hạ tầng

Liên kết trực tiếp với quy trình kiểm soát thay đổi phạm vi (`04_raci_va_kiem_soat_pham_vi.md` và `05_kiem_soat_thay_doi_pham_vi.md`):

1. **Nguyên tắc trần ngân sách thực chi:** Mọi đề xuất mua thêm phần cứng hoặc thuê dịch vụ trả phí phát sinh ngoài **Khoản A + Dự phòng (15%)** bắt buộc lập phiếu `CR-XXX` và có sự đồng thuận của cả 05 thành viên nhóm (vì ảnh hưởng trực tiếp tới phần đóng góp tài chính của từng người).
2. **Kiểm soát chuyển đổi hạ tầng:** Nếu đề xuất đổi từ chạy local sang thuê Cloud Server (`phá vỡ GĐ-01`) hoặc mua thiết bị phần cứng 3D/hồng ngoại chuyên dụng (`Out-of-Scope`), phải xếp **CR Mức 3** để Hội đồng CCB và GVHD Đỗ Oanh Cường xem xét.
3. **Kiểm soát sử dụng quỹ dự phòng nhân công:** `PM` đối chiếu số giờ thực tế hàng tuần so với `Expected Time` (`02_bang_uoc_luong_pert_wbs.md`). Nếu một gói công việc tiêu hao vượt > 20% giờ dự kiến, `PM` điều phối cặp dự phòng (`DEV1 ↔ DEV2`, `PM ↔ BA`, `QA ↔ BA`) trước khi chạm vào quỹ dự phòng.

---

## 6. Checklist hoàn thiện Cost Baseline trước khi chốt

Để nâng cấp tài liệu này từ `v1.0 – Dự thảo` lên **Cost Baseline chính thức (`v1.1`)** khớp với `04_checklist_kiem_tra_uoc_luong.md`, nhóm cần hoàn tất 05 đầu việc sau:

| STT | Đầu việc cần hoàn thiện | Nguồn cung cấp dữ liệu | Người phụ trách | Trạng thái |
| :-: | :--- | :--- | :---: | :---: |
| 1 | Điền cấu hình laptop thật của 05 thành viên và `Available Hours` | Mục 4.2, 4.3 & 5.1 của `01_co_cau_va_nang_luc_nguon_luc.md` | Cả nhóm (05 thành viên) | `[ ]` |
| 2 | Hoàn thiện bảng ước lượng 3 điểm `PERT` (`O`, `M`, `P`, `TE`) cho 28 gói WBS | `02_bang_uoc_luong_pert_wbs.md` | Thành viên phụ trách tệp `02` | `[ ]` |
| 3 | Chốt Tech Stack, phương án mượn/mua đầu đọc vân tay USB và báo giá thực tế | Gói công việc `1.2.3` (Tuần 3) | `DEV1`, `DEV2`, `PM` | `[ ]` |
| 4 | Cập nhật số giờ `TE` vào Bảng 3.2 và tính giá trị chính xác cho `C`, `D`, `E1`, `E2` | Liên kết tệp `02` → tệp `05` | `PM` & người phụ trách tệp `05` | `[ ]` |
| 5 | Đối chiếu cân bằng nguồn lực (`Utilization ≤ 100%`) và rà soát Checklist Task 03 | `03_danh_gia_va_can_bang_nguon_luc.md`, `04_checklist_kiem_tra_uoc_luong.md` | Cả nhóm | `[ ]` |
