# Đánh giá và cân bằng nguồn lực

## Mốc lấy từ GitHub Projects

Ảnh view Table của Project `nhom08-66httt2` cho thấy issue #1–#10 đều có assignee, ngày bắt đầu, ngày đích và trạng thái Todo tại thời điểm chụp. Cột Estimate bị cắt và ảnh không hiển thị Milestone. Những ngày dưới đây là mốc đang hiển thị, đồng thời là mốc đề xuất giữ lại trong phương án cân bằng bằng cách chia giờ hỗ trợ. Cần kiểm tra lại trạng thái thực tế trước khi cập nhật.

| WBS | Issue | Assignee trong ảnh | Start Date (2026) | Target Date (2026) | Estimate PERT (giờ) |
| --- | --- | --- | --- | --- | --- |
| 1.1.1 | #1 | Maiquangvu206 | 30/11 | 01/12 | 4,00 |
| 1.1.2 | #2 | DoMinhTien21 | 02/12 | 03/12 | 5,00 |
| 1.1.3 | #3 | phanhoanglevy | 04/12 | 04/12 | 4,00 |
| 1.1.4 | #4 | hieuhayho1204 | 05/12 | 05/12 | 3,00 |
| 1.1.5 | #5 | huyenthule | 06/12 | 06/12 | 3,00 |
| 1.2.1 | #6 | hieuhayho1204 | 07/12 | 15/12 | 12,00 |
| 1.2.2 | #7 | DoMinhTien21 | 10/12 | 17/12 | 22,00 |
| 1.2.3 | #8 | phanhoanglevy | 14/12 | 20/12 | 12,00 |
| 1.3.1 | #9 | phanhoanglevy | 21/12 | 25/12 | 12,00 |
| 1.3.2 | #10 | phanhoanglevy | 22/12 | 27/12 | 8,00 |

## Phân bổ giờ sau cân bằng

Assignee chịu trách nhiệm đầu ra. Mỗi số trong bảng là giờ công thực hiện hoặc hỗ trợ, để nhóm có thể cộng tải theo người mà không tính hai lần.

| Issue | Quang | Huyền | Tiên | Hiếu | Vy | Tổng |
| --- | --- | --- | --- | --- | --- | --- |
| #1 | 4 | 0 | 0 | 0 | 0 | 4 |
| #2 | 0 | 0 | 5 | 0 | 0 | 5 |
| #3 | 0 | 0 | 0 | 0 | 4 | 4 |
| #4 | 0 | 0 | 0 | 3 | 0 | 3 |
| #5 | 0 | 3 | 0 | 0 | 0 | 3 |
| #6 | 1 | 1 | 2 | 7 | 1 | 12 |
| #7 | 3 | 3 | 11 | 1 | 4 | 22 |
| #8 | 3 | 3 | 1 | 1 | 4 | 12 |
| #9 | 1 | 2 | 2 | 4 | 3 | 12 |
| #10 | 3 | 2 | 2 | 0 | 1 | 8 |

- **#6:** Hiếu giữ giao diện. Tiên kiểm tra đầu nối, Vy thử dữ liệu, Huyền rà trường và Quang chuẩn bị dữ liệu bàn giao.
- **#7:** Tiên giữ phần tích hợp. Vy ghép cặp để chạy phản hồi mẫu và thử lịch. Hiếu kiểm thử lỗi, Huyền chuẩn bị tình huống, Quang hỗ trợ rà quy tắc và minh chứng.
- **#8–#10:** Vy giữ đầu ra chính. Chia phần chuẩn bị dữ liệu, kiểm thử, soát báo cáo và slide cho các thành viên theo bảng.

## Mức sử dụng trước và sau điều chỉnh

Trước điều chỉnh quy toàn bộ E cho assignee trong ảnh. Sau điều chỉnh dùng giờ ở bảng trên. Utilization = giờ được giao / giờ hữu ích. Tính theo phần trăm chưa làm tròn: dưới 60% dư tải, 60–85% an toàn, trên 85–100% cận biên, trên 100% quá tải.

| Giai đoạn | Thành viên | Quỹ giờ | Trước (giờ / %) | Sau (giờ / %) |
| --- | --- | --- | --- | --- |
| 1.1 | Quang | 4,50 | 4 / 88,89% | 4 / 88,89% |
| 1.1 | Huyền | 4,50 | 3 / 66,67% | 3 / 66,67% |
| 1.1 | Tiên | 7,50 | 5 / 66,67% | 5 / 66,67% |
| 1.1 | Hiếu | 5,25 | 3 / 57,14% | 3 / 57,14% |
| 1.1 | Vy | 6,00 | 4 / 66,67% | 4 / 66,67% |
| 1.2 | Quang | 9,00 | 0 / 0,00% | 7 / 77,78% |
| 1.2 | Huyền | 9,00 | 0 / 0,00% | 7 / 77,78% |
| 1.2 | Tiên | 15,00 | 22 / 146,67% | 14 / 93,33% |
| 1.2 | Hiếu | 10,50 | 12 / 114,29% | 9 / 85,71% |
| 1.2 | Vy | 12,00 | 12 / 100,00% | 9 / 75,00% |
| 1.3 | Quang | 4,50 | 0 / 0,00% | 4 / 88,89% |
| 1.3 | Huyền | 4,50 | 0 / 0,00% | 4 / 88,89% |
| 1.3 | Tiên | 7,50 | 0 / 0,00% | 4 / 53,33% |
| 1.3 | Hiếu | 5,25 | 0 / 0,00% | 4 / 76,19% |
| 1.3 | Vy | 6,00 | 20 / 333,33% | 4 / 66,67% |

| Thành viên | Quỹ cả dự án | Trước (giờ / %) | Sau (giờ / %) |
| --- | --- | --- | --- |
| Quang | 18,00 | 4 / 22,22% | 15 / 83,33% |
| Huyền | 18,00 | 3 / 16,67% | 14 / 77,78% |
| Tiên | 30,00 | 27 / 90,00% | 23 / 76,67% |
| Hiếu | 21,00 | 15 / 71,43% | 16 / 76,19% |
| Vy | 24,00 | 36 / 150,00% | 17 / 70,83% |

Chênh lệch cao nhất – thấp nhất toàn dự án giảm từ **133,33** xuống **12,50 điểm phần trăm**. Sau điều chỉnh không có ai vượt quỹ ở cấp giai đoạn hoặc toàn dự án theo giờ giả định. Tuần 2 và 3, phân bổ theo thứ tự Quang, Huyền, Tiên, Hiếu, Vy lần lượt là **3/3/7/5/4** và **4/4/7/4/5 giờ**. Hiếu ở tuần 2 và Tiên ở cả hai tuần vẫn cận biên. Dự phòng 12,75 giờ nằm ngoài phân công cơ sở. Khi dùng phải trừ vào giờ còn rảnh của người thực sự làm.

## Khoảng trống kỹ năng và điều kiện giữ mốc

- **#7 – tích hợp LLM:** Theo điểm dự kiến, chỉ Tiên đạt mức 4. Đây là điểm nghẽn đơn điểm. Dùng một phần giờ hỗ trợ của Vy để ghép cặp, chạy thử dữ liệu mẫu và viết lại các bước xử lý lỗi. Nếu API chưa sẵn sàng, thử luồng với phản hồi mô phỏng và ghi rõ chế độ đã dùng.
- **#8 – giữ trạng thái khi lập lại lịch:** Vy có thể xây dựng với lịch mẫu, nhưng cần Tiên rà cách nhận và áp dụng lịch mới trước khi tích hợp. Kiểm NT-03 sớm để tránh lỗi ghi đè việc đã xong.
- **#9 và #10 – bàn giao tuần cuối:** Hiếu rà phiếu lỗi, Huyền chuẩn bị dữ liệu và Quang so kết quả với báo cáo. Chốt nội dung báo cáo sau khi có kết quả #9. Nếu một người mất giờ do thi, rà quỹ tuần đó rồi giãn mốc hoặc giao lại phần hỗ trợ.
- Ngày #1–#5 đã qua theo ảnh nhưng trạng thái vẫn là Todo. Đối chiếu với tài liệu TASK01 đã nộp để cập nhật trạng thái theo thực tế. Quỹ trong bảng là quỹ kế hoạch, không dùng thay số giờ đã làm.

## Đồng bộ sau khi nhóm xác nhận

Kiểm tra quỹ giờ và bảng Estimate hiện tại, rồi nhập E và ngày đã thống nhất cho #1–#10 trên cùng Project. Nếu phải dời mốc, sửa bảng này và Project cùng lúc. Ghi nhận một ảnh Table thấy đủ Estimate và ngày sau cập nhật.

## Tải từng tuần sau điều chỉnh

Mỗi ô ghi giờ được giao trên giờ hữu ích. Tuần 2 và tuần 3 cộng lại bằng giai đoạn 1.2.

| Tuần | Quang | Huyền | Tiên | Hiếu | Vy | Tổng giao |
| --- | --- | --- | --- | --- | --- | ---: |
| 30/11–06/12 | 4/4,50 | 3/4,50 | 5/7,50 | 3/5,25 | 4/6,00 | 19 |
| 07/12–13/12 | 3/4,50 | 3/4,50 | 7/7,50 | 5/5,25 | 4/6,00 | 22 |
| 14/12–20/12 | 4/4,50 | 4/4,50 | 7/7,50 | 4/5,25 | 5/6,00 | 24 |
| 21/12–27/12 | 4/4,50 | 4/4,50 | 4/7,50 | 4/5,25 | 4/6,00 | 20 |
| Toàn dự án | 15/18,00 | 14/18,00 | 23/30,00 | 16/21,00 | 17/24,00 | 85 |

### Bàn giao để giữ mốc

- **#6:** Hiếu làm luồng nhập và kiểm dữ liệu ở tuần 2, rồi hoàn thành phần còn lại trước 15/12. Tiên thử đầu nối bằng dữ liệu mẫu trong lúc chờ giao diện.
- **#7 và #8:** Tiên phụ trách tích hợp. Vy làm lưu trạng thái bằng lịch mẫu từ 14/12 và ghép cặp thử bộ xếp lịch. Chốt đầu ra #7 trước 17/12 để còn thời gian nối và kiểm #8 trước 20/12.
- **#9 và #10:** Hiếu rà phiếu kết quả do Vy gửi. Quang và Huyền có thể chuẩn bị khung báo cáo và slide. Điền kết quả thực tế sau khi #9 nghiệm thu, rồi chốt hướng dẫn trước 27/12.

## Mô phỏng khi lệch kế hoạch

| Tình huống | Tải mới | Cách xử lý dự kiến |
| --- | --- | --- |
| Tiên mất 2 giờ rảnh tuần 3 | Quỹ từ 7,50 xuống 6,00. Tải 7/6 = 116,67% | Chuyển 1 giờ thử lịch mẫu cho Vy nếu Vy còn 1 giờ. Tiên giữ phần tích hợp |
| Hiếu cần thêm 1 giờ tuần 2 | Tải 6/5,25 = 114,29% | Huyền chạy lại dữ liệu lỗi từ bộ mẫu, Hiếu rà kết quả. Huyền còn 1,50 giờ ở tuần này |
| #7 tăng từ E 22 lên P 40 | Tăng 18 giờ, vượt 12,75 giờ dự phòng chung | Đo lại phần còn lại và rà lịch. Dùng phản hồi mô phỏng để xác minh sớm. Báo Quang nếu cần dời mốc hoặc xin đổi phạm vi |
| NT-03 chưa đạt ở tuần 4 | #10 thiếu kết quả xác nhận luồng lập lại lịch | Ghi bước tái hiện, chuyển cho người làm #8 và chốt buổi chạy lại trước khi hoàn tất báo cáo |

## Nhật ký cập nhật Project

Khi nhập số, kiểm đúng số issue, mã WBS, assignee và milestone. Điền Estimate theo E. Nếu số đang dùng bằng E, ghi nhận đã đối chiếu. Khi đổi ngày, ghi ngày trước, ngày sau, lý do và issue phụ thuộc. Chụp lại Table hiển thị đủ Estimate và các mốc sau khi hoàn tất.

Mỗi lượt cập nhật lưu ngày, người nhập, người rà, liên kết Project và danh sách trường đã thay đổi. Việc chuẩn bị bảng này chưa xác nhận thay đổi trên GitHub.
