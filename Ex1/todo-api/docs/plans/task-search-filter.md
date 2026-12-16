Spec: `docs/specs/task-search-filter.md`

# Kế hoạch tìm kiếm và lọc trên GET /tasks

Dùng Node 22 và CommonJS. Đọc tiện ích sẵn có trước khi tạo hàm. Không cài gói, sửa dữ liệu hay test cũ. Chạy lệnh tại gốc repo, đối chiếu mảng đủ trường theo đúng thứ tự ID và kiểm tra error.code khi có lỗi. Sau mỗi task dừng để Nam đọc diff, không commit.

### Task 1: Kiểm tên, số lần xuất hiện và trạng thái

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: handleListTasks, URLSearchParams, parseFlag và sendError hiện có.
- Produces: Danh sách khóa hợp lệ và lỗi truy vấn thống nhất.

- [ ] Chỉ cho phép q, done, assignee_id, due_from, due_to. Duyệt khóa và dùng getAll để phát hiện lặp.
- [ ] Giữ parseFlag cho done và trả 400 INVALID_QUERY trước khi lọc nếu sai.

**Không lọc**

Run: `node scripts/try-request.js GET /tasks`  
Expected: HTTP 200, #1, #2, #3, #4, #5, #6

**Việc đã xong**

Run: `node scripts/try-request.js GET "/tasks?done=true"`  
Expected: HTTP 200, #1

**Việc chưa xong**

Run: `node scripts/try-request.js GET "/tasks?done=false"`  
Expected: HTTP 200, #2, #3, #4, #5, #6

**Cờ sai**

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`  
Expected: HTTP 400, INVALID_QUERY

**Tham số lạ**

Run: `node scripts/try-request.js GET "/tasks?donne=true"`  
Expected: HTTP 400, INVALID_QUERY

**Tham số lặp**

Run: `node scripts/try-request.js GET "/tasks?q=a&q=b"`  
Expected: HTTP 400, INVALID_QUERY

**Vẫn báo lỗi khi không có kết quả**

Run: `node scripts/try-request.js GET "/tasks?q=xyz&done="`  
Expected: HTTP 400, INVALID_QUERY

**Cờ lặp**

Run: `node scripts/try-request.js GET "/tasks?done=true&done=false"`  
Expected: HTTP 400, INVALID_QUERY

### Task 2: Tìm một phần tên tiếng Việt

**Files:**
- Create: `src/utils/search.js`
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 và cleanTitle trong src/utils/input.js.
- Produces: normalizeSearch(text) trả chuỗi dùng để so khớp.

- [ ] Dùng cleanTitle, đổi null thành chuỗi rỗng, chuyển chữ thường, phân rã NFD, bỏ dấu kết hợp và đổi đ thành d.
- [ ] Chuẩn hóa q một lần. Nếu còn chữ, so khớp chuỗi con với title đã chuẩn hóa trên tập việc sau lọc done.

**Một phần tên**

Run: `node scripts/try-request.js GET "/tasks?q=đăng"`  
Expected: HTTP 200, #1, #5

**Chữ hoa**

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"`  
Expected: HTTP 200, #1, #5

**Gõ không dấu**

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`  
Expected: HTTP 200, #1, #5

**Khoảng trắng thừa**

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "`  
Expected: HTTP 200, #1, #5

**Xóa ô tìm**

Run: `node scripts/try-request.js GET "/tasks?q="`  
Expected: HTTP 200, #1, #2, #3, #4, #5, #6

**Chỉ có dấu cách, giữ bộ lọc**

Run: `node scripts/try-request.js GET "/tasks?q=+++&done=false"`  
Expected: HTTP 200, #2, #3, #4, #5, #6

**Tên người không phải tên việc**

Run: `node scripts/try-request.js GET "/tasks?q=Hà"`  
Expected: HTTP 200, []

**Không có kết quả**

Run: `node scripts/try-request.js GET "/tasks?q=xyz"`  
Expected: HTTP 200, []

**Chuyển đ thành d**

Run: `node scripts/try-request.js GET "/tasks?q=dat"`  
Expected: HTTP 200, #4, #6

### Task 3: Lọc theo số thành viên

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1, Task 2 và parseId.
- Produces: Điều kiện assignee_id trên tập kết quả hiện tại.

- [ ] Khi có khóa, dùng parseId và kiểm tra số nguyên an toàn trước khi lọc. Giá trị sai trả cùng lỗi truy vấn.
- [ ] So sánh ID bằng số. Không yêu cầu tra thành viên, không khớp trả [].

**Người phụ trách**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`  
Expected: HTTP 200, #2, #3

**Không ai khớp**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=999"`  
Expected: HTTP 200, []

**ID không dương**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=0"`  
Expected: HTTP 400, INVALID_QUERY

**ID rỗng**

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`  
Expected: HTTP 400, INVALID_QUERY

### Task 4: Lọc hạn theo ngày và ghép điều kiện

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 3 và isValidDate trong src/utils/date.js.
- Produces: Khoảng đóng có thể thiếu một cận.

- [ ] Xác thực từng cận có mặt và thứ tự hai cận trước khi lọc. Báo INVALID_QUERY nếu sai.
- [ ] Khi có cận, bỏ hạn null và so sánh chuỗi ISO theo từng cận. Lọc tiếp trên kết quả cũ, giữ thứ tự và nguyên từng việc.

**Gồm hai biên, giữ thứ tự gốc**

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-14"`  
Expected: HTTP 200, #3, #5

**Chỉ có cận dưới**

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`  
Expected: HTTP 200, #3, #6

**Chỉ có cận trên**

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`  
Expected: HTTP 200, #1, #2

**Cùng ngày**

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-13"`  
Expected: HTTP 200, #5

**Ngày không tồn tại**

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`  
Expected: HTTP 400, INVALID_QUERY

**Khoảng đảo**

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-13"`  
Expected: HTTP 400, INVALID_QUERY

**Ngày rỗng**

Run: `node scripts/try-request.js GET "/tasks?due_to="`  
Expected: HTTP 400, INVALID_QUERY

**Sai định dạng ngày**

Run: `node scripts/try-request.js GET "/tasks?due_to=14-12-2026"`  
Expected: HTTP 400, INVALID_QUERY

**Kết hợp năm điều kiện**

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&assignee_id=3&done=false&due_from=2026-12-07&due_to=2026-12-13"`  
Expected: HTTP 200, #5

**Loại việc chưa có hạn**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1&due_to=2026-12-31"`  
Expected: HTTP 200, []

**Việc trong tuần của Nam**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"`  
Expected: HTTP 200, #3

### Task 5: Ghi hợp đồng cho Hà và kiểm hồi quy

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: Task 4 và bảng GET /tasks.
- Produces: Dòng API có đủ năm tham số và quy tắc lỗi.

- [ ] Ghi cú pháp, tìm không dấu, AND, cận đóng, hạn null, giá trị rỗng và lỗi tên lạ hoặc lặp. Thêm ví dụ trong tuần của Nam.
- [ ] Đọc diff, đối chiếu bảng với yêu cầu sau đó chạy kiểm tên và sáu test.

**Bảng API**

Run: `git diff -- docs/api.md`  
Expected: Dòng GET /tasks có q, done, assignee_id, due_from, due_to và INVALID_QUERY.

**Hồi quy**

Run: `npm run check`  
Expected: Kiểm tên: 0 lỗi. 6/6 test qua, fail 0.

**Dữ liệu**

Run: `git status --short data/`  
Expected: Không in dòng nào.
