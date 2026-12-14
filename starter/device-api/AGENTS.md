# Quy ước dự án device-api

## Lệnh

- Chạy API cục bộ tại http://localhost:3000: `npm start`
- Chạy toàn bộ bộ test tự động: `npm test`
- Chạy lệnh kiểm đầy đủ (chạy test và kiểm tên theo quy ước nhóm): `npm run check`
- Chạy riêng bước kiểm tên tệp, đường dẫn route và hàm xử lý: `node scripts/check_names.js`

## Cấu trúc thư mục

- `src/server.js`: khởi tạo HTTP server (`createServer`) và bảng định tuyến `routes`
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`, `writeDevices`)
- `src/lib/text.js`: hàm dùng chung cho mã thiết bị và tên người (`normalizeCode`, `compareCode`, `sameName`)
- `src/lib/reply.js`: hàm trả JSON chuẩn và đọc thân yêu cầu (`reply`, `replyError`, `readBody`)
- `data/devices.json`: sổ mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm tự động tên tệp, đường dẫn route và tên hàm xử lý
- `test/`: bộ test tự động (`test/devices.test.js`, `test/text.test.js`, `test/start_server.js`)

## Quy ước code

- Tên tệp trong `src/` và `test/` viết chữ thường, nối bằng dấu gạch dưới (`_`), ví dụ `device_store.js`, `devices.test.js` (không dùng camelCase hay dấu gạch ngang).
- Đường dẫn route viết chữ thường, nối bằng dấu gạch ngang (`-`), ví dụ `/devices/:code/borrow`; đường dẫn cố định khai báo trước đường dẫn có `:code` trong `routes` của `src/server.js`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` + việc (ví dụ `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã gọi `normalizeCode`, xếp mã (`LT-2` trước `LT-10`) gọi `compareCode`, so sánh tên gọi `sameName` từ `src/lib/text.js`; không tự viết hàm trùng chức năng.
- Trả phản hồi thành công bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.
- Test chạy trên bản sao dữ liệu tạm qua biến môi trường `DEVICE_DATA` (hỗ trợ bởi `test/start_server.js`), không ghi vào tệp dữ liệu thật.

## Không được làm

- Không sửa tay hoặc để mã thử nghiệm ghi vào `data/devices.json`: đây là sổ mượn thật của nhóm.
- Không sửa `scripts/check_names.js` để bỏ qua lỗi (đây là luật chung của nhóm, sai tên thì sửa mã cho đúng quy ước).
- Không cài thêm gói npm ngoài (`npm install`): dự án viết bằng Node thuần (`node:http`), không phụ thuộc thư viện bên ngoài.
- Không tự `git commit` thay Nam: Nam cần đọc diff và kiểm tra kết quả trước khi commit.
