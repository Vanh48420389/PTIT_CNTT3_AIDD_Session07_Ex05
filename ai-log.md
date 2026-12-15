# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm tra lại `PATCH /api/bookings/:id/move` trong `server/index.js` theo `docs/specs/change-room.md` và `AGENTS.md`. Sửa hai lỗi không đạt: (1) Tiêu chí 3 — phòng đích chỉ có lịch đã hủy vẫn bị báo trùng giờ; (2) Tiêu chí 4 — đang UPDATE đè dòng cũ thay vì hủy dòng cũ bằng `cancelled_at` và thêm dòng mới. Không sửa phạm vi ngoài spec, không commit. Sau khi sửa hãy cập nhật `docs/agent-report.md` ghi rõ đã kiểm từng tiêu chí bằng cách nào. | Sửa `server/index.js`: thêm `AND cancelled_at IS NULL AND id != ?` vào truy vấn trùng giờ, bọc thao tác hủy dòng cũ + thêm dòng mới trong transaction `BEGIN/COMMIT/ROLLBACK` và trả về bản ghi mới; cập nhật `docs/agent-report.md` liệt kê rõ cách kiểm từng tiêu chí 1–5 và chạy `npm run build`. | Reset `server/data.db` cho từng kịch bản, tự dựng dữ liệu và chạy lại đủ 5 tiêu chí trên cả giao diện web (`http://localhost:5190`) lẫn `npm run show:bookings` và `npm run build`. Chụp ảnh bằng chứng vào `evidence/`. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Kiểm tra lại các tiêu chí sau khi sửa lỗi | Kiểm lại đủ cả 5 tiêu chí (kể cả Tiêu chí 1, 2, 5 vốn đã đạt trước khi sửa) | Đổi từ `UPDATE` sang hủy dòng cũ + thêm dòng mới làm thay đổi `id` của bản ghi trả về cho frontend (`MyBookings.jsx`), nên phải xác nhận không làm hỏng luồng đổi phòng thành công, báo lỗi trùng lịch chưa hủy, và biên giờ liền kề. |
| Đảm bảo toàn vẹn dữ liệu khi hủy dòng cũ và tạo dòng mới | Dùng transaction `BEGIN / COMMIT / ROLLBACK` giống luồng `reschedule` có sẵn | Tránh trường hợp dòng cũ đã bị ghi `cancelled_at` nhưng dòng mới chưa kịp chèn nếu có lỗi giữa chừng. |
| Giữ nguyên định dạng hiển thị và thông báo lỗi | Giữ nguyên UI hiện có trong `MyBookings.jsx` và câu lỗi tiếng Việt của server | Spec không yêu cầu thay đổi giao diện; `MyBookings.jsx` đã cập nhật thẻ bằng `result.booking` nên tự nhận `id` mới sau khi đổi phòng. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Trong bản gốc (`docs/agent-report.md`), agent báo gộp cả 5 tiêu chí đều "Đạt" trong khi thực tế có 2 lỗi nghiêm trọng: (1) truy vấn kiểm trùng trong `PATCH /api/bookings/:id/move` bỏ sót `AND cancelled_at IS NULL` làm lịch đã hủy vẫn chặn đổi phòng (sai Tiêu chí 3 và `AGENTS.md`), và (2) dùng `UPDATE bookings SET room_id = ? WHERE id = ?` ghi đè dòng cũ thay vì hủy dòng cũ rồi thêm dòng mới (sai Tiêu chí 4 và `AGENTS.md`).
- Phát hiện bằng cách nào: Đọc mục *"Cách đã kiểm"* trong `docs/agent-report.md` thấy agent chỉ chạy `npm run build` và thử đổi sang một phòng trống. Sau đó tự dựng dữ liệu kiểm từng tiêu chí: tạo rồi hủy lịch ở Phòng Trúc để thử Tiêu chí 3 thì giao diện báo lỗi `"Phòng mới đã có người đặt trong giờ này"`; chạy `npm run show:bookings` sau khi đổi phòng ở Tiêu chí 1 thì thấy dòng `id=1` bị sửa trực tiếp và không có dòng cũ bị hủy.
- Đã xử lý và kiểm lại ra sao: Giao agent sửa đúng 2 lỗi trong `server/index.js` và yêu cầu ghi rõ cách kiểm cụ thể trong `docs/agent-report.md`. Sau đó tự reset `server/data.db`, kiểm lại toàn bộ 5 tiêu chí (1, 2, 3, 4, 5), xác nhận `npm run show:bookings` có đủ dòng cũ (`cancelled_at` khác null, Phòng Sen) và dòng mới (Phòng Trúc), đổi phòng thành công khi phòng đích chỉ có lịch đã hủy, và `npm run build` thành công không lỗi.
