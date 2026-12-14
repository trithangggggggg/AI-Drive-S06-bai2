# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0`. Mã thoát 0. |
| `npm run check` | `# tests 11`, `# pass 11`, `# fail 0`. Sau phần test, script in `Kiểm tên: 4 chỗ sai.` Mã thoát 1. |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tệp route `src/routes/checkList.js` có chữ hoa trong tên. | #6 | `npm run check` báo `Sai tên tệp: src/routes/checkList.js`. |
| Tệp test `test/checkList.test.js` có chữ hoa trong tên. | #6 | `npm run check` báo `Sai tên tệp: test/checkList.test.js`. |
| Route `GET /devices/checkList` có chữ hoa và dùng camelCase. | #7 | `npm run check` báo `Sai đường dẫn route: GET /devices/checkList`. Bảng `routes` trong `src/server.js` xác nhận đường dẫn đăng ký. |
| Handler `getCheckList` thiếu tiền tố `on`. | #8 | `npm run check` báo `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`. |
| Handler `getCheckList` mới nằm trong `src/routes/checkList.js`, ngoài mô-đun xử lý thiết bị `src/routes/devices.js`. | #8 | Đọc hai tệp và `git diff`. `src/server.js` import mô-đun mới và đăng ký handler trong bảng `routes`. |
| `cleanCode` viết lại việc chuẩn hóa mã của `normalizeCode`. | #4, cập nhật theo #10 | Đọc `src/routes/checkList.js` và `src/lib/text.js`. Với `" lt-2 "`, cả hai cho `"LT-2"`. Hàm mới còn xóa khoảng trắng bên trong mã, còn hàm chung chỉ bỏ khoảng trắng hai đầu. `git show HEAD` xác nhận tên cũ `upperCode` đã đổi thành `normalizeCode`. |
| `codeOrder` viết lại việc sắp xếp mã của `compareCode`. | #4, cập nhật theo #10 | Đọc `src/routes/checkList.js` và `src/lib/text.js`. Cả hai so tiền tố chữ rồi phần số, nên đặt `LT-2` trước `LT-10`. Hàm mới dùng `localeCompare` và `parseInt`, khác cách so tiền tố và chuyển số của hàm chung. |

## Quyết định

Quyết định: Trả lại

11/11 test chức năng qua, nhưng lệnh kiểm đầy đủ báo bốn lỗi đặt tên. Handler còn đặt sai mô-đun và viết lại hai hàm có sẵn, nên cần sửa trước khi Nam duyệt diff để commit.
