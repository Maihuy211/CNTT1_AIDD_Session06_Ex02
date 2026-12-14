# AIDD Session 06 — Bài 2: Phản biện phiên agent và viết file quy ước cho `device-api`

Bài tập gồm hai phần (đã tự kiểm đạt **22/22** mục bằng `python check.py`):

## Thành phần bài làm

- **Phần 1 — Phản biện phiên agent:** [starter/review.md](starter/review.md)
  - Bảng lệnh kiểm đã chạy (`npm test`: 11/11 qua; `npm run check` và `node scripts/check_names.js`: mã thoát 1, 4 chỗ sai đặt tên).
  - Bảng chỉ rõ 7 chỗ sai quy ước (tên tệp `src/routes/checkList.js`, `test/checkList.test.js`; đường dẫn `GET /devices/checkList`; tên hàm `getCheckList`; đặt handler ngoài `src/routes/devices.js`; viết trùng `cleanCode` với `normalizeCode` và `codeOrder` với `compareCode`).
  - Quyết định: **Trả lại** kèm lý do cụ thể.
- **Phần 2 — File quy ước:** [starter/device-api/AGENTS.md](starter/device-api/AGENTS.md)
  - Đủ 4 mục đúng thứ tự (`## Lệnh`, `## Cấu trúc thư mục`, `## Quy ước code`, `## Không được làm`), 27 dòng có chữ (≤ 40 dòng), bám sát repo hiện tại (sau commit `671b810`).
- **Gói `.zip` nộp chuẩn (giữ nguyên thư mục ẩn `.git`):** [CNTT1_AIDD_Session06_InClass.zip](CNTT1_AIDD_Session06_InClass.zip)
  - Chứa `starter/review.md` và `starter/device-api` (gồm nguyên vẹn `.git` với 2 commit `60851ea`, `671b810`, thay đổi chưa commit của agent và `AGENTS.md` chưa commit). Giải nén ra thư mục tạm và chạy `python check.py` đạt **22/22 mục**.

## Kết quả tự kiểm (`python check.py`)

```text
Kết quả: 22/22 mục đạt.
Mọi mục đều đạt. Giảng viên còn chấm thêm bằng một bộ kiểm tra không công bố.
```
