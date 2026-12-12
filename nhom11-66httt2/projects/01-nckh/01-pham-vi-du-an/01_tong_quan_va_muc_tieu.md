# 01. Tổng Quan Và Mục Tiêu Dự Án

- **Học phần:** CSE392 - Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT2`)
- **Nhóm thực hiện:** `nhom11-66httt2` (Nhóm 11)
- **Giảng viên hướng dẫn:** Đỗ Oánh Cường
- **Đề tài NCKH:** **Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên**
- **Thành viên phụ trách chính tệp tài liệu:** Phạm Quốc Cường (`2451160751` - Nhóm trưởng / PM)

---

## 1. Tên Đề Tài NCKH Và Định Hướng Triển Khai

- **Tên đầy đủ đề tài:** *Xây dựng hệ thống AI Agent phân tích xu hướng ngành nghề cho học sinh THPT và sinh viên.*
- **Mục tiêu chuyển hóa từ NCKH sang dự án CNTT:** Chuẩn hóa đề tài nghiên cứu thành kế hoạch triển khai sản phẩm Web MVP có tính khả thi cao trong thời gian 10 tuần (4 Sprint) với quy mô nhóm 5 thành viên, đảm bảo kiểm soát chặt chẽ phạm vi, chất lượng dữ liệu thị trường lao động và độ tin cậy câu trả lời của AI Agent.

---

## 2. Bối Cảnh Và Bài Toán Thực Tiễn Cần Giải Quyết

### 2.1. Thực trạng và khoảng trống thông tin của người học
1. **Đối với học sinh THPT:**
   - Nhiều học sinh chọn tổ hợp môn và ngành đại học dựa trên cảm tính, xu hướng đám đông hoặc định hướng chủ quan từ gia đình.
   - Thiếu nguồn dữ liệu tổng hợp, trực quan và cập nhật về nhu cầu thị trường lao động trong khung thời gian 3–5 năm tới cũng như mối liên hệ giữa môn học thế mạnh, tổ hợp xét tuyển và triển vọng nhóm ngành đào tạo.
2. **Đối với sinh viên (Cao đẳng / Đại học):**
   - Khó theo dõi một cách có hệ thống tốc độ tăng trưởng nhu cầu nhân lực theo từng vị trí việc làm cụ thể và bộ kỹ năng cốt lõi mà nhà tuyển dụng đang yêu cầu.
   - Chưa có công cụ hỗ trợ đối chiếu năng lực hiện tại với yêu cầu thực tế để nhận diện chính xác **khoảng trống kỹ năng (*Skill Gap*)** và sắp xếp thứ tự học tập bổ sung trước kỳ thực tập hoặc tốt nghiệp.

### 2.2. Hạn chế của các giải pháp hiện hữu và lý do cần AI Agent
- **Trang thống kê tĩnh / báo cáo PDF rời rạc:** Chứa nhiều số liệu nhưng thiếu tính cá nhân hóa theo xuất phát điểm của từng học sinh THPT hoặc sinh viên.
- **Chatbot LLM thông thường (hỏi–đáp thuần túy):** Dễ gặp hiện tượng suy diễn sai lệch số liệu (*hallucination*), thiếu dữ liệu thị trường lao động cập nhật tại Việt Nam và không hiển thị nguồn trích dẫn để người dùng kiểm chứng.
- **Giải pháp đề xuất của Nhóm 11:** Xây dựng nền tảng Web responsive tích hợp **AI Agent** vận hành theo kiến trúc **RAG (Retrieval-Augmented Generation)** kết hợp **Tool-calling**, truy xuất trực tiếp từ cơ sở dữ liệu ngành nghề – kỹ năng chuẩn hóa, song hành cùng **Dashboard trực quan hóa xu hướng** và cơ chế trích dẫn nguồn minh bạch.

---

## 3. Mục Tiêu Dự Án Theo Tiêu Chí SMART

### 3.1. Mục tiêu tổng quát
Xây dựng và hoàn thiện phiên bản khả dụng tối thiểu (**Web MVP**) cho hệ thống AI Agent phân tích xu hướng ngành nghề, phục vụ tách biệt hai nhóm đối tượng **Học sinh THPT** và **Sinh viên**, đảm bảo độ tin cậy thông tin dựa trên dữ liệu chuẩn hóa có trích dẫn nguồn trong vòng **10 tuần** (1 học kỳ) với nguồn lực **5 thành viên** của Nhóm 11.

### 3.2. Chi tiết các mục tiêu cụ thể theo SMART

| Mã MT | Mục tiêu | Specific (Cụ thể) | Measurable (Đo lường được) | Achievable (Khả thi) | Relevant (Liên quan) | Time-bound (Thời hạn) |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **MT-01** | **Chuẩn hóa CSDL thị trường & Dashboard xu hướng** | Xây dựng lược đồ CSDL chuẩn hóa về ngành nghề, kỹ năng, dải thu nhập và triển khai Dashboard trực quan hóa xu hướng. | Nạp tối thiểu **15–20 ngành/vị trí** đại diện tại Việt Nam có đủ nguồn trích dẫn; Dashboard có tối thiểu **2 biểu đồ** trực quan, bộ lọc phản hồi **< 2 giây**. | Thực hiện bởi Data Engineer + FE/UI bằng công cụ mã nguồn mở và bộ dữ liệu công khai hợp lệ. | Tạo nền tảng số liệu thực chứng (*Single Source of Truth*) cho cả người học lẫn AI Agent. | Hoàn thành CSDL ở **Sprint 1 (Tuần 5)** và Dashboard ở **Sprint 2 (Tuần 8)**. |
| **MT-02** | **Triển khai lõi AI Agent (RAG + Tool-calling) đáng tin cậy** | Xây dựng AI Agent tách luồng hồ sơ THPT/Sinh viên, truy xuất RAG/Tool, phân tích *Skill Gap*, gợi ý lộ trình và gắn trích dẫn nguồn. | Gợi ý **3–5 nhóm ngành** cho THPT hoặc phân tích **3 phần Skill Gap** cho Sinh viên; **100%** phản hồi dùng số liệu có khối trích dẫn nguồn và *AI Disclaimer*; đạt tiêu chuẩn trên bộ **15–20 câu hỏi mẫu** (*Golden Evaluation Set*). | Sử dụng LLM API kết hợp RAG/Tool-calling (không tự pre-train LLM từ đầu). | Giải quyết trực tiếp bài toán cá nhân hóa tư vấn và chống ảo giác số liệu AI. | Hoàn thành lõi Agent ở **Sprint 1 (Tuần 5)** và tích hợp UI ở **Sprint 2 (Tuần 8)**. |
| **MT-03** | **Đảm bảo Web MVP responsive, an toàn và bảo mật API** | Hoàn thiện giao diện Web tương thích máy tính/điện thoại, ẩn khóa API phía máy chủ, kiểm tra dữ liệu đầu vào và giới hạn tần suất gọi AI. | **0** khóa API lộ ở client/Git; input không hợp lệ (> 2.000 ký tự, rỗng, mã độc) trả HTTP `400`; vượt ngưỡng tần suất (> 15 req/phút) trả HTTP `429`; **0 lỗi Critical/High** khi nghiệm thu. | Áp dụng biến môi trường `.env`, middleware validation và Rate Limiting chuẩn REST API. | Bảo vệ chi phí quota LLM API và đảm bảo tính sẵn sàng khi demo/đánh giá. | Hoàn thành tích hợp ở **Sprint 2 (Tuần 8)** và chốt kiểm thử ở **Sprint 3 (Tuần 10)**. |
| **MT-04** | **Hoàn tất quản trị dự án & hồ sơ NCKH chuẩn mực** | Tổ chức đầy đủ hồ sơ phạm vi, WBS, RACI, Change Control, User Stories, báo cáo kiểm thử và bản Demo trực tuyến. | Đạt **100%** các hạng mục *Must have* (9/9 hạng mục) và **100%** thành viên có đóng góp Git hợp lệ theo từng giai đoạn. | Phân công rõ 5 thành viên làm việc song song theo chuẩn Git nhánh nhóm `nhom11-66httt2`. | Đáp ứng chuẩn mực học phần CSE392 và làm nền tảng mở rộng NCKH sau này. | Chốt phạm vi ở **Tuần 1–2**, nghiệm thu toàn bộ vào **Tuần 10**. |

---

## 4. Sản Phẩm Cốt Lõi Dự Kiến (Core Products)

Khi kết thúc dự án phiên bản MVP, hệ thống cung cấp 4 nhóm sản phẩm cốt lõi:
1. **Bộ hồ sơ quản lý dự án & đặc tả kỹ thuật:** Tài liệu Tổng quan & Mục tiêu, Tuyên bố phạm vi (kèm phân loại MoSCoW), Cây WBS 3 cấp & Từ điển WBS, Ma trận RACI, Quy trình kiểm soát thay đổi phạm vi, Danh sách User Stories và Báo cáo kiểm thử.
2. **Kho dữ liệu chuẩn hóa ngành nghề & tri thức RAG:** Lược đồ CSDL chuẩn hóa + *seed script* nạp 15–20 ngành/vị trí kèm nguồn trích dẫn minh bạch và chỉ mục Vector Store phục vụ truy xuất ngữ nghĩa.
3. **Dịch vụ AI Agent phân tích định hướng:**
   - Bộ công cụ (*Tools*) truy vấn số liệu xu hướng thật và tính toán *Skill Gap*.
   - Bộ *System Prompt* phân vai chuyên biệt cho **Học sinh THPT** và **Sinh viên**, kèm cơ chế hiển thị khối **"Nguồn tham khảo"** và thông báo miễn trừ trách nhiệm (*AI Disclaimer*).
4. **Ứng dụng Web MVP Responsive:**
   - Màn hình khởi tạo & thu thập hồ sơ phân tách theo 2 đối tượng (THPT / Sinh viên).
   - Giao diện hội thoại nhiều lượt (*Conversational UI*) lưu giữ ngữ cảnh hồ sơ trong phiên, xử lý trạng thái tải và lỗi kết nối thân thiện.
   - Dashboard trực quan hóa xu hướng tăng trưởng nhu cầu nhân lực và top kỹ năng được tuyển dụng.
   - Lớp bảo mật API phía server và cơ chế *Rate Limiting*.

---

## 5. Danh Sách Các Bên Liên Quan Chính (Stakeholders)

| STT | Bên liên quan (Stakeholder) | Vai trò / Phân loại | Mối quan tâm & Kỳ vọng chính | Mức độ ảnh hưởng | Tần suất tương tác |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | **Đỗ Oánh Cường** | Giảng viên hướng dẫn / Hội đồng nghiệm thu *(External / Sponsor)* | Đảm bảo dự án tuân thủ chuẩn quy trình QLDA CNTT, làm việc đúng nhánh/thư mục Git, sản phẩm có giá trị thực tiễn và minh bạch đóng góp từng thành viên. | Rất cao | Hàng tuần / Theo các mốc Sprint & Nghiệm thu |
| 2 | **Nhóm 11 (5 thành viên)** | Đội ngũ phát triển & quản lý dự án *(Internal)* | Phạm Quốc Cường (PM/Integration), Nguyễn Thành Đô (AI/BE), Phạm Huỳnh Đăng Dương (Data), Tăng Thùy Trâm (FE/UI-UX), Lê Yến Vi (BA/QA). Hoàn thành đúng tiến độ 10 tuần, không trễ mốc MVP. | Rất cao | Hàng ngày / Họp Sprint hàng tuần |
| 3 | **Học sinh THPT** | Người dùng cuối mục tiêu nhóm 1 *(End-User)* | Giao diện dễ dùng, câu trả lời dễ hiểu (ít thuật ngữ hàn lâm), gợi ý 3–5 nhóm ngành sát môn thế mạnh và tổ hợp xét tuyển. | Cao | Tham gia khảo sát nhu cầu & kiểm thử trải nghiệm |
| 4 | **Sinh viên Cao đẳng / Đại học** | Người dùng cuối mục tiêu nhóm 2 *(End-User)* | Số liệu kỹ năng tuyển dụng sát thực tế, chỉ rõ *Skill Gap* ưu tiên (Cốt lõi / Nên bổ sung) và lộ trình học tập theo năm học. | Cao | Tham gia khảo sát nhu cầu & kiểm thử độ chính xác |
| 5 | **Quản trị viên hệ thống (Admin)** | Vận hành dữ liệu & giám sát *(Operational)* | Cập nhật bộ dữ liệu ngành nghề, kiểm soát nguồn tri thức RAG, theo dõi log truy vấn Tool và bảo vệ hạn mức LLM API. | Trung bình | Định kỳ khi cập nhật dữ liệu & bảo trì |
| 6 | **Nhà cung cấp LLM API & Nguồn dữ liệu lao động công khai** | Nhà cung cấp dịch vụ & nguồn tri thức bên ngoài *(External Dependency)* | Độ ổn định API, hạn mức request/token phù hợp ngân sách sinh viên; tính hợp lệ, minh bạch và khả năng trích dẫn của nguồn dữ liệu công khai. | Trung bình | Liên tục qua API / Cập nhật dữ liệu định kỳ |
