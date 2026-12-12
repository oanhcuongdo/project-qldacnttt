# 02. TUYÊN BỐ PHẠM VI DỰ ÁN (PROJECT SCOPE STATEMENT)

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)- 66HTTT1
- **Nhóm:** `nhom4-66httt1` (Lớp học phần: `66HTTT1`)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Dự án:** `01-nckh` – Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay *(Xây dựng hệ thống quản lý điểm danh sinh viên sử dụng công nghệ nhận dạng khuôn mặt và xác thực vân tay)*
- **Nhiệm vụ:** Task 01 – Tuyên bố phạm vi dự án
- **Người phụ trách tệp:** Nguyễn Thị Ngọc Khánh (BA) – MSV `2451160797`
- **Tài liệu liên quan & kế thừa:**
  - `01_tong_quan_va_muc_tieu.md` (Bối cảnh bài toán, mục tiêu SMART `MT1`–`MT5`, mốc tiến độ dự kiến, bên liên quan và rủi ro ban đầu)
  - `nhom4-66httt1/danhsachnhom.md` (Thông tin thành viên, vai trò và cấu trúc thư mục bàn giao)
  - `README.md` (Quy chuẩn quản lý nhánh Git và nộp bài của học phần)
- **Trạng thái tài liệu:** `v1.1 – Dự thảo (Draft)` *(Chờ nhóm rà soát, chốt các giả định và trình giảng viên hướng dẫn phê duyệt)*

> **Nguyên tắc biên soạn:** Tài liệu này **kế thừa trực tiếp** bối cảnh, phân tích vấn đề, bảng mục tiêu SMART, lộ trình dự kiến và danh sách bên liên quan đã thống nhất tại `01_tong_quan_va_muc_tieu.md` (không lặp lại nội dung của tệp `01`), tập trung xác lập ranh giới **Product Scope vs. Project Scope**, **In Scope vs. Out of Scope**, chi tiết hóa **Deliverables**, **Ràng buộc**, **Giả định**, **Tiêu chí nghiệm thu** và **Cơ chế kiểm soát thay đổi phạm vi**. Các thông số kỹ thuật hoặc nghiệp vụ chưa được nhóm chốt chính thức được đánh dấu rõ là **Đề xuất** hoặc **Giả định**.

---

## Mục lục

1. [Mục tiêu dự án và ánh xạ phạm vi](#1-mục-tiêu-dự-án-và-ánh-xạ-phạm-vi)
2. [Phân biệt Phạm vi sản phẩm và Phạm vi dự án](#2-phân-biệt-phạm-vi-sản-phẩm-và-phạm-vi-dự-án)
3. [Phạm vi sản phẩm (Product Scope – In Scope)](#3-phạm-vi-sản-phẩm-product-scope--in-scope)
   - [3.1. Các phân hệ chức năng cốt lõi](#31-các-phân-hệ-chức-năng-cốt-lõi)
   - [3.2. Yêu cầu phi chức năng và giới hạn đặc tính sản phẩm](#32-yêu-cầu-phi-chức-năng-và-giới-hạn-đặc-tính-sản-phẩm)
4. [Phạm vi dự án (Project Scope – In Scope)](#4-phạm-vi-dự-án-project-scope--in-scope)
5. [Ngoài phạm vi dự án (Out of Scope) và Giới hạn](#5-ngoài-phạm-vi-dự-án-out-of-scope-và-giới-hạn)
   - [5.1. Các chức năng không triển khai](#51-các-chức-năng-không-triển-khai)
   - [5.2. Công việc không thuộc trách nhiệm của nhóm](#52-công-việc-không-thuộc-trách-nhiệm-của-nhóm)
   - [5.3. Giới hạn về thiết bị, hạ tầng và tích hợp bên ngoài](#53-giới-hạn-về-thiết-bị-hạ-tầng-và-tích-hợp-bên-ngoài)
6. [Sản phẩm bàn giao (Deliverables)](#6-sản-phẩm-bàn-giao-deliverables)
7. [Các ràng buộc của dự án (Constraints)](#7-các-ràng-buộc-của-dự-án-constraints)
8. [Các giả định của dự án (Assumptions)](#8-các-giả-định-của-dự-án-assumptions)
9. [Tiêu chí nghiệm thu cụ thể (Acceptance Criteria)](#9-tiêu-chí-nghiệm-thu-cụ-thể-acceptance-criteria)
   - [9.1. Tiêu chí nghiệm thu sản phẩm](#91-tiêu-chí-nghiệm-thu-sản-phẩm)
   - [9.2. Tiêu chí nghiệm thu hồ sơ dự án và quy chuẩn học phần](#92-tiêu-chí-nghiệm-thu-hồ-sơ-dự-án-và-quy-chuẩn-học-phần)
10. [Phê duyệt và kiểm soát phạm vi (Scope Governance)](#10-phê-duyệt-và-kiểm-soát-phạm-vi-scope-governance)

---

## 1. Mục tiêu dự án và ánh xạ phạm vi

Bối cảnh bài toán thực tiễn (khắc phục việc tốn thời gian điểm danh, điểm danh hộ, dữ liệu giấy rời rạc và khó thống kê) cùng định nghĩa chi tiết 05 mục tiêu SMART (`MT1`–`MT5`) đã được trình bày tại Mục 2 và Mục 3 của tệp `01_tong_quan_va_muc_tieu.md`.

Ở cấp độ phạm vi, dự án hướng tới mục tiêu cốt lõi là **xây dựng và chạy thử nghiệm thành công một hệ thống điểm danh đa phương thức sinh trắc học (khuôn mặt làm kênh chính, vân tay làm kênh xác thực bổ sung/thay thế)** trên quy mô lớp học/nhóm sinh viên mẫu. Bảng dưới đây ánh xạ các mục tiêu đã thống nhất sang ranh giới phạm vi thực hiện:

| Mã mục tiêu (theo tệp `01`) | Trọng tâm mục tiêu | Phân hệ / Công việc In-Scope tương ứng | Đầu ra kiểm chứng phạm vi |
| :-: | :--- | :--- | :--- |
| **MT1** | Nhận diện khuôn mặt qua camera để điểm danh *(đề xuất độ chính xác ≥ 90%)* | Phân hệ Quản lý sinh trắc học & Điểm danh khuôn mặt; chuẩn bị tập ảnh mẫu thử nghiệm | Module nhận diện khuôn mặt + Báo cáo đo độ chính xác |
| **MT2** | Xác thực vân tay làm phương án thứ hai *(đề xuất tỷ lệ thành công ≥ 95%)* | Phân hệ Xác thực vân tay qua thiết bị đọc/SDK (kèm chế độ mô phỏng dự phòng nếu chậm thiết bị) | Module xác thực vân tay + Kết quả kiểm thử tích hợp |
| **MT3** | Quản lý dữ liệu điểm danh tập trung và xuất báo cáo | CSDL tập trung; Phân hệ Lớp học, Buổi học, Kết quả điểm danh, Thống kê & Báo cáo | Lược đồ CSDL + Chức năng tra cứu & xuất báo cáo theo lớp/buổi |
| **MT4** | Giao diện trực quan cho giảng viên và quản trị viên | Phân hệ Tài khoản/Phân quyền và Giao diện vận hành toàn luồng nghiệp vụ | Giao diện Web/Desktop *(chờ chốt nền tảng)* cho GV & Quản trị viên |
| **MT5** | Kiểm thử toàn diện và chạy thử nghiệm thực tế | Lập kế hoạch/kịch bản kiểm thử; chạy thử tối thiểu 01 lớp hoặc nhóm sinh viên mẫu | Test Cases, Test Report và Biên bản chạy thử nghiệm |

---

## 2. Phân biệt Phạm vi sản phẩm và Phạm vi dự án

Để tránh nhầm lẫn giữa **tính năng phần mềm** và **khối lượng công việc của nhóm**, hai khái niệm phạm vi được tách bạch như sau:

| Tiêu chí | Phạm vi sản phẩm (Product Scope) | Phạm vi dự án (Project Scope) |
| :--- | :--- | :--- |
| **Định nghĩa** | Tập hợp các phân hệ chức năng, luồng nghiệp vụ và đặc tính chất lượng của phần mềm điểm danh bằng khuôn mặt & vân tay cần bàn giao. | Toàn bộ công việc quản lý, phân tích, thiết kế, thu thập dữ liệu mẫu, lập trình, kiểm thử, lập tài liệu và báo cáo mà `nhom4-66httt1` phải thực hiện để tạo ra sản phẩm đó. |
| **Trọng tâm quản lý** | *"Hệ thống làm được những gì và đạt ngưỡng chất lượng nào?"* | *"Nhóm phải làm những đầu việc gì, giao những hồ sơ/mã nguồn nào?"* |
| **Căn cứ đối chiếu** | Mục 3 & Mục 9.1 của tài liệu này; tài liệu đặc tả yêu cầu (SRS) ở giai đoạn sau. | Mục 4, Mục 6 & Mục 9.2 của tài liệu này; WBS và kế hoạch tiến độ của nhóm. |

---

## 3. Phạm vi sản phẩm (Product Scope – In Scope)

Sản phẩm của dự án là hệ thống phần mềm hỗ trợ 02 nhóm người dùng vận hành trực tiếp là **Giảng viên giảng dạy** và **Quản trị viên hệ thống** (trong khi **Sinh viên** là đối tượng đăng ký mẫu sinh trắc học và thực hiện điểm danh tại buổi học).

### 3.1. Các phân hệ chức năng cốt lõi

| Mã | Phân hệ chức năng | Phạm vi tính năng chi tiết (In Scope) | Mức độ xác nhận |
| :-: | :--- | :--- | :---: |
| **F1** | **Quản lý sinh viên & dữ liệu sinh trắc học** | - Quản lý hồ sơ sinh viên (MSV duy nhất, họ tên, lớp sinh hoạt, email, trạng thái học tập); tìm kiếm, lọc, thêm/sửa/vô hiệu hóa.<br>- *(Đề xuất)* Nhập danh sách sinh viên từ tệp CSV/Excel.<br>- Liên kết hồ sơ sinh viên với dữ liệu mẫu khuôn mặt và mẫu vân tay; ghi nhận trạng thái đồng thuận thu thập dữ liệu sinh trắc học. | Cốt lõi (theo `01`) / Nhập CSV là *Đề xuất* |
| **F2** | **Quản lý môn học và lớp học phần** | - Quản lý danh mục môn học (mã môn, tên môn, số tín chỉ).<br>- Quản lý lớp học phần (mã lớp học phần, môn học, học kỳ, giảng viên phụ trách).<br>- Quản lý danh sách sinh viên thuộc lớp học phần (thêm/gỡ sinh viên, chống trùng lặp trong cùng lớp). | Cốt lõi |
| **F3** | **Quản lý tài khoản và phân quyền (RBAC)** | - Đăng nhập, đăng xuất, đổi mật khẩu (mật khẩu lưu dạng băm an toàn).<br>- Phân quyền theo 02 vai trò vận hành chính:<br>  + **Quản trị viên:** Quản lý tài khoản, danh mục đào tạo, hồ sơ sinh viên, cấu hình hệ thống & thiết bị.<br>  + **Giảng viên:** Quản lý buổi học, mở phiên điểm danh, theo dõi/xử lý ngoại lệ và xuất báo cáo cho các lớp được phân công. | Cốt lõi (theo `MT4`) |
| **F4** | **Quản lý buổi học** | - Tạo, cập nhật, hủy buổi học thuộc lớp học phần (ngày học, giờ bắt đầu – kết thúc, trạng thái: *Chưa mở / Đang mở điểm danh / Đã đóng*).<br>- Chỉ cho phép ghi nhận điểm danh tự động khi buổi học ở trạng thái *Đang mở điểm danh*.<br>- *(Đề xuất)* Cấu hình ngưỡng thời gian phân biệt *Có mặt đúng giờ* và *Đi muộn*. | Cốt lõi / Ngưỡng đi muộn là *Đề xuất* |
| **F5** | **Điểm danh bằng nhận dạng khuôn mặt** | - **Đăng ký mẫu:** Thu ảnh khuôn mặt (từ camera hoặc ảnh mẫu có kiểm soát), kiểm tra chất lượng cơ bản (phát hiện 1 khuôn mặt rõ nét), trích xuất vector đặc trưng lưu vào hệ thống.<br>- **Điểm danh:** Nhận luồng ảnh từ camera trong buổi học đang mở, đối chiếu với danh sách sinh viên của lớp đó theo ngưỡng tin cậy cấu hình.<br>- Tự động ghi nhận phương thức `Khuôn mặt` và chống ghi trùng trong cùng buổi; thông báo gợi ý chuyển sang vân tay nếu không nhận diện được. | Cốt lõi (theo `MT1`) |
| **F6** | **Xác thực bằng vân tay** | - **Đăng ký mẫu:** Giao tiếp thiết bị đọc vân tay qua SDK để thu thập và liên kết mẫu vân tay với hồ sơ sinh viên.<br>- **Xác thực:** Đối chiếu vân tay sinh viên trong buổi học đang mở (1-N theo lớp hoặc 1-1 theo MSV tùy năng lực SDK thiết bị chọn) để ghi nhận phương thức `Vân tay` khi nhận diện khuôn mặt thất bại hoặc cần xác thực bổ sung.<br>- **Chế độ mô phỏng dự phòng:** Kiến trúc tách lớp giao tiếp phần cứng để hỗ trợ mô phỏng trong trường hợp chậm thiết bị thật (đồng bộ rủi ro #2 của tệp `01`). | Cốt lõi (theo `MT2` & Rủi ro #2) |
| **F7** | **Theo dõi và quản lý kết quả điểm danh** | - Hiển thị danh sách trạng thái điểm danh theo thời gian thực trong buổi học và lịch sử sau buổi học.<br>- Lưu đầy đủ thông tin mỗi lượt theo `MT3`: Sinh viên, Lớp học phần, Buổi học, Thời gian, Trạng thái (*Có mặt / Đi muộn / Vắng mặt / Có phép*), Phương thức (`Khuôn mặt` / `Vân tay` / `Thủ công`).<br>- Cho phép giảng viên chỉnh sửa ngoại lệ thủ công kèm lý do bắt buộc và lưu vết người/thời gian sửa. | Cốt lõi (theo `MT3`) / Lưu vết ngoại lệ là *Đề xuất* |
| **F8** | **Thống kê và báo cáo** | - Thống kê theo buổi học (sĩ số, có mặt, muộn, vắng, tỷ lệ chuyên cần, phân bổ theo phương thức khuôn mặt/vân tay).<br>- Tổng hợp chuyên cần tích lũy theo lớp học phần và theo từng sinh viên.<br>- *(Đề xuất)* Cảnh báo trực quan sinh viên vắng vượt ngưỡng (ví dụ ≥ 20% số buổi).<br>- Xuất báo cáo chi tiết theo buổi và tổng hợp theo lớp *(đề xuất định dạng `.xlsx` / `.csv` hoặc `.pdf`)*. | Cốt lõi (theo `MT3`, `MT4`) |
| **F9** | **Chức năng quản trị hệ thống** | - Cấu hình tham số hệ thống (ngưỡng nhận dạng khuôn mặt, thời gian điểm danh/đi muộn, ngưỡng cảnh báo vắng).<br>- Kiểm tra trạng thái kết nối camera và thiết bị đọc vân tay.<br>- *(Đề xuất)* Xem nhật ký thao tác quan trọng (Audit Log: đăng nhập, chỉnh sửa dữ liệu sinh trắc học, sửa điểm danh thủ công). | Hỗ trợ vận hành (*một số mục đề xuất cần chốt*) |

### 3.2. Yêu cầu phi chức năng và giới hạn đặc tính sản phẩm

- **Bảo vệ dữ liệu sinh trắc học:** Dữ liệu khuôn mặt và vân tay lưu trữ dưới dạng đặc trưng (embedding/template) hoặc mã hóa theo định hướng tại Mục 4 & Mục 6 của tệp `01_tong_quan_va_muc_tieu.md`; không hiển thị hoặc cho phép xuất thô dữ liệu nhạy cảm.
- **Tính dễ sử dụng:** Giảng viên và quản trị viên thực hiện được các thao tác nghiệp vụ qua giao diện đồ họa, không cần chạy câu lệnh kỹ thuật (`MT4`).
- **Quy mô vận hành mục tiêu:** Thiết kế tối ưu cho môi trường thử nghiệm/demo tại 01 máy trạm hoặc mạng nội bộ cho quy mô lớp học mẫu (không phải hệ thống phân tán chịu tải đồng thời hàng nghìn người dùng).

---

## 4. Phạm vi dự án (Project Scope – In Scope)

Trong suốt lộ trình 05 giai đoạn (dự kiến 12 tuần như đã nêu tại Mục 3.3 của `01_tong_quan_va_muc_tieu.md`), nhóm `nhom4-66httt1` chịu trách nhiệm thực hiện các nhóm công việc sau:

1. **Quản lý dự án và thiết lập quy chuẩn:**
   - Hoàn thiện hồ sơ quản lý dự án (Tổng quan & Mục tiêu, Tuyên bố phạm vi, WBS, Kế hoạch tiến độ/Gantt, RACI, Sổ đăng ký rủi ro, Biên bản họp).
   - Tuân thủ làm việc trên nhánh riêng `nhom4-66httt1` và cấu trúc thư mục theo `README.md`.
2. **Khảo sát, phân tích yêu cầu và thiết kế kỹ thuật:**
   - Khảo sát thực tế quy trình điểm danh, chốt công nghệ & thiết bị phần cứng, chốt các giả định tại Mục 8.
   - Xây dựng Tài liệu đặc tả yêu cầu (SRS), thiết kế kiến trúc hệ thống, thiết kế giao diện mẫu và thiết kế CSDL (ERD, Từ điển dữ liệu).
3. **Chuẩn bị dữ liệu mẫu có đồng thuận:**
   - Thu thập bộ dữ liệu ảnh khuôn mặt (đa dạng góc nhìn/ánh sáng theo hướng giảm thiểu rủi ro #1 của tệp `01`) và mẫu vân tay thử nghiệm từ các tình nguyện viên/nhóm sinh viên mẫu sau khi thông báo rõ mục đích và có sự đồng ý.
4. **Phát triển và tích hợp phần mềm:**
   - Lập trình module nhận diện khuôn mặt, module xác thực vân tay (tích hợp SDK thiết bị hoặc giao diện mô phỏng), Backend, CSDL và Giao diện người dùng; thực hiện code review và sửa lỗi.
5. **Kiểm thử và chạy thử nghiệm:**
   - Lập Test Plan, thiết kế Test Cases, kiểm thử chức năng/tích hợp, đo lường độ chính xác sinh trắc học và tổ chức chạy thử nghiệm với tối thiểu **01 lớp hoặc nhóm sinh viên mẫu** (`MT5`).
6. **Biên soạn tài liệu hướng dẫn và bàn giao đồ án:**
   - Hoàn thiện hướng dẫn cài đặt/chạy mã nguồn, hướng dẫn sử dụng, báo cáo tổng kết đồ án, slide bảo vệ và mở Pull Request nộp bài theo quy định học phần.

---

## 5. Ngoài phạm vi dự án (Out of Scope) và Giới hạn

Các hạng mục dưới đây **không thuộc phạm vi cam kết** của dự án `01-nckh`, nhằm đảm bảo khả thi trong thời gian học phần và kiểm soát rủi ro phình to phạm vi:

### 5.1. Các chức năng không triển khai

- **Ứng dụng di động (Mobile App Native iOS/Android) hoặc Cổng thông tin riêng cho sinh viên:** Không xây dựng tính năng cho phép sinh viên tự đăng nhập xem lịch học, tự điểm danh từ xa qua điện thoại hay gửi đơn xin nghỉ phép trực tuyến *(trừ khi được bổ sung qua Change Request)*.
- **Nhận dạng qua camera giám sát toàn phòng / hành lang (CCTV) và phân tích hành vi:** Chỉ thực hiện nhận diện qua camera tại điểm điểm danh trong thời gian mở phiên điểm danh; không theo dõi liên tục suốt tiết học hay phân tích cảm xúc/tập trung.
- **Chống giả mạo sinh trắc học chuyên sâu (3D Liveness / Anti-Spoofing phần cứng chuyên dụng):** Không triển khai xác thực chiều sâu 3D/hồng ngoại chuyên dụng nếu phần cứng phổ thông không hỗ trợ.
- **Các nghiệp vụ ngoài điểm danh lớp học:** Không bao gồm chấm công giảng viên/nhân sự, tính điểm rèn luyện, xét học bổng, thu học phí hay xử lý kỷ luật học vụ.
- **Hệ thống thông báo tự động đa kênh trả phí:** Không tích hợp SMS Gateway, Zalo OA hay dịch vụ gửi email hàng loạt quy mô lớn cho sinh viên/phụ huynh.

### 5.2. Công việc không thuộc trách nhiệm của nhóm

- **Đầu tư, mua sắm và thi công lắp đặt thiết bị cố định** (camera, đầu đọc vân tay, hạ tầng mạng) cho các giảng đường thực tế của nhà trường.
- **Triển khai vận hành chính thức (Production), thuê máy chủ Cloud dài hạn và bảo trì thương mại** sau khi kết thúc học phần QLDACNTT.
- **Giải quyết khiếu nại hành chính hoặc ban hành quy chế đào tạo** liên quan đến kết quả chuyên cần của sinh viên.

### 5.3. Giới hạn về thiết bị, hạ tầng và tích hợp bên ngoài

- **Không tích hợp với hệ thống hiện có của nhà trường:** Không kết nối API trực tiếp với hệ thống Quản lý đào tạo, LMS, ERP hay xác thực tập trung SSO của trường; dữ liệu danh mục phục vụ thử nghiệm được tạo mới hoặc nhập từ tệp mẫu.
- **Không tích hợp kiểm soát ra vào vật lý:** Không kết nối với cửa từ, cổng barrier hay thẻ từ RFID/NFC của tòa nhà.
- **Giới hạn cấu hình phần cứng thử nghiệm:** Hệ thống chỉ thử nghiệm với **01 máy tính trạm / mạng cục bộ**, kết nối **01 camera phổ thông** và **01 thiết bị đọc vân tay USB có SDK** (hoặc trình mô phỏng nếu chưa có thiết bị vật lý kịp tiến độ).

---

## 6. Sản phẩm bàn giao (Deliverables)

Kế thừa danh mục sản phẩm cốt lõi tại Mục 4 của `01_tong_quan_va_muc_tieu.md` và cấu trúc chuẩn trong `danhsachnhom.md`, các sản phẩm bàn giao bắt buộc của dự án gồm 07 nhóm sau:

| STT | Nhóm sản phẩm bàn giao | Thành phần cụ thể | Vị trí lưu trữ dự kiến | Người chịu trách nhiệm chính |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Tài liệu quản lý & phân tích yêu cầu** | - Hồ sơ phạm vi (`01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`)<br>- Kế hoạch dự án (WBS, Gantt, RACI, Risk Register)<br>- Tài liệu đặc tả yêu cầu phần mềm (SRS), Use Case, luồng nghiệp vụ | `nhom4-66httt1/projects/...` hoặc `nhom4-66httt1/docs/` *(theo thống nhất nhóm)* | **BA** (Nguyễn Thị Ngọc Khánh) & **PM** (Nguyễn Huy Hoàng) |
| **2** | **Tài liệu thiết kế hệ thống** | - Kiến trúc tổng thể & luồng tích hợp AI/SDK phần cứng<br>- Thiết kế CSDL (ERD, Từ điển dữ liệu)<br>- Thiết kế giao diện mẫu (Wireframe/Mockup) & cơ chế bảo mật dữ liệu sinh trắc học | Thư mục tài liệu dự án của nhóm | **DEV** (Nguyễn Đăng Quyền, Nguyễn Duy Kiên) phối hợp **BA** |
| **3** | **Cơ sở dữ liệu** | - Script khởi tạo cấu trúc bảng (DDL)<br>- Dữ liệu mẫu thử nghiệm (môn học, lớp, sinh viên, tài khoản thử nghiệm; không chứa ảnh/vân tay thật nhạy cảm trên repo công khai) | `nhom4-66httt1/src/database/` *(theo mẫu `danhsachnhom.md`)* | **DEV** (Nguyễn Duy Kiên, Nguyễn Đăng Quyền) |
| **4** | **Mã nguồn ứng dụng** | - Module nhận diện khuôn mặt<br>- Module xác thực vân tay (SDK / mô phỏng)<br>- Backend xử lý nghiệp vụ, API và phân quyền | `nhom4-66httt1/src/backend/` *(và thư mục module liên quan)* | **DEV** (Nguyễn Đăng Quyền, Nguyễn Duy Kiên) |
| **5** | **Giao diện hệ thống** | - Giao diện hoàn chỉnh cho Giảng viên và Quản trị viên đáp ứng đầy đủ các phân hệ `F1`–`F9` | `nhom4-66httt1/src/frontend/` *(hoặc module UI nếu dùng Desktop App)* | **DEV** (Nguyễn Duy Kiên, Nguyễn Đăng Quyền) |
| **6** | **Tài liệu kiểm thử** | - Kế hoạch kiểm thử (Test Plan) & Kịch bản kiểm thử (Test Cases)<br>- Báo cáo kết quả kiểm thử độ chính xác nhận dạng & chức năng<br>- Biên bản chạy thử nghiệm với nhóm sinh viên mẫu | Thư mục tài liệu dự án của nhóm | **QA** (Nguyễn Thùy Dương) |
| **7** | **Tài liệu hướng dẫn sử dụng & Báo cáo tổng kết** | - Hướng dẫn cài đặt, cấu hình môi trường & khởi chạy hệ thống<br>- Tài liệu hướng dẫn sử dụng (Giảng viên, Quản trị viên, hướng dẫn quy trình cho Sinh viên)<br>- Báo cáo tổng kết đồ án & Slide thuyết trình | `nhom4-66httt1/danhsachnhom.md`, `docs/` | **BA** (Nguyễn Thị Ngọc Khánh) chủ trì HDSD; **Cả nhóm** lập báo cáo |

---

## 7. Các ràng buộc của dự án (Constraints)

1. **Ràng buộc thời gian:** Toàn bộ công việc từ khởi tạo đến bàn giao phải hoàn tất trong khung thời gian học phần QLDACNTT (lộ trình dự kiến 12 tuần tại tệp `01`, có thể điều chỉnh theo lịch chính thức của giảng viên hướng dẫn).
2. **Ràng buộc nhân lực:** Đội ngũ gồm cố định 05 sinh viên lớp `66HTTT1` với tỷ lệ đóng góp 20%/người (`danhsachnhom.md`), thực hiện bán thời gian song song với các học phần khác, đòi hỏi bám sát vai trò PM/BA/QA/DEV đã phân công.
3. **Ràng buộc công nghệ:** Sử dụng thư viện nhận dạng khuôn mặt mã nguồn mở, SDK phổ thông của đầu đọc vân tay và hệ quản trị CSDL/framework quen thuộc với nhóm để đảm bảo tính khả thi; không tự huấn luyện mô hình AI từ đầu.
4. **Ràng buộc thiết bị phần cứng:** Phụ thuộc vào camera sẵn có (webcam/USB camera) và thiết bị đọc vân tay có SDK tương thích; nếu chậm có phần cứng vân tay, thiết kế bắt buộc cho phép tách lớp mô phỏng để không chặn tiến độ.
5. **Ràng buộc dữ liệu và quyền riêng tư:** Dữ liệu khuôn mặt và vân tay là dữ liệu sinh trắc học nhạy cảm. Nhóm chỉ thu thập mẫu thử nghiệm trên tinh thần tự nguyện có đồng ý, lưu dạng vector đặc trưng hoặc mã hóa, giới hạn truy cập và **tuyệt đối không đưa dữ liệu sinh trắc học cá nhân thật lên kho lưu trữ GitHub**.
6. **Ràng buộc quy chuẩn lưu trữ:** Mọi tệp phải nằm trọn trong `nhom4-66httt1/`, làm việc trên nhánh riêng `nhom4-66httt1`, tuân thủ `.gitignore` (không commit `node_modules/`, `venv/`, `.env`, tệp nén dung lượng lớn...) theo `README.md`.

---

## 8. Các giả định của dự án (Assumptions)

Các yếu tố dưới đây được tạm giả định để thiết lập phạm vi ban đầu. Nhóm cần họp rà soát và xác nhận chính thức ở Giai đoạn 2 (Khảo sát & Thiết kế):

| Mã | Nội dung giả định | Rủi ro / Tác động nếu giả định sai | Trạng thái |
| :-: | :--- | :--- | :---: |
| **GĐ-01** | **Nền tảng triển khai** là Web App chạy cục bộ/LAN hoặc Desktop App trên máy trạm phục vụ trình diễn lớp học (chưa triển khai Cloud diện rộng). | Nếu yêu cầu triển khai đa phòng học qua Internet, cần bổ sung hạ tầng server và xử lý kết nối thiết bị USB từ máy khách. | **Chưa xác nhận – DEV & PM cần chốt** |
| **GĐ-02** | **Đầu đọc vân tay vật lý** được nhóm chuẩn bị kịp trong Giai đoạn 2–3 và có SDK tương thích hệ điều hành phát triển. | Nếu không kịp có thiết bị thật, nhóm phải dùng chế độ mô phỏng khi demo và ghi rõ giới hạn này trong biên bản nghiệm thu. | **Chưa xác nhận – Cần chốt sớm** |
| **GĐ-03** | **Sinh viên không cần tài khoản đăng nhập hệ thống**, chỉ tham gia đăng ký mẫu sinh trắc học và điểm danh tại lớp. | Nếu GVHD yêu cầu có trang tra cứu riêng cho sinh viên, phạm vi sản phẩm và khối lượng code/test sẽ tăng. | **Chưa xác nhận – Đề xuất Out of Scope** |
| **GĐ-04** | **Dữ liệu danh mục & mẫu sinh trắc học** do nhóm tự chuẩn bị từ tập sinh viên tình nguyện, không phụ thuộc API của nhà trường. | Nếu thiếu tình nguyện viên tham gia tạo tập mẫu, kết quả kiểm chứng độ chính xác (`MT1`, `MT2`, `MT5`) sẽ kém khách quan. | **Chưa xác nhận – Nhóm cần lên kế hoạch thu thập** |
| **GĐ-05** | **Điểm danh thực hiện 01 lượt mỗi buổi học** (Check-in đầu/giữa buổi), không yêu cầu điểm danh lại lúc ra về (Check-out). | Nếu bổ sung Check-out để kiểm soát bỏ tiết, phải mở rộng luồng nghiệp vụ và logic tổng hợp trạng thái chuyên cần. | **Chưa xác nhận – Đề xuất giữ Check-in** |
| **GĐ-06** | **Ngôn ngữ và CSDL lựa chọn** nằm trong vùng kỹ năng sẵn có của 02 thành viên DEV (ví dụ đề xuất: Python cho nhận diện/backend + MySQL hoặc PostgreSQL). | Nếu chọn stack hoàn toàn mới, thời gian nghiên cứu công nghệ có thể làm trễ mốc xây dựng Tuần 5–8. | **Chưa xác nhận – DEV cần chốt** |
| **GĐ-07** | **Lịch học phần thực tế** đáp ứng khung dự kiến khoảng 12 tuần và các thành viên duy trì đầy đủ tiến độ đóng góp đã cam kết. | Nếu thời gian thực tế ngắn hơn, cần cắt giảm các chức năng *Đề xuất* (Audit Log, cảnh báo, nhập CSV...) để bảo toàn lõi. | **Chưa xác nhận – Theo lịch học phần** |

---

## 9. Tiêu chí nghiệm thu cụ thể (Acceptance Criteria)

### 9.1. Tiêu chí nghiệm thu sản phẩm

Sản phẩm phần mềm được nghiệm thu khi đạt toàn bộ các điều kiện kiểm chứng sau *(các chỉ số định lượng kế thừa dưới dạng đề xuất từ `01_tong_quan_va_muc_tieu.md`)*:

| STT | Hạng mục | Tiêu chí nghiệm thu cụ thể | Bằng chứng kiểm chứng |
| :-: | :--- | :--- | :--- |
| **1** | **Nghiệp vụ quản lý & phân quyền (`F1`–`F4`)** | 100% chức năng quản lý tài khoản, phân quyền (Admin/Giảng viên), sinh viên, môn học, lớp học phần, buổi học vận hành đúng đặc tả; Giảng viên chỉ thao tác được trên lớp mình phụ trách. | Test Report chức năng đạt 100% test case mức High/Critical |
| **2** | **Nhận dạng khuôn mặt (`F5`, `MT1`)** | Độ chính xác nhận dạng trên tập dữ liệu kiểm thử của nhóm đạt **≥ 90%** *(ngưỡng đề xuất)*; không ghi trùng lượt điểm danh cho cùng một sinh viên trong cùng buổi học. | Báo cáo đánh giá độ chính xác (Accuracy Test Report) |
| **3** | **Xác thực vân tay (`F6`, `MT2`)** | Tỷ lệ xác thực thành công đối với vân tay đã đăng ký đạt **≥ 95%** *(ngưỡng đề xuất)*; hoạt động thông suốt ở kịch bản dự phòng khi nhận dạng khuôn mặt thất bại. | Kết quả kiểm thử thiết bị thật (hoặc kịch bản tích hợp đã thống nhất nếu dùng mô phỏng) |
| **4** | **Kết quả & Báo cáo (`F7`, `F8`, `MT3`)** | Mỗi lượt điểm danh lưu đủ: Sinh viên, Lớp, Buổi học, Thời gian, Trạng thái, Phương thức (`Khuôn mặt`/`Vân tay`/`Thủ công`); chỉnh sửa thủ công có lưu lý do; xuất được báo cáo theo buổi và theo lớp khớp 100% số liệu trong CSDL. | Đối chiếu dữ liệu CSDL và tệp báo cáo xuất ra |
| **5** | **Giao diện & Chạy thử nghiệm (`MT4`, `MT5`)** | Giao diện hoàn chỉnh cho Giảng viên và Quản trị viên; chạy thử nghiệm thành công với tối thiểu **01 lớp hoặc nhóm sinh viên mẫu**; không tồn đọng lỗi nghiêm trọng làm gián đoạn luồng chính (Blocker/Critical). | Biên bản chạy thử nghiệm (Pilot Test Report) & Test Report |
| **6** | **An toàn dữ liệu cơ bản** | Mật khẩu tài khoản được băm; dữ liệu sinh trắc học lưu dưới dạng đặc trưng hoặc mã hóa; không lưu thông tin nhạy cảm hay dữ liệu mẫu thật trái quy định trên GitHub. | Kiểm tra mã nguồn, cấu trúc CSDL và lịch sử kho lưu trữ |

### 9.2. Tiêu chí nghiệm thu hồ sơ dự án và quy chuẩn học phần

- Bàn giao đầy đủ 07 nhóm sản phẩm tại Mục 6 đúng thời hạn quy định của học phần QLDACNTT.
- Kho lưu trữ của nhóm tuân thủ 100% quy chuẩn `README.md` (nhánh `nhom4-66httt1`, đúng cấu trúc thư mục nhóm, có `danhsachnhom.md`, không dính tệp rác `.gitignore` và không tác động vào thư mục nhóm khác).
- Được Giảng viên hướng dẫn (Đỗ Oanh Cường) đánh giá đạt yêu cầu học phần.

---

## 10. Phê duyệt và kiểm soát phạm vi (Scope Governance)

Danh sách các bên liên quan (`6` nhóm đối tượng) và vai trò chi tiết của `5` thành viên trong `nhom4-66httt1` được thực hiện thống nhất theo **Mục 5 của `01_tong_quan_va_muc_tieu.md`** và **`danhsachnhom.md`**. Cơ chế phê duyệt và kiểm soát phạm vi (nhằm xử lý Rủi ro #4 – phình to phạm vi đã nêu ở tệp `01`) được quy định như sau:

### 10.1. Quy trình phê duyệt Đường cơ sở phạm vi (Scope Baseline)

1. **Hoàn thiện dự thảo (BA):** Nguyễn Thị Ngọc Khánh hoàn thiện tệp `02_tuyen_bo_pham_vi.md` đối chiếu chặt chẽ với `01_tong_quan_va_muc_tieu.md`.
2. **Rà soát chéo trong nhóm (PM, DEV, QA):**
   - **DEV** (Nguyễn Đăng Quyền, Nguyễn Duy Kiên) xác nhận tính khả thi kỹ thuật, công nghệ và phần cứng (`GĐ-01`, `GĐ-02`, `GĐ-06`).
   - **QA** (Nguyễn Thùy Dương) xác nhận tính đo lường được của các tiêu chí nghiệm thu tại Mục 9.
   - **PM** (Nguyễn Huy Hoàng) rà soát cân đối giữa phạm vi với nguồn lực 05 người và quỹ thời gian học phần.
3. **Trình duyệt GVHD:** Sau khi nhóm thống nhất và chốt các giả định tại Mục 8, PM và BA trình tài liệu để Giảng viên hướng dẫn (Đỗ Oanh Cường) góp ý và xác nhận.

### 10.2. Quy trình kiểm soát thay đổi phạm vi (Change Request – CR)

Mọi đề xuất thêm, bớt hoặc điều chỉnh chức năng, sản phẩm bàn giao hay tiêu chí nghiệm thu sau khi chốt phạm vi đều phải đi qua quy trình 04 bước:

1. **Tiếp nhận đề xuất (CR):** Thành viên đề xuất hoặc giảng viên nêu rõ nội dung thay đổi và lý do.
2. **Phân tích tác động:** **BA** phối hợp **DEV** và **QA** đánh giá ảnh hưởng của thay đổi đến kiến trúc, khối lượng công việc, tiến độ 12 tuần và kiểm thử.
3. **Thẩm định & Quyết định:** **PM** chủ trì họp nhóm xem xét (*Chấp thuận / Từ chối / Đưa ra Out of Scope*); các thay đổi làm lệch mục tiêu `MT1`–`MT5` hoặc ảnh hưởng mốc nộp bài phải xin ý kiến Giảng viên hướng dẫn.
4. **Cập nhật tài liệu & Lưu vết:** Nếu được chấp thuận, BA cập nhật phiên bản `02_tuyen_bo_pham_vi.md`, PM cập nhật WBS/kế hoạch tiến độ/Risk Register và thông báo toàn nhóm.

### 10.3. Trạng thái phê duyệt tài liệu

| Vai trò | Họ và tên | Trạng thái | Ghi chú |
| :--- | :--- | :---: | :--- |
| BA (Người soạn thảo) | Nguyễn Thị Ngọc Khánh | Dự thảo (`v1.1`) | Đề nghị nhóm họp chốt Mục 8 (Giả định) |
| PM (Nhóm trưởng) | Nguyễn Huy Hoàng | *[Chờ rà soát]* | |
| QA (Kiểm thử) | Nguyễn Thùy Dương | *[Chờ rà soát]* | |
| DEV (Phát triển) | Nguyễn Duy Kiên | *[Chờ rà soát]* | |
| DEV (Phát triển) | Nguyễn Đăng Quyền | *[Chờ rà soát]* | |
| Giảng viên hướng dẫn | Đỗ Oanh Cường | *[Chờ góp ý/duyệt]* | |
