# 01. TỔNG QUAN VÀ MỤC TIÊU DỰ ÁN

- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin (QLDACNTT)
- **Nhóm:** `nhom4-66httt1`
- **Dự án:** 01 – Đề tài NCKH của nhóm
- **Nhiệm vụ:** Task 01 – Xác định phạm vi dự án
- **Người phụ trách tệp:** Nguyễn Huy Hoàng (Nhóm trưởng, PM) – MSV `2451160780`

---

## 1. Tên đề tài NCKH

**Quản lý điểm danh sinh viên dựa trên khuôn mặt và vân tay.**

Hệ thống cho phép ghi nhận sự có mặt của sinh viên trong buổi học một cách tự động, bằng hai yếu tố sinh trắc học là **nhận diện khuôn mặt** (qua camera) và **xác thực vân tay** (qua thiết bị đọc vân tay), thay cho việc gọi tên hoặc ký tên thủ công.

---

## 2. Bối cảnh và bài toán thực tiễn

### 2.1. Bối cảnh

Điểm danh là hoạt động bắt buộc ở mỗi buổi học, là căn cứ để giảng viên đánh giá chuyên cần và để nhà trường quản lý quá trình học tập của sinh viên. Hiện nay nhiều lớp học vẫn điểm danh bằng cách gọi tên, ký giấy hoặc dùng bảng tính, trong khi công nghệ sinh trắc học (nhận diện khuôn mặt, vân tay) đã phổ biến và có chi phí hợp lý.

### 2.2. Vấn đề cần giải quyết

| STT | Vấn đề của cách điểm danh thủ công | Hệ quả |
| :-: | :--- | :--- |
| 1 | Mất thời gian đầu mỗi buổi học, nhất là lớp đông | Giảm thời lượng giảng dạy thực tế |
| 2 | Dễ xảy ra điểm danh hộ (nhờ bạn ký hoặc trả lời thay) | Dữ liệu chuyên cần thiếu chính xác |
| 3 | Dữ liệu nằm trên giấy hoặc tệp rời rạc, dễ sai sót và thất lạc | Khó tổng hợp, tra cứu và đối chiếu |
| 4 | Khó thống kê chuyên cần theo sinh viên, theo lớp, theo thời gian | Khó phát hiện sớm sinh viên vắng nhiều |

### 2.3. Hướng giải quyết

Xây dựng một hệ thống điểm danh kết hợp hai phương thức sinh trắc học:

- **Khuôn mặt:** nhận diện nhanh, không cần chạm, phù hợp điểm danh số đông.
- **Vân tay:** độ tin cậy cao, dùng làm phương án xác thực thay thế khi nhận diện khuôn mặt thất bại (ánh sáng yếu, đeo khẩu trang, góc camera chưa tốt).

Kết quả điểm danh được lưu vào cơ sở dữ liệu tập trung, có giao diện để giảng viên và quản trị viên theo dõi, tra cứu và xuất báo cáo.

---

## 3. Mục tiêu dự án (theo tiêu chí SMART)

> Các chỉ số dưới đây là mục tiêu đề xuất của nhóm, có thể điều chỉnh khi nhóm khảo sát thực tế và theo hướng dẫn của giảng viên.

### 3.1. Mục tiêu tổng quát

Xây dựng và triển khai thử nghiệm một hệ thống điểm danh sinh viên tự động bằng khuôn mặt và vân tay, đáp ứng nhu cầu điểm danh nhanh, chính xác, hạn chế điểm danh hộ trong môi trường lớp học.

### 3.2. Mục tiêu cụ thể

| Mã | Mục tiêu | S – Cụ thể | M – Đo lường được | A – Khả thi | R – Phù hợp | T – Thời hạn |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| MT1 | Nhận diện khuôn mặt để điểm danh | Xây dựng module nhận diện khuôn mặt sinh viên từ camera | Độ chính xác nhận diện đạt từ **90%** trở lên trên tập dữ liệu kiểm thử của nhóm | Dùng thư viện nhận diện khuôn mặt mã nguồn mở | Giải quyết trực tiếp vấn đề điểm danh hộ và tốn thời gian | Hoàn thành trước giai đoạn kiểm thử tổng thể |
| MT2 | Xác thực vân tay | Tích hợp thiết bị đọc vân tay làm phương án xác thực thứ hai | Tỷ lệ xác thực vân tay thành công từ **95%** trở lên với vân tay đã đăng ký | Dùng module đọc vân tay phổ thông có SDK hỗ trợ | Bổ sung phương án khi khuôn mặt không nhận diện được | Hoàn thành song song hoặc ngay sau MT1 |
| MT3 | Quản lý dữ liệu điểm danh | Thiết kế cơ sở dữ liệu và chức năng lưu, tra cứu, xuất báo cáo điểm danh | Mỗi lượt điểm danh được ghi nhận đủ thông tin (sinh viên, lớp, thời gian, phương thức); xuất được báo cáo theo lớp và theo buổi | Dùng hệ quản trị CSDL quen thuộc với nhóm | Thay thế sổ điểm danh giấy, dễ thống kê chuyên cần | Hoàn thành trước giai đoạn kiểm thử tổng thể |
| MT4 | Giao diện sử dụng | Xây dựng giao diện cho giảng viên và quản trị viên | Hoàn thành các chức năng chính: đăng nhập, quản lý sinh viên, điểm danh, xem và xuất báo cáo | Nhóm có thành viên phụ trách lập trình giao diện | Giúp người dùng thao tác không cần kiến thức kỹ thuật | Hoàn thành trước giai đoạn kiểm thử tổng thể |
| MT5 | Kiểm thử và nghiệm thu | Kiểm thử chức năng, độ chính xác và chạy thử với một nhóm sinh viên | Có kịch bản kiểm thử và báo cáo kết quả; chạy thử với tối thiểu **một lớp hoặc nhóm sinh viên mẫu** | Nhóm có thành viên chuyên trách kiểm thử | Bảo đảm sản phẩm đạt chất lượng trước khi bàn giao | Hoàn thành trước thời điểm nộp bài cuối học phần |

### 3.3. Mốc tiến độ dự kiến

| Giai đoạn | Nội dung chính |
| :--- | :--- |
| Tuần 1–2 | Xác định phạm vi, lập kế hoạch, phân công (Task 01) |
| Tuần 3–4 | Khảo sát yêu cầu, thiết kế giải pháp và cơ sở dữ liệu |
| Tuần 5–8 | Thu thập dữ liệu mẫu, xây dựng module khuôn mặt, vân tay, backend và giao diện |
| Tuần 9–10 | Kiểm thử, sửa lỗi, chạy thử với sinh viên mẫu |
| Tuần 11–12 | Hoàn thiện tài liệu, báo cáo và bàn giao |

> Số tuần có thể điều chỉnh theo lịch học phần thực tế và yêu cầu của giảng viên.

---

## 4. Sản phẩm cốt lõi dự kiến

| STT | Sản phẩm | Mô tả ngắn |
| :-: | :--- | :--- |
| 1 | Module nhận diện khuôn mặt | Phát hiện và nhận diện sinh viên từ ảnh hoặc luồng camera, đối chiếu với dữ liệu đã đăng ký |
| 2 | Module xác thực vân tay | Đăng ký và đối chiếu vân tay qua thiết bị đọc vân tay |
| 3 | Backend và cơ sở dữ liệu | Lưu hồ sơ sinh viên, dữ liệu sinh trắc học (đã mã hóa hoặc ở dạng đặc trưng), lịch sử điểm danh |
| 4 | Giao diện quản lý và điểm danh | Giao diện cho giảng viên và quản trị viên: quản lý lớp, sinh viên, điểm danh, báo cáo |
| 5 | Bộ tài liệu dự án | Tài liệu phạm vi, WBS, RACI, kịch bản kiểm thử, hướng dẫn sử dụng |
| 6 | Báo cáo kiểm thử và biên bản chạy thử | Kết quả đo độ chính xác và nhận xét từ lần chạy thử với sinh viên mẫu |

---

## 5. Các bên liên quan chính (Stakeholders)

### 5.1. Danh sách các bên liên quan

| STT | Bên liên quan | Vai trò trong dự án | Mối quan tâm chính | Mức ảnh hưởng |
| :-: | :--- | :--- | :--- | :-: |
| 1 | Giảng viên hướng dẫn học phần | Hướng dẫn, đánh giá và nghiệm thu dự án | Đúng quy chuẩn quản lý dự án, đúng tiến độ, chất lượng tài liệu và sản phẩm | Cao |
| 2 | Nhóm dự án `nhom4-66httt1` | Thực hiện toàn bộ dự án | Hoàn thành đúng phạm vi, thời hạn và chất lượng | Cao |
| 3 | Giảng viên giảng dạy (người dùng chính) | Dùng hệ thống để điểm danh và xem báo cáo | Thao tác nhanh, kết quả chính xác, dễ tra cứu | Cao |
| 4 | Sinh viên (đối tượng được điểm danh) | Đăng ký khuôn mặt, vân tay và dùng khi điểm danh | Thuận tiện, nhanh; bảo mật dữ liệu sinh trắc học cá nhân | Trung bình |
| 5 | Quản trị viên hệ thống / bộ phận quản lý đào tạo | Quản lý dữ liệu sinh viên, lớp học, tài khoản | Dữ liệu nhất quán, dễ quản lý và tổng hợp | Trung bình |
| 6 | Nhà cung cấp thiết bị (camera, đầu đọc vân tay) | Cung cấp phần cứng và SDK | Thiết bị tương thích, có tài liệu kỹ thuật | Thấp |

### 5.2. Vai trò các thành viên trong nhóm

| STT | Thành viên | MSV | Vai trò | Phụ trách chính |
| :-: | :--- | :--- | :-: | :--- |
| 1 | Nguyễn Huy Hoàng | 2451160780 | PM | Điều phối, lập kế hoạch, quản lý tiến độ |
| 2 | Nguyễn Thị Ngọc Khánh | 2451160797 | BA | Phân tích yêu cầu, phạm vi, đặc tả |
| 3 | Nguyễn Đăng Quyền | 2451160818 | DEV | Thiết kế và lập trình giải pháp kỹ thuật |
| 4 | Nguyễn Duy Kiên | 2451160799 | DEV | Phát triển giao diện, backend, cơ sở dữ liệu |
| 5 | Nguyễn Thùy Dương | 2451160764 | QA | Kế hoạch và kịch bản kiểm thử |

---

## 6. Rủi ro chính cần lưu ý ở giai đoạn đầu

| STT | Rủi ro | Hướng giảm thiểu |
| :-: | :--- | :--- |
| 1 | Độ chính xác nhận diện khuôn mặt giảm khi ánh sáng yếu, khẩu trang, góc camera | Thu thập ảnh mẫu đa dạng điều kiện; dùng vân tay làm phương án thay thế |
| 2 | Chưa có hoặc chậm có thiết bị đọc vân tay | Chốt thiết bị sớm; chuẩn bị phương án mô phỏng để không chặn tiến độ |
| 3 | Dữ liệu sinh trắc học là dữ liệu cá nhân nhạy cảm | Chỉ thu thập khi có sự đồng ý; lưu ở dạng đặc trưng hoặc mã hóa; hạn chế người truy cập |
| 4 | Thời gian học phần có hạn, phạm vi dễ phình to | Bám sát tuyên bố phạm vi (tệp 02); mọi thay đổi phải qua quy trình Change Request |
