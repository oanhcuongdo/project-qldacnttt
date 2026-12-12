# Dự toán chi phí và hạ tầng

## Hạ tầng và dữ liệu cho bản demo

- **Máy tính:** 5 máy cá nhân theo kế hoạch, lấy CPU 2 nhân và RAM 8 GB làm mức kiểm tra ban đầu cho web chạy cục bộ. Dùng máy của thành viên khác làm dự phòng trình bày. Mức này là giả định, cần chạy thử trên máy được chọn.
- **Cloud/GPU:** 0 giờ GPU và 0 tháng thuê VPS trong phương án demo cục bộ. Khi cần chia sẻ bản trình diễn, thống nhất lại cách triển khai và chi phí trước khi đưa vào phạm vi.
- **Dữ liệu:** 5 bộ ca NT dùng đầu vào giả lập do nhóm viết. Không phát sinh gán nhãn tập lớn. Dự trù dưới 50 MB cho bộ thử, phản hồi mô phỏng và minh chứng văn bản. Ảnh hoặc video nếu có được đo riêng.
- **API:** Dự trù tối đa 70 lượt, gồm 45 lượt xây dựng và 25 lượt kiểm thử. Với giả định 2.000 token/lượt, trần sử dụng là 140.000 token. Dùng phản hồi mô phỏng khi mất mạng, hết hạn mức hoặc cần tái hiện lỗi.
- **Công cụ:** 5 tài khoản GitHub, IDE và trình duyệt sẵn có. Dự kiến không mua giấy phép, tên miền và thiết bị khảo sát.

## Ngân sách tiền mặt dự kiến

Trần API **100.000 VNĐ** là mức giả định để nhóm xác nhận, không phải giá của nhà cung cấp. Chi phí thực tế phải đối chiếu bảng giá và khả năng chi trả trước khi mua.

| Khoản | Mức cơ sở (VNĐ) |
| --- | --- |
| API | 100.000 |
| Hosting, GPU và tên miền | 0 |
| Dữ liệu, khảo sát và in ấn | 0 |
| Dự phòng tiền mặt (15%) | 15.000 |
| Trần tiền mặt dự kiến | 115.000 |

## Nhân công quy đổi phục vụ bài tập

| Vai trò | Giờ sau cân bằng | Đơn giá giả định (VNĐ/giờ) | Thành tiền (VNĐ) |
| --- | --- | --- | --- |
| Quang – PM | 15 | 70.000 | 1.050.000 |
| Huyền – BA | 14 | 60.000 | 840.000 |
| Tiên – AI/backend | 23 | 90.000 | 2.070.000 |
| Hiếu – Frontend/QA | 16 | 75.000 | 1.200.000 |
| Vy – Dev/QA | 17 | 75.000 | 1.275.000 |
| Tổng nhân công cơ sở | 85 |  | 6.435.000 |
| Dự phòng quy đổi 15% | 12,75 |  | 965.250 |
| Tổng nhân công có dự phòng | 97,75 |  | 7.400.250 |

Tổng dự toán quy đổi có dự phòng gồm trần tiền mặt và nhân công là **7.515.250 VNĐ**. Trong đó chỉ tối đa **115.000 VNĐ** là khoản tiền mặt dự kiến. Nếu nhóm dùng phương án mô phỏng hoàn toàn, chi phí API thực tế có thể bằng 0.

## Theo dõi hạn mức API

70 lượt là trần lập kế hoạch, chia thành 45 lượt xây dựng và 25 lượt kiểm thử. Ghi theo mã issue, ngày, mục đích, chế độ chạy, token đầu vào và đầu ra. Theo dõi cả lượt lỗi nếu nhà cung cấp tính phí. Phản hồi mô phỏng được ghi riêng để người khác có thể chạy lại.

| Mốc | Điều kiện | Xử lý |
| --- | --- | --- |
| Bình thường | Dưới 50 lượt và chưa dùng 70% trần API | Ưu tiên ca cần xác minh tích hợp thật |
| Gần trần | Từ 50 lượt hoặc đã dùng 70% trần API | Dùng mẫu phản hồi cho ca lặp và rà số lượt cần cho nghiệm thu |
| Chạm trần | 70 lượt hoặc 100.000 VNĐ API cơ sở | Rà nhu cầu trước khi gọi thêm. Chỉ dùng dự phòng khi nhóm thống nhất và ghi lý do |

Với giả định mỗi lượt có 1.000 token đầu vào và 1.000 token đầu ra, 70 lượt tương ứng khoảng 70.000 token mỗi loại. Khi hai loại có đơn giá khác nhau, tính chi phí theo từng loại. Lấy giá từ dịch vụ sau khi chọn, đối chiếu với trần nhóm thống nhất trước khi mua.

## So sánh phương án demo

| Phương án | Điều kiện | Tiền mặt dự kiến | Mục đích |
| --- | --- | ---: | --- |
| Cục bộ, dùng phản hồi mô phỏng | Có dữ liệu mẫu và đã thử trên máy của nhóm | 0 VNĐ tiền API | Kiểm quy tắc xếp lịch và tái hiện lỗi |
| Cục bộ, kết nối dịch vụ LLM | Có mạng và quyền dùng API, đã thử cấu hình | Tối đa 115.000 VNĐ gồm dự phòng | Xác minh phần gọi AI thật và chạy demo |

### Rà hạ tầng và ghi chi phí sau khi chạy

- Chạy NT-01 và NT-05 trên máy chính. Mở lại trên máy dự phòng bằng phản hồi mô phỏng để kiểm việc chuyển máy.
- Xác nhận tệp đầu vào dùng lịch và mã nhiệm vụ giả lập. Không cần đưa thông tin cá nhân thật vào dữ liệu demo.
- Ghi số lượt, token và phần tiền thực tế theo chứng từ hoặc bảng sử dụng của nhà cung cấp. Khoản chưa phát sinh giữ ở cột dự kiến.
- Nếu dùng giờ dự phòng, ghi người làm, số giờ và đơn giá quy đổi tương ứng. Tiền quy đổi nhân công và chi tiền mặt được theo dõi riêng.
