# Phân công và cân bằng tải

## 1. Tải công việc theo RACI

Số issue tính theo lượt phân công R. Một issue đồng phụ trách được tính vào số issue của từng R. Tổng Estimate cá nhân lấy phần giờ thực hiện đã thống nhất, nhằm giữ tổng giờ của nhóm bằng tổng giờ của các gói.

| Thành viên | GitHub | Số gói được phân công | Tổng Estimate (giờ) | Đánh giá mức cân bằng |
| --- | --- | ---: | ---: | --- |
| Phạm Quốc Cường | @ZaneC2122 | 6 | — | Chờ chốt giờ và kiểm tra các tuần trùng tải |
| Nguyễn Thành Đô | @thanhdo-1301 | 8 | — | Chờ chốt giờ và kiểm tra các tuần trùng tải |
| Phạm Huỳnh Đăng Dương | @Duonghttt2 | 5 | 48 | Tuần 04–10/01 dự kiến 16 giờ cho #9. Nếu #13 trễ, rà phần tải trùng với #17. |
| Tăng Thùy Trâm | @ThuyTram06 | 6 | 48 | Tuần 18–28/01 trùng tải giữa #16 (12h) và #17 (10h); ưu tiên hoàn tất #16, #17 trước khi triển khai gói Should have #18. |
| Lê Yến Vi | @Vi1004 | 6 | — | Chờ chốt giờ và kiểm tra các tuần trùng tải |

Nhóm rà tải theo tuần, đặc biệt các gói đồng phụ trách. Ghi rõ phân bổ hoặc điều chỉnh giờ sau khi từng R xác nhận.

Giờ dự kiến của Dương gồm 2 giờ rà RACI (#2), 10 giờ thiết kế dữ liệu (#8), 16 giờ chuẩn bị dữ liệu mẫu (#9), 10 giờ cho pipeline (#13) và 10 giờ làm API số liệu (#17). Phần giờ của các đồng phụ trách #2 và #17 chờ họ xác nhận.

Giờ dự kiến của Trâm gồm 2 giờ rà Change Control (#2), 12 giờ thiết kế UX & Wireframe (#6), 12 giờ phát triển giao diện hồ sơ & Chat UI (#16), 10 giờ làm giao diện Dashboard (#17), 6 giờ giao diện mở rộng (#18) và 6 giờ thiết kế slide bảo vệ (#22). Phần giờ của Đô ở #2, #18 và Vi ở #22 chờ đồng phụ trách xác nhận.

## 2. Mô phỏng vòng đời Issue

| Issue | R | A | Commit tham chiếu | Bằng chứng review và đóng |
| --- | --- | --- | --- | --- |
| [#1 — WBS 1.1](https://github.com/ZaneC2122/project-qldacnttt/issues/1) | @ZaneC2122, @Vi1004 | @ZaneC2122 | Chờ SHA commit cá nhân có Refs #1 | Chờ bình luận nhận việc, gửi review, checklist, Done và đóng Completed |
| [#2 — WBS 1.2](https://github.com/ZaneC2122/project-qldacnttt/issues/2) | @thanhdo-1301, @Duonghttt2, @ThuyTram06 | @ZaneC2122 | RACI: [`c7a5fa1`](https://github.com/ZaneC2122/project-qldacnttt/commit/c7a5fa18ec5f50ea8a2fe7080e7f3334915aae0f) với `Refs #2` | In Progress. Dương đã [nhận việc ngày 12/12/2026](https://github.com/ZaneC2122/project-qldacnttt/issues/2#issuecomment-7647452292) và [gửi phần RACI cho Cường](https://github.com/ZaneC2122/project-qldacnttt/issues/2#issuecomment-7647482639). Chờ đồng phụ trách xác nhận WBS và Change Control, xác nhận #1, rồi chuyển In Review để A duyệt. |

Mỗi R ghi giờ bắt đầu trên issue, đẩy commit thật có [task02] và Refs #id, rồi gửi liên kết tệp hoặc commit để A kiểm tra. A đánh dấu từng tiêu chí đã đạt và ghi nhận quyết định trên issue.

## 3. Xử lý yêu cầu thay đổi CR-01

- Issue: [CR-01 — Ứng dụng Android và iOS độc lập](https://github.com/ZaneC2122/project-qldacnttt/issues/23)
- Đề xuất: Hoãn ứng dụng mobile độc lập để giữ phạm vi Web MVP.
- Quyết định của PM: Chờ đối chiếu phạm vi và cập nhật trên issue.
- Bằng chứng: Chờ link bình luận và kết quả đóng hoặc điều chỉnh kế hoạch sau quyết định.
