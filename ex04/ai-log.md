# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hãy đọc hai tệp ex04/docs/team-answers.md và ex04/docs/specs/booking-window.md. Duyệt kỹ bản spec booking-window.md đối chiếu với những điều đã chốt trong team-answers.md để tìm: 1. Chỗ bỏ ngỏ / nói hai đường 2. Chỗ tự thêm không có trong team-answers.md 3. Chỗ đổi hoặc trái ngược với điều đã chốt 4. Chỗ còn thiếu hoặc viết mơ hồ chưa đủ rõ để làm và nghiệm thu. Trình bày rõ từng câu/ý trong spec có vấn đề, thuộc loại nào, và cần sửa/chốt lại thế nào. Chỉ đọc và phân tích, không sửa file.` | Trả về danh sách phân loại theo 4 nhóm: 3 chỗ bỏ ngỏ (dòng 9, 13, 16), 2 chỗ tự thêm (dòng 8, 17), 5 chỗ trái với điều đã chốt (dòng 7, 9, 13, 16, 18), và 7 điểm thiếu/mơ hồ (thiếu "hôm nay đặt được", nội dung lời báo, kiểm tra ở máy chủ, tiêu chí nghiệm thu 1 & 2, múi giờ/định dạng ngày). | Đối chiếu với bảng tự lập trước đó: ghi nhận agent tìm thêm được mục tự thêm ở dòng 8 (`hạn mức theo người; duyệt ngoại lệ`) và 2 điểm kỹ thuật (múi giờ, định dạng ngày), đồng thời ghi nhận chỗ agent chưa chốt sâu (chưa xét bối cảnh `Đổi giờ` giữ nguyên ngày của app và trường hợp ngày đã qua). |
| 2 | `Sửa ex04/docs/specs/booking-window.md theo toàn bộ điều đã chốt trong ex04/docs/team-answers.md và các quyết định đã tự chốt (đổi giờ, mốc ngày máy chủ, định dạng lời báo lỗi, giữ nguyên phạm vi Không làm). Không viết code.` | Đã cập nhật đầy đủ 5 mục trong `ex04/docs/specs/booking-window.md`. | Đọc lại toàn bộ `ex04/docs/specs/booking-window.md` và xem `git diff` so với commit gốc để kiểm tra không còn từ ngữ bỏ ngỏ (`hoặc`, `có thể`, `nếu muốn`, `phù hợp`, `hợp lý`), đủ 6 điều trong `team-answers.md`, và `git status` không có tệp code nào bị chỉnh sửa. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đổi giờ một lịch đã có (`PATCH /api/bookings/:id/reschedule`) | Cho phép đổi giờ nếu ngày của lịch từ `hôm nay` trở đi (kể cả lịch đặt trước > 14 ngày); từ chối nếu ngày lịch đã qua. | Đổi giờ không đổi ngày và không tạo giữ chỗ mới xa hơn, phù hợp với quy tắc giữ nguyên lịch cũ > 14 ngày; chặn ngày đã qua để nhất quán không sửa lịch quá khứ. |
| Hai mục tự thêm ở phần Không làm (`hạn mức theo người; duyệt ngoại lệ`) | Giữ lại trong mục `Không làm` cùng với `màn quản trị để đổi số ngày`. | Giúp khóa phạm vi, ngăn agent/dev tự làm thêm tính năng ngoài yêu cầu mà không mâu thuẫn với `team-answers.md`. |
| Mốc ngày `hôm nay` và múi giờ | Lấy theo ngày hiện tại của máy chủ (`YYYY-MM-DD`, múi giờ hệ thống). | Đảm bảo máy chủ làm nguồn chân lý, không bị người dùng chỉnh giờ máy cá nhân để vượt giới hạn 14 ngày. |
| Nội dung & định dạng lời báo lỗi | Máy chủ trả HTTP `400` tiếng Việt; quá 14 ngày ghi rõ ngày xa nhất dạng `Thứ ..., DD/MM`; ngày đã qua báo `Không thể đặt phòng cho ngày đã qua.` | Tuân theo quy ước `AGENTS.md` của dự án (tiếng Việt, ngày dạng `Thứ Hai, 14/12`) và cấu trúc API hiện tại. |
| Mối quan hệ kiểm tra UI và máy chủ | Máy chủ bắt buộc kiểm tra & từ chối; màn Đặt phòng hiển thị nguyên văn lỗi từ máy chủ trả về. | Tránh lệch logic kiểm tra giữa UI và API, bảo đảm gọi thẳng API vẫn bị từ chối. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Ở lần duyệt trong hội thoại mới, với dòng 17 (`Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi`), agent chỉ dừng ở mức nhận xét "đây là nội dung tự thêm, cần hỏi lại nhóm xem đổi ngày có kiểm tra không" mà không kiểm tra quy ước ứng dụng (chỉ có luồng Đổi giờ giữ nguyên ngày, chưa xử lý trường hợp đổi giờ lịch ở ngày đã qua). Ở spec gốc trước khi sửa, agent viết spec đã tự đổi `14 ngày` thành `một tháng tới`, bỏ ngỏ 2 câu (`bị hủy hoặc giữ nguyên`, `có thể được tính hoặc không`), tự thêm ý `nếu muốn, thêm màn quản trị` trái với điều đã chốt, và chỉ ghi kiểm ở màn Đặt phòng.
- Phát hiện bằng cách nào: Tự đọc và lập bảng chỗ hở đối chiếu từng dòng giữa `ex04/docs/specs/booking-window.md` và `ex04/docs/team-answers.md` trước khi nhờ agent duyệt, sau đó đối chiếu kết quả của agent với bảng tự lập và kiểm tra thêm luồng `reschedule` trong `starter-booking-app`.
- Đã xử lý và kiểm lại ra sao: Tự chốt rõ quy tắc đổi giờ (cho phép với lịch `>= hôm nay`, chặn với lịch `< hôm nay`), sửa lại toàn bộ `ex04/docs/specs/booking-window.md`, rồi đọc lại nguyên văn file và `git diff` để xác nhận toàn bộ điều đã chốt được phản ánh chính xác, không còn câu bỏ ngỏ và không có tệp code nào thay đổi.
