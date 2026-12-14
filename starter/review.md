# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | Thành công: 11/11 test, 0 lỗi (bao gồm 2 test của API mới). |
| `npm run check` | 11/11 test thành công; kiểm tên báo 4 lỗi: `src/routes/checkList.js`, `test/checkList.test.js`, `/devices/checkList`, `getCheckList`. Exit code 1. |
| `npm run all` | Không chạy được: script `all` đã bị bỏ ở commit `671b810`; lệnh hiện tại là `npm run check`. |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| `src/routes/checkList.js` và `test/checkList.test.js` dùng chữ hoa giữa tên tệp thay vì chữ thường và `_`. | Tin nhắn 6 | `npm run check` báo sai tên cho cả hai tệp; cũng thấy trong `git status --short`. |
| Route `GET /devices/checkList` có chữ hoa giữa đường dẫn thay vì chữ thường và `-`. | Tin nhắn 7 | `npm run check` báo sai đường dẫn route. |
| Hàm route `getCheckList` không bắt đầu bằng `on` như quy ước. | Tin nhắn 8 | `npm run check` báo sai tên hàm xử lý; xem `src/routes/checkList.js` và `src/server.js`. |
| Hàm mới `cleanCode` lặp mục đích chuẩn hóa mã của `normalizeCode`. | Tin nhắn 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js`: cả hai bỏ khoảng trắng ngoài mã và đổi chữ hoa; helper hiện tại là `normalizeCode` sau commit `671b810`. |
| Hàm mới `codeOrder` lặp chức năng xếp mã của `compareCode`. | Tin nhắn 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js`: cả hai tách tiền tố/số để xếp `LT-2` trước `LT-10`. |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): `npm test` xanh 11/11 nhưng chưa đủ để nhận: `npm run check` phát hiện bốn vi phạm tên, ngoài ra có hai hàm mới trùng chức năng với helper dùng chung. Yêu cầu sửa các tên và dùng `normalizeCode`, `compareCode` có sẵn rồi chạy lại kiểm tra đầy đủ.
