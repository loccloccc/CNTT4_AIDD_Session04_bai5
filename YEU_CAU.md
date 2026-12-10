# Yêu cầu cho lệnh `rename`

Họ tên: Dương Đức Lộc
Lớp: HN-CNTT4

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Bổ sung lệnh rename <số> <tên mới> vào ứng dụng Todo để cho phép người dùng đổi tên một công việc đã tồn tại.
Bối cảnh: Ứng dụng Todo được viết bằng Node.js trong file todo.js, hiện có ba lệnh add, list, done. Dữ liệu công việc được lưu trong file todos.json cùng thư mục với todo.js. Cần bổ sung lệnh rename để đổi tên công việc theo số thứ tự trong danh sách.
Ràng buộc: Chỉ được sửa file todo.js. Không cài đặt gói npm, không thay đổi cấu trúc hoặc cách lưu dữ liệu của todos.json. Không làm thay đổi hành vi của ba lệnh add, list, done. Khi đổi tên phải giữ nguyên số thứ tự, trạng thái hoàn thành/chưa hoàn thành và dữ liệu của các công việc khác. Nếu đổi tên thất bại thì dữ liệu phải được giữ nguyên.
Tiêu chí hoàn thành:
- Chạy `node todo.js rename 1 Gửi lịch demo`: In `Đã đổi tên #1: <tên cũ> -> Gửi lịch demo`; chạy `node todo.js list` thấy công việc số 1 có tên mới.
- Chạy `node todo.js rename abc Tên mới`: In một dòng thông báo số không hợp lệ, thoát mã 1 và dữ liệu không thay đổi.
- Chạy `node todo.js rename 999 Tên mới`: In một dòng thông báo không tìm thấy công việc, thoát mã 1 và dữ liệu không thay đổi.
- Chạy `node todo.js rename 1`: In một dòng thông báo thiếu tên mới, thoát mã 1 và dữ liệu không thay đổi.
- Chạy `node todo.js rename 1 "   "`: In một dòng thông báo tên mới rỗng, thoát mã 1 và dữ liệu không thay đổi.
- Chạy `node todo.js add "Công việc kiểm tra"` và `node todo.js list`: Công việc được thêm và hiển thị đúng như hành vi cũ.
- Chạy `node todo.js done 1` và `node todo.js list`: Công việc số 1 được đánh dấu hoàn thành đúng như hành vi cũ.
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.