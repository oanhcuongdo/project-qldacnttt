# Cấu hình GitHub Project

**Nhóm** nhom08-66httt2  
**Repo** [Kho Fork](https://github.com/Maiquangvu206/project-qldacnttt) và [tab Issues](https://github.com/Maiquangvu206/project-qldacnttt/issues)  
**Project trong ảnh** nhom08-66httt2, thuộc Maiquangvu206  
**URL trực tiếp của Project** [Project nhóm 08](https://github.com/users/Maiquangvu206/projects/5). Ảnh Table cũ có biểu tượng khóa, còn ảnh Board mới hơn có biểu tượng quả địa cầu. Hồ sơ chưa có kết quả kiểm tra link khi đăng xuất.  
**Tên theo đề** [QLDACNTT] nhom08-66httt2 - Ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI

Khi rà hồ sơ, kiểm tra người chấm mở được URL Project khi đăng xuất và đối chiếu quyền Write của 5 thành viên. Biểu tượng quả địa cầu trên ảnh Board là minh chứng giao diện tại thời điểm chụp.

## Milestones đã đối chiếu trên kho Fork

| WBS cấp 2 | Milestone | Due date |
| --- | --- | --- |
| 1.1 | [Xác định và kiểm soát phạm vi](https://github.com/Maiquangvu206/project-qldacnttt/milestone/1) | 06/12/2026 |
| 1.2 | [Thiết kế và xây dựng web demo](https://github.com/Maiquangvu206/project-qldacnttt/milestone/2) | 19/12/2026 |
| 1.3 | [Kiểm thử và bàn giao](https://github.com/Maiquangvu206/project-qldacnttt/milestone/3) | 27/12/2026 |

Hạn milestone 1.2 đang sớm hơn Target Date của #8 trong ảnh một ngày. Nhóm cần đối chiếu lại rồi chốt đổi hạn milestone hoặc điều chỉnh issue. Bảng truy vết giữ nguyên hai giá trị đã quan sát.

## Labels và Custom Fields

- **Loại công việc theo đề:** `type:research`, `type:docs`, `type:design`, `type:dev`, `type:test`, `type:change-request`.
- **Ưu tiên theo đề:** `priority:high`, `priority:medium`, `priority:low`.
- **Kiểm soát trạng thái và phạm vi:** `blocked`, `out-of-scope`.
- **Labels đang thấy trên 10 issue:** `documentation`, `enhancement`, `testing`. Nhóm cần tạo hoặc kiểm tra bộ nhãn chuẩn rồi gán loại công việc và ưu tiên cho từng issue.
- **Phase** kiểu Single select, gồm 1.1, 1.2 và 1.3. **Priority** kiểu Single select, gồm High, Medium và Low. **Estimate** kiểu Number, đơn vị giờ công. **Start Date** và **Target Date** kiểu Date.

## Ba khung nhìn cần có

1. **Table:** Hiện Title, Assignees, Status, Milestone, Labels, Priority, Estimate, Start Date và Target Date. Group by Milestone hoặc Phase.
2. **Board:** Group by Status. Có bốn cột Todo, In Progress, In Review và Done.
3. **Roadmap:** Dùng Start Date và Target Date làm hai mốc cho mỗi issue. Kiểm tra khoảng thời gian của #8 sau khi xử lý lệch hạn ở trên.

## Mẫu Issue

Tiêu đề theo đề có dạng `[WBS-x.y.z] Tên gói công việc`, ví dụ `[WBS-1.2.2] Tích hợp gợi ý AI và xếp phiên học`. Đổi tiêu đề trên issue hiện có để giữ nguyên số issue. Mỗi issue dùng mẫu sau.

```markdown
## Mã WBS
1.2.2

## Mô tả công việc
Nhận gợi ý AI, kiểm tra cấu trúc phản hồi và xếp phiên học.

## Sản phẩm đầu ra
Lịch đề xuất và danh sách nhiệm vụ chưa xếp được.

## Phụ thuộc công việc
Depends on #2, #6

## Tiêu chí nghiệm thu
- [ ] Phiên học nằm trong giờ rảnh, không trùng và không quá hạn.
- [ ] Khi thiếu giờ hoặc AI lỗi, có thông báo và dữ liệu đã nhập vẫn còn.
```

## Ảnh minh chứng

![Ảnh Table hiện có, thấy 10 issue cùng assignee, trạng thái và ngày](./images/table_view.png)

Ảnh Table chưa thấy trọn cột Estimate và Milestone.

![Board hiện có với 10 issue ở Todo và ba cột trạng thái](./images/board_view.png)

Board đã có Todo, In Progress và Done. Cần thêm In Review và chụp lại sau khi cấu hình.

![Roadmap hiện có với danh sách 10 issue và trục thời gian](./images/roadmap_view.png)

Roadmap đã hiện danh sách issue và trục thời gian. Cần kiểm tra cấu hình Start Date và Target Date, rồi chụp lại khi các thanh tiến độ hiển thị rõ.

Ảnh `images/issue_review_sample.png` còn chờ minh chứng review hoặc CR-01 thực tế. Mỗi ảnh cần dưới 2 MB.

## Cấu hình và kiểm tra trước khi chụp minh chứng

1. **Kho và quyền.** Quang kiểm tra tab Issues mở được trên kho Fork và Project đã liên kết đúng repo. Xác nhận đủ năm thành viên có quyền cập nhật. Thử mở URL Project khi đăng xuất để kiểm tra quyền của người chấm.
2. **Table.** Hiện Title, Assignees, Status, Milestone, Labels, Priority, Estimate, Start Date và Target Date. Nhóm theo Milestone và để cả ba nhóm mở. Đối chiếu số thẻ theo nhóm là 5, 3, 2. Thu gọn cột tiêu đề hoặc dùng hai ảnh bổ sung nếu hàng cột không vừa màn hình. Ảnh chính cần thấy các trường dùng để chấm.
3. **Board.** Hiện đủ Todo, In Progress, In Review và Done, kể cả cột trống. Chụp khi thấy trạng thái thực tế của #1 và #2. Giữ mã và số issue hiện rõ để đối chiếu với commit.
4. **Roadmap.** Gắn trường Start Date và Target Date của các issue. Chọn khoảng nhìn bao quát 30/11–27/12/2026. Kiểm tra trực quan thanh #6, #7 và #8 trước khi lưu ảnh. Nếu vẫn chỉ thấy dấu cộng, kiểm tra view đang dùng đúng hai trường ngày trong Table.
5. **Review hoặc CR.** Chọn một issue có checklist review và bình luận phê duyệt, hoặc CR-01 đã xử lý. Chụp sao cho thấy số issue, kết quả và thông tin tham chiếu. Lưu dưới tên issue_review_sample.png.

### Quy tắc dùng trường khi giao việc

| Trường | Ai cập nhật | Khi nào và kiểm thế nào |
| --- | --- | --- |
| Assignees | Người nhận việc hoặc người điều phối | Đối chiếu vai trò R trong tệp 04 của TASK01 |
| Milestone và Phase | Người phụ trách issue | Dùng cùng nhóm WBS cấp 2 ở cả hai trường. Nếu ngày issue vượt hạn milestone, báo nhóm trước khi lưu lại mốc |
| Priority và nhãn ưu tiên | Người phụ trách issue, nhóm trưởng rà | High cho gói chặn luồng chính hoặc nghiệm thu. Medium cho phần có thể làm song song. Giữ Priority và nhãn cùng mức |
| Estimate | Người thực hiện xác nhận | Ghi giờ công của cả gói. Không ghi số ngày vào cùng cột giờ |
| Start Date và Target Date | Người thực hiện và người giao đầu vào | Kiểm tra Start không sau Target. Có thể bắt đầu bằng dữ liệu mẫu trong lúc chờ phụ thuộc, ghi rõ điều kiện tích hợp thật |
| Status | Người nhận việc, người rà xác nhận đầu ra | Chuyển khi có thao tác hoặc bằng chứng tương ứng. Nếu đang chờ đầu vào, ghi lý do và dùng nhãn blocked |

### Nhánh và ghi nhận thay đổi cấu hình

Lưu tài liệu trên nhánh nhom08-66httt2. Ghi một dòng cho mỗi thay đổi có ảnh hưởng đến việc chấm gồm ngày, người cập nhật, trường hoặc view đã sửa và ảnh chụp sau khi sửa. Ảnh trong hồ sơ là bản chụp tại một thời điểm, nên chỉ dùng để xác nhận những cột hoặc trạng thái đang nhìn thấy.
