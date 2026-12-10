# Yêu cầu cho lệnh `undone`

Họ tên: ...
Lớp: ...

Trong thư mục này còn có: `todo.js` (app hiện tại, chạy thử để biết app in ra gì), `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác) và `kiem_khung.js` (công cụ kiểm hình thức khung).

Chạy thử (không bắt buộc): `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list`, và thử `node todo.js done abc` để xem một thông báo lỗi trông thế nào.

Nhiệm vụ: viết khung bốn phần cho lệnh mới `undone <số>`, dựa trên `HOP_DONG.md` (hợp đồng app Todo hiện tại) và mục "Việc cần làm" bên dưới. Chỉ viết, chưa giao cho agent (việc giao là Bài 3).

## Việc cần làm (đề bài)

Thêm lệnh `undone <số>`: mở lại một việc đã đánh dấu xong, để nó trở lại chưa xong.

- Làm được: in `Đã mở lại #<số>: <tên việc>`, việc đó trở lại `[ ]` khi `list`.
- Chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên.
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: thiếu số, số không hợp lệ (ví dụ `abc`), số không có trong danh sách, việc đó chưa xong.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi tên hay đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành từ 4 đến 6 gạch, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi (nhớ có cả trường hợp lỗi và lệnh cũ).

```text
Mục tiêu: Bổ sung lệnh `undone <số>` để mở lại một việc đã hoàn thành, đưa việc đó về trạng thái chưa hoàn thành.
Bối cảnh: Ứng dụng Node.js hiện có trong `todo.js` với các lệnh `add`, `list`, `done`; dữ liệu được lưu trong `todos.json` cùng thư mục với `todo.js`.
Ràng buộc: Chỉ sửa `todo.js`; giữ nguyên hành vi `add`, `list`, `done`, cấu trúc và cách lưu `todos.json`; không sửa `kiem_tra.js`, `HOP_DONG.md`, `YEU_CAU.md`, `NHAT_KY.md` hoặc cài gói npm.
Tiêu chí hoàn thành:
- Sau khi thêm và đánh dấu xong việc #1, `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp`; `node todo.js list` hiển thị `#1 [ ] Đặt phòng họp`.
- Với hai việc A và B đều đã xong, `node todo.js undone 2` rồi `node todo.js list` chỉ chuyển #2 thành `[ ]`, còn #1 vẫn là `[x]`.
- Khi thiếu số, `node todo.js undone` in đúng một dòng nêu lý do, thoát mã 1 và không đổi dữ liệu.
- Với số không hợp lệ, `node todo.js undone abc` in đúng một dòng nêu lý do, thoát mã 1 và không đổi dữ liệu.
- Với số không có trong danh sách, `node todo.js undone 99` in đúng một dòng nêu lý do, thoát mã 1 và không đổi dữ liệu.
- Với việc chưa xong, `node todo.js undone 2` in đúng một dòng nêu lý do, thoát mã 1 và không đổi dữ liệu; các lệnh `node todo.js add "Đặt phòng họp"`, `node todo.js list`, và `node todo.js done 1` vẫn cho kết quả theo hợp đồng.
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 4 6`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng với kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Đủ bốn trường hợp lỗi và cả lệnh cũ.
