# Nhật ký tìm kiếm và lọc GET /tasks

- Họ tên: Nguyễn Quang Huy
- Lớp: CNTT2
- Ngày làm: 16/12/2026
- Bản Antigravity: Không sử dụng. Phiên này dùng Codex trong IntelliJ.
- Preset quyền đang dùng: Codex workspace-write, xét duyệt tự động. Không xác minh preset Antigravity.
- Môi trường: Node 24.22.1, Git 2.45.1.windows.1. Commit gốc do setup tạo là 4273332. Sáu test qua. Trước khi sửa tài liệu, `git status --short` trống và `node scripts/try-request.js GET "/tasks?q=dang nhap"` trả HTTP 200 với cả sáu ID.

## 1. Nhật ký brainstorm

Theo yêu cầu làm trọn phần bắt buộc, Codex đọc trực tiếp requester-notes.md và hỗ trợ cả các bước AI-0. Đây là một phiên duy nhất. Agent gộp thiết kế vào một lần xác nhận, bỏ qua vòng hỏi từng yêu cầu và so sánh phương án riêng. Bảng ghi các câu hỏi thực tế, gồm cả phạm vi và quyền thao tác.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Bạn muốn làm cả phần Bắt buộc và Nâng cao, hay chỉ phần Bắt buộc? | Lựa chọn | chỉ làm hết phần bắt buộc | Mình quyết (giới hạn thời gian) |
| 2 | Bạn xác nhận để mình ghi spec theo phương án này chứ? Tìm một phần tên bằng q, bỏ dấu, bỏ phân biệt hoa thường và gom khoảng trắng. Kết hợp done, assignee_id, due_from, due_to theo AND, tính cả hai đầu ngày. q rỗng bỏ qua, tham số lạ, lặp hoặc sai trả 400 INVALID_QUERY. Giữ thứ tự và cấu trúc cũ. | Trình bày lại | Xác nhận ghi spec và lập plan | Đồng ý đề xuất |
| 3 | AGENTS.md giao người dùng tự commit, còn đề cần lịch sử Git để kiểm tra và đóng ZIP. Bạn có cho phép mình tạo các commit tài liệu cục bộ cho cả hai repo không? | Khác | Cho phép commit tài liệu cả hai repo | Mình quyết (cần lịch sử Git để kiểm) |
| Nguồn | Đối chiếu bổ sung, không phải lượt chat | Khác | Hà: “Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm.” | Lời Hà (Codex trích trực tiếp, không do người dùng gửi) |

### Trích nguồn đối chiếu trực tiếp, không phải lượt chat

Hà: “Không tìm thấy gì thì trả mảng rỗng, app tự hiện chữ "Không tìm thấy việc nào".”

Chị Linh: “Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau.”

## 2. Quyết định đã chốt

- Tìm một phần tên việc, bỏ dấu, hoa thường và khoảng trắng thừa (Hà).
- Không tìm theo tên thành viên (chị Linh).
- Xóa ô tìm vẫn giữ các bộ lọc khác (Hà và cách kết hợp AND đã xác nhận).
- Lọc theo số thành viên, trạng thái và hạn cùng lúc (Hà).
- Không tính việc chưa có hạn vào khoảng ngày (chị Linh).
- Giữ thứ tự và hình dạng mảng, trả [] khi không khớp (chị Linh và Hà).
- Báo lỗi cho tên lạ, dùng lại INVALID_QUERY (Hà và mã hiện tại).
- Dùng q, assignee_id, done, due_from, due_to, lấy cả hai biên và từ chối khóa lặp (đề xuất Codex được người giao duyệt).
- Ghi hợp đồng vào docs/api.md khi triển khai (Hà).

## 3. Duyệt spec

- Tên tệp spec: docs/specs/task-search-filter.md
- `node check.mjs spec todo-api/docs/specs/task-search-filter.md` lần đầu: Kết quả: 6/7 mục đạt.
- Điều đã sửa khi duyệt: Codex gộp lệnh kiểm trạng thái data/ với npm run check vì máy không nhận một tiêu chí Git riêng. Đối chiếu trên JSON cho thấy #1 và #5 chứa “đăng nhập”, chỉ #5 chưa xong. Khoảng 13–14/12 trả #3 trước #5 theo thứ tự tệp.
- `node check.mjs spec todo-api/docs/specs/task-search-filter.md` sau khi sửa: Kết quả: 7/7 mục đạt.
- Người giao xác nhận thiết kế và cho phép lập plan. Chưa có lượt duyệt riêng bản Markdown.

## 4. Lập plan

- Tên tệp plan: docs/plans/task-search-filter.md
- `node check.mjs plan todo-api/docs/plans/task-search-filter.md todo-api/docs/specs/task-search-filter.md`: Kết quả: 7/7 mục đạt.
- Codex lập plan cùng phiên sau commit spec. Tách kiểm khóa, tìm tên, lọc người, lọc ngày và cập nhật tài liệu. Task 4 kiểm cả #4 không có hạn và trường hợp lọc theo tuần. Cả 5 task có lệnh cùng kết quả cụ thể. Độ phủ theo máy 31/31. Chưa triển khai.

## 5. Số liệu

Đếm tin nhắn người dùng, gồm đề, xác định phạm vi, giao cả phần AI-0 và hai phản hồi biểu mẫu. Yêu cầu lập plan nằm trong lần xác nhận chung.

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 5 | 0 | Không |
| Plan | 0 lượt riêng | 0 | Không |
