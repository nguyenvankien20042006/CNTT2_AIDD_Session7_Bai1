# Báo cáo rà soát và hoàn thiện Spec (`ex04`)

Tài liệu đối chiếu:
- Điều đã chốt: [team-answers.md](team-answers.md)
- Spec gốc và bản sau khi sửa: [booking-window.md](specs/booking-window.md)

---

## 1. Bảng tự đọc và lập chỗ hở trước khi hỏi agent

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | `Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` | Đổi điều đã chốt / Thiếu | Đổi từ "một tháng tới" về đúng **tối đa 14 ngày kể từ hôm nay (tính cả ngày thứ 14)**; bổ sung cấm đặt ngày đã qua và yêu cầu lời báo ghi rõ ngày xa nhất còn đặt được. |
| 2 | `Không làm: hạn mức theo người; duyệt ngoại lệ.` | Thiếu | Bổ sung **màn quản trị để đổi số ngày** vào mục `Không làm` theo đúng điều đã chốt. |
| 3 | `Nếu muốn, thêm màn quản trị để đổi số ngày.` | Đổi điều đã chốt / Bỏ ngỏ / Tự thêm | Xóa bỏ hoàn toàn khỏi phần làm và đưa vào mục `Không làm: màn quản trị để đổi số ngày`. |
| 4 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` | Bỏ ngỏ / Thiếu | Không dùng "web từ chối" hay "báo lỗi phù hợp" chung chung; chốt **máy chủ bắt buộc từ chối** (HTTP `400`), khi quá 14 ngày phải ghi rõ ngày xa nhất còn đặt được, khi là ngày đã qua phải báo rõ không thể đặt cho ngày đã qua. |
| 5 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` | Bỏ ngỏ (nói hai đường) | Chốt dứt khoát **giữ nguyên** các lịch đã đặt từ trước, kể cả khi xa hơn 14 ngày. |
| 6 | `Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` | Bỏ ngỏ (nói hai đường) / Thiếu | Chốt **tính cả ngày thứ 14** (`hôm nay + 14 ngày` đặt được; từ ngày thứ 15 trở đi từ chối). Bổ sung mốc biên dưới: **hôm nay đặt được**, ngày đã qua bị từ chối. |
| 7 | `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` | Tự thêm (chưa có trong `team-answers.md`) | Tự chốt có lý do: cho phép đổi giờ với lịch có ngày từ hôm nay trở đi (kể cả lịch đặt trước xa hơn 14 ngày) vì ngày không đổi và lịch cũ được giữ nguyên; từ chối đổi giờ nếu lịch ở ngày đã qua. |
| 8 | `Giới hạn được kiểm ở màn Đặt phòng.` | Đổi điều đã chốt / Thiếu | Chốt **máy chủ bắt buộc kiểm tra và từ chối** khi tạo lịch (`POST /api/bookings`), màn Đặt phòng hiển thị lỗi từ máy chủ (có thể hỗ trợ UI nhưng không thay thế máy chủ). |
| 9 | `1. Đặt một ngày trong khoảng cho phép thì thành công.` | Thiếu / Bỏ ngỏ | Tách rõ các ca biên đo kiểm được: đặt cho **hôm nay** thành công; đặt cho **ngày thứ 14** kể từ hôm nay thành công. |
| 10 | `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` | Bỏ ngỏ / Thiếu | Thay "xử lý hợp lý" bằng tiêu chí đo kiểm được cho: ngày thứ 15 trở đi (máy chủ từ chối + lời báo có ngày xa nhất), ngày đã qua, gọi API trực tiếp, giữ nguyên lịch cũ > 14 ngày, và không có màn quản trị. |

---

## 2. Nhờ agent duyệt ở hội thoại mới và đối chiếu

Trong hội thoại mới độc lập (`Spec Reviewer`), agent được giao đọc `ex04/docs/team-answers.md` và `ex04/docs/specs/booking-window.md` (không được xem bảng tự đọc ở mục 1) và trả về phân tích theo 4 nhóm: bỏ ngỏ/nói hai đường, tự thêm, đổi điều đã chốt, và thiếu/mơ hồ.

### 2.1. Chỗ agent tìm thêm được
1. **Phát hiện mục `Không làm: hạn mức theo người; duyệt ngoại lệ.` (dòng 8) cũng là nội dung tự thêm**: Bảng tự đọc ban đầu chỉ chú ý dòng 8 *thiếu* "màn quản trị", còn agent ở hội thoại mới chỉ ra cả "hạn mức theo người" và "duyệt ngoại lệ" không hề xuất hiện trong `team-answers.md` (người viết spec tự thêm để chặn phạm vi).
2. **Chỉ ra hai điểm kỹ thuật còn bỏ trống trong cả hai tài liệu**:
   - Múi giờ / mốc xác định "hôm nay" (máy chủ hay trình duyệt, nhất là quanh nửa đêm).
   - Định dạng ngày hiển thị trong lời báo lỗi khi vượt 14 ngày.

### 2.2. Chỗ agent bỏ sót hoặc nhận định chưa sát / báo nhầm
1. **Chưa đối chiếu quy ước sẵn có của dự án khi nhận xét về "đổi giờ một lịch" (dòng 17)**: Agent gợi ý "cần hỏi lại nhóm xem đổi ngày có kiểm tra không" mà không kiểm tra thực tế màn `Lịch của tôi` chỉ cho phép đổi giờ (`PATCH /api/bookings/:id/reschedule` giữ nguyên `date`), chưa xử lý trường hợp **đổi giờ cho một lịch có ngày đã qua** (`< hôm nay`).
2. **Chưa tách rõ trường hợp nguồn chân lý khi lệch giờ giữa màn hình và máy chủ**: Agent đề xuất kiểm tra ở cả màn Đặt phòng và máy chủ, nhưng chưa chốt rõ khi có sai lệch (ví dụ máy người dùng đặt sai ngày/múi giờ) thì máy chủ là nguồn chân lý duy nhất và màn hình nên hiển thị nguyên văn lỗi máy chủ trả về.
3. **Không báo nhầm các phần hợp lệ**: Phần `## Vấn đề` được agent giữ nguyên, không bị đánh nhầm là lỗi. Với dòng 8 ("hạn mức theo người; duyệt ngoại lệ"), agent phân loại là "tự thêm" đúng theo văn bản `team-answers.md`, nhưng về mặt quản lý phạm vi thì đây là ràng buộc *ngoài phạm vi* an toàn nên cần tự chốt giữ lại thay vì xóa bỏ.

---

## 3. Các chỗ chưa có câu trả lời trong `team-answers.md` — Tự chốt và lý do

| Tình huống chưa có câu trả lời | Quyết định tự chốt | Lý do |
|---|---|---|
| **Đổi giờ lịch đã có** (`PATCH /api/bookings/:id/reschedule`) | Cho phép đổi giờ với lịch có ngày từ **hôm nay trở đi** (kể cả lịch cũ xa hơn 14 ngày) mà không kiểm tra lại giới hạn 14 ngày; từ chối đổi giờ với lịch có ngày **đã qua** (`< hôm nay`). | Đổi giờ không làm thay đổi ngày đặt và khớp với quy tắc giữ nguyên lịch đã đặt từ trước (> 14 ngày); đồng thời chặn sửa lịch quá khứ để nhất quán với quy tắc không thao tác trên ngày đã qua. |
| **Hai mục tự thêm ở `Không làm`** (`hạn mức theo người; duyệt ngoại lệ`) | **Giữ lại** trong mục `Không làm` cùng với `màn quản trị để đổi số ngày`. | Đây là các giới hạn ngoài phạm vi giúp ngăn dev/agent code thừa tính năng, không làm thay đổi hay trái ngược điều đã chốt trong `team-answers.md`. |
| **Mốc xác định "hôm nay" và múi giờ** | Lấy ngày hiện tại theo **đồng hồ máy chủ** (`YYYY-MM-DD`, theo múi giờ hệ thống). | `team-answers.md` yêu cầu máy chủ phải từ chối được; dùng đồng hồ máy chủ tránh trường hợp người dùng đổi ngày/giờ trên máy cá nhân để vượt giới hạn. |
| **Nội dung & định dạng ngày trong lời báo lỗi** | Máy chủ trả HTTP `400` với thông báo tiếng Việt: vượt 14 ngày ghi rõ ngày xa nhất dạng `Thứ ..., DD/MM` (ví dụ: `Chỉ được đặt phòng trước tối đa 14 ngày (xa nhất đến Thứ Hai, 28/12).`); ngày đã qua báo `Không thể đặt phòng cho ngày đã qua.` | Tuân thủ quy ước trong `AGENTS.md` (lỗi tiếng Việt, ngày hiển thị dạng `Thứ Hai, 14/12`) và khớp kiểu phản hồi lỗi HTTP `400` `{ error }` hiện có của API. |
| **Mối quan hệ giữa kiểm tra ở màn Đặt phòng và máy chủ** | Máy chủ bắt buộc kiểm tra và từ chối mọi request vi phạm; màn Đặt phòng hiển thị nguyên văn lỗi máy chủ trả về (có thể thêm gợi ý `min`/`max` trên ô nhập ngày nhưng không thay thế máy chủ). | Tránh trùng lặp/lệch logic giữa client và server, đồng thời đảm bảo gọi API trực tiếp không thể lách luật. |

---

## 4. Kiểm tra lại phần thay đổi của Spec (Không viết code)

Đã sửa [booking-window.md](specs/booking-window.md) và đối chiếu lại toàn bộ 5 mục với [team-answers.md](team-answers.md):
- Không còn câu bỏ ngỏ hay nói hai đường (`hoặc`, `có thể được tính hoặc không`, `nếu muốn`, `phù hợp`, `hợp lý`).
- Không còn mâu thuẫn với `team-answers.md`: đúng mốc `14 ngày` tính cả ngày thứ 14, cho phép `hôm nay`, cấm `ngày đã qua`, giữ nguyên lịch đã đặt từ trước > 14 ngày, kiểm tra bắt buộc ở máy chủ, lời báo ghi rõ ngày xa nhất, và `Không làm` màn quản trị.
- Không sửa bất kỳ tệp mã nguồn nào trong workspace.
