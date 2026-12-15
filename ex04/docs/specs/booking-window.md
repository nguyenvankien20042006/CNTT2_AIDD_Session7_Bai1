# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt phòng trong khoảng từ **hôm nay** đến hết **14 ngày kể từ hôm nay** (tính cả ngày thứ 14); kiểm tra và từ chối ở **máy chủ** (đồng thời hiển thị lỗi trên màn Đặt phòng); hiện lời báo ghi rõ ngày xa nhất còn đặt được khi vượt quá 14 ngày và lời báo rõ ràng khi đặt ngày đã qua; giữ nguyên các lịch đã đặt từ trước kể cả khi xa hơn 14 ngày.
- Không làm: màn quản trị để đổi số ngày; hạn mức theo người; duyệt ngoại lệ.

## Hành vi
- Khoảng ngày hợp lệ để tạo lịch đặt mới là từ `hôm nay` đến `hôm nay + 14 ngày` (xác định theo ngày hiện tại của máy chủ).
- Khi đặt phòng mới (`POST /api/bookings`) với ngày quá 14 ngày:
  - Máy chủ từ chối (HTTP `400`) và trả về lời báo lỗi tiếng Việt ghi rõ ngày xa nhất còn đặt được (định dạng theo quy ước dự án `Thứ ..., DD/MM`, ví dụ: `Chỉ được đặt phòng trước tối đa 14 ngày (xa nhất đến Thứ Hai, 28/12).`).
  - Màn Đặt phòng hiển thị nguyên văn lời báo lỗi do máy chủ trả về.
- Khi đặt phòng mới với ngày đã qua (trước ngày hôm nay):
  - Máy chủ từ chối (HTTP `400`) và trả về lời báo lỗi tiếng Việt (ví dụ: `Không thể đặt phòng cho ngày đã qua.`).
  - Màn Đặt phòng hiển thị nguyên văn lời báo lỗi do máy chủ trả về.
- Lịch đã đặt từ trước (tồn tại trước khi áp dụng giới hạn) được **giữ nguyên** (vẫn hiển thị trong danh sách và vẫn giữ chỗ), kể cả khi ngày đặt xa hơn 14 ngày.

## Trường hợp biên
- **Ngày hôm nay (ngày 0)**: được phép đặt bình thường.
- **Ngày thứ 14 (`hôm nay + 14 ngày`)**: **được tính** trong khoảng cho phép và đặt được bình thường.
- **Ngày thứ 15 trở đi (`> hôm nay + 14 ngày`)**: bị máy chủ từ chối và trả về lời báo ghi rõ ngày xa nhất còn đặt được.
- **Ngày đã qua (`< hôm nay`)**: bị máy chủ từ chối với lời báo không thể đặt phòng cho ngày đã qua.
- **Đổi giờ một lịch đã có (`PATCH /api/bookings/:id/reschedule`)**:
  - Với lịch có ngày từ `hôm nay` trở đi (kể cả lịch đã đặt từ trước xa hơn 14 ngày): cho phép đổi giờ mà không áp lại giới hạn 14 ngày vì ngày đặt không đổi và lịch cũ được giữ nguyên.
  - Với lịch có ngày đã qua (`< hôm nay`): máy chủ từ chối, không cho đổi giờ.
- **Mốc ngày và nguồn chân lý**: lấy ngày hiện tại theo đồng hồ máy chủ (`YYYY-MM-DD`, múi giờ hệ thống) làm chuẩn; mọi yêu cầu gửi thẳng lên API máy chủ bỏ qua giao diện vẫn phải bị kiểm tra và từ chối tương tự (trên giao diện có thể gợi ý `min`/`max` trên ô chọn ngày nhưng không thay thế kiểm tra ở máy chủ).

## Tiêu chí nghiệm thu
1. Đặt phòng cho **hôm nay** thành công.
2. Đặt phòng đúng **ngày thứ 14 kể từ hôm nay** thành công.
3. Đặt phòng từ **ngày thứ 15 trở đi** bị từ chối ở cả màn Đặt phòng lẫn khi gọi API máy chủ trực tiếp; không tạo lịch; lời báo lỗi ghi rõ ngày xa nhất còn đặt được.
4. Đặt phòng cho **ngày đã qua** bị từ chối ở cả màn Đặt phòng lẫn khi gọi API máy chủ trực tiếp; không tạo lịch; hiển thị lời báo lỗi không thể đặt phòng cho ngày đã qua.
5. Lịch đã đặt từ trước có ngày xa hơn 14 ngày vẫn giữ nguyên (hiển thị trong danh sách và giữ chỗ bình thường); đổi giờ trên lịch từ hôm nay trở đi vẫn thành công, còn lịch ở ngày đã qua bị từ chối đổi giờ.
6. Không tồn tại màn quản trị cấu hình số ngày đặt trước.
