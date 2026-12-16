# Sắp xếp danh sách việc trên GET /tasks

## User story

Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Quy tắc và điểm cần duyệt

Chị Linh cần ưu tiên hạn gần và có lựa chọn theo tên. Hà dùng một tham số `sort`, dấu trừ để đảo chiều, thường gửi cùng `done=false`. Giá trị sai phải trả HTTP 400 với `error.code` là `INVALID_QUERY`, giống done=maybe.

Đề xuất chờ chị Linh duyệt trước khi triển khai và áp dụng các kết quả bên dưới:

- Không gửi sort thì giữ thứ tự tệp sau khi lọc done. Chỉ sắp xếp bản sao kết quả. Không mất việc hay đổi cấu trúc phản hồi.
- `due_date` tăng theo ngày, `-due_date` giảm. Việc chưa có hạn luôn ở cuối cả hai chiều, để không đẩy việc có hạn xuống dưới.
- `title` và `-title` theo thứ tự tiếng Việt tăng và giảm, dùng locale vi. D đứng trước Đ, Đ đứng trước G. Khi bằng khóa, kể cả hai hạn null, giữ thứ tự gốc ở cả hai chiều.
- Chỉ chấp nhận đúng bốn giá trị trên. sort rỗng, lặp, sai hoa thường, có khoảng trắng hoặc nhiều khóa đều là lỗi. Không thay đổi cách xử lý các tham số khác.

## Tiêu chí chấp nhận

Chạy tại gốc repo với dữ liệu mẫu. Mỗi số # là ID của một việc đủ trường, theo đúng thứ tự trả về.

1. Hạn tăng: `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, #1, #2, #5, #3, #6, #4
2. Hạn giảm: `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, #6, #3, #5, #2, #1, #4
3. Tên tiếng Việt tăng: `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, #2, #1, #4, #3, #5, #6
4. Thứ tự gốc: `node scripts/try-request.js GET /tasks` → HTTP 200, #1, #2, #3, #4, #5, #6
5. Tên giảm: `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, #6, #5, #3, #4, #1, #2
6. Lọc trước khi xếp: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, #2, #5, #3, #6, #4
7. Đảo hạn sau lọc: `node scripts/try-request.js GET "/tasks?done=false&sort=-due_date"` → HTTP 200, #6, #3, #5, #2, #4
8. Tên sau lọc: `node scripts/try-request.js GET "/tasks?done=false&sort=title"` → HTTP 200, #2, #4, #3, #5, #6
9. Một việc: `node scripts/try-request.js GET "/tasks?done=true&sort=title"` → HTTP 200, #1
10. Trường không hỗ trợ: `node scripts/try-request.js GET "/tasks?sort=priority"` → HTTP 400, INVALID_QUERY
11. Giá trị rỗng: `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, INVALID_QUERY
12. Lặp khác giá trị: `node scripts/try-request.js GET "/tasks?sort=title&sort=due_date"` → HTTP 400, INVALID_QUERY
13. Lặp cùng giá trị: `node scripts/try-request.js GET "/tasks?sort=title&sort=title"` → HTTP 400, INVALID_QUERY
14. Thiếu tên trường: `node scripts/try-request.js GET "/tasks?sort=-"` → HTTP 400, INVALID_QUERY
15. Cờ sai: `node scripts/try-request.js GET "/tasks?done=maybe&sort=title"` → HTTP 400, INVALID_QUERY
16. Lọc cũ: `node scripts/try-request.js GET "/tasks?done=false"` → HTTP 400, INVALID_QUERY
17. Sai chữ hoa: `node scripts/try-request.js GET "/tasks?sort=TITLE"` → HTTP 400, INVALID_QUERY
18. Nhiều khóa: `node scripts/try-request.js GET "/tasks?sort=due_date,title"` → HTTP 400, INVALID_QUERY
19. Sai khi có bộ lọc: `node scripts/try-request.js GET "/tasks?done=false&sort=bad"` → HTTP 400, INVALID_QUERY
20. Hồi quy: `npm run check` → Kiểm tên: 0 lỗi. 6/6 test qua, fail 0.  `git status --short data/` → Không in dòng nào.

## Ngoài phạm vi

- Phân trang, sắp xếp nhiều trường hoặc theo người phụ trách.
- Lưu lựa chọn người dùng và giao diện nút trên app.

## Ràng buộc

Dùng sendError với mã hiện có, ghi lựa chọn sort vào docs/api.md khi triển khai. Không sửa data/, test có sẵn hoặc cài gói.
