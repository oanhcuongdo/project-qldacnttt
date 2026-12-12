# 05. KIỂM SOÁT THAY ĐỔI PHẠM VI DỰ ÁN (GÓC NHÌN KIỂM THỬ – QA/TESTER)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Lớp học phần:** `66HTTT1`
- **Nhóm thực hiện:** `nhom4-66httt1`
- **Dự án:** `01-nckh` – *Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay*
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Nhiệm vụ:** Task 01 – Kiểm soát thay đổi phạm vi 
- **Người phụ trách tệp:** Nguyễn Thùy Dương (Thành viên, QA / Tester) – MSV `2451160764`
- **Tài liệu tham chiếu & kế thừa:**
  - `nhom4-66httt1/danhsachnhom.md`
  - `01_tong_quan_va_muc_tieu.md` (Mục tiêu `MT1`–`MT5`, lộ trình 12 tuần, danh sách rủi ro)
  - `02_tuyen_bo_pham_vi.md` (Phân hệ `F1`–`F9`, Out-of-Scope, giả định `GĐ-01`–`GĐ-07`, tiêu chí nghiệm thu)
  - `04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI `1.1.1`–`1.5.4`, CCB, quy trình CR 06 bước, biểu mẫu CR và Change Log)
- **Phiên bản tài liệu:** `v1.1 – Dự thảo (Draft)`
- **Ngày lập:** 07/12/2026

> **Định vị tài liệu:** Nếu tệp `04_raci_va_kiem_soat_pham_vi.md` thiết lập khung phân công RACI và quy trình Change Request (CR) chung ở cấp quản lý dự án, thì tệp `05_kiem_soat_thay_doi_pham_vi.md` cụ thể hóa **cơ chế kiểm soát thay đổi phạm vi dưới góc nhìn của Tester (QA)** — tập trung vào việc bảo vệ **tính kiểm chứng được (Testability)**, **ngưỡng chất lượng `MT1`–`MT5`**, **khối lượng kiểm thử ở Giai đoạn 4 (Tuần 9–10)**, **phạm vi kiểm thử hồi quy (Regression Testing)** và **ngăn chặn tính năng phát sinh ngoài cam kết (Scope Creep / Gold Plating)** trước khi nghiệm thu.

---

## MỤC LỤC

1. [Mục đích và vai trò của Tester (QA) trong kiểm soát thay đổi phạm vi](#1-mục-đích-và-vai-trò-của-tester-qa-trong-kiểm-soat-thay-đổi-phạm-vi)
2. [Đường cơ sở phạm vi phục vụ kiểm thử (Test-Aligned Scope Baseline)](#2-đường-cơ-sở-phạm-vi-phục-vụ-kiểm-thử-test-aligned-scope-baseline)
3. [Quy trình kiểm soát thay đổi phạm vi gắn cổng kiểm thử (QA Gate)](#3-quy-trình-kiểm-soát-thay-đổi-phạm-vi-gắn-cổng-kiểm-thử-qa-gate)
4. [Khung đánh giá tác động kiểm thử và hồi quy (QA Impact Analysis)](#4-khung-đánh-giá-tác-động-kiểm-thử-và-hồi-quy-qa-impact-analysis)
5. [Kiểm soát sai lệch phạm vi, Gold Plating và biến động giả định](#5-kiểm-soat-sai-lệch-phạm-vi-gold-plating-và-biến-động-giả-định)
   - [5.1. Quy trình xử lý khi Tester phát hiện sai lệch phạm vi](#51-quy-trình-xử-lý-khi-tester-phát-hiện-sai-lệch-phạm-vi-scope-deviation--gold-plating)
   - [5.2. Bảng kiểm soát biến động các Giả định (`GĐ-01`–`GĐ-07`)](#52-bảng-kiểm-soát-biến-động-các-giả-định-gđ-01gđ-07-theo-tệp-02)
   - [5.3. Kiểm soát thay đổi phạm vi khi hệ thống đã xây xong (Code Freeze & Hậu bàn giao)](#53-kiểm-soat-thay-đổi-phạm-vi-khi-hệ-thống-đã-xây-xong-code-freeze--hậu-bàn-giao)
6. [Biểu mẫu kiểm chứng thay đổi của Tester và nhật ký theo dõi](#6-biểu-mẫu-kiểm-chứng-thay-đổi-của-tester-và-nhật-ký-theo-dõi)
7. [Xác nhận rà soát và phê duyệt tài liệu](#7-xác-nhận-rà-soát-và-phê-duyệt-tài-liệu)

---

## 1. Mục đích và vai trò của Tester (QA) trong kiểm soát thay đổi phạm vi

Trong dự án học phần kéo dài **12 tuần** với quỹ thời gian kiểm thử tập trung chủ yếu ở **Giai đoạn 4 (Tuần 9–10)** (`1.4.1`–`1.4.5`), mọi thay đổi về chức năng, luồng nghiệp vụ, thiết bị phần cứng hay tiêu chí nghiệm thu đều có thể làm tăng đột biến số lượng Test Cases, phá vỡ dữ liệu kiểm thử hoặc gây trễ mốc Pilot Test. Với vai trò **QA độc lập** trong nhóm `nhom4-66httt1`, Tester thực hiện 04 nhiệm vụ trọng tâm trong kiểm soát thay đổi phạm vi:

1. **Đánh giá tính kiểm chứng được (Testability Gate):** Không chấp nhận yêu cầu thay đổi mơ hồ, thiếu điều kiện đúng/sai rõ ràng hoặc không đo lường được bằng kịch bản kiểm thử và tiêu chí nghiệm thu.
2. **Bảo vệ ngưỡng chất lượng cam kết (`MT1`–`MT5`):** Giám sát để mọi thay đổi không âm thầm hạ thấp độ chính xác nhận diện khuôn mặt (`≥ 90%`), tỷ lệ xác thực vân tay (`≥ 95%`), hay tính toàn vẹn dữ liệu báo cáo (`khớp 100% CSDL`).
3. **Định lượng nỗ lực kiểm thử và lỗi hồi quy:** Cung cấp số liệu giờ công viết Test Cases, chuẩn bị dữ liệu mẫu, chạy test chức năng và chạy kiểm thử hồi quy (Regression) cho Hội đồng CCB trước khi quyết định duyệt CR.
4. **Chốt cổng nghiệm thu đầu ra (QA Sign-off):** Là một trong hai vai trò trực tiếp thực hiện Bước 6 của quy trình CR (`R: QA, BA` theo tệp `04`), chỉ xác nhận đóng CR khi thay đổi đã vượt qua kiểm thử và không làm hỏng các phân hệ đang ổn định.

### Nguyên tắc bất biến dưới góc độ QA

- **Không có CR được duyệt – Không đưa vào phạm vi nghiệm thu:** Mọi tính năng mới hoặc thay đổi luồng nghiệp vụ chưa có mã `CR-XXX` ở trạng thái *Chấp thuận* sẽ không được viết Test Case chính thức và không được tính vào kết quả hoàn thành sản phẩm.
- **Chặn "Gold Plating" ngay tại pha test:** Nếu phát hiện chức năng ngoài `02_tuyen_bo_pham_vi.md` xuất hiện trong bản dựng tích hợp (`1.3.7`), Tester lập tức ghi nhận lỗi sai lệch phạm vi (*Scope Deviation*) để `PM` xử lý.
- **Giữ nguyên kỷ luật bảo mật dữ liệu sinh trắc học:** Mọi thay đổi liên quan đến tập ảnh khuôn mặt hoặc mẫu vân tay thử nghiệm đều phải kiểm tra lại điều kiện đồng thuận và nguyên tắc **không đưa dữ liệu sinh trắc học thật lên GitHub**.

---

## 2. Đường cơ sở phạm vi phục vụ kiểm thử (Test-Aligned Scope Baseline)

### 2.1. Ma trận ánh xạ Phạm vi – Tiêu chí nghiệm thu – Phạm vi kiểm thử (Baseline RTM)

Bảng dưới đây đồng bộ giữa **Mục tiêu (`01`)**, **Phân hệ `F1`–`F9` (`02`)** *(tương ứng `P1`–`P9` trong tệp `04`)*, **Tiêu chí nghiệm thu (`02` Mục 9.1)** và **Phạm vi kiểm thử gốc** mà Tester dùng làm chuẩn đối chiếu khi có yêu cầu thay đổi:

| Mã phân hệ (`02` / `04`) | Tên phân hệ | Mục tiêu liên kết | Tiêu chí nghiệm thu gốc (Baseline) | Trọng tâm kiểm thử của QA (Baseline Test Scope) | Mức độ nhạy cảm với thay đổi |
| :-: | :--- | :-: | :--- | :--- | :-: |
| **F1** / `P1` | Quản lý sinh viên & dữ liệu sinh trắc học | `MT3`, `MT4` | CRUD sinh viên đúng đặc tả; liên kết mẫu khuôn mặt/vân tay; ghi nhận đồng thuận; *(Đề xuất: nhập CSV/Excel)*. | Test CRUD, kiểm tra ràng buộc MSV duy nhất, lọc/tìm kiếm, kiểm tra luồng đồng thuận và xử lý file CSV lỗi định dạng (nếu chốt triển khai). | **Trung bình** |
| **F2** / `P2` | Quản lý môn học và lớp học phần | `MT3`, `MT4` | CRUD môn học, lớp học phần; thêm/gỡ sinh viên không trùng lặp trong cùng lớp. | Test ràng buộc khóa ngoại, chống trùng SV trong lớp, phân công đúng giảng viên phụ trách. | **Thấp** |
| **F3** / `P3` | Quản lý tài khoản và phân quyền (RBAC) | `MT4` | Mật khẩu băm an toàn; phân tách quyền Admin và Giảng viên (GV chỉ thao tác trên lớp phụ trách). | Test đăng nhập/đăng xuất/đổi mật khẩu, kiểm tra ma trận phân quyền, test truy cập chéo trái phép giữa các giảng viên. | **Cao** |
| **F4** / `P4` | Quản lý buổi học | `MT3`, `MT4` | Quản lý trạng thái (*Chưa mở / Đang mở điểm danh / Đã đóng*); chỉ điểm danh tự động khi *Đang mở*; *(Đề xuất: ngưỡng đi muộn)*. | Test chuyển trạng thái buổi học, test chặn điểm danh khi buổi học chưa mở hoặc đã đóng, kiểm tra biên thời gian đi muộn. | **Trung bình** |
| **F5** / `P5` | Điểm danh bằng nhận dạng khuôn mặt | `MT1` | Độ chính xác **≥ 90%** *(đề xuất)* trên tập dữ liệu kiểm thử; chống ghi trùng trong cùng buổi; gợi ý chuyển vân tay khi thất bại. | Test đăng ký ảnh (1 khuôn mặt rõ nét, từ chối ảnh lỗi), đo Accuracy/FAR/FRR trên tập mẫu đa điều kiện ánh sáng/góc nhìn, test chống điểm danh đúp. | **Rất cao** |
| **F6** / `P6` | Xác thực bằng vân tay | `MT2` | Tỷ lệ xác thực thành công **≥ 95%** *(đề xuất)*; hỗ trợ luồng thay thế khi khuôn mặt lỗi; có lớp mô phỏng dự phòng nếu chậm phần cứng. | Test đăng ký & đối chiếu vân tay qua SDK thiết bị thật (hoặc tách lớp test logic Simulator + test thiết bị thật khi có hàng), test luồng fallback từ F5 sang F6. | **Rất cao** |
| **F7** / `P7` | Theo dõi và quản lý kết quả điểm danh | `MT3` | Lưu đủ: SV, Lớp, Buổi, Thời gian, Trạng thái, Phương thức (`Khuôn mặt`/`Vân tay`/`Thủ công`); sửa thủ công có lý do và lưu vết *(đề xuất)*. | Test cập nhật real-time trong phiên, kiểm tra bắt buộc nhập lý do khi sửa ngoại lệ, đối chiếu dữ liệu lưu xuống CSDL. | **Trung bình** |
| **F8** / `P8` | Thống kê và báo cáo | `MT3`, `MT4` | Thống kê theo buổi, theo lớp, theo SV; xuất báo cáo **khớp 100% số liệu CSDL**; *(Đề xuất: cảnh báo vắng ≥ 20%, định dạng `.xlsx`/`.csv`/`.pdf`)*. | Test công thức tổng hợp tỷ lệ chuyên cần, test đối chiếu từng dòng dữ liệu xuất ra so với truy vấn CSDL gốc, test cảnh báo ngưỡng vắng. | **Trung bình** |
| **F9** / `P9` | Chức năng quản trị hệ thống | `MT4` | Cấu hình ngưỡng nhận diện/thời gian; kiểm tra kết nối camera & đầu đọc vân tay; *(Đề xuất: Audit Log)*. | Test thay đổi tham số cấu hình và tác động sang F4/F5/F6, test thông báo ngắt kết nối phần cứng, kiểm tra ghi Audit Log (nếu chốt). | **Cao** |

### 2.2. Ranh giới loại trừ kiểm thử (Out-of-Scope Boundary)

Tester căn cứ trực tiếp Mục 5 của `02_tuyen_bo_pham_vi.md` để từ chối tiếp nhận yêu cầu kiểm thử hoặc yêu cầu lập **CR Mức 3 (có sự đồng ý của GVHD)** nếu đề xuất chạm vào các hạng mục sau:

- Ứng dụng di động (iOS/Android) hoặc cổng đăng nhập riêng cho sinh viên tự xem lịch/xin nghỉ phép.
- Nhận diện qua camera giám sát toàn phòng (CCTV) suốt buổi học hoặc phân tích hành vi/cảm xúc.
- Chống giả mạo sinh trắc học 3D Liveness / hồng ngoại phần cứng chuyên dụng.
- Tích hợp API với hệ thống Quản lý đào tạo, LMS, ERP, SSO hoặc cửa từ/RFID/SMS/Zalo OA.
- Chấm công giảng viên, tính điểm rèn luyện, kiểm thử chịu tải quy mô hàng nghìn người dùng đồng thời.

---

## 3. Quy trình kiểm soát thay đổi phạm vi gắn cổng kiểm thử (QA Gate)

Quy trình dưới đây kế thừa nguyên vẹn **06 bước** và thẩm quyền **CCB (Mức 1 / Mức 2 / Mức 3)** tại Mục 5.3 và Mục 6 của `04_raci_va_kiem_soat_pham_vi.md`, bổ sung các **điểm kiểm soát bắt buộc của Tester (QA)** ở từng bước:

```mermaid
flowchart TD
    B1["Bước 1: Ghi nhận CR-XXX\n(Người đề xuất & PM)"] --> B2["Bước 2: Sàng lọc sơ bộ & Testability\n(PM + BA + QA kiểm tra Out-of-Scope/đo lường)"]
    B2 --> C1{"Đủ thông tin &\nkiểm chứng được?"}
    C1 -- "Không" --> R1["Trả lại bổ sung tiêu chí chấp nhận\n(Chưa phân tích tác động)"]
    C1 -- "Có" --> B3["Bước 3: Đánh giá tác động đa chiều\n(QA chấm điểm Chất lượng/Test & Bảo mật;\nBA + DEV đánh giá nghiệp vụ/kỹ thuật)"]
    B3 --> B4["Bước 4: Thẩm định & Phê duyệt CCB\n(Mức 1: PM | Mức 2: CCB ≥4/5 | Mức 3: GVHD)"]
    B4 --> C2{"Quyết định CCB?"}
    C2 -- "Từ chối / Hoãn" --> R2["Đóng/Hoãn CR trong Change Log\n(QA không cập nhật Test Baseline)"]
    C2 -- "Chấp thuận / Có điều kiện" --> B5["Bước 5: Cập nhật Baseline & Triển khai\n(BA/PM cập nhật 02, 03, 04;\nQA cập nhật Test Plan, Test Cases, Test Data)"]
    B5 --> B6["Bước 6: Kiểm chứng & Đóng CR (QA Gate)\n(QA test chức năng mới + Regression + Kiểm tra MT1–MT5)"]
    B6 --> C3{"Đạt 100% tiêu chí\nCR & không lỗi hồi quy?"}
    C3 -- "Chưa đạt" --> F1["Mở Bug Log gắn mã CR-XXX\nTrả về DEV sửa lỗi & Retest"]
    F1 --> B6
    C3 -- "Đạt" --> END["QA & BA ký xác nhận (Sign-off)\nPM đóng CR (Closed) trong Change Log"]
```

### Bảng trách nhiệm và cổng kiểm soát của Tester theo 06 bước

| Bước | Tên bước (theo tệp `04`) | Hoạt động cụ thể của Tester (QA) | Tiêu chí cổng kiểm soát (QA Gate) | Đầu ra của QA |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Đề xuất & Ghi nhận** | Nhận thông báo `CR-XXX` từ `PM`; rà xem đề xuất có ảnh hưởng trực tiếp tới gói công việc `1.4.1`–`1.4.5` hoặc dữ liệu mẫu `1.3.1` hay không. | Phiếu CR phải ghi rõ mã phân hệ (`F1`–`F9`) hoặc mã WBS bị ảnh hưởng. | Ghi nhận theo dõi ban đầu. |
| **2** | **Sàng lọc sơ bộ** | Phối hợp `BA` kiểm tra tính **đo lường được (Testability)** của đề xuất: nếu chấp thuận thì kiểm thử thế nào, thế nào là đạt/không đạt. | Không chuyển sang Bước 3 nếu CR chỉ mô tả chung chung (ví dụ *"làm nhận diện tốt hơn"*) mà không có ngưỡng/điều kiện kiểm thử cụ thể. | Ý kiến xác nhận Testability hoặc yêu cầu làm rõ. |
| **3** | **Đánh giá tác động** | Thực hiện **QA Impact Analysis** (theo Mục 4): ước lượng số Test Cases thêm/sửa, nhu cầu dữ liệu sinh trắc học mới, mức độ Regression và ảnh hưởng lên `MT1`, `MT2`, `MT5`. | Bắt buộc điền đủ điểm (1–3) cho chiều **Chất lượng & Kiểm thử** và **Rủi ro & Bảo mật**; đề xuất điều kiện cắt giảm hoặc tách giai đoạn nếu vượt tải Tuần 9–10. | Phụ lục *Đánh giá tác động kiểm thử* trên phiếu `CR-XXX`. |
| **4** | **Thẩm định & Phê duyệt** | Tham gia biểu quyết trong Hội đồng CCB (đặc biệt với CR **Mức 2** cần ≥ 4/5 thành viên đồng thuận). Nếu CR tác động tới ngưỡng `MT1`/`MT2`, Pilot Test `MT5` hoặc dùng mô phỏng khi bảo vệ, QA phải bỏ phiếu yêu cầu nâng lên **Mức 3 trình GVHD**. | Không được duyệt CR Mức 1/2 nếu CR đó làm thay đổi tiêu chí nghiệm thu cấp mục tiêu (`MT1`–`MT5`). | Phiếu biểu quyết & yêu cầu điều kiện kiểm thử đi kèm (nếu *Chấp thuận có điều kiện*). |
| **5** | **Cập nhật Baseline & Triển khai** | Ngay sau khi CR được duyệt: cập nhật danh sách Test Cases (`1.4.1`), bổ sung dữ liệu test nếu cần (`1.3.1`), gắn thẻ các Test Case bị ảnh hưởng vào danh sách chạy Regression (`1.4.4`). | `DEV` phải thông báo commit gắn mã `CR-XXX` và mô tả rõ vùng code thay đổi để QA khoanh vùng kiểm thử hồi quy. | Bộ Test Cases & Regression Suite cập nhật theo phiên bản Baseline mới. |
| **6** | **Kiểm chứng & Đóng CR** | Thực thi kiểm thử tính năng theo CR + kiểm thử hồi quy các phân hệ liên quan; đối chiếu số liệu CSDL/độ chính xác; kiểm tra không vi phạm bảo mật GitHub. | 100% Test Case của CR đạt `Pass`; **0 lỗi Blocker/Critical**; các phân hệ liên quan không phát sinh lỗi hồi quy; hoàn thành Checklist tại Mục 6.2. | Biên bản/Checklist xác nhận `QA Sign-off` để `PM` đóng `Closed`. |

---

## 4. Khung đánh giá tác động kiểm thử và hồi quy (QA Impact Analysis)

Để hỗ trợ Bước 3 của quy trình CR trong `04_raci_va_kiem_soat_pham_vi.md` có căn cứ định lượng thay vì ước lượng cảm tính, Tester áp dụng khung chấm điểm và ước lượng dưới đây.

### 4.1. Chi tiết thang điểm QA cho Ma trận tác động (tệp `04` Mục 6.3)

| Mức điểm | Chiều 4: Chất lượng & Kiểm thử | Chiều 5: Rủi ro & Bảo mật dữ liệu (góc độ QA) | Ngưỡng giờ công kiểm thử ước tính |
| :-: | :--- | :--- | :---: |
| **1 – Thấp** | Chỉ sửa/thêm ≤ 5 Test Cases trong 01 phân hệ; không đổi dữ liệu test; không chạm logic chấm công/sinh trắc học; Regression cục bộ trên 01 màn hình. | Không đụng tới dữ liệu sinh trắc học, phân quyền `F3` hay file nhạy cảm trên GitHub. | **≤ 4 giờ** *(~0.5 ngày công)* |
| **2 – Trung bình** | Cần viết/sửa 6–15 Test Cases hoặc liên quan 2–3 phân hệ; cần tạo lại một phần dữ liệu mẫu; cần kiểm thử tích hợp luồng chính (`F4`–`F7` hoặc Adapter/Simulator `F6`). | Có chỉnh sửa luồng xử lý dữ liệu sinh trắc học/mật khẩu/Audit Log nhưng kiểm soát được bằng môi trường test nội bộ. | **4–12 giờ** *(0.5–1.5 ngày công)* |
| **3 – Cao** | Viết/sửa > 15 Test Cases; phải thu thập lại bộ ảnh khuôn mặt/mẫu vân tay (`1.3.1`); ảnh hưởng trực tiếp ngưỡng `MT1` (≥ 90%), `MT2` (≥ 95%); hoặc buộc chạy lại toàn bộ Regression & Pilot Test (`1.4.5`). | Nguy cơ lộ ảnh/mẫu vân tay thật lên repo; thay đổi làm mất tính khách quan của tập kiểm thử hoặc không kịp hoàn tất test trước Tuần 11. | **> 12 giờ** *(> 1.5 ngày công)* |

### 4.2. Ma trận khoanh vùng Kiểm thử Hồi quy (Regression Scope Matrix)

Khi một phân hệ bị thay đổi qua CR, Tester sử dụng bảng phụ thuộc sau để xác định các phân hệ bắt buộc phải kiểm thử hồi quy cùng lúc:

| Phân hệ thay đổi qua CR | Phân hệ phụ thuộc bắt buộc phải chạy Regression | Lý do phụ thuộc nghiệp vụ / kỹ thuật |
| :--- | :--- | :--- |
| **F1** (Sinh viên & Sinh trắc học) | `F2`, `F5`, `F6`, `F7`, `F8` | Thay đổi hồ sơ hoặc định dạng liên kết mẫu sinh trắc ảnh hưởng trực tiếp tới gán lớp, đối chiếu khuôn mặt/vân tay và thống kê. |
| **F2** (Môn học & Lớp học phần) | `F3`, `F4`, `F7`, `F8` | Thay đổi danh sách lớp/giảng viên phụ trách ảnh hưởng quyền xem lớp (`F3`), tạo buổi (`F4`) và báo cáo tổng hợp (`F8`). |
| **F3** (Tài khoản & Phân quyền) | Toàn bộ `F1`–`F9` *(luồng truy cập)* | Mọi thao tác nghiệp vụ của Admin và Giảng viên đều đi qua lớp kiểm tra quyền (`RBAC`). |
| **F4** (Quản lý buổi học) | `F5`, `F6`, `F7`, `F8` | Trạng thái *Đang mở điểm danh* và ngưỡng đi muộn quyết định việc `F5`/`F6` có được ghi nhận hay không và trạng thái lưu ở `F7`/`F8`. |
| **F5** (Điểm danh khuôn mặt) | `F4`, `F6` *(fallback)*, `F7`, `F9` | Ngưỡng nhận diện (`F9`), trạng thái buổi (`F4`), chuyển tiếp sang vân tay khi lỗi (`F6`) và chống ghi trùng (`F7`). |
| **F6** (Xác thực vân tay) | `F4`, `F5`, `F7`, `F9` | Giao tiếp phần cứng/Simulator (`F9`), xác thực thay thế cho `F5` và ghi phương thức `Vân tay` ở `F7`. |
| **F7** (Kết quả điểm danh) | `F5`, `F6`, `F8`, `F9` *(Audit Log)* | Thay đổi trạng thái/ngoại lệ thủ công tác động thẳng tới số liệu thống kê `F8` và nhật ký thao tác `F9`. |
| **F8** (Thống kê & Báo cáo) | `F7` | Kiểm tra đối khớp 100% giữa dữ liệu ghi nhận tại `F7` và file/bảng xuất ra tại `F8`. |
| **F9** (Quản trị hệ thống) | `F3`, `F4`, `F5`, `F6` | Thay đổi cấu hình ngưỡng nhận diện, thời gian đi muộn hoặc trạng thái thiết bị tác động trực tiếp tới luồng vận hành. |

### 4.3. Điều kiện QA đề xuất kích hoạt Escalate Mức 3 (Trình GVHD)

Tester có trách nhiệm kiến nghị `PM` đưa CR lên **Mức 3 – Trình Giảng viên hướng dẫn (Đỗ Oanh Cường)** ngay lập tức nếu xuất hiện bất kỳ dấu hiệu nào sau đây:
1. CR làm điều chỉnh hoặc hạ thấp ngưỡng nghiệm thu `MT1` (`< 90%`), `MT2` (`< 95%`), hoặc giảm quy mô Pilot Test `MT5` (`< 01 lớp/nhóm SV mẫu`).
2. CR phát sinh vào **Tuần 9–12** với nỗ lực kiểm thử > 1.5 ngày công, đe dọa trực tiếp mốc đóng băng mã nguồn trước khi bảo vệ.
3. Không kịp có thiết bị đọc vân tay vật lý đến trước buổi nghiệm thu cuối kỳ, dẫn tới phải dùng Simulator thay cho kiểm chứng phần cứng thật.
4. CR mở rộng phạm vi sang các mục **Out-of-Scope** (ví dụ thêm cổng đăng nhập cho sinh viên hoặc điểm danh 2 lượt Check-in/Check-out).

---

## 5. Kiểm soát sai lệch phạm vi, Gold Plating và biến động giả định

### 5.1. Quy trình xử lý khi Tester phát hiện sai lệch phạm vi (Scope Deviation / Gold Plating)

Trong quá trình kiểm thử tích hợp (`1.3.7` hoặc `1.4.2`), nếu Tester phát hiện một trong các tình huống:
- **Gold Plating:** `DEV` tự ý thêm chức năng/nút bấm/báo cáo ngoài `02_tuyen_bo_pham_vi.md` và không có trong Change Log.
- **Thiếu hụt phạm vi ngầm (Silent Scope Drop):** Một mục *Cốt lõi* trong `F1`–`F9` bị ẩn, bỏ qua hoặc thay bằng dữ liệu cứng (hard-code) mà chưa có CR cắt giảm.
- **Sai lệch tiêu chí nghiệm thu:** Ngưỡng cấu hình mặc định hoặc cách tính tỷ lệ chuyên cần không khớp `02_tuyen_bo_pham_vi.md`.

Tester thực hiện **03 bước xử lý**:
1. **Gắn nhãn trên Bug/Issue Log:** Tạo mục theo dõi gắn thẻ `[SCOPE-DEVIATION]` (phân biệt với bug kỹ thuật thông thường), ghi rõ vị trí màn hình/chức năng và điều khoản bị lệch trong tệp `02`.
2. **Báo cáo `PM` và `BA` trong vòng 24 giờ:**
   - Nếu là **Thiếu hụt phạm vi ngầm** → `DEV` bắt buộc bổ sung đúng theo Baseline.
   - Nếu là **Gold Plating** → `PM` quyết định **gỡ bỏ (Revert)** để giữ sạch nhánh `nhom4-66httt1`, hoặc nếu thấy thực sự cần thiết thì người đề xuất phải mở phiếu `CR-XXX` đi lại từ Bước 1 (chỉ được giữ lại sau khi CCB duyệt).
3. **Không nghiệm thu cho đến khi khép vòng xử lý:** Mọi mục `[SCOPE-DEVIATION]` chưa đóng đều tính là chưa đạt tiêu chí kiểm thử.

### 5.2. Bảng kiểm soát biến động các Giả định (`GĐ-01`–`GĐ-07` theo tệp `02`)

Tệp `02_tuyen_bo_pham_vi.md` (Mục 8) xác định **07 giả định chưa chốt (`GĐ-01`–`GĐ-07`)** *(lưu ý: tệp `04` mục `1.2.1` ghi nhầm là `GĐ-01`–`GĐ-08`, cần hiệu chỉnh đồng bộ về `GĐ-01`–`GĐ-07` khi rà soát WBS)*. Dưới đây là ngưỡng kích hoạt CR và tác động kiểm thử tương ứng mà Tester theo dõi:

| Mã giả định (`02`) | Nội dung giả định gốc | Dấu hiệu giả định bị phá vỡ (Trigger lập CR) | Phân loại CR dự kiến | Tác động trực tiếp lên công việc của Tester (QA) |
| :-: | :--- | :--- | :---: | :--- |
| **GĐ-01** | Triển khai Web/Desktop cục bộ/LAN tại 01 máy trạm. | Yêu cầu chạy đa phòng học qua Internet hoặc truy cập thiết bị USB từ xa qua trình duyệt. | **Mức 3** | Phải bổ sung kịch bản kiểm thử mạng, độ trễ truyền ảnh, tương thích trình duyệt/quyền camera từ xa. |
| **GĐ-02** | Đầu đọc vân tay vật lý kịp có ở Giai đoạn 2–3 và tương thích SDK. | Chậm thiết bị ở Giai đoạn 3 (cần Simulator tạm thời) hoặc không có thiết bị thật tới Tuần 9–10. | **Mức 2** *(tạm thời)* / **Mức 3** *(đến nghiệm thu)* | Phải tách bộ Test Case logic (trên Simulator) và bộ Test Case phần cứng thật để đo `MT2 ≥ 95%`; không thể tự xác nhận `MT2` nếu thiếu phần cứng thật. |
| **GĐ-03** | Sinh viên không cần tài khoản đăng nhập hệ thống. | Yêu cầu thêm cổng đăng nhập cho sinh viên xem chuyên cần / gửi đơn xin nghỉ. | **Mức 3** | Phát sinh thêm toàn bộ bộ Test Case phân quyền vai trò thứ 3 (`Sinh viên`), giao diện mới và bảo mật phiên đăng nhập. |
| **GĐ-04** | Nhóm tự thu thập tập mẫu sinh viên tình nguyện có đồng thuận. | Thiếu người tham gia thu thập mẫu (ví dụ quá ít mẫu hoặc chỉ 1 điều kiện ánh sáng). | **Mức 2** | Kết quả đo độ chính xác `MT1`, `MT2` và Pilot Test `MT5` có nguy cơ thiếu khách quan; QA phải phối hợp `PM`/`BA` điều chỉnh kế hoạch thu thập mẫu trước Tuần 8. |
| **GĐ-05** | Điểm danh 01 lượt mỗi buổi học (Check-in). | Yêu cầu bổ sung điểm danh 2 lượt (Check-in đầu giờ + Check-out cuối giờ). | **Mức 3** | Phải viết lại toàn bộ Test Cases cho `F4`, `F5`, `F6`, `F7`, `F8` vì thay đổi logic tính *Có mặt / Vắng / Bỏ tiết* và thời lượng buổi học. |
| **GĐ-06** | Dùng stack công nghệ quen thuộc của `DEV1`/`DEV2`. | `DEV` đổi công nghệ/CSDL giữa chừng ở Tuần 5–8. | **Mức 2** hoặc **Mức 3** | Trì hoãn bàn giao bản build cho QA; QA phải cài đặt lại môi trường test và chạy lại Regression toàn hệ thống. |
| **GĐ-07** | Đủ quỹ thời gian ~12 tuần và đủ nhân lực 05 người. | Thời gian học phần rút ngắn hoặc thành viên bận lịch thi; phải cắt giảm các tính năng *Đề xuất* (nhập CSV, ngưỡng đi muộn, cảnh báo vắng 20%, Audit Log). | **Mức 2** *(cắt tính năng Đề xuất)* / **Mức 3** *(ảnh hưởng lõi)* | QA cập nhật lại danh sách Test Cases loại bỏ các mục *Đề xuất* được hoãn để tập trung 100% bảo vệ luồng cốt lõi `MT1`–`MT5`. |

### 5.3. Kiểm soát thay đổi phạm vi khi hệ thống đã xây xong (Code Freeze & Hậu bàn giao)

Khi sản phẩm đã hoàn thành phần xây dựng và tích hợp (**cuối Tuần 8 – bước vào kiểm thử tổng thể**), mọi thay đổi đều tiềm ẩn rủi ro vỡ cấu trúc CSDL, phát sinh lỗi dây chuyền và trễ hạn bảo vệ. Dưới góc nhìn Tester, kỷ luật kiểm soát thay đổi sau thời điểm này được siết chặt theo 03 trạng thái:

| Giai đoạn / Trạng thái hệ thống | Mức độ cho phép thay đổi | Quy tắc kiểm soát bắt buộc của Tester (QA) | Cách xử lý các đề xuất mới phát sinh |
| :--- | :---: | :--- | :--- |
| **1. Đóng băng tính năng (Code Freeze – Tuần 9–10)** | **Chỉ sửa lỗi (Bug Fix) & tinh chỉnh nhỏ** | Không tiếp nhận thêm tính năng mới vào bản test đang chạy Pilot (`1.4.5`). Mọi chỉnh sửa code bắt buộc gắn với mã Bug hoặc `CR` khẩn cấp đã duyệt và phải chạy lại Regression theo Mục 4.2. | Nếu đề xuất tính năng mới không mang tính *Blocker*, QA kiến nghị **Hoãn (Deferred)** để bảo vệ kết quả đo `MT1`, `MT2` và Pilot Test. |
| **2. Đóng băng phát hành (Release Freeze – Tuần 11–12)** | **Khóa phạm vi (Frozen)** | Chỉ xử lý lỗi nghiêm trọng ảnh hưởng trực tiếp tới buổi Demo/nghiệm thu (`1.5.4`) hoặc vi phạm bảo mật/quy chuẩn `.gitignore` (`1.5.3`). Sau mỗi lần sửa khẩn, QA kiểm tra nhanh (Smoke + Sanity Test) toàn bộ luồng chính. | Ghi nhận toàn bộ ý tưởng nâng cấp vào mục *Hướng phát triển* trong `baocao_doan.pdf` (`1.5.2`) thay vì sửa mã nguồn sát giờ nộp. |
| **3. Sau khi hoàn thành & bàn giao (Post-Delivery)** | **Ngoài phạm vi học phần** | Theo Mục 5.2 của tệp `02`, dự án không bao gồm vận hành Production và bảo trì thương mại sau khi kết thúc học phần QLDACNTT. | Mọi yêu cầu mở rộng (Mobile App, cổng sinh viên, chống giả mạo 3D, tích hợp LMS/SSO) được chuyển thành backlog cho giai đoạn/đề tài tiếp theo nếu nhóm tiếp tục phát triển. |

---

## 6. Biểu mẫu kiểm chứng thay đổi của Tester và nhật ký theo dõi

### 6.1. Phụ lục Đánh giá Tác động Kiểm thử (đính kèm Mục 2 Phiếu `CR-XXX` ở tệp `04`)

Khi `PM` chuyển phiếu `CR-XXX` sang Bước 3, Tester điền trực tiếp phụ lục sau để bổ sung bằng chứng cho Hội đồng CCB:

```markdown
#### PHỤ LỤC ĐÁNH GIÁ TÁC ĐỘNG KIỂM THỬ (QA IMPACT ADDENDUM) – MÃ CR: CR-XXX

- **Người đánh giá (QA):** Nguyễn Thùy Dương – MSV 2451160764
- **Ngày đánh giá:** DD/MM/YYYY
- **Phân hệ ảnh hưởng trực tiếp:** [F1–F9]
- **Phân hệ cần chạy Kiểm thử Hồi quy (theo Mục 4.2):** [...]

1. **Tác động lên hiện vật kiểm thử:**
   - Số Test Case cần viết mới: [X] | Cần cập nhật: [Y] | Cần loại bỏ/hoãn: [Z]
   - Tác động lên dữ liệu test / tập mẫu sinh trắc học: [Không / Có – mô tả rõ]
   - Điều kiện phần cứng cần thiết để test: [Webcam / Đầu đọc vân tay thật / Simulator]
2. **Tác động lên Tiêu chí nghiệm thu (Mục 9 tệp 02):**
   - Có ảnh hưởng ngưỡng MT1 (≥ 90%) / MT2 (≥ 95%) / MT5 không?: [Không / Có – giải trình]
3. **Ước lượng nỗ lực QA phát sinh:**
   - Thiết kế/sửa Test Case & Data: [...] giờ
   - Thực thi test mới & Regression: [...] giờ
   - **Tổng giờ công QA:** [...] giờ  → **Điểm QA đề xuất (Chiều 4):** [1 / 2 / 3] | **Điểm Rủi ro/Bảo mật (Chiều 5):** [1 / 2 / 3]
4. **Kiến nghị của QA:**
   - [ ] Đủ điều kiện tiếp nhận nếu được CCB duyệt
   - [ ] Đề nghị duyệt có điều kiện: [Nêu điều kiện cắt giảm hoặc mốc bàn giao code để kịp test]
   - [ ] Đề nghị nâng Mức 3 xin ý kiến GVHD / Hoãn sang sau học phần
```

### 6.2. Checklist Kiểm chứng Đóng CR (QA Verification & Sign-off Checklist)

Ở **Bước 6**, Tester chỉ ký xác nhận cho `PM` đóng `CR-XXX` khi toàn bộ các mục phù hợp dưới đây đạt trạng thái **Đạt (`[x]`)**:

| STT | Hạng mục kiểm chứng của Tester | Điều kiện đạt | Trạng thái |
| :-: | :--- | :--- | :-: |
| 1 | **Đồng bộ tài liệu Baseline** | `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md` và bộ Test Cases đã cập nhật khớp nội dung CR được duyệt. | `[ ]` |
| 2 | **Kiểm thử chức năng theo CR** | 100% Test Cases viết mới/cập nhật cho `CR-XXX` chạy đạt (`Pass`), có bằng chứng ảnh chụp/log kết quả. | `[ ]` |
| 3 | **Kiểm thử hồi quy (Regression)** | 100% phân hệ phụ thuộc (theo bảng Mục 4.2) chạy không phát sinh lỗi mới; **0 lỗi Blocker/Critical** còn mở. | `[ ]` |
| 4 | **Bảo toàn ngưỡng `MT1`–`MT5`** | Nếu CR chạm tới `F5`/`F6`/`F7`/`F8`, đã đo lại và xác nhận vẫn đạt ngưỡng `MT1 ≥ 90%`, `MT2 ≥ 95%` (hoặc ngưỡng đã được GVHD duyệt), báo cáo khớp 100% CSDL. | `[ ]` |
| 5 | **Kiểm tra an toàn dữ liệu & Git** | Commit gắn mã `CR-XXX` trên nhánh `nhom4-66httt1`, không chứa ảnh khuôn mặt/mẫu vân tay thật hay tệp bị cấm trong `.gitignore`. | `[ ]` |

### 6.3. Tình huống mẫu minh họa dưới góc nhìn Tester *(Tình huống giả định tham khảo)*

> **Ghi chú:** Các tình huống dưới đây là ví dụ giả định giúp nhóm hình dung cách QA vận hành quy trình thực tế, chưa phải CR đã phát sinh.

#### Tình huống A: Đối ứng góc nhìn QA cho `CR-000 (Minh họa)` trong tệp `04` (Chế độ Fingerprint Simulator & so khớp 1–1)

- **Bối cảnh (kế thừa tệp `04` Mục 7.2):** Thiết bị đọc vân tay vật lý về trễ 02 tuần so với kế hoạch Tuần 5; `DEV1` đề xuất bổ sung giao diện trừu tượng `FingerprintProvider`, chế độ Simulator và chuyển sang đối chiếu `1–1` theo MSV.
- **Đánh giá của Tester (QA):**
  - *Testability:* Hợp lệ vì có thể kiểm thử tách bạch 2 lớp: (1) luồng nghiệp vụ & trạng thái CSDL trên Simulator; (2) độ chính xác sinh trắc học `MT2 ≥ 95%` trên thiết bị thật.
  - *Tác động kiểm thử (2 điểm – ~6 giờ):* Cần bổ sung ~8 Test Cases cho kịch bản nhập MSV + mô phỏng thành công/thất bại/timeout, đồng thời chỉnh kịch bản `F6` từ quét trực tiếp `1–N` sang nhập MSV trước (`1–1`).
  - *Điều kiện chặn của QA (QA Gate):* Chấp thuận triển khai ở Giai đoạn 3 để không tắc tiến độ, nhưng **không được phép dùng kết quả từ Simulator để ký đạt tiêu chí `MT2 ≥ 95%`**. Nếu đến đầu **Tuần 9** vẫn chưa có thiết bị thật để chạy Test Case phần cứng, QA bắt buộc đề xuất lập CR **Mức 3** báo cáo GVHD Đỗ Oanh Cường.

#### Tình huống B: Đề xuất bổ sung điểm danh ra về (Check-out) – Phá vỡ giả định `GĐ-05`

- **Bối cảnh giả định:** Ở cuối Tuần 6, có đề xuất thêm lượt điểm danh Check-out cuối buổi học để phát hiện sinh viên bỏ tiết giữa giờ.
- **Đánh giá của Tester (QA):**
  - *Rà soát Baseline:* Mục 8 (`GĐ-05`) của tệp `02` đang giả định điểm danh 01 lượt Check-in. Bổ sung Check-out làm thay đổi cấu trúc trạng thái buổi học (`F4`), luồng camera/vân tay (`F5`, `F6`), logic tính chuyên cần (`F7`) và biểu mẫu thống kê (`F8`).
  - *Chấm điểm QA:* Chiều 4 = **3 điểm** (sửa > 20 Test Cases, phải chạy lại toàn bộ Regression cho `F4`–`F8`, phát sinh ~20 giờ công QA, nguy cơ trễ Pilot Test Tuần 9–10); Chiều 5 = **2 điểm** (tăng số lần quét sinh trắc học mẫu).
  - *Kiến nghị của QA:* Xếp **Mức 3 (Lớn)** — đề xuất **Hoãn (Deferred)** sang phiên bản nâng cấp sau học phần, hoặc nếu GVHD yêu cầu bắt buộc thực hiện thì phải cắt giảm các tính năng *Đề xuất* (nhập CSV, Audit Log, cảnh báo tự động) để bù quỹ thời gian test.

### 6.4. Sổ theo dõi kiểm chứng thay đổi của Tester (QA Verification Log)

Bảng này được QA cập nhật song song với *Scope Change Log* của `PM` tại Mục 7.3 tệp `04`:

| Mã CR | Ngày nhận đánh giá | Phân loại | Số TC mới / sửa | Phạm vi Regression | Kết quả test CR | Kết quả Regression | Trạng thái QA Sign-off | Ngày ký |
| :-: | :-: | :-: | :-: | :--- | :-: | :-: | :-: | :-: |
| *(Chưa phát sinh)* | — | — | — | *Baseline đang ở giai đoạn khởi tạo (Task 01); chưa có CR sau chốt phạm vi.* | — | — | — | — |

---

## 7. Xác nhận rà soát và phê duyệt tài liệu

### 7.1. Nhật ký phiên bản tài liệu

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi | Trạng thái |
| :-: | :-: | :--- | :--- | :--- |
| `v1.0` | 07/12/2026 | Nguyễn Thùy Dương (QA – MSV `2451160764`) | Khởi tạo tài liệu Kiểm soát thay đổi phạm vi dưới góc nhìn Tester: ma trận Baseline RTM, cổng kiểm soát QA ở 6 bước CR, khung chấm điểm tác động QA & Regression, kiểm soát Gold Plating/giả định `GĐ-01`–`GĐ-07` và bộ biểu mẫu QA Sign-off. | Đã cập nhật lên `v1.1` |
| `v1.1` | 07/12/2026 | Nguyễn Thùy Dương (QA – MSV `2451160764`) | Cập nhật tiêu đề nhiệm vụ `Task 05` và bổ sung **Mục 5.3** quy định kiểm soát thay đổi phạm vi theo mốc đóng băng hệ thống khi đã xong mã nguồn (Code Freeze, Release Freeze và Hậu bàn giao). | **Dự thảo (Draft)** – *Chờ nhóm rà soát chéo & đồng bộ tệp 03* |

### 7.2. Bảng xác nhận rà soát nội bộ nhóm `nhom4-66httt1`

| STT | Họ và tên | MSV | Vai trò | Trạng thái rà soát | Ngày xác nhận | Nội dung rà soát chính |
| :-: | :--- | :-: | :-: | :-: | :-: | :--- |
| 1 | Nguyễn Huy Hoàng | `2451160780` | PM | *[Chờ xác nhận]* | — | Rà soát ngưỡng Escalate lên Mức 3 và đồng bộ Change Log |
| 2 | Nguyễn Thị Ngọc Khánh | `2451160797` | BA | *[Chờ xác nhận]* | — | Đối chiếu ma trận `F1`–`F9`, giả định `GĐ-01`–`GĐ-07` và tiêu chí nghiệm thu tệp `02` |
| 3 | Nguyễn Đăng Quyền | `2451160818` | DEV1 | *[Chờ xác nhận]* | — | Rà soát điều kiện kiểm thử phần cứng vân tay/khuôn mặt và Simulator |
| 4 | Nguyễn Duy Kiên | `2451160799` | DEV2 | *[Chờ xác nhận]* | — | Đối chiếu khớp quy trình 06 bước CR và phân công RACI tại tệp `04` |
| 5 | Nguyễn Thùy Dương | `2451160764` | QA | **Đã hoàn thiện bản thảo** | 07/12/2026 | Người soạn thảo chính tệp `05` (góc nhìn Tester) |
| 6 | Đỗ Oanh Cường | — | GVHD | *[Chờ góp ý/duyệt]* | — | Tham chiếu và phê duyệt các mốc/thay đổi Mức 3 (nếu phát sinh) |
