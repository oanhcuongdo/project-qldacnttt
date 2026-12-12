# Phân công, cân bằng tải và vận hành issue

<!-- GHI CHÚ TẠM TH02 — HUYỀN VÀ HIẾU CHIA TỆP 03
Huyền đưa bản đầu lên nhánh nhóm, phụ trách phần tải và minh chứng vòng đời #1–#2. Quang và Tiên tự thực hiện issue của mình, rồi gửi SHA và link review để Huyền ghi.
Hiếu lấy bản mới nhất, cập nhật riêng phần CR-01 với link issue và quyết định thực tế. Hiếu cũng tự cập nhật dòng #5 ở tệp 02.
Gợi ý cho Huyền: docs(nhom08-66httt2): [task02] danh gia tai va ghi minh chung review
Gợi ý cho Hiếu: docs(nhom08-66httt2): [task02] ghi nhan xu ly yeu cau thay doi CR-01
-->

## Thống kê theo assignee chính

<!-- Huyền — Tính lại tổng giờ theo assignee khi đã xác nhận Estimate. -->

Số issue lấy từ kho Fork. Giờ công dùng Estimate sơ bộ của TASK02 và được tính toàn bộ cho assignee chính trong bảng này để thấy tải ban đầu.

| Thành viên | Issue | Số issue | Giờ dự kiến | Nhận xét |
| --- | --- | ---: | ---: | --- |
| Quang | #1 | 1 | 4 | Có thể hỗ trợ rà hồ sơ và báo cáo |
| Huyền | #5 | 1 | 3 | Có thể hỗ trợ dữ liệu thử và rà phạm vi |
| Tiên | #2, #7 | 2 | 27 | #7 cần tập trung kỹ năng tích hợp AI |
| Hiếu | #4, #6 | 2 | 15 | Tải chính ở luồng nhập và chỉnh kế hoạch |
| Vy | #3, #8, #9, #10 | 4 | 36 | Có 20 giờ dự kiến dồn vào kiểm thử và báo cáo |
| **Tổng** | **#1–#10** | **10** | **85** | |

Vy giữ đầu ra của #9–#10. Hiếu có thể rà ca kiểm thử, Huyền chuẩn bị dữ liệu mẫu và Quang đối chiếu báo cáo với kết quả. Tiên giữ tích hợp #7 và ghép cặp với Vy để có người chạy lại được dữ liệu mô phỏng. Nhóm đối chiếu giờ rảnh trước khi chốt ngày.

## Mô phỏng vòng đời hai issue

<!-- HUYỀN — Ghi minh chứng vòng đời ở mục này và mục Nhật ký bên dưới sau khi Quang và Tiên gửi kết quả thật. -->

Chọn [#1](https://github.com/Maiquangvu206/project-qldacnttt/issues/1) do Quang thực hiện và [#2](https://github.com/Maiquangvu206/project-qldacnttt/issues/2) do Tiên thực hiện, Quang xác nhận. Hai issue vẫn mở khi kiểm tra. Các bước dưới đây là kịch bản thực hành, chưa có SHA commit hoặc bằng chứng review để ghi đã hoàn tất.

1. Assignee tự chuyển issue từ Todo sang In Progress rồi bình luận xác nhận bắt đầu và đầu ra sẽ bàn giao.
2. Thành viên cập nhật tệp thuộc phần mình trên nhánh nhóm. Gắn tham chiếu trong commit, ví dụ `docs(nhom08-66httt2): [task02] doi chieu muc tieu voi WBS (Refs #1)` hoặc `docs(nhom08-66httt2): [task02] bo sung tieu chi nghiem thu (Refs #2)`.
3. Chuyển sang In Review và bình luận kèm link tệp hoặc commit. Quang đối chiếu checklist, tick từng mục đã đạt và bình luận phê duyệt. Với #1, Quang giữ cả R và A theo RACI, có thể nhờ Tiên rà chéo trước khi xác nhận.
4. Chuyển sang Done và đóng issue sau khi đủ minh chứng. Lưu ảnh review hoặc liên kết bình luận, cùng SHA đã đẩy lên GitHub. `Refs #id` dùng để tham chiếu. Nếu dùng `Closes #id` trong PR, vẫn kiểm tra issue đã đóng và trạng thái Board đã đúng.

| Issue | Đầu ra để rà | Commit tham chiếu | Review và đóng |
| --- | --- | --- | --- |
| [#1](https://github.com/Maiquangvu206/project-qldacnttt/issues/1) | Tệp tổng quan và mục tiêu SMART | Chưa có SHA đã xác minh | Chờ minh chứng |
| [#2](https://github.com/Maiquangvu206/project-qldacnttt/issues/2) | Tệp phạm vi và năm ca nghiệm thu | Chưa có SHA đã xác minh | Chờ minh chứng |

### Đối chiếu minh chứng vòng đời

| Issue | Nhận việc | Commit tham chiếu | Review | Kết quả cuối |
| --- | --- | --- | --- | --- |
| [#1](https://github.com/Maiquangvu206/project-qldacnttt/issues/1) | Chưa có minh chứng trong hồ sơ | [`3ba55e8`](https://github.com/Maiquangvu206/project-qldacnttt/commit/3ba55e88045b45d8bea4a588d67d30fba1137848) | Chưa có minh chứng trong hồ sơ | Đang mở (`open`), chưa có minh chứng review và đóng issue |
| [#2](https://github.com/Maiquangvu206/project-qldacnttt/issues/2) | Chưa có minh chứng trong hồ sơ | [`bc87177`](https://github.com/Maiquangvu206/project-qldacnttt/commit/bc87177d93c9ab4ee943b7fad0725bff141c5bb0) | Chưa có minh chứng trong hồ sơ | Đang mở (`open`), chưa có minh chứng review và đóng issue |

## Phiếu mô phỏng [CR-01] Đồng bộ Google Calendar

<!-- HIẾU — Cập nhật mục này và mục Ghi nhận CR-01 bên dưới sau khi có số issue, bình luận quyết định và trạng thái đóng. -->

- **Nguồn phát sinh:** Tình huống giả lập từ TASK01. Sinh viên đề xuất lấy giờ rảnh từ Google Calendar để giảm nhập tay.
- **Tác động:** #6 phải đổi luồng nhập và kiểm tra quyền. #7 cần rà cách dùng thời gian lấy từ lịch. #9 phải bổ sung ca chấp thuận, từ chối và thu hồi quyền. Hiếu, Tiên và Vy cần thêm thời gian nên có thể ảnh hưởng mốc demo.
- **Phương án:** Giữ nhập tay cho bản demo. Xem lại đồng bộ sau khi hoàn tất NT-01–NT-05 và thử được cơ chế quyền truy cập.
- **Quyết định mô phỏng:** Hoãn khỏi bản demo hiện tại. Khi thực hành trên GitHub, nhóm trưởng bình luận lý do, gắn `type:change-request` và `out-of-scope`, rồi chọn Close as not planned. Chưa có issue CR-01 được xác minh để gắn số hoặc link thật.

## Đóng góp cá nhân

Mỗi thành viên tự cập nhật các issue mình giữ vai trò R, gồm mô tả, nghiệm thu, Estimate, ngày và bình luận nhận việc. Sau đó tự cập nhật dòng ánh xạ tương ứng trong tệp 02. Mỗi bạn dùng định danh GitHub cá nhân để có ít nhất một commit `[task02]`. Ghi mã commit thật khi đã đẩy lên nhánh nhóm.

## Phân công cập nhật hồ sơ và issue

| Thành viên | Phần việc trên GitHub | Phần hồ sơ tự cập nhật |
| --- | --- | --- |
| Quang | Nhận #1, rà #2, ghi quyết định CR-01 | Cấu hình Project và minh chứng các view, dòng #1 trong ma trận |
| Tiên | Nhận #2, mô phỏng đủ vòng đời và rà #7 | Dòng #2 và #7, gửi link commit thật của #2 cho Huyền |
| Vy | Rà #3, #8, #9, #10 và mốc bàn giao | Dòng #3, #8, #9, #10 và đối chiếu đủ 10 gói |
| Huyền | Rà #4, #6 và kiểm chứng review #1–#2 | Dòng #4 và #6, phần tải và minh chứng vòng đời |
| Hiếu | Rà #5, lập và theo dõi CR-01 | Dòng #5, phần tác động và quyết định CR-01 |

Mỗi người sửa dòng hoặc mục được giao, kiểm tra thay đổi và ghi một commit của chính mình có mã [task02]. Khi cập nhật tệp dùng chung, lấy phiên bản mới nhất trước để tránh ghi đè phần người khác.

## Nhật ký cần ghi khi thực hành #1 và #2

<!-- Huyền — Điền SHA và link review thật. Quang làm #1, Tiên làm #2. -->

| Bước | #1 — Quang | #2 — Tiên |
| --- | --- | --- |
| Nhận việc | Bình luận thời điểm bắt đầu, đầu ra là tệp 01 | Bình luận thời điểm bắt đầu, đầu ra là tệp 02 |
| Làm và liên kết | Commit nội dung đã sửa có Refs #1 rồi lưu SHA | Commit nội dung đã sửa có Refs #2 rồi lưu SHA |
| Gửi review | Chuyển In Review, dẫn tệp hoặc commit. Tiên có thể rà chéo vì Quang giữ A/R | Chuyển In Review, gửi Quang link và nêu hai tiêu chí cần kiểm |
| Xác nhận | Kiểm tình huống ví dụ và mốc đo. Tick mục đã đạt, ghi kết quả | Quang đối chiếu giới hạn web demo và đủ năm ca NT trước khi tick |
| Đóng | Chuyển Done, đóng issue và lưu link bình luận | Chuyển Done, đóng issue sau phê duyệt, lưu ảnh hoặc link review |

Bảng trên là cách thực hiện. Sau mỗi lượt, ghi ngày thao tác, người thực hiện, SHA commit, link bình luận review và link ảnh. Nếu thiếu bước hoặc thiếu minh chứng, giữ trạng thái chưa xác minh trong bảng kết quả phía trên.

## Ghi nhận CR-01 sau khi có issue thật

### Kết quả xử lý CR-01

- **Issue:** Chưa có minh chứng trong hồ sơ (chưa xác minh số và URL thật của CR-01 trên GitHub)
- **Yêu cầu mô phỏng:** Đọc giờ bận trên Google Calendar để gợi ý giờ rảnh.
- **Tác động:** #6 phải sửa luồng nhập và xử lý quyền, #7 phải rà dữ liệu xếp lịch, #9 phải bổ sung ca cấp và từ chối quyền.
- **Quyết định ghi nhận:** Chưa có minh chứng trong hồ sơ (chưa xác minh quyết định thật của Quang và lý do)
- **Minh chứng:** Chưa có minh chứng trong hồ sơ (chưa xác minh link bình luận và trạng thái cuối của CR-01)
- **Ảnh lưu trong hồ sơ:** Chưa có minh chứng trong hồ sơ (chưa có ảnh `images/issue_review_sample.png` hoặc ảnh CR-01)

<!-- Hiếu — Điền số issue, link quyết định của Quang và trạng thái đóng. -->

1. Hiếu tạo issue mang tiền tố [CR-01], ghi việc đọc lịch để gợi ý giờ rảnh, gắn nhãn type:change-request và nêu rõ đây là tình huống mô phỏng.
2. So hai phương án: thêm ngay vào demo hoặc hoãn. Nếu thêm, #6 phải xử lý kết nối và xác nhận giờ rảnh, #7 cần rà quy tắc xếp lịch, #9 cần thử khi cấp, từ chối và thu hồi quyền. Nhóm chưa có ước lượng đủ tin cậy cho phần phát sinh.
3. Quang ghi quyết định. Với phương án hoãn khỏi demo, thêm nhãn out-of-scope và đóng theo lý do Close as not planned. Giữ nhập tay trong demo. Điều kiện xem lại là đã chạy đủ năm ca hiện tại và thử được cơ chế quyền.
4. Hiếu lưu số issue thật, dẫn tới bình luận của Quang, ghi trạng thái đóng và chèn link ảnh nếu có. Đối chiếu tệp 02 để chắc CR-01 không bị tính thành gói WBS thực thi thứ 11.

### Kiểm tra tải trước đợt bàn giao

<!-- Huyền — Rà tải tuần cuối và ghi người hỗ trợ nếu có thay đổi. -->

Vy đang có 20 giờ sơ bộ ở #9 và #10 trong tuần cuối. Nếu giờ rảnh không đủ, tách phần chuẩn bị dữ liệu cho Huyền, phần so lỗi cho Hiếu và phần rà báo cáo cho Quang. Vy giữ trách nhiệm thực hiện chính. Ghi rõ đầu ra, người hỗ trợ và ngày giao lại. Phân bổ giờ chi tiết và so với quỹ khả dụng được phản ánh trong TASK03.
