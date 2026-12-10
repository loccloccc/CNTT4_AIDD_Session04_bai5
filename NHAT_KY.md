# Nhật ký Bài 5: giao yêu cầu `rename` cho agent

- Họ tên: Dương Đức Lộc
- Lớp: HN-CNTT4
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` | 9/9 đạt; không có tình huống hỏng. |
| Diff | `git status --short`, `git diff --stat` | Agent chỉ sửa tệp `todo.js`; có 30 dòng thêm mới và 7 dòng bị xóa. |
| Chạy thật | `node todo.js rename 1 Ôn tập Java Core`, `node todo.js list` | Đổi tên thành công: `Học Java` thành `Ôn tập Java Core`. Số thứ tự và trạng thái `[x]` được giữ nguyên. |
| So bản lưu | `git diff --no-index ..\ban_luu.txt ..\ban_luu_sau.txt` | Chỉ có tên công việc #1 thay đổi; công việc #2 và trạng thái hoàn thành không thay đổi. |

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Lệnh `rename` đổi tên công việc thành công. | Giữ | Bộ kiểm tra đạt 9/9 và chạy thử thực tế thành công. |
| Lệnh `list` hiển thị tên mới sau khi đổi tên. | Giữ | Kết quả chạy thực tế xác nhận tên mới được cập nhật. |
| Số thứ tự và trạng thái hoàn thành của công việc được giữ nguyên. | Giữ | Trạng thái `[x]` không thay đổi sau khi đổi tên. |
| Các trường hợp nhập sai được xử lý đúng. | Giữ | Bộ kiểm tra tự động đạt 9/9. |
| Agent chỉ sửa tệp `todo.js`, không sửa tệp ngoài phạm vi yêu cầu. | Giữ | `git status --short` chỉ hiển thị `M todo.js`. |
| Không thấy chỗ hỏng. | Giữ | Bộ kiểm tra đạt 9/9, chạy thử thực tế thành công và diff bản lưu xác nhận chỉ tên công việc #1 thay đổi. |

## 3. Số liệu

- Số lượt em gửi cho agent: ...
- Bộ kiểm tra ngay khi agent báo xong: 9/9
- Bộ kiểm tra sau khi em xử lý: 9/9
- Agent có sửa tệp nào ngoài `todo.js` không: Không
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không