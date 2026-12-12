# Ước lượng PERT cho WBS cấp 3

O, M, P lần lượt là giờ công khi thuận lợi, thường gặp và bất lợi. E = (O + 4M + P) / 6. Sigma = (P − O) / 6. Số giờ là nỗ lực của cả gói, gồm cả hỗ trợ có phân bổ trong tệp 03. Sigma từ 2 giờ được đánh dấu để theo dõi kỹ hơn.

| WBS | Issue | O | M | P | E | Sigma | Cơ sở ước lượng | Phi nhân lực |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1.1.1 | #1 | 2 | 4 | 6 | 4,00 | 0,67 | Ví dụ trước và sau đổi lịch, ba mốc SMART, một lượt họp chốt mục tiêu | Máy cá nhân và 1 tệp Markdown |
| 1.1.2 | #2 | 3 | 5 | 7 | 5,00 | 0,67 | Một luồng chính, quy tắc xếp lịch, 5 ca NT và rà chéo | Máy cá nhân, 5 bộ thử |
| 1.1.3 | #3 | 2 | 4 | 6 | 4,00 | 0,67 | Cây 3 cấp, từ điển 10 gói và kiểm phụ thuộc | Máy cá nhân, 1 tệp Markdown |
| 1.1.4 | #4 | 1 | 3 | 5 | 3,00 | 0,67 | 10 dòng RACI và đối chiếu 5 người | Máy cá nhân, 1 ma trận |
| 1.1.5 | #5 | 1 | 3 | 5 | 3,00 | 0,67 | Mẫu phiếu, ví dụ CR-01 và một lượt rà | Máy cá nhân, 1 phiếu mẫu |
| 1.2.1 | #6 | 8 | 11 | 20 | 12,00 | 2,00 ⚠ | Form, kiểm tra dữ liệu, màn hình sửa phiên và tích hợp giao diện | Máy cá nhân, 3 mẫu nhập |
| 1.2.2 | #7 | 12 | 20 | 40 | 22,00 | 4,67 ⚠ | 1 tích hợp LLM, bộ kiểm cấu trúc, xếp lịch và xử lý thiếu giờ/lỗi AI | Tối đa 45 lượt LLM, 0 giờ GPU |
| 1.2.3 | #8 | 6 | 11 | 22 | 12,00 | 2,67 ⚠ | Xác nhận, lưu tiến độ, xếp lại lịch, tích hợp và sửa lỗi | Máy cá nhân, 2 luồng thử |
| 1.3.1 | #9 | 6 | 11 | 22 | 12,00 | 2,67 ⚠ | Chuẩn bị và làm sạch dữ liệu giả lập, 5 ca NT, ghi lỗi và chạy lại | 5 bộ thử, tối đa 25 lượt LLM |
| 1.3.2 | #10 | 4 | 8 | 12 | 8,00 | 1,33 | Báo cáo, hướng dẫn chạy, chuẩn bị slide và diễn tập | Máy cá nhân, 1 báo cáo và 1 bộ slide |

## Tổng hợp Bottom-Up

| Nhóm WBS | Gói | Giờ công E |
| --- | --- | --- |
| 1.1 | 1.1.1 đến 1.1.5 | 19,00 |
| 1.2 | 1.2.1 đến 1.2.3 | 46,00 |
| 1.3 | 1.3.1 đến 1.3.2 | 20,00 |
| Tổng cơ sở | 10 gói | 85,00 |
| Dự phòng | 15% × 85 | 12,75 |
| Tổng có dự phòng | Giờ công | 97,75 |

Ví dụ #7 có E = (12 + 4 × 20 + 40) / 6 = 22 giờ và sigma = 4,67 giờ. P tăng do có thể gặp phản hồi sai cấu trúc, lỗi giới hạn lượt gọi hoặc phải sửa quy tắc khi tích hợp. Gói #6, #8 và #9 cũng có sigma từ 2 giờ. Nhóm nên thử dữ liệu mẫu sớm và dành thời gian chạy lại sau khi sửa.

Họp chốt mục tiêu nằm trong #1. Chuẩn bị dữ liệu giả lập, kiểm thử và sửa lỗi được tính trong #6–#9. Báo cáo, slide và diễn tập nằm trong #10. Các hạng mục ngoài phạm vi như đồng bộ Google Calendar và huấn luyện mô hình riêng không được tính. Chi tiết ngân sách và hạn mức ở [tệp 05](./05_du_toan_chi_phi_va_ha_tang.md).

## Phân rã kịch bản khả dĩ nhất M

| Issue | Đầu việc và giờ công cấu thành | M (giờ) | Điều làm tăng lên P |
| --- | --- | ---: | --- |
| #1 | Họp chốt mục tiêu 1 giờ, viết tổng quan và SMART 2 giờ, rà ví dụ 1 giờ | 4 | Phải viết lại mục tiêu sau góp ý |
| #2 | Liệt kê chức năng và giới hạn 1 giờ, viết quy tắc và ca thử 3 giờ, rà chéo 1 giờ | 5 | Phải làm lại ca vì hiểu khác phạm vi |
| #3 | Lập cây 1 giờ, viết từ điển 2 giờ, rà phụ thuộc 1 giờ | 4 | Đổi cách chia gói và cập nhật mã |
| #4 | Chuẩn bị mã 1 giờ, lập ma trận 1 giờ, so phân công 1 giờ | 3 | Có gói chưa rõ người chịu trách nhiệm |
| #5 | Viết quy trình 1 giờ, điền CR-01 1 giờ, rà WBS/RACI 1 giờ | 3 | Phải sửa tiêu chí duyệt và đóng phiếu |
| #6 | Màn hình nhập 4 giờ, kiểm dữ liệu 2 giờ, chỉnh phiên 3 giờ, nối luồng và sửa lỗi 2 giờ | 11 | Đổi cấu trúc dữ liệu hoặc sửa lỗi giao diện nhiều bước |
| #7 | Cấu hình gọi AI 4 giờ, kiểm phản hồi 4 giờ, xếp lịch 7 giờ, tích hợp và sửa lỗi 5 giờ | 20 | API giới hạn lượt gọi hoặc phản hồi sai, phải chỉnh bộ xếp lịch |
| #8 | Lưu tiến độ 3 giờ, xếp lại lịch 5 giờ, nối luồng và sửa lỗi 3 giờ | 11 | Lịch mới ghi đè việc đã hoàn thành |
| #9 | Rà dữ liệu 2 giờ, chạy năm ca 4 giờ, ghi lỗi và chạy lại 5 giờ | 11 | Lỗi nối luồng khiến nhiều ca phải chạy lại |
| #10 | Viết báo cáo 3 giờ, hướng dẫn và dữ liệu mẫu 2 giờ, slide và diễn tập 3 giờ | 8 | Phải chạy lại demo để lấy minh chứng |

Kịch bản O giả định đầu vào và tiêu chí đã rõ, dữ liệu mẫu dùng được và chỉ cần một lượt rà. Với gói kỹ thuật, O còn giả định dùng lại được giao diện hoặc quy tắc hiện có. P phản ánh phần có khả năng phải làm lại như nêu trong bảng. Các số là ước lượng ban đầu để thành viên trực tiếp thực hiện rà, chưa phải giờ đã làm.

## Cách theo dõi sai lệch và dùng dự phòng

Ví dụ #6 có E = (8 + 4 × 11 + 20) / 6 = 12 giờ và sigma = (20 − 8) / 6 = 2 giờ. Kiểm riêng từng dòng rồi cộng E lên milestone. Sigma dùng để rà độ bất định của gói.

Nếu #7 đã dùng 18 giờ và còn 6 giờ dự kiến, dự báo mới là 24 giờ. Chênh 2 giờ so với E đưa vào lượt rà tải. Giữ E cơ sở, ghi riêng giờ đã dùng, giờ còn lại, nguyên nhân và người đủ quỹ để hoàn tất. Quỹ dự phòng 12,75 giờ là quỹ chung, chỉ sử dụng khi xác định được người và khung giờ có thể làm.
