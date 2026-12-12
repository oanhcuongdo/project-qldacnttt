# WBS 2.3 – NGHIÊN CỨU PHƯƠNG PHÁP GỢI Ý TÀI LIỆU HỌC TẬP THÔNG MINH

## 1. Thông tin chung

- **Mã WBS:** `2.3` (Giai đoạn `2.0 – Nghiên cứu và Phân tích yêu cầu`)
- **GitHub Issue liên kết:** `#8` (`[WBS 2.3] Nghiên cứu phương pháp gợi ý tài liệu học tập thông minh`)
- **Đề tài NCKH:** Nghiên cứu và phát triển hệ thống quản lý, tìm kiếm ngữ nghĩa và gợi ý tài liệu học tập thông minh cho sinh viên.
- **Nhóm thực hiện:** Nhóm 05 – 66HTTT2 (`nhom05-66httt2`)
- **Người thực hiện nghiên cứu:** Bùi Đình Quang Khải (`qkhai2512`)
- **Người phụ trách nghiệm thu (`A` theo WBS 2.0):** Vũ Thu Thủy (`thuthuy2207`)
- **Tài liệu đầu vào & kế thừa:** Kết quả khảo sát nhu cầu (`WBS 2.1`), định hướng MVP tại [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md); làm cơ sở đầu vào cho đặc tả yêu cầu (`WBS 2.4` / `#9`), thiết kế API gợi ý (`WBS 3.4` / `#13`) và triển khai module `4.4` (`#23–#25`).

---

## 2. Phân tích bài toán gợi ý tài liệu học tập ở mức MVP

Trong kho tài liệu học tập của sinh viên, người dùng thường gặp hai vấn đề:
1. Sau khi tìm thấy một tài liệu hữu ích, sinh viên cần khám phá thêm các bài giảng, đề cương hoặc tài liệu tham khảo liên quan cùng môn học/chủ đề.
2. Khi dữ liệu người dùng ở giai đoạn khởi chạy (MVP) còn ít, hệ thống vẫn phải đưa ra được gợi ý có ích ngay cả với sinh viên mới đăng ký (**bài toán Cold-Start**).

### So sánh các hướng tiếp cận hệ thống gợi ý (Recommender Systems)

| Hướng tiếp cận | Nguyên lý hoạt động | Ưu điểm đối với đề tài | Hạn chế ở mức MVP | Mức độ phù hợp MVP |
| :--- | :--- | :--- | :--- | :---: |
| **1. Lọc dựa trên nội dung (Content-Based Filtering – CBF)** | Biểu diễn tài liệu bằng thuộc tính (môn học, chủ đề) và vector ngữ nghĩa (Embedding), so khớp với hồ sơ hoặc nội dung người dùng đang quan tâm | Hoạt động tốt ngay khi ít dữ liệu tương tác; giải quyết triệt để Cold-Start cho tài liệu mới tải lên; dễ giải thích lý do gợi ý | Nếu chỉ dùng nhãn cứng (môn/chủ đề) thì chưa bắt được ngữ nghĩa sâu giữa các tài liệu | **Rất phù hợp (làm lõi chính)** |
| **2. Lọc cộng tác (Collaborative Filtering – CF)** | Dự đoán sở thích dựa trên hành vi tương đồng giữa nhiều người dùng (User-User / Item-Item) | Khám phá được tài liệu chéo môn ngoài từ khóa trực tiếp | Phụ thuộc ma trận tương tác lớn; bị nghẽn nặng khi mới triển khai (Data Sparsity & User Cold-Start) | **Chưa phù hợp** *(để hướng mở rộng sau MVP)* |
| **3. Kết hợp nhẹ (Hybrid: Content-Based + Lịch sử tìm kiếm)** | Kết hợp CBF theo môn học/chủ đề với vector ngữ nghĩa tổng hợp từ lịch sử truy vấn gần đây của sinh viên | Vừa bám sát ngữ cảnh học tập hiện tại, vừa tận dụng sẵn pipeline Embedding từ chức năng tìm kiếm ngữ nghĩa (`WBS 4.3`) | Cần xử lý trọng số khi người dùng chưa có lịch sử tìm kiếm | **Tối ưu nhất cho MVP** |

---

## 3. Phân tích 3 cơ chế gợi ý cốt lõi cho phiên bản MVP

Bám sát phạm vi `WBS 4.4` (`4.4.1`, `4.4.2`, `4.4.3`), hệ thống gợi ý được chia thành **03 luồng nghiệp vụ** rõ ràng:

### 3.1. Gợi ý theo môn học (`WBS 4.4.1` – Issue `#23`)

- **Dữ liệu đầu vào:** `course_id` của tài liệu sinh viên đang mở xem, hoặc danh sách môn học sinh viên đang theo dõi trong hồ sơ cá nhân.
- **Nguyên lý xử lý:**
  1. Lọc tập tài liệu ứng viên có trạng thái **đã kiểm duyệt** (`status = approved`) thuộc cùng `course_id`.
  2. Loại trừ chính tài liệu đang mở xem (`doc_id != current_doc_id`).
  3. Xếp hạng theo mức độ liên quan nội dung (nếu đang xem một tài liệu cụ thể, tính thêm độ tương đồng cosine giữa vector Embedding của tài liệu đang xem với các tài liệu cùng môn) kết hợp độ mới / lượt tải xuống.
- **Xử lý trường hợp thiếu dữ liệu (Cold-Start):** Nếu sinh viên chưa chọn môn học theo dõi và chưa mở tài liệu nào, trả về nhóm tài liệu phổ biến theo ngành học/khối kiến thức chung.

### 3.2. Gợi ý theo chủ đề quan tâm (`WBS 4.4.2` – Issue `#24`)

- **Dữ liệu đầu vào:** Tập nhãn chủ đề (`topic_ids`) do sinh viên chọn trong hồ sơ cá nhân (`WBS 4.1.2`) và tập chủ đề của các tài liệu sinh viên đã xem/lưu gần đây.
- **Nguyên lý xử lý:**
  1. Tính độ trùng khớp nhãn chủ đề giữa hồ sơ người dùng $U_{topics}$ và tài liệu $D_{topics}$ bằng hệ số Jaccard:
     $$S_{topic\_tag}(u, d) = \frac{|U_{topics} \cap D_{topics}|}{|U_{topics} \cup D_{topics}|}$$
  2. Kết hợp so khớp ngữ nghĩa giữa vector biểu diễn tên/mô tả các chủ đề quan tâm với vector Embedding của tài liệu để gợi ý cả những tài liệu có nội dung gần gũi dù gắn nhãn chủ đề phụ khác nhau.

### 3.3. Gợi ý dựa trên lịch sử tìm kiếm (`WBS 4.4.3` – Issue `#25`)

- **Dữ liệu đầu vào:** `K` câu truy vấn gần nhất của sinh viên trong bảng lịch sử tìm kiếm (`search_history`, khuyến nghị `K = 5` truy vấn gần nhất trong 14 ngày).
- **Nguyên lý xử lý:**
  1. Tái sử dụng trực tiếp mô hình Embedding tiếng Việt/đa ngôn ngữ của module Tìm kiếm ngữ nghĩa (`paraphrase-multilingual-MiniLM-L12-v2` hoặc `vietnamese-bi-encoder`) để chuyển mỗi truy vấn $q_i$ thành vector $\vec{v}_{q_i}$.
  2. Tổng hợp thành **vector hồ sơ truy vấn người dùng** $\vec{v}_{history}(u)$ có trọng số suy giảm theo thời gian (truy vấn mới hơn có ảnh hưởng lớn hơn):
     $$\vec{v}_{history}(u) = \frac{\sum_{i=1}^{K} \alpha^{i-1} \cdot \vec{v}_{q_i}}{\left\|\sum_{i=1}^{K} \alpha^{i-1} \cdot \vec{v}_{q_i}\right\|_2}, \quad \alpha \in (0.7, 0.85)$$
     *(với $i = 1$ là truy vấn gần nhất).*
  3. Tính độ tương đồng Cosine giữa $\vec{v}_{history}(u)$ và vector tài liệu $\vec{v}_d$ trong kho đã kiểm duyệt, lấy Top-N tài liệu có điểm cao nhất.

---

## 4. Đề xuất giải pháp tổng hợp và quy tắc nghiệp vụ cho MVP

### 4.1. Mô hình xếp hạng Hybrid nhẹ (Weighted Scoring)

Để thống nhất một công thức gợi ý đơn giản, dễ giải trình và chạy nhanh trên CPU / PostgreSQL / MySQL / SQLite + NumPy hoặc FAISS (`0 VNĐ`):

$$\text{Score}(u, d) = w_1 \cdot S_{course}(u, d) + w_2 \cdot S_{topic}(u, d) + w_3 \cdot S_{history}(u, d)$$

- **Trọng số khuyến nghị khởi tạo:** $w_1 = 0{,}35$, $w_2 = 0{,}25$, $w_3 = 0{,}40$.
- **Cơ chế thích ứng khi thiếu tín hiệu:** Nếu sinh viên chưa có lịch sử tìm kiếm ($S_{history}$ không khả dụng), hệ thống tự động chuẩn hóa lại trọng số trên các thành phần còn lại ($w_1' = \frac{0{,}35}{0{,}60} \approx 0{,}58$, $w_2' = \frac{0{,}25}{0{,}60} \approx 0{,}42$) để luôn đảm bảo có danh sách gợi ý hợp lý.

### 4.2. Các quy tắc ràng buộc bắt buộc (khớp Tiêu chí nghiệm thu Task 01)

1. **Chỉ gợi ý tài liệu hợp lệ:** 100% tài liệu trong danh sách gợi ý phải ở trạng thái **đã được Quản trị viên kiểm duyệt** (`approved`), không hiển thị tài liệu chờ duyệt hoặc bị từ chối.
2. **Loại trừ trùng lặp:** Không gợi ý lại chính tài liệu sinh viên đang mở xem (`doc_id != current_doc_id`) và loại bỏ trùng lặp nếu một tài liệu xuất hiện ở nhiều tiêu chí.
3. **Tối ưu hiệu năng phản hồi:** Vector Embedding của tài liệu được tính toán trước và lưu ngay tại thời điểm tải lên/kiểm duyệt; khi truy vấn gợi ý chỉ thực hiện lọc SQL + nhân vô hướng vector trên tập `40–60` tài liệu mẫu (độ trễ `< 100 ms` trên CPU laptop thông thường).

---

## 5. Phương án đánh giá hiệu quả gợi ý (đầu vào cho WBS 5.3)

Để phục vụ kiểm thử và đánh giá ở Giai đoạn `5.0` (Issue `#31`), nhóm áp dụng 2 nhóm thước đo trên tập `40–60` tài liệu mẫu:
- **Định lượng:**
  - `Precision@5`: Tỷ lệ tài liệu thực sự phù hợp trong Top 5 kết quả gợi ý.
  - `Hit Rate@5`: Tỷ lệ kịch bản thử nghiệm có ít nhất 1 tài liệu đúng kỳ vọng nằm trong Top 5.
- **Định tính:** Kiểm tra thủ công trên 3 kịch bản đại diện (cùng môn học, đúng chủ đề quan tâm trong hồ sơ, và bám sát 3–5 truy vấn tìm kiếm gần nhất).

---

## 6. Tài liệu tham khảo

1. Ricci, F., Rokach, L., & Shapira, B. (2022). *Recommender Systems Handbook* (3rd ed.). Springer.
2. Lops, P., de Gemmis, M., & Semeraro, G. (2011). *Content-based Recommender Systems: State of the Art and Trends*. Recommender Systems Handbook, Springer, pp. 73–105.
3. Reimers, N., & Gurevych, I. (2019). *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks*. EMNLP-IJCNLP.
4. Johnson, J., Douze, M., & Jégou, H. (2019). *Billion-scale similarity search with GPUs (FAISS)*. IEEE Transactions on Big Data.
