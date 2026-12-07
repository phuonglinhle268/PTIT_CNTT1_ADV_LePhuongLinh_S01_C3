# Lý do chọn từng hàng trong bảng trường hợp — Bài C3

- **Hàng `A 09:00 07/12` (mong đợi `'T2,T4,T6'`)**: Kiểm tra trường hợp cơ bản vào giờ hành chính có đủ việc hạn hôm nay (`T2`), hạn ngày mai (`T4, T6`) và việc đã xong (`T5`), giúp bắt lỗi quên lọc `!t.done`, chỉ lấy hạn hôm nay hoặc chỉ lấy hạn ngày mai.
- **Hàng `B 06:30 07/12` (mong đợi `'T2,T4,T6'`)**: Chọn thời điểm sáng sớm trước 07:00 theo giờ Việt Nam để bắt bản sai lấy ngày theo giờ UTC (chậm 7 tiếng nên bị lùi sang ngày `06/12` và trả về nhầm `T1,T2`).
- **Hàng `C 09:00 31/12` (mong đợi `'T7'`)**: Chọn ngày cuối tháng và cuối năm để bắt bản sai tính ngày mai bằng cách cộng 1 trực tiếp vào số ngày (`2026-12-32`) thay vì dùng đối tượng `Date` chuyển sang `2027-01-01` (nên bỏ sót `T7`).
- **Hàng `D 09:00 08/12` (mong đợi `'T4,T6'`)**: Chọn ngày chỉ có việc hạn hôm nay (`T4, T6`) mà không có việc hạn ngày mai (`09/12`), giúp bắt bản sai chỉ lọc hạn ngày mai hoặc bao gồm nhầm việc đã quá hạn như `T1, T2`.
- **Hàng `E 09:00 10/12` (mong đợi `''`)**: Chọn thời điểm cả hôm nay lẫn ngày mai đều không có việc đến hạn để kiểm tra trường hợp kết quả rỗng, đồng thời bắt lỗi quên chặn cận dưới (`t.due >= today`) hoặc xử lý sai việc không có hạn (`T8` có `due: null`).
