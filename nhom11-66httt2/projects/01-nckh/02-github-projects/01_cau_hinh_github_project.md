# Cấu hình GitHub Project — Nhóm 11, 66HTTT2

- [GitHub Project công khai](https://github.com/users/ZaneC2122/projects/2)
- [GitHub Issues của fork](https://github.com/ZaneC2122/project-qldacnttt/issues)
- Nhánh làm việc: `nhom11-66httt2`

## Milestones

| Giai đoạn | Hạn hiện tại |
| --- | --- |
| [GĐ1 - Khởi tạo & Quản lý dự án](https://github.com/ZaneC2122/project-qldacnttt/milestone/1) | 2026-12-20 |
| [GĐ2 - Phân tích nghiệp vụ & Thiết kế hệ thống](https://github.com/ZaneC2122/project-qldacnttt/milestone/2) | 2027-01-03 |
| [GĐ3 - Dữ liệu thị trường & Lõi AI Agent](https://github.com/ZaneC2122/project-qldacnttt/milestone/3) | 2027-01-17 |
| [GĐ4 - Phát triển Ứng dụng Web & Tích hợp](https://github.com/ZaneC2122/project-qldacnttt/milestone/4) | 2027-01-31 |
| [GĐ5 - Kiểm thử, Đánh giá & Bàn giao](https://github.com/ZaneC2122/project-qldacnttt/milestone/5) | 2027-02-14 |

## Labels

- Loại công việc: `type:research`, `type:docs`, `type:design`, `type:dev`, `type:test`, `type:change-request`.
- Độ ưu tiên: `priority:high`, `priority:medium`, `priority:low`.
- Trạng thái và phạm vi: `blocked`, `out-of-scope`.

## Trường của Project

| Trường | Kiểu và cách dùng |
| --- | --- |
| Status | Todo → In Progress → In Review → Done |
| Phase | Text, giá trị GĐ1–GĐ5 |
| Priority | Single select, High / Medium / Low |
| Estimate | Number, đơn vị giờ công |
| Start Date | Date, ngày dự kiến bắt đầu |
| Target Date | Date, ngày dự kiến kết thúc |

## Các view và ảnh minh chứng

- **Danh mục WBS chi tiết** — Table có Title, Assignees, Status, Milestone, Labels, Priority, Estimate, Start Date và Target Date. Nhóm theo Milestone.
- **Kanban - Theo dõi tiến độ** — Board theo Status với bốn cột chuẩn.
- **Biểu đồ tiến độ** — Roadmap theo Start Date và Target Date.

Sau khi nhập kế hoạch và hoàn thành review, lưu bốn ảnh thật dưới 2 MB mỗi ảnh trong thư mục `images/`. Tên ảnh và cú pháp chèn vào hồ sơ:

```markdown
![Table nhóm theo Milestone](images/table_view.png)
![Kanban theo Status](images/board_view.png)
![Roadmap theo Start Date và Target Date](images/roadmap_view.png)
![Issue đã review hoặc CR-01](images/issue_review_sample.png)
```

## Biểu mẫu Issue

**Tiêu đề** `[WBS-0.x.y] <Tên gói công việc>`

```markdown
## Mã WBS

0.x.y

## Mô tả công việc

<Nêu phạm vi và công việc cần thực hiện.>

## Sản phẩm đầu ra (Deliverable)

<Nêu tài liệu, mã nguồn hoặc kết quả kiểm chứng.>

## Phụ thuộc công việc

Depends on #<số issue>

## Tiêu chí nghiệm thu

- [ ] <Tiêu chí kiểm tra được thứ nhất.>
- [ ] <Tiêu chí kiểm tra được thứ hai.>
```

Ghi “Không có” nếu gói không có phụ thuộc. Mỗi mã WBS cấp 3 có một issue. Các R tự cập nhật issue, nhận việc và commit bằng tài khoản cá nhân.
