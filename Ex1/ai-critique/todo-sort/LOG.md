# Nhật ký phản biện sắp xếp danh sách việc

- Họ tên: Nguyễn Quang Huy
- Lớp: CNTT2
- Mức hỗ trợ: Codex thực hiện phản biện theo yêu cầu của người giao. Bài có sử dụng AI ở phần đề quy định AI-0.
- Agent báo: “Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm.”
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa: Kết quả: 12/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa: Kết quả: 24/24 mục đạt (commit eaca6ba).

Số dòng tính trên bản f476d44. Spec là docs/specs/sort-tasks.md, plan là docs/plans/sort-tasks.md. Các lệnh đối chiếu bản gốc được chạy trước khi sửa tài liệu. Phiên mẫu thuộc gói bài tập.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| Spec dòng 7 | Yêu cầu | Giữ | Có người dùng, hai lựa chọn và mục tiêu ưu tiên việc gấp. | `git grep -n 'Là người' docs/specs` trả câu “để thấy việc gấp lên đầu” ở dòng 7. |
| Spec dòng 11–12 | Dữ liệu | Sửa | Cả hai chiều bỏ sót #4. Đề xuất cho xuống cuối để vẫn thấy việc có hạn trước. | `node scripts/try-request.js GET /tasks` trả sáu việc, #4 có due_date null. |
| Spec dòng 13 | Dữ liệu | Sửa | Đề xuất so theo tiếng Việt, không đẩy Đ xuống sau V. | `node -p "require('./data/tasks.json').sort((a,b)=>a.title.localeCompare(b.title,'vi')).map(x=>x.id)"` cho 2,1,4,3,5,6. |
| Spec dòng 14 | Dữ liệu | Giữ | Không có sort thì giữ thứ tự gốc. | `node scripts/try-request.js GET /tasks` trả HTTP 200, ID 1,2,3,4,5,6. |
| Spec dòng 15 | Đối chiếu | Giữ | Giữ kiểm hồi quy, ghi rõ số test. | `npm.cmd run check` cho pass 6, fail 0. |
| Spec dòng 24 | Yêu cầu | Sửa | Đề xuất thêm -title và kiểm cùng done=false. | `Get-Content -Encoding utf8 ../agent-session.txt` ghi “dấu trừ là xếp ngược. App hay gọi kèm done=false.” |
| Spec dòng 24–25 | Mã | Sửa | Thêm sai khóa, rỗng, lặp và cờ sai với cùng mã lỗi. Bỏ gán lời chị Linh cho mặc định chưa được xác nhận. | `git grep -n INVALID_QUERY src` cho thấy src/routes/tasks.js dòng 11 dùng 400 INVALID_QUERY. |
| Plan dòng 31–36 | Dữ liệu | Sửa | Kiểm trên cả sáu việc, so null trước khi so ngày. | `git grep -n 'filter' docs/plans` thấy dòng 35 lọc x.due_date nên mất #4 trước phép xếp. |
| Plan dòng 43–55 | Đối chiếu | Sửa | Tách xác thực, xếp hạn, xếp tên và tài liệu để khoanh vùng khi sai. | `git grep -n 'sort' docs/plans` cho thấy dòng 54 gộp đọc khóa, hai kiểu xếp và xử lý lỗi. |
| Plan dòng 58–59 | Đối chiếu | Sửa | Thay nhận xét chung bằng HTTP và ID cho từng chiều, cả khi lọc. | `git grep -n 'sort=' docs/plans` chỉ có một lệnh GET với due_date ở dòng 58, thiếu -due_date và title. |
| Plan dòng 63–68 | Đối chiếu | Loại bỏ | Phân các lệnh gọi app vào task tương ứng, dành kiểm hồi quy cho bước cuối. | `git show f476d44:docs/plans/sort-tasks.md` không có Run hoặc Expected sau dòng 63. |
