# Tuyên bố phạm vi web demo

**Người phụ trách** Đỗ Minh Tiên  
**Hình thức demo đã chốt** Web app chạy trên trình duyệt

Bản demo phục vụ sinh viên lập kế hoạch học tập cá nhân. Sinh viên mở web, nhập mục tiêu, hạn hoàn thành và giờ rảnh, sau đó xem, chỉnh và xác nhận lịch do ứng dụng đề xuất. Phần việc WBS 1.1.2 hoàn tất khi tuyên bố phạm vi và năm ca nghiệm thu được rà soát trong chính tệp này.

## Trong phạm vi

- Nhập mục tiêu, môn học hoặc nhiệm vụ, hạn hoàn thành, mức ưu tiên và khung giờ rảnh.
- Dùng AI để gợi ý các bước học và ước lượng thời gian. Xếp từng bước vào giờ rảnh và báo rõ việc nào chưa xếp được.
- Cho phép xem, chỉnh, xác nhận kế hoạch và đánh dấu nhiệm vụ đã hoàn thành.
- Lập lại lịch cho phần việc còn lại khi hạn hoặc giờ rảnh thay đổi. Giữ trạng thái của phần việc đã hoàn thành.
- Nếu AI gặp lỗi, giữ lại thông tin sinh viên đã nhập để họ thử lại hoặc tự thêm việc cần làm.

## Ngoài phạm vi

- Phát triển ứng dụng cài đặt riêng cho Android, iOS hoặc máy tính.
- Đồng bộ với hệ thống quản lý học tập hoặc lịch bên ngoài.
- Chấm điểm, đánh giá năng lực hoặc làm bài thay sinh viên.
- Huấn luyện mô hình AI riêng hoặc triển khai trên quy mô toàn trường.

## Quy tắc xếp lịch

- Giờ bắt đầu phải trước giờ kết thúc. Thời lượng nhiệm vụ phải lớn hơn 0. Dữ liệu thiếu hoặc sai phải được báo trước khi tạo lịch.
- Mỗi phiên học phải kết thúc trong khung giờ rảnh và đúng hạn của nhiệm vụ. Các phiên trong một kế hoạch không được chồng lên nhau.
- Khi nhiều nhiệm vụ cùng cần một khung giờ, xét hạn gần hơn trước. Với cùng hạn, xét mức ưu tiên cao hơn trước.
- Khi không đủ giờ, hiển thị phần đã xếp và phần còn thiếu. Sau khi sinh viên chỉnh tay, kiểm tra lại các điều kiện trước khi xác nhận.

## Sản phẩm bàn giao và tiêu chí nghiệm thu

- **Hồ sơ TASK01:** Đủ phần tổng quan và mục tiêu, tuyên bố phạm vi, WBS ba cấp và từ điển, RACI và quy trình thay đổi. Mọi gói công việc trong WBS có đúng một người chịu trách nhiệm cuối cùng trong RACI.
- **Bản web demo:** Mở được trong trình duyệt và chạy được luồng nhập dữ liệu, nhận đề xuất, chỉnh và xác nhận lịch, cập nhật tiến độ và lập lại lịch. Các phiên học nằm trong giờ rảnh, không trùng nhau và không vượt hạn. Nhiệm vụ chưa xếp được và lỗi AI có thông báo tương ứng.
- **Kịch bản và kết quả kiểm thử:** Ghi dữ liệu đầu vào, kết quả mong đợi và kết quả thực tế cho cả năm tình huống NT-01 đến NT-05 bên dưới.
- **Báo cáo tổng kết:** Ghi nhận phạm vi thực hiện, kết quả kiểm thử, hạn chế của bản demo và cách tái hiện luồng minh họa.

### Kịch bản nghiệm thu bản demo

| Mã | Thiết lập và thao tác | Kết quả mong đợi |
| --- | --- | --- |
| NT-01 | Hai nhiệm vụ, thời lượng cộng lại 90 phút, có 120 phút rảnh trước hạn. Tạo và xác nhận lịch. | Cả hai nhiệm vụ được xếp. Không có phiên trùng giờ hoặc kết thúc sau hạn. |
| NT-02 | Cần 120 phút học nhưng chỉ có 60 phút rảnh trước hạn. Tạo lịch. | Lịch chỉ dùng tối đa 60 phút. Phần chưa xếp được hiển thị rõ để người dùng điều chỉnh. |
| NT-03 | Đánh dấu một nhiệm vụ hoàn thành, đổi hạn của nhiệm vụ còn lại rồi lập lại lịch. | Nhiệm vụ hoàn thành giữ nguyên trạng thái. Phần còn lại được xếp theo hạn mới hoặc báo không đủ giờ. |
| NT-04 | Mô phỏng AI hết thời gian chờ hoặc trả đề xuất sai định dạng. | Ứng dụng báo lỗi, giữ dữ liệu đã nhập và cho phép thử lại hoặc nhập nhiệm vụ thủ công. |
| NT-05 | Chỉnh một phiên sang giờ trùng phiên khác hoặc sau hạn rồi xác nhận. | Ứng dụng chỉ ra lỗi và cho phép sửa trước khi lưu. |

## Giả định và ràng buộc

- **Giả định:** Dữ liệu kiểm thử là dữ liệu giả lập. Sinh viên nhập mục tiêu và thời gian rảnh. Nhóm có quyền sử dụng dịch vụ AI phù hợp hoặc có thể dùng phản hồi mô phỏng để kiểm thử luồng.
- **Thời gian và nhân lực:** Năm thành viên hiện có đảm nhiệm công việc trong lịch học phần. Mốc bốn tuần là đề xuất, tính từ khi nhóm chốt phạm vi.
- **Công nghệ:** Nhóm đã chọn hình thức web app. Framework và dịch vụ AI sẽ được chọn sau khi thử tích hợp. Trước khi hiện lịch, ứng dụng kiểm tra đề xuất theo các quy tắc xếp lịch ở trên.

## Dữ liệu và điều kiện đầu vào

| Dữ liệu | Trường dùng trong demo | Cách xử lý khi thiếu hoặc sai |
| --- | --- | --- |
| Nhiệm vụ | Tên việc, hạn hoàn thành, mức ưu tiên | Chỉ rõ trường cần sửa trước khi tạo lịch |
| Giờ rảnh | Ngày, giờ bắt đầu, giờ kết thúc | Báo lỗi nếu giờ kết thúc bằng hoặc sớm hơn giờ bắt đầu |
| Gợi ý từ AI | Tên bước học, thời lượng tính bằng phút | Giữ dữ liệu đầu vào và cho thử lại hoặc nhập việc bằng tay |
| Phiên học | Nhiệm vụ tương ứng, giờ bắt đầu, giờ kết thúc | Kiểm tra giờ rảnh, hạn và trùng giờ trước khi lưu |
| Tiến độ | Việc đã hoàn thành và việc còn lại | Giữ phần đã hoàn thành khi lập lại lịch |

### Quy tắc trong các trường hợp dễ nhầm

- Hai phiên có thể liền nhau. Một phiên kết thúc 20:00 và phiên sau bắt đầu 20:00 không tính là trùng.
- Nếu còn 60 phút trước hạn và có hai việc cùng cần 60 phút, ứng dụng chỉ xếp một việc. Việc còn lại phải xuất hiện riêng trong danh sách chưa xếp.
- Nếu khung giờ kết thúc đúng vào hạn nộp, phiên học có thể kết thúc ở thời điểm đó. Phiên kết thúc muộn hơn phải báo lỗi.
- Khi sinh viên chỉnh lịch, ứng dụng kiểm tra cả vị trí mới lẫn các phiên đã có. Việc chỉnh chưa hợp lệ không được xác nhận.

## Hướng dẫn chạy năm ca nghiệm thu

Dùng dữ liệu giả lập và cố định phản hồi AI theo từng ca. Ghi giờ theo định dạng 24 giờ để người khác đọc lại được. Bảng dưới đây bổ sung thao tác cho các mã nghiệm thu đã nêu ở trên.

| Mã | Dữ liệu và thao tác cụ thể | Minh chứng lưu khi chạy |
| --- | --- | --- |
| NT-01 | Hai việc 30 và 60 phút cùng hạn thứ Sáu 17:00. Chỉ có một khung rảnh thứ Năm 19:00–21:00. Tạo rồi xác nhận lịch. | Lịch có hai phiên, đủ 90 phút và không trùng giờ |
| NT-02 | Hai việc cùng dài 60 phút và cùng hạn. Cho việc A ưu tiên cao hơn B. Chỉ mở thứ Năm 19:00–20:00. | Việc A được xếp. Việc B còn 60 phút và nằm trong danh sách chưa xếp |
| NT-03 | Đánh dấu việc A đã xong. Đổi hạn việc B từ thứ Sáu sang thứ Năm 18:00. Thêm khung thứ Năm 16:00–17:00 và lập lại lịch cho việc B dài 60 phút. | Trạng thái A giữ nguyên. B chuyển vào 16:00–17:00 |
| NT-04 | Chạy một lượt với AI hết thời gian chờ. Chạy lượt khác với dữ liệu gợi ý có thời lượng âm. | Thông báo lỗi và dữ liệu đầu vào vẫn còn để thử lại hoặc nhập tay |
| NT-05 | Đặt hai phiên liền nhau. Kéo phiên sau vào giữa phiên trước rồi xác nhận. Thử lại bằng cách kéo phiên ra sau hạn nộp. | Mỗi lượt có thông báo tương ứng và lịch hợp lệ trước đó vẫn còn |

### Phiếu ghi kết quả chạy thử

- **Mã ca và lần chạy** ghi mã NT, phiên bản demo hoặc mã commit, ngày và người chạy.
- **Đầu vào** lưu bộ dữ liệu giả lập và cách thiết lập phản hồi AI.
- **Kết quả thực tế** ghi thời gian từng phiên, trạng thái nhiệm vụ hoặc nội dung lỗi nhìn thấy.
- **Kết luận** ghi đạt, chưa đạt hoặc chưa chạy. Với ca chưa đạt, lưu các bước để người sửa có thể chạy lại.

Nhóm dùng kết quả thực tế trong báo cáo. Các giá trị ở bảng trên là điều kiện thử và kết quả dự kiến.
