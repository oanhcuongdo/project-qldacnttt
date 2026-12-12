# Tổng quan và mục tiêu dự án

**Nhóm** nhom08-66httt2  
**Đề tài** Ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI  
**Người phụ trách** Vũ Mai Quang

## Bối cảnh

Khi nhiều môn có bài phải nộp trong cùng một tuần, sinh viên phải tính xem nên làm bài nào trước và dành bao nhiêu thời gian cho từng bài. Nếu bận đột xuất, họ phải xếp lại lịch. Nhóm muốn thử dùng AI để chia bài thành các bước nhỏ và ước lượng thời gian. Ứng dụng dùng giờ rảnh và hạn nộp để xếp các bước đó vào lịch.

## Mục tiêu SMART

- Cuối tuần 2, hoàn thành màn hình nhập mục tiêu, nhiệm vụ, hạn, mức ưu tiên và giờ rảnh. Dùng dữ liệu giả lập để kiểm tra cả trường hợp nhập đúng lẫn nhập thiếu.
- Cuối tuần 3, hoàn thành bản demo cho phép tạo, chỉnh và xác nhận kế hoạch, đánh dấu việc đã làm và xếp lại những việc còn lại.
- Cuối tuần 4, kiểm thử đủ năm tình huống [NT-01 đến NT-05](./02_tuyen_bo_pham_vi.md#kịch-bản-nghiệm-thu-bản-demo) gồm đủ giờ, thiếu giờ, đổi hạn, lỗi AI và chỉnh lịch sai. Các phiên học đã xếp phải nằm trong giờ rảnh, không trùng nhau và không vượt hạn. Việc chưa xếp được phải được hiển thị riêng.

Các mốc trên là dự kiến, tính từ ngày nhóm chốt phạm vi.

## Tình huống sử dụng

Một sinh viên có bài nộp thứ Sáu và rảnh ba buổi tối. Sau khi nhập hạn nộp và giờ rảnh, bạn nhận được lịch gồm đọc đề, làm bài và soát lại trước khi nộp. Nếu tối thứ Tư bận, bạn bỏ khung giờ đó và xem ứng dụng có xếp được những việc còn lại trước thứ Sáu không.

## Sản phẩm và các bên liên quan

Nhóm dự kiến bàn giao bản demo lập kế hoạch học tập, bộ dữ liệu giả lập, kịch bản kiểm thử và hồ sơ phạm vi.

- **Sinh viên** nhập thông tin, xem và chỉnh kế hoạch.
- **Nhóm 08** xây dựng bản demo, chạy thử và ghi nhận kết quả.
- **TS. Đỗ Oanh Cường** góp ý và đánh giá theo yêu cầu học phần.

## Tình huống mẫu dùng xuyên suốt

Một sinh viên có bài báo cáo cần nộp trước 17:00 thứ Sáu. Để chạy thử, nhóm cố định gợi ý của AI thành ba việc với thời lượng biết trước. Nhờ vậy, cùng một đầu vào có thể dùng lại khi so sánh kết quả giữa các phiên bản demo.

| Việc cần làm | Thời lượng | Lịch đề xuất ban đầu |
| --- | --- | --- |
| Đọc đề và xác định yêu cầu | 30 phút | Thứ Hai, 19:00–19:30 |
| Viết báo cáo | 60 phút | Thứ Tư, 19:00–20:00 |
| Soát báo cáo trước khi nộp | 30 phút | Thứ Năm, 19:00–19:30 |

### Khi giờ rảnh thay đổi

1. Sinh viên xác nhận lịch ban đầu rồi đánh dấu việc đọc đề đã xong.
2. Sinh viên bỏ giờ rảnh tối thứ Tư và đổi giờ rảnh thứ Năm thành 19:00–20:30.
3. Sau khi lập lại lịch, sinh viên xem hai việc còn lại trong tối thứ Năm và xác nhận nếu thấy phù hợp.
4. Nhóm chạy lại với khung thứ Năm chỉ còn 19:00–20:00 để kiểm tra thông báo về việc chưa có giờ học.

Trong cả hai lượt, trạng thái đã hoàn thành của việc đọc đề phải được giữ. Thời gian soát bài chỉ được đưa vào lịch khi còn đủ chỗ trước hạn.

## Cách kiểm tra các mốc SMART

| Mốc dự kiến | Việc cần trình diễn | Minh chứng cần giữ |
| --- | --- | --- |
| Cuối tuần 2 | Nhập dữ liệu hợp lệ, sau đó thử bỏ hạn hoặc nhập giờ kết thúc sớm hơn giờ bắt đầu | Bộ dữ liệu mẫu và ảnh thông báo ở trường lỗi |
| Cuối tuần 3 | Tạo lịch, chỉnh một phiên, xác nhận, đánh dấu một việc đã xong rồi lập lại lịch | Lịch trước và sau khi chỉnh cùng trạng thái của từng việc |
| Cuối tuần 4 | Chạy đủ NT-01 đến NT-05 và ghi kết quả | Phiên bản demo, đầu vào, kết quả thực tế và kết luận từng ca |

### Câu hỏi nhóm cần trả lời khi xem demo

- Gợi ý có đủ rõ để sinh viên biết cần làm gì trong mỗi phiên học không? Nhóm ghi lại những bước bị sinh viên sửa hoặc bỏ trong lượt thử.
- Khi không còn đủ giờ trước hạn, người dùng có nhận ra việc nào chưa được xếp và còn thiếu bao nhiêu thời gian không?
- Khi sinh viên đổi lịch, ứng dụng có giữ việc đã xong và kiểm tra lại những phiên bị ảnh hưởng không?

Các mục tiêu trên phục vụ nghiệm thu bản demo trong học phần. Nhóm chưa có dữ liệu để kết luận ứng dụng cải thiện điểm số hoặc kết quả học tập dài hạn.
