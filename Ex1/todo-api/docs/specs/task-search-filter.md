# Tìm kiếm và lọc trên GET /tasks

## User story

Là thành viên nhóm chị Linh, mình muốn tìm một phần tên việc và lọc theo người phụ trách, trạng thái, hạn, để biết ai còn việc gì trong tuần.

## Hợp đồng với màn hình Việc của nhóm

- `q` chỉ tìm chuỗi con liên tiếp trong `title`. Chuẩn hóa cả hai phía về chữ thường, bỏ dấu tiếng Việt (kể cả đ), bỏ khoảng trắng hai đầu và gộp các khoảng trắng liên tiếp. Chuỗi rỗng sau chuẩn hóa bỏ qua riêng điều kiện tìm.
- `done` nhận đúng `true` hoặc `false`. `assignee_id` là dãy chữ số biểu diễn số nguyên dương an toàn. ID hợp lệ chưa có việc trả mảng rỗng.
- `due_from` và `due_to` là ngày có thật dạng YYYY-MM-DD. Cho phép một hoặc cả hai cận, lấy cả ngày biên. Khi có cận, bỏ việc có `due_date: null`.
- Kết hợp bằng AND. Kiểm tra trước khi lọc. Tên lạ, khóa lặp, giá trị sai hoặc rỗng ngoài q, cận dưới lớn hơn cận trên đều trả HTTP 400 với `error.code` là `INVALID_QUERY`.
- HTTP 200 giữ nguyên mảng và thứ tự dữ liệu, mỗi phần tử có id, title, done, assignee_id và due_date như trước. Khi triển khai cần ghi các tham số vào bảng trong `docs/api.md`.

## Tiêu chí chấp nhận

Chạy tại gốc repo với dữ liệu mẫu. Mỗi số # là ID của một việc đủ trường, theo đúng thứ tự trả về.

1. Không lọc: `node scripts/try-request.js GET /tasks` → HTTP 200, #1, #2, #3, #4, #5, #6
2. Một phần tên: `node scripts/try-request.js GET "/tasks?q=đăng"` → HTTP 200, #1, #5
3. Chữ hoa: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"` → HTTP 200, #1, #5
4. Gõ không dấu: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, #1, #5
5. Khoảng trắng thừa: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "` → HTTP 200, #1, #5
6. Xóa ô tìm: `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, #1, #2, #3, #4, #5, #6
7. Chỉ có dấu cách, giữ bộ lọc: `node scripts/try-request.js GET "/tasks?q=+++&done=false"` → HTTP 200, #2, #3, #4, #5, #6
8. Tên người không phải tên việc: `node scripts/try-request.js GET "/tasks?q=Hà"` → HTTP 200, []
9. Không có kết quả: `node scripts/try-request.js GET "/tasks?q=xyz"` → HTTP 200, []
10. Việc đã xong: `node scripts/try-request.js GET "/tasks?done=true"` → HTTP 200, #1
11. Việc chưa xong: `node scripts/try-request.js GET "/tasks?done=false"` → HTTP 200, #2, #3, #4, #5, #6
12. Cờ sai: `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, INVALID_QUERY
13. Người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, #2, #3
14. Không ai khớp: `node scripts/try-request.js GET "/tasks?assignee_id=999"` → HTTP 200, []
15. ID không dương: `node scripts/try-request.js GET "/tasks?assignee_id=0"` → HTTP 400, INVALID_QUERY
16. ID rỗng: `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, INVALID_QUERY
17. Gồm hai biên, giữ thứ tự gốc: `node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-14"` → HTTP 200, #3, #5
18. Chỉ có cận dưới: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, #3, #6
19. Chỉ có cận trên: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, #1, #2
20. Cùng ngày: `node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-13"` → HTTP 200, #5
21. Ngày không tồn tại: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, INVALID_QUERY
22. Khoảng đảo: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-13"` → HTTP 400, INVALID_QUERY
23. Ngày rỗng: `node scripts/try-request.js GET "/tasks?due_to="` → HTTP 400, INVALID_QUERY
24. Kết hợp năm điều kiện: `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=3&done=false&due_from=2026-12-07&due_to=2026-12-13"` → HTTP 200, #5
25. Loại việc chưa có hạn: `node scripts/try-request.js GET "/tasks?assignee_id=1&due_to=2026-12-31"` → HTTP 200, []
26. Tham số lạ: `node scripts/try-request.js GET "/tasks?donne=true"` → HTTP 400, INVALID_QUERY
27. Tham số lặp: `node scripts/try-request.js GET "/tasks?q=a&q=b"` → HTTP 400, INVALID_QUERY
28. Vẫn báo lỗi khi không có kết quả: `node scripts/try-request.js GET "/tasks?q=xyz&done="` → HTTP 400, INVALID_QUERY
29. Chuyển đ thành d: `node scripts/try-request.js GET "/tasks?q=dat"` → HTTP 200, #4, #6
30. Việc trong tuần của Nam: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, #3
31. Cờ lặp: `node scripts/try-request.js GET "/tasks?done=true&done=false"` → HTTP 400, INVALID_QUERY
32. Sai định dạng ngày: `node scripts/try-request.js GET "/tasks?due_to=14-12-2026"` → HTTP 400, INVALID_QUERY
33. Hồi quy: `npm run check` → Kiểm tên: 0 lỗi. 6/6 test qua, fail 0.  `git status --short data/` → Không in dòng nào.

## Ngoài phạm vi

- Tìm theo tên người phụ trách.
- Sắp xếp, phân trang hoặc thay đổi dữ liệu.
- Giao diện tìm kiếm và thông báo khi không có kết quả.
