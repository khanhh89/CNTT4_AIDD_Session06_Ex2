# Quy ước device-api

## Lệnh
- `npm start` — chạy API ở cổng 3000.
- `npm test` — chạy toàn bộ kiểm thử Node.
- `npm run check` — chạy kiểm thử và kiểm tên theo quy ước.
- `git status --short` — xem tệp đã thay đổi.
- `git diff` — đọc thay đổi chưa commit.
- `git log --oneline` — xem lịch sử commit.
- `git show 671b810` — xem thay đổi cấu trúc gần nhất.

## Cấu trúc thư mục
- `src/server.js` khai báo bảng `routes`.
- `src/routes/devices.js` chứa các hàm xử lý route thiết bị.
- `src/lib/text.js` chứa `normalizeCode`, `compareCode`, `sameName`.
- `src/lib/reply.js` chứa `reply` và `replyError`.
- `src/store/device_store.js` đọc và ghi sổ thiết bị.
- `scripts/check_names.js` kiểm tên tệp, đường dẫn API và hàm route.
- `test/devices.test.js` chứa kiểm thử API; `test/start_server.js` dùng bản sao dữ liệu tạm.

## Quy ước code
- Tên tệp JavaScript dùng chữ thường và `_`; tên test kết thúc bằng `.test.js` (ví dụ `device_store.js`, `devices.test.js`).
- Đường dẫn API viết chữ thường, các từ nối bằng `-` (ví dụ `/devices/:code/borrow`).
- Hàm xử lý route đặt tên `on` + hành động (ví dụ `onListDevices`) trong `src/routes/devices.js`; đăng ký hàm trong bảng `routes` ở `src/server.js`.
- Dùng `normalizeCode`, `compareCode`, `sameName` từ `src/lib/text.js` thay vì viết lại chức năng đó.
- Trả thành công bằng `reply` với dạng `{ "ok": true, "data": ... }`; trả lỗi bằng `replyError` với dạng `{ "ok": false, "code": "...", "message": "..." }`.
- Dùng Node.js tích hợp sẵn; không thêm gói npm.

## Không được làm
- Không sửa `data/devices.json` bằng tay (đây là sổ mượn thật của nhóm).
- Không để kiểm thử hoặc thử API ghi vào `data/devices.json` (kiểm thử phải dùng bản sao tạm qua `DEVICE_DATA`).
- Không sửa `scripts/check_names.js` để bỏ qua tên sai (đây là bộ kiểm tra quy ước chung của nhóm).
- Không cài thêm gói npm (API dùng Node.js tích hợp sẵn, không có dependency ngoài).
- Không commit thay Nam trước khi Nam đọc `git diff` (Nam chịu trách nhiệm duyệt thay đổi).
