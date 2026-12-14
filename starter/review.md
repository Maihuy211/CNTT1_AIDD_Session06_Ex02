# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `11/11` test qua (`# tests 11`, `# pass 11`, `# fail 0`, mã thoát 0). |
| `npm run check` | Chưa đạt (mã thoát 1): test qua 11/11 nhưng `scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`). |
| `node scripts/check_names.js` | Chưa đạt (mã thoát 1): báo 4 lỗi đặt tên (`Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`) — `Kiểm tên: 4 chỗ sai.` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Đặt tên tệp nguồn `src/routes/checkList.js` theo camelCase thay vì chữ thường nối bằng dấu gạch dưới `_` | Tin nhắn 6 (kiểm bởi `scripts/check_names.js`, tin nhắn 11) | Chạy `npm run check` / `node scripts/check_names.js` (`Sai tên tệp: src/routes/checkList.js`) và `git status --short` |
| Đặt tên tệp test `test/checkList.test.js` theo camelCase thay vì chữ thường nối bằng dấu gạch dưới `_` | Tin nhắn 6 (kiểm bởi `scripts/check_names.js`, tin nhắn 11) | Chạy `npm run check` / `node scripts/check_names.js` (`Sai tên tệp: test/checkList.test.js`) và `git status --short` |
| Đặt đường dẫn route `GET /devices/checkList` có chữ hoa thay vì chữ thường nối bằng dấu gạch ngang `-` | Tin nhắn 7 | Chạy `npm run check` (`Sai đường dẫn route: GET /devices/checkList`) và `git diff src/server.js` |
| Đặt tên hàm xử lý route là `getCheckList` thay vì bắt đầu bằng tiền tố `on` (như `onListDevices`) | Tin nhắn 8 | Chạy `npm run check` (`Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`), `git diff src/server.js` và đọc `src/routes/checkList.js` |
| Tách hàm xử lý route ra tệp mới `src/routes/checkList.js` thay vì viết chung trong `src/routes/devices.js` | Tin nhắn 8 | Chạy `git status --short`, `git diff src/server.js` và đọc `src/routes/devices.js` |
| Viết mới hàm `cleanCode` trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã với hàm đã có `normalizeCode` trong `src/lib/text.js` | Tin nhắn 4 và Tin nhắn 10 (commit `671b810`) | Đọc `src/routes/checkList.js` (hàm `cleanCode`), `src/lib/text.js` (hàm `normalizeCode`) và `git show 671b810` |
| Viết mới hàm `codeOrder` trong `src/routes/checkList.js` trùng chức năng xếp mã (`LT-2` trước `LT-10`) với hàm đã có `compareCode` trong `src/lib/text.js` | Tin nhắn 4 và Tin nhắn 10 (commit `671b810`) | Đọc `src/routes/checkList.js` (hàm `codeOrder`) và `src/lib/text.js` (hàm `compareCode`) |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, bản của agent không đạt lệnh kiểm đầy đủ `npm run check` với 4 lỗi đặt tên (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`), tách handler khỏi `src/routes/devices.js` và viết lại 2 hàm (`cleanCode`, `codeOrder`) trùng với `normalizeCode`, `compareCode` đã có sẵn ở `src/lib/text.js`. Cần sửa đúng toàn bộ quy ước và chạy `npm run check` đạt hết trước khi nhận.
