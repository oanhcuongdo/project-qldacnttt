# Ma trận RACI và kiểm soát phạm vi

## Phân công soạn tài liệu TASK01

- [01 — Tổng quan và mục tiêu](./01_tong_quan_va_muc_tieu.md) — Vũ Mai Quang
- [02 — Tuyên bố phạm vi](./02_tuyen_bo_pham_vi.md) — Đỗ Minh Tiên
- [03 — Phân rã công việc](./03_wbs_phan_ra_cong_viec.md) — Phan Hoàng Lê Vy
- [04 — RACI và kiểm soát phạm vi](./04_raci_va_kiem_soat_pham_vi.md) — Đỗ Minh Hiếu
- [05 — Kiểm soát thay đổi phạm vi](./05_kiem_soat_thay_doi_pham_vi.md) — Lê Thị Thu Huyền

## Ma trận trách nhiệm dự án

Phân công các gói xây dựng, kiểm thử và bàn giao bản demo là dự kiến.

R trực tiếp thực hiện. A chịu trách nhiệm cuối cùng. C được tham vấn. I được thông báo. A/R nghĩa là cùng một người thực hiện và chịu trách nhiệm cuối cùng.

| WBS | Vũ Mai Quang | Lê Thị Thu Huyền | Đỗ Minh Tiên | Đỗ Minh Hiếu | Phan Hoàng Lê Vy |
| --- | --- | --- | --- | --- | --- |
| 1.1.1 | A/R | C | I | I | I |
| 1.1.2 | A | C | R | C | I |
| 1.1.3 | A | C | C | C | R |
| 1.1.4 | A | C | C | R | I |
| 1.1.5 | A | R | C | C | I |
| 1.2.1 | I | C | A | R | C |
| 1.2.2 | I | C | A/R | C | I |
| 1.2.3 | I | C | A | C | R |
| 1.3.1 | I | C | C | A | R |
| 1.3.2 | A | C | C | I | R |

Các mã gói công việc tra tại [WBS và từ điển WBS](./03_wbs_phan_ra_cong_viec.md).

## Rà soát và bàn giao giữa các thành viên

1. Quang và Tiên đối chiếu mục tiêu ở tệp 01 với tiêu chí nghiệm thu ở tệp 02.
2. Vy dùng phạm vi trong tệp 02 để chia gói công việc. Nếu đổi mã WBS, Vy báo Hiếu sửa dòng tương ứng trong RACI.
3. Hiếu kiểm tra mỗi dòng có đúng một A và ít nhất một R. Quang theo dõi các thay đổi đã duyệt cho đến khi các tệp liên quan được cập nhật.

## Quy trình kiểm soát phạm vi

Thành viên ghi đề xuất thay đổi. BA làm rõ nhu cầu cùng người đề xuất. Nhóm đánh giá ảnh hưởng đến phạm vi, tiến độ, nhân lực và nghiệm thu. Nhóm trưởng ghi quyết định và lấy ý kiến giảng viên khi thay đổi ảnh hưởng đến yêu cầu học phần. Sau khi duyệt, người phụ trách cập nhật các tài liệu bị ảnh hưởng và thông báo cho cả nhóm. Xem [quy trình chi tiết](./05_kiem_soat_thay_doi_pham_vi.md).

## Cách lập và rà soát bàn giao

1. Người giữ vai trò **R** tự kiểm theo điều kiện hoàn tất trong WBS. Khi gửi phần việc, ghi mã gói, tên đầu ra và chỗ cần người nhận rà.
2. Người giữ vai trò **A** kiểm đầu ra với tiêu chí liên quan. Nếu còn thiếu dữ liệu hoặc minh chứng, ghi cụ thể mục cần bổ sung và trả lại cho R.
3. Người giữ vai trò **C** góp ý vào vấn đề cần chuyên môn của mình. Người giữ vai trò **I** nhận kết quả khi có thay đổi ảnh hưởng đến tiến độ hoặc phần việc.
4. Nếu một người giữ **A/R**, dùng tiêu chí trong WBS để tự kiểm và thông báo đầu ra đã sẵn sàng cho người làm gói tiếp theo.

### Bàn giao năm phần TASK01

| Tệp | Người làm | Người cần nhận kết quả | Nội dung người nhận kiểm tra |
| --- | --- | --- | --- |
| 01 | Quang | Tiên | Mục tiêu phải đo được bằng luồng demo hoặc ca nghiệm thu |
| 02 | Tiên | Vy và Hiếu | Giới hạn phạm vi, quy tắc lịch và ca NT đủ rõ để chia gói và thiết kế kiểm thử |
| 03 | Vy | Hiếu | Mã cấp 3 đủ để lập RACI. Mỗi gói có đầu ra và điều kiện hoàn tất |
| 04 | Hiếu | Quang và Huyền | Phân công đúng tên. Các mã bị tác động bởi thay đổi có người xử lý |
| 05 | Huyền | Quang | Phiếu ghi được tác động, người quyết định, việc cần cập nhật và cách đóng |

## Hai lượt bàn giao trong giai đoạn demo

### Từ nhập dữ liệu sang xếp lịch

Hiếu thực hiện 1.2.1 và gửi cho Tiên một đầu vào hợp lệ, một đầu vào thiếu hạn và một trường hợp giờ rảnh sai. Tiên rà các trường cần cho 1.2.2 trước khi dùng chúng để tạo lịch. Nếu phải thêm trường mới, hai người đối chiếu tệp 02 để xem đó là sửa chi tiết hay thay đổi tiêu chí cần ghi phiếu.

### Từ kiểm thử sang báo cáo

Vy chạy 1.3.1 rồi gửi Hiếu phiếu kết quả NT-01 đến NT-05. Với ca chưa đạt, Hiếu rà bước tái hiện và yêu cầu bổ sung nếu người khác chưa chạy lại được. Sau khi có kết quả, Vy tổng hợp ở 1.3.2. Quang đối chiếu báo cáo với minh chứng trước khi xác nhận bàn giao.

## Theo dõi khi có thay đổi về phân công

- Nêu rõ mã WBS, người đang làm, người nhận tiếp và đầu ra đã bàn giao.
- Cập nhật dòng RACI tương ứng rồi kiểm lại điều kiện một A và ít nhất một R.
- Báo người làm gói phụ thuộc nếu mốc giao thay đổi. Nếu thay đổi kéo theo việc thêm, bớt hoặc đổi tiêu chí, ghi phiếu theo [tệp 05](./05_kiem_soat_thay_doi_pham_vi.md).
- Giữ người phụ trách tài liệu TASK01 theo phân công đã chốt cho tới khi nhóm thống nhất thay đổi.
