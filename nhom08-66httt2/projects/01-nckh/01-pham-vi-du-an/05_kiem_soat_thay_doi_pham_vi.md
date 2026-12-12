# Kiểm soát thay đổi phạm vi

**Người phụ trách tệp TASK01** — Lê Thị Thu Huyền.

1. **Đề xuất.** Người đề xuất ghi mã yêu cầu, ngày, mô tả, lý do, kết quả mong muốn và các tệp hoặc gói WBS có thể bị ảnh hưởng.
2. **Đánh giá.** BA làm rõ nhu cầu. Tech Lead và người thực hiện ước lượng công sức, ảnh hưởng tới phụ thuộc, lịch và kỹ thuật. QA rà soát tiêu chí nghiệm thu và các tình huống cần kiểm thử lại.
3. **Quyết định.** Nhóm trưởng ghi rõ chấp thuận, hoãn hoặc từ chối cùng lý do. Nếu yêu cầu làm thay đổi sản phẩm hoặc tiêu chí nộp bài, nhóm tham vấn giảng viên trước khi triển khai.
4. **Cập nhật.** Với yêu cầu được duyệt, người phụ trách cập nhật tuyên bố phạm vi, WBS, RACI và kịch bản kiểm thử liên quan. Nhóm trưởng thông báo phạm vi mới cho các thành viên.
5. **Đóng yêu cầu.** Người phụ trách ghi kết quả thực hiện và bằng chứng kiểm thử. Nhóm trưởng xác nhận hoàn tất.

## Mẫu ghi nhận yêu cầu

| Trường | Nội dung cần ghi |
| --- | --- |
| Mã, ngày và người đề xuất | Mã duy nhất theo dạng CR-01, thời điểm ghi nhận và tên người đề xuất |
| Thay đổi và lý do | Hiện trạng, thay đổi mong muốn và nhu cầu mà thay đổi giải quyết |
| Phương án và tác động | Phần việc thêm hoặc bớt, mã WBS, công sức, phụ thuộc và tiêu chí nghiệm thu bị ảnh hưởng |
| Quyết định | Chấp thuận, hoãn hoặc từ chối, kèm người quyết định và lý do |
| Thực hiện và xác minh | Người phụ trách, tài liệu phải sửa, hạn xử lý và bằng chứng nghiệm thu |
| Trạng thái | Mới, đang đánh giá, đã duyệt, hoãn, từ chối hoặc đã đóng |

## Ví dụ minh họa

Giả sử có đề xuất **CR-01** để lấy giờ rảnh từ Google Calendar thay cho việc nhập tay. Nếu nhận đề xuất, nhóm phải sửa màn hình nhập giờ rảnh (gói 1.2.1) và kiểm thử trường hợp người dùng từ chối cấp quyền truy cập lịch (gói 1.3.1).

Trong ví dụ này, nhóm hoãn đề xuất đến sau bản demo để giữ mốc bốn tuần. Sinh viên vẫn nhập giờ rảnh trên màn hình hiện có. Nếu đề xuất được duyệt sau đó, Quang sẽ theo dõi việc cập nhật phạm vi, WBS, RACI và tiêu chí nghiệm thu.

## Trường hợp cần mở phiếu thay đổi

- Thêm chức năng mới, bỏ một chức năng đã thống nhất hoặc đổi cách người dùng hoàn thành một luồng chính.
- Sửa mốc hoặc sản phẩm bàn giao đã chốt.
- Thay đổi kết quả mong đợi của một ca NT, hoặc thêm ca mới do phạm vi mở rộng.
- Sửa lỗi chính tả và sửa lỗi để đáp ứng tiêu chí hiện có thuộc công việc thường ngày. Nếu cách sửa đòi hỏi đổi tiêu chí hay bỏ chức năng, nhóm mở phiếu.

## Điền phiếu và so sánh phương án

1. Ghi hiện trạng bằng một tình huống cụ thể. Ví dụ, sinh viên phải nhập từng khung giờ rảnh trên màn hình.
2. Nêu mục tiêu của thay đổi. Người đánh giá cần hiểu sinh viên hoặc nhóm được lợi gì và cách kiểm tra lợi ích đó.
3. Đối chiếu tệp 02 để xác định chức năng hoặc điều kiện nghiệm thu nào thay đổi. Tra mã trong tệp 03 rồi xem người liên quan trong tệp 04.
4. So ít nhất hai phương án có thể thực hiện, kể cả giữ phạm vi hiện tại. Ghi ảnh hưởng đến thời gian, công sức, phụ thuộc và dữ liệu.
5. Ghi quyết định, lý do và điều kiện xem lại nếu hoãn. Khi nhóm chấp thuận, ghi người thực hiện, mốc và minh chứng cần có để đóng phiếu.

### Các câu hỏi dùng khi đánh giá tác động

| Nội dung | Câu hỏi cần trả lời |
| --- | --- |
| Phạm vi | Luồng nào đổi? Điều nào trong tệp 02 cần bổ sung hoặc bỏ? |
| Công sức | Cần sửa những gói nào? Có thêm phụ thuộc hoặc quyền truy cập không? |
| Tiến độ | Gói nào phải chờ? Mốc tuần 2, 3 hoặc 4 bị ảnh hưởng ra sao? |
| Kiểm thử | Ca NT nào phải chạy lại? Có cần tình huống mới hoặc dữ liệu thử mới không? |
| Duyệt và bàn giao | Ai quyết định? Ai sửa tài liệu, ai xác nhận và dựa vào minh chứng gì? |

## Phiếu CR-01 đã điền minh họa

| Trường | Nội dung |
| --- | --- |
| Hiện trạng | Sinh viên nhập giờ rảnh bằng tay. Demo chưa đồng bộ với lịch bên ngoài. |
| Thay đổi đề xuất | Đọc lịch Google Calendar sau khi sinh viên đồng ý cấp quyền để giảm công nhập. |
| Tác động dự kiến | Sửa màn hình và dữ liệu của 1.2.1. Gói 1.3.1 cần thử hai tình huống cấp quyền và từ chối. Nếu dữ liệu lịch được dùng khi xếp phiên, kiểm tra lại NT-01 và NT-02. |
| Phương án trong demo | Giữ cách nhập tay. Sinh viên vẫn dùng được các luồng hiện có. |
| Quyết định minh họa | Hoãn tới sau demo. Chưa có ước lượng tích hợp và nhóm cần giữ mốc bốn tuần. |
| Điều kiện xem lại | Hoàn thành năm ca nghiệm thu hiện tại và thử được cách xin quyền, đọc lịch, xử lý khi quyền bị thu hồi. |
| Nếu duyệt sau | Sửa tệp 02, cập nhật đầu ra ở 03 và trách nhiệm ở 04. Ghi ca kiểm thử mới trước khi triển khai. |

### Điều kiện đóng phiếu

Với phiếu đã duyệt, người thực hiện ghi liên kết tới tài liệu hoặc bản demo đã cập nhật và kết quả ca kiểm thử liên quan. Nhóm trưởng đối chiếu với quyết định ban đầu rồi xác nhận đóng. Phiếu hoãn giữ lý do cùng điều kiện xem lại để nhóm có thể mở lại khi có đủ thông tin.
