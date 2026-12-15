# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hãy đọc tài liệu điều đã chốt trong "d:\AI Driven Software Development\Sesson07\homework-session-07-bank\ex04\docs\team-answers.md" và bản spec trong "d:\AI Driven Software Development\Sesson07\homework-session-07-bank\ex04\docs\specs\booking-window.md". Hãy duyệt kỹ bản spec để liệt kê toàn bộ các chỗ nói hai đường (bỏ ngỏ), chỗ tự thêm ngoài team-answers.md, chỗ đổi điều đã chốt, hoặc chỗ còn thiếu so với team-answers.md. Trích dẫn đúng câu trong spec và phân loại rõ ràng. Không sửa file hay viết code.` | Agent ở hội thoại mới (`b8b75daa-8675-4daf-8fc7-9facfdbd002f`) trả về danh sách 4 nhóm: (1) 6 chỗ bỏ ngỏ/mơ hồ (`Nếu muốn...`, `báo lỗi phù hợp`, `bị hủy hoặc giữ nguyên`, `có thể được tính hoặc không`, `xử lý hợp lý`, `một tháng tới`); (2) 3 chỗ tự thêm (`Có người giữ chỗ trước cả quý...`, `hạn mức theo người; duyệt ngoại lệ`, `Đổi giờ một lịch...`); (3) 5 chỗ đổi điều đã chốt; (4) 5 chỗ còn thiếu. | Đối chiếu từng dòng với bảng tự lập trước khi hỏi agent và với `team-answers.md`. Xác nhận không có file nào bị sửa hay code nào được viết. Ghi nhận agent tìm thêm được tính mơ hồ của `"một tháng tới"`, nhưng báo nhầm dòng bối cảnh vấn đề (`Có người giữ chỗ...`) là tự thêm và còn thiếu phân tích biên của thao tác đổi giờ, lời báo ngày đã qua, cũng như mục `Không làm màn quản trị` ở danh sách thiếu. |
| 2 | Giao agent cập nhật `docs/specs/booking-window.md` trong thư mục bài nộp dựa trên `team-answers.md` và các quyết định đã tự chốt ở Phần 3 của `bao-cao-duyet-spec.md`; không viết code. | Agent đã viết lại `docs/specs/booking-window.md` đủ 5 mục (`Vấn đề`, `Phạm vi`, `Hành vi`, `Trường hợp biên`, `Tiêu chí nghiệm thu` gồm 8 tiêu chí), loại bỏ toàn bộ câu nói hai đường và phần tự thêm ngoài phạm vi. | Đọc lại toàn bộ 37 dòng của `docs/specs/booking-window.md` sau chỉnh sửa và chạy `Compare-Object` so với bản gốc trong `homework-session-07-bank/ex04/docs/specs/booking-window.md`; kiểm tra đủ 6/6 điều trong `team-answers.md` và xác nhận không có tệp mã nguồn nào bị sửa. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đổi giờ một lịch hiện có (`reschedule`, ngày không đổi) | Lịch đã đặt từ trước có ngày từ hôm nay trở về sau (kể cả xa hơn 14 ngày) được phép đổi giờ không cần kiểm giới hạn 14 ngày; từ chối nếu ngày của lịch là ngày đã qua. | `team-answers.md` chốt *"Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày"*; giữ khả năng đổi giờ giúp không làm hỏng lịch đã chốt, nhưng vẫn chặn ngày đã qua vì không còn hợp lệ. |
| Nội dung lời báo khi đặt ngày đã qua | Máy chủ từ chối (HTTP `400`) và trả lời báo nêu rõ không thể đặt ngày đã qua, kèm khoảng ngày hợp lệ từ hôm nay đến ngày xa nhất còn đặt được. | `team-answers.md` mới chốt lời báo cho ngày quá xa; chốt thông báo tường minh cho ngày đã qua để người dùng hiểu ngay lý do và đồng nhất trải nghiệm. |
| Mốc tính "14 ngày kể từ hôm nay" | So sánh theo ngày dương lịch (`YYYY-MM-DD`) theo giờ địa phương của máy chủ (`today <= date <= today + 14 ngày`). | Khớp với kiểu dữ liệu ngày (`YYYY-MM-DD`) trên giao diện và DB, tránh sai lệch theo giờ/phút. |
| Hai mục tự thêm trong `Không làm` (`hạn mức theo người; duyệt ngoại lệ`) | Xóa khỏi spec, chỉ giữ đúng `Không làm màn quản trị`. | Bám sát quy tắc bài toán: *"Spec không được đổi, thêm hoặc bỏ ngỏ điều nào."* |
| Mã HTTP khi máy chủ từ chối ngày không hợp lệ | Trả HTTP `400 Bad Request` kèm JSON `{error: "<lời báo>"}`. | Nhất quán với xử lý lỗi đầu vào hiện tại của API đặt phòng. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì:
  1. Ở bản spec ban đầu (`ex04/docs/specs/booking-window.md`), agent viết trước đó đã đổi `14 ngày` thành `một tháng tới`, đổi `Không làm màn quản trị` thành `Nếu muốn, thêm màn quản trị...`, bỏ ngỏ 2 phương án ở lịch đã đặt từ trước (`bị hủy hoặc giữ nguyên`) và ngày biên (`có thể được tính hoặc không`), tự thêm `hạn mức theo người; duyệt ngoại lệ` và `Đổi giờ một lịch không cần kiểm giới hạn`, đồng thời làm thiếu yêu cầu kiểm tra bắt buộc ở máy chủ và lời báo ghi rõ ngày xa nhất.
  2. Ở lượt nhờ agent hội thoại mới duyệt lại spec, agent báo nhầm dòng mô tả bối cảnh (`Có người giữ chỗ trước cả quý rồi không dùng.`) là "tự thêm ngoài `team-answers.md`", và còn bỏ sót phân tích các trường hợp chưa có câu trả lời của thao tác đổi giờ (ngày đã qua / lịch > 14 ngày), lời báo cho ngày đã qua, và tiêu chí test gọi API trực tiếp + xác nhận không có màn quản trị.
- Phát hiện bằng cách nào: Tự đọc đối chiếu từng câu giữa `team-answers.md` và `booking-window.md`, lập bảng chỗ hở trước khi gọi agent, rồi so sánh chéo với kết quả trả về từ hội thoại mới.
- Đã xử lý và kiểm lại ra sao: Tự chốt các tình huống còn thiếu câu trả lời kèm lý do rõ ràng, sửa lại toàn bộ `docs/specs/booking-window.md`, sau đó đọc lại toàn bộ nội dung và đối chiếu diff với bản gốc để bảo đảm không còn chỗ bỏ ngỏ, nói hai đường hay sai lệch nào.

