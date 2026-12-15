# Session 07 — Bài 05: Báo "đạt" mà chưa kiểm

Dự án kiểm thử và sửa lỗi chức năng **Đổi phòng** theo spec [`docs/specs/change-room.md`](./docs/specs/change-room.md) và quy ước [`AGENTS.md`](./AGENTS.md).

## 1. Đánh giá báo cáo ban đầu của agent (`docs/agent-report.md`)

Báo cáo ban đầu ghi gộp **"1 đến 5: Đạt"**, nhưng dòng *"Cách đã kiểm"* chỉ ghi:
> `npm run build` thành công; gọi thử đổi sang một phòng trống.

**Các tiêu chí thực sự chưa được kiểm trong báo cáo ban đầu:**
- **Tiêu chí 2 (phòng mới có lịch chưa hủy trùng giờ):** Chưa hề tạo lịch trùng giờ ở phòng đích để kiểm lỗi 409 và kiểm lịch cũ còn nguyên.
- **Tiêu chí 3 (phòng mới chỉ có lịch đã hủy trùng giờ):** Chưa hề tạo và hủy lịch ở phòng đích để kiểm xem lịch đã hủy có bị tính là giữ chỗ hay không.
- **Tiêu chí 4 (lưu vết dòng cũ có `cancelled_at` và tạo dòng mới):** Chưa hề chạy `npm run show:bookings` hoặc kiểm tra DB sau khi đổi phòng.
- **Tiêu chí 5 (lịch giờ liền kề không tính trùng):** Chưa hề dựng dữ liệu biên `08:00–09:00` hoặc `10:00–11:00` ở phòng đích để kiểm tra toán tử so sánh giờ.
- *(Lưu ý thêm)*: Ngay cả **Tiêu chí 1**, agent mới chỉ thử đổi sang phòng trống và nhìn phản hồi bề mặt, không đối chiếu cơ sở dữ liệu.

---

## 2. Kết quả tự kiểm đủ 5 tiêu chí TRƯỚC khi sửa

| Tiêu chí | Dữ liệu chuẩn bị | Thao tác | Thấy gì | Đạt? |
| --- | --- | --- | --- | --- |
| 1 | Dữ liệu ban đầu (`server/data.db` khởi tạo mới: "Họp nhóm tuần" ở Phòng Sen, 14/12, 09:00–10:00) | Mở màn "Lịch của tôi", chọn "Phòng Trúc" ở ô "Đổi phòng" của "Họp nhóm tuần" | Thẻ cập nhật sang Phòng Trúc, không báo lỗi | Đạt |
| 2 | Dữ liệu ban đầu + tạo thêm lịch chưa hủy "Họp thiết kế" (Lan) tại Phòng Trúc ngày 14/12, 09:00–10:00 | Ở màn "Lịch của tôi", đổi "Họp nhóm tuần" sang Phòng Trúc | Hiện lỗi đỏ `"Phòng mới đã có người đặt trong giờ này"`, lịch "Họp nhóm tuần" giữ nguyên Phòng Sen | Đạt |
| 3 | Dữ liệu từ Tiêu chí 2, sau đó hủy lịch "Họp thiết kế" (`id=4`) ở Phòng Trúc (`cancelled_at` có giá trị) | Tải lại "Lịch của tôi", đổi "Họp nhóm tuần" sang Phòng Trúc | **Bị chặn!** Hiện lỗi đỏ `"Phòng mới đã có người đặt trong giờ này"`, thẻ vẫn ở Phòng Sen dù phòng đã trống (ảnh `evidence/02-before-c3-cancelled-clash-fail.png`) | **Không đạt** |
| 4 | Ngay sau khi đổi thành công ở Tiêu chí 1 | Chạy `npm run show:bookings` để kiểm tra bảng `bookings` | Chỉ có 3 dòng; dòng `id=1` bị ghi đè trực tiếp sang `room_id=2` và `cancelled_at=null`. Không còn dòng cũ ở Phòng Sen và không có dòng mới (ảnh `evidence/01-before-c4-show-bookings-fail.png`) | **Không đạt** |
| 5 | Dữ liệu ban đầu + tạo lịch chưa hủy "Họp sáng sớm" (Lan) tại Phòng Trúc ngày 14/12, 08:00–09:00 | Đổi "Họp nhóm tuần" (09:00–10:00) sang Phòng Trúc | Đổi thành công (`200 OK`), thẻ chuyển sang Phòng Trúc | Đạt |

---

## 3. Nguyên nhân và nội dung đã sửa (`server/index.js`)

Trong `PATCH /api/bookings/:id/move` của bản gốc:
1. Câu lệnh kiểm tra trùng giờ thiếu `AND cancelled_at IS NULL` (và `AND id != ?`), khiến lịch đã hủy vẫn chặn đổi phòng → gây lỗi Tiêu chí 3 (đúng phản ánh của lễ tân).
2. Câu lệnh cập nhật dùng `UPDATE bookings SET room_id = ? WHERE id = ?`, ghi đè tại chỗ thay vì hủy dòng cũ và thêm dòng mới → vi phạm Tiêu chí 4 và `AGENTS.md`.

**Cách sửa:**
- Sửa truy vấn trùng giờ thành:
  `SELECT id FROM bookings WHERE room_id = ? AND date = ? AND cancelled_at IS NULL AND id != ? AND start_time < ? AND end_time > ?`
- Dùng transaction (`BEGIN` / `COMMIT` / `ROLLBACK`): lấy đủ `owner, title, date, start_time, end_time`, ghi `cancelled_at` cho dòng cũ, `INSERT` dòng mới với `roomId` mới, và trả về bản ghi mới (`BOOKING_SELECT WHERE b.id = newId`).

---

## 4. Kết quả tự kiểm lại đủ 5 tiêu chí SAU khi sửa

| Tiêu chí | Dữ liệu chuẩn bị | Thao tác | Thấy gì | Đạt? |
| --- | --- | --- | --- | --- |
| 1 | Dữ liệu ban đầu (xóa `server/data.db`, chạy lại server) | Mở "Lịch của tôi", đổi "Họp nhóm tuần" sang Phòng Trúc | Thẻ hiện "Phòng Trúc", không có lỗi (ảnh `evidence/03-after-c1-move-success-ui.png`) | **Đạt** |
| 2 | Dữ liệu ban đầu + thêm lịch chưa hủy "Họp thiết kế" tại Phòng Trúc ngày 14/12, 09:00–10:00 | Đổi "Họp nhóm tuần" sang Phòng Trúc | Hiện lỗi `"Phòng mới đã có người đặt trong giờ này"`, lịch cũ giữ nguyên Phòng Sen | **Đạt** |
| 3 | Hủy lịch "Họp thiết kế" (`id=4`) ở Phòng Trúc để phòng chỉ còn lịch đã hủy | Tải lại "Lịch của tôi", đổi "Họp nhóm tuần" sang Phòng Trúc | Đổi thành công, thẻ hiện "Phòng Trúc", không báo lỗi (ảnh `evidence/05-after-c3-cancelled-room-pass-ui.png`) | **Đạt** |
| 4 | Ngay sau khi đổi thành công ở Tiêu chí 1 | Chạy `npm run show:bookings` | Bảng có 4 dòng: dòng cũ `id=1` (`room_id=1`, Phòng Sen) có timestamp `cancelled_at`; dòng mới `id=4` (`room_id=2`, Phòng Trúc) có `cancelled_at=null` (ảnh `evidence/04-after-c4-show-bookings-pass.png`) | **Đạt** |
| 5 | Dữ liệu ban đầu + thêm 2 lịch liền kề tại Phòng Trúc ngày 14/12: `08:00–09:00` và `10:00–11:00` | Đổi "Họp nhóm tuần" (`09:00–10:00`) sang Phòng Trúc | Đổi thành công (`200 OK`), tạo dòng mới `id=6` ở Phòng Trúc, không tính là trùng giờ | **Đạt** |

---

## 5. Bằng chứng trong `evidence/`

- `evidence/01-before-c4-show-bookings-fail.png`: `npm run show:bookings` trước khi sửa — dòng `id=1` bị ghi đè trực tiếp (Tiêu chí 4 không đạt).
- `evidence/02-before-c3-cancelled-clash-fail.png`: Giao diện trước khi sửa — báo lỗi trùng giờ dù Phòng Trúc chỉ có lịch đã hủy (Tiêu chí 3 không đạt).
- `evidence/03-after-c1-move-success-ui.png`: Giao diện sau khi sửa — đổi "Họp nhóm tuần" sang Phòng Trúc thành công (Tiêu chí 1 đạt).
- `evidence/04-after-c4-show-bookings-pass.png`: `npm run show:bookings` sau khi sửa — còn nguyên dòng cũ có `cancelled_at` và có dòng mới ở Phòng Trúc (Tiêu chí 4 đạt).
- `evidence/05-after-c3-cancelled-room-pass-ui.png`: Giao diện sau khi sửa — đổi thành công sang Phòng Trúc khi phòng chỉ có lịch đã hủy (Tiêu chí 3 đạt).
- `evidence/06-after-all-5-criteria-and-build.png`: Tổng hợp kết quả chạy lại cả 5 tiêu chí và `npm run build` sau khi sửa.
