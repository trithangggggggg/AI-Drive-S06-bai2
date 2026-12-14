## Lệnh

- Chạy API bằng `npm start`. Xem danh mục tại http://localhost:3000/devices.
- Chạy bộ test bằng `npm test`.
- Trước khi bàn giao, chạy `npm run check` để kiểm cả test và tên.

## Cấu trúc thư mục

- `src/server.js` chứa bảng `routes`, đặt đường dẫn cố định trước đường dẫn có tham số `:code`.
- `src/routes/devices.js` chứa handler của API thiết bị.
- `src/store/device_store.js` đọc và ghi dữ liệu thiết bị.
- `src/lib/text.js` chứa `normalizeCode`, `compareCode` và `sameName`.
- `src/lib/reply.js` chứa `reply` và `replyError`.
- `test/start_server.js` mở API cho test với bản sao dữ liệu trong thư mục tạm.
- `scripts/check_names.js` kiểm tên tệp, đường dẫn route và tên handler.

## Quy ước code

- Tên tệp JavaScript dùng chữ thường, nối từ bằng dấu gạch dưới, ví dụ `device_store.js` và `device_status.test.js`.
- Đoạn tĩnh của đường dẫn route dùng chữ thường, nối từ bằng dấu gạch ngang, ví dụ `/devices/:code/borrow`.
- Tên handler bắt đầu bằng `on` và chữ hoa kế tiếp, ví dụ `onListDevices`. Viết handler thiết bị trong `src/routes/devices.js` và đăng ký tại bảng `routes` trong `src/server.js`.
- Dùng `normalizeCode` để bỏ khoảng trắng hai đầu và viết hoa mã, dùng `compareCode` để xếp `LT-2` trước `LT-10`, dùng `sameName` để so tên người mượn.
- Dùng `reply` cho thành công (`{"ok": true, "data": ...}`) và `replyError` cho lỗi (`{"ok": false, "code": "...", "message": "..."}`).

## Không được làm

- Không sửa tay `data/devices.json` hoặc cho code ghi vào tệp này khi thử (đây là sổ mượn thật, test dùng bản sao tạm).
- Không sửa `scripts/check_names.js` để bỏ qua lỗi tên (script là luật chung, cần sửa chỗ đặt sai tên).
- Không cài thêm gói npm (API và test dùng các mô-đun có sẵn của Node).
- Không tự commit thay Nam (Nam đọc diff rồi mới commit).
