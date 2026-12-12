# Cơ cấu và năng lực nguồn lực

**Nhóm** nhom08-66httt2  
**Sản phẩm** Web app hỗ trợ lập kế hoạch học tập cá nhân hóa bằng AI  
**Cơ sở lập** WBS/RACI TASK01 và ảnh Table của Project TASK02. Kế hoạch kéo dài từ 30/11 đến 27/12/2026. Số giờ, điểm kỹ năng và cấu hình bên dưới là giả định làm việc để nhóm xác nhận theo lịch học, lịch thi và thiết bị thực tế.

## RBS

1. **Nhân lực.** Năm thành viên đảm nhiệm PM, BA, tích hợp AI/backend, frontend và QA. Bảng dưới quy đổi giờ rảnh dự kiến sang giờ làm việc hữu ích.
2. **Hạ tầng.** Dự kiến 5 máy cá nhân. Máy chạy demo cần trình duyệt, mạng ổn định, CPU tối thiểu 2 nhân và RAM 8 GB theo giả định lập kế hoạch. Nhóm dự kiến 0 giờ GPU và 0 tháng thuê máy chủ. Kiểm tra cấu hình thực trước khi chạy demo.
3. **Phần mềm, API và dữ liệu.** 5 tài khoản GitHub, trình duyệt và IDE trên máy nhóm. Có thể dùng một cấu hình LLM cho các lượt thử. Chuẩn bị 5 bộ ca giả lập NT-01 đến NT-05 và tệp phản hồi mẫu. Dự kiến dưới 50 MB, không dùng dữ liệu hồ sơ thật của sinh viên.
4. **Ngân sách và dự phòng.** Tách tiền mặt và giờ công quy đổi. Dùng dự phòng 15% cho cả hai loại, tính riêng theo đơn vị tại [dự toán](./05_du_toan_chi_phi_va_ha_tang.md).

## Quỹ giờ khả dụng

Giờ rảnh là giả định sau khi trừ thời gian học, thi và lịch cá nhân. Nhóm dùng hệ số tập trung 0,75. Quỹ theo giai đoạn lần lượt bằng 1, 2 và 1 lần quỹ tuần.

| Thành viên | Vai trò chính | Giờ rảnh/tuần | Giờ hữu ích/tuần | Giờ/4 tuần |
| --- | --- | --- | --- | --- |
| Quang | PM | 6 | 4,50 | 18,00 |
| Huyền | BA | 6 | 4,50 | 18,00 |
| Tiên | AI/backend | 10 | 7,50 | 30,00 |
| Hiếu | Frontend/QA | 7 | 5,25 | 21,00 |
| Vy | Phát triển/QA | 8 | 6,00 | 24,00 |

Nếu một người giảm 2 giờ rảnh trong tuần thi, trừ tiếp 1,5 giờ hữu ích ở đúng tuần đó và tính lại mức tải trước khi chốt ngày.

## Ma trận kỹ năng dự kiến

Thang 1–5: 1 mới làm quen, 2 cần kèm, 3 làm phần thông thường, 4 làm độc lập, 5 có thể hướng dẫn người khác. Đây là điểm dự kiến, chờ từng thành viên tự xác nhận.

| Kỹ năng | Quang | Huyền | Tiên | Hiếu | Vy |
| --- | --- | --- | --- | --- | --- |
| Lập kế hoạch, phối hợp | 4 | 3 | 3 | 2 | 3 |
| Phân tích yêu cầu, tài liệu | 4 | 4 | 3 | 3 | 3 |
| Frontend, kiểm tra đầu vào | 2 | 2 | 3 | 4 | 3 |
| Backend và tích hợp LLM | 2 | 1 | 4 | 2 | 2 |
| Xếp lịch và xử lý dữ liệu | 2 | 2 | 4 | 3 | 3 |
| Kiểm thử và ghi minh chứng | 3 | 3 | 3 | 4 | 4 |

## Xác nhận quỹ giờ theo từng tuần

Bảng hiện tại dùng một mức giờ rảnh cố định cho bốn tuần. Trước khi áp dụng, từng người trừ lịch học, lịch thi và việc cá nhân ở từng tuần, rồi xác nhận số còn lại. Chỉ nhân hệ số 0,75 sau bước này. Không cần công khai lịch cá nhân chi tiết trong hồ sơ nộp.

| Tuần | Khoảng ngày | Nội dung cần xác nhận |
| --- | --- | --- |
| 1 | 30/11–06/12 | Đối chiếu việc đã hoàn thành với hồ sơ TASK01, ghi giờ thực tế nếu có |
| 2 | 07/12–13/12 | Hiếu và Tiên xác nhận giờ làm chung và thời điểm giao dữ liệu mẫu |
| 3 | 14/12–20/12 | Tiên và Vy chốt khung giờ ghép cặp để nối luồng lập lại lịch |
| 4 | 21/12–27/12 | Vy, Hiếu và Quang chốt buổi nghiệm thu, rà báo cáo và diễn tập |

**Thông tin cần ghi mỗi tuần:** thành viên, giờ rảnh sau khi trừ lịch cố định, giờ hữu ích, mã issue nhận làm và khung giờ có thể ghép cặp. Ví dụ, Tiên có 10 giờ rảnh thì quỹ hữu ích là 7,5 giờ. Nếu mất 2 giờ vì lịch thi, quỹ còn 6 giờ. Khi đó phải so lại với 7 giờ đang giao trong tuần 3.

## Cách xác nhận kỹ năng và tài nguyên

| Kỹ năng | Việc thử | Minh chứng |
| --- | --- | --- |
| PM | Đánh giá một đề xuất thay đổi | Xác định được gói bị ảnh hưởng và người ra quyết định |
| BA | Viết dữ liệu cho NT-02 | Người khác chạy lại được mà không phải đoán hạn hoặc ưu tiên |
| AI/backend | Thử phản hồi hợp lệ và sai cấu trúc | Giải thích cách lọc dữ liệu và báo lỗi trước khi xếp lịch |
| Frontend | Nhập thiếu hạn và nhập sai giờ | Chỉ đúng trường cần sửa, dữ liệu hợp lệ vẫn còn |
| QA | Tái hiện lỗi trùng lịch ở NT-05 | Ghi đủ phiên bản, dữ liệu, bước chạy và kết quả |

Điểm 3 cần minh chứng làm được việc thông thường theo hướng dẫn. Điểm 4 cần minh chứng xử lý được lỗi thường gặp độc lập. Mỗi thành viên tự rà điểm trước khi chốt ma trận.

Chọn máy demo chính và một máy dự phòng. Chạy cùng bộ dữ liệu giả lập trên cả hai máy. Xác nhận người tích hợp có quyền truy cập kho, người kiểm thử mở được issue và khóa API nằm trong cấu hình cục bộ.
