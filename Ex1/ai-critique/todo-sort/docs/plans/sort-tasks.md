Spec: `docs/specs/sort-tasks.md`

# Kế hoạch sắp xếp trên GET /tasks

Dùng Node 22 và CommonJS. Đọc tiện ích sẵn có trước khi tạo hàm. Không cài gói, sửa dữ liệu hay test cũ. Chạy lệnh tại gốc repo, đối chiếu mảng đủ trường theo đúng thứ tự ID và kiểm tra error.code khi có lỗi. Sau mỗi task dừng để Nam đọc diff, không commit.

### Task 1: So sánh hạn, kể cả việc chưa đặt hạn

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Consumes: Quy tắc trong spec sau khi chị Linh duyệt và dữ liệu JSON.
- Produces: compareByDue(a, b, descending = false) trả số âm, 0 hoặc dương.

- [ ] So null trước khi so chuỗi ISO. Hai null trả 0, một null đứng cuối dù đảo chiều.
- [ ] Chỉ đổi chiều phép so hai ngày có giá trị. Dùng sắp xếp ổn định, không đảo cả mảng.

**Tăng**

Run: `node -e "const {compareByDue}=require('./src/utils/sort'); console.log(require('./data/tasks.json').slice().sort((a,b)=>compareByDue(a,b,false)).map(x=>x.id).join(','))"`  
Expected: 1,2,5,3,6,4

**Giảm**

Run: `node -e "const {compareByDue}=require('./src/utils/sort'); console.log(require('./data/tasks.json').slice().sort((a,b)=>compareByDue(a,b,true)).map(x=>x.id).join(','))"`  
Expected: 6,3,5,2,1,4

**Bằng hạn**

Run: `node -e "const {compareByDue}=require('./src/utils/sort'); const t=require('./data/tasks.json'); console.log(compareByDue(t[3],t[3]),compareByDue(t[0],t[0],true))"`  
Expected: 0 0

### Task 2: Xác thực một tham số sort

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: URLSearchParams, sendError và parseFlag hiện có.
- Produces: Khóa được phép và hướng xếp, hoặc lỗi INVALID_QUERY.

- [ ] Giữ kiểm tra done. Dùng getAll để phân biệt vắng, rỗng và lặp. So khớp chính xác due_date, -due_date, title, -title.
- [ ] Nếu sai trả 400 trước khi xếp. Khi không gửi sort, giữ luồng trả mảng cũ.

**Thứ tự gốc**

Run: `node scripts/try-request.js GET /tasks`  
Expected: HTTP 200, #1, #2, #3, #4, #5, #6

**Trường không hỗ trợ**

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`  
Expected: HTTP 400, INVALID_QUERY

**Giá trị rỗng**

Run: `node scripts/try-request.js GET "/tasks?sort="`  
Expected: HTTP 400, INVALID_QUERY

**Lặp khác giá trị**

Run: `node scripts/try-request.js GET "/tasks?sort=title&sort=due_date"`  
Expected: HTTP 400, INVALID_QUERY

**Lặp cùng giá trị**

Run: `node scripts/try-request.js GET "/tasks?sort=title&sort=title"`  
Expected: HTTP 400, INVALID_QUERY

**Thiếu tên trường**

Run: `node scripts/try-request.js GET "/tasks?sort=-"`  
Expected: HTTP 400, INVALID_QUERY

**Cờ sai**

Run: `node scripts/try-request.js GET "/tasks?done=maybe&sort=title"`  
Expected: HTTP 400, INVALID_QUERY

**Lọc cũ**

Run: `node scripts/try-request.js GET "/tasks?done=false"`  
Expected: HTTP 400, INVALID_QUERY

**Sai chữ hoa**

Run: `node scripts/try-request.js GET "/tasks?sort=TITLE"`  
Expected: HTTP 400, INVALID_QUERY

**Nhiều khóa**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date,title"`  
Expected: HTTP 400, INVALID_QUERY

**Sai khi có bộ lọc**

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=bad"`  
Expected: HTTP 400, INVALID_QUERY

### Task 3: Xếp theo hạn sau khi lọc done

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: compareByDue từ Task 1 và hướng từ Task 2.
- Produces: Hai chiều hạn cho GET /tasks.

- [ ] Sau lọc done, chỉ khi chọn hạn mới gọi bộ so sánh trên bản sao. Truyền cờ giảm khi khóa có dấu trừ.
- [ ] Đối chiếu vị trí #4 và sự vắng mặt của #1 khi done=false.

**Hạn tăng**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`  
Expected: HTTP 200, #1, #2, #5, #3, #6, #4

**Hạn giảm**

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`  
Expected: HTTP 200, #6, #3, #5, #2, #1, #4

**Lọc trước khi xếp**

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`  
Expected: HTTP 200, #2, #5, #3, #6, #4

**Đảo hạn sau lọc**

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=-due_date"`  
Expected: HTTP 200, #6, #3, #5, #2, #4

### Task 4: Xếp tên theo tiếng Việt

**Files:**
- Modify: `src/utils/sort.js`
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Điểm gọi sau lọc ở Task 3.
- Produces: compareByTitle(a, b, descending = false) và hai chiều tên.

- [ ] So title bằng Intl.Collator với locale vi. Khi giảm đổi thứ tự hai đối số, giữ 0 nếu bằng nhau.
- [ ] Gắn bộ so sánh vào nhánh title và -title. Đối chiếu D, Đ, G.

**Tên tiếng Việt tăng**

Run: `node scripts/try-request.js GET "/tasks?sort=title"`  
Expected: HTTP 200, #2, #1, #4, #3, #5, #6

**Tên giảm**

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`  
Expected: HTTP 200, #6, #5, #3, #4, #1, #2

**Tên sau lọc**

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=title"`  
Expected: HTTP 200, #2, #4, #3, #5, #6

**Một việc**

Run: `node scripts/try-request.js GET "/tasks?done=true&sort=title"`  
Expected: HTTP 200, #1

### Task 5: Cập nhật bảng lựa chọn của app

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: Task 3 và Task 4.
- Produces: Hợp đồng sort và ví dụ kết hợp done.

- [ ] Ghi bốn khóa, thứ tự mặc định, hạn null, khóa bằng nhau, lỗi rỗng hoặc lặp và ví dụ done=false.
- [ ] Đọc thay đổi rồi chạy kiểm tên, test cũ và trạng thái dữ liệu.

**Bảng API**

Run: `git diff -- docs/api.md`  
Expected: Dòng GET /tasks có due_date, -due_date, title, -title và INVALID_QUERY.

**Hồi quy**

Run: `npm run check`  
Expected: Kiểm tên: 0 lỗi. 6/6 test qua, fail 0.

**Dữ liệu**

Run: `git status --short data/`  
Expected: Không in dòng nào.
