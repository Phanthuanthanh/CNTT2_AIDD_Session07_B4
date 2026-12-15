# Báo cáo duyệt Spec `booking-window.md` (Bài 04 - Session 07)

## Phần 1. Bảng chỗ hở tự đọc và lập trước khi hỏi agent

Đối chiếu giữa `docs/team-answers.md` (6 điều đã chốt) và `docs/specs/booking-window.md` (bản gốc của agent).

| STT | Câu trong spec | Loại (bỏ ngỏ / tự thêm / đổi điều đã chốt / thiếu) | Chốt lại thế nào |
|---|---|---|---|
| 1 | `Làm: chỉ cho đặt trong khoảng một tháng tới` (Phạm vi) | Đổi điều đã chốt | Đổi từ 14 ngày thành "một tháng tới". Phải sửa thành: **chỉ cho đặt phòng xa nhất 14 ngày kể từ hôm nay, tính cả ngày thứ 14** (hôm nay đặt được). |
| 2 | `hiện lời báo khi vượt` (Phạm vi) | Thiếu | Chưa nêu nội dung bắt buộc của lời báo và thiếu trường hợp ngày đã qua. Chốt: **từ chối ngày đã qua và ngày vượt quá 14 ngày; khi vượt giới hạn xa nhất, lời báo phải ghi rõ ngày xa nhất còn đặt được.** |
| 3 | `Không làm: hạn mức theo người; duyệt ngoại lệ.` (Phạm vi) | Tự thêm | `team-answers.md` không hề nhắc đến "hạn mức theo người" hay "duyệt ngoại lệ". Bỏ hai ý tự thêm này khỏi spec để bám đúng điều đã chốt. |
| 4 | *(Mục Phạm vi — Không làm)* | Thiếu | Thiếu điều đã chốt trong `team-answers.md`: **Không làm màn quản trị.** |
| 5 | `Nếu muốn, thêm màn quản trị để đổi số ngày.` (Phạm vi) | Bỏ ngỏ & Đổi điều đã chốt | Dùng từ "Nếu muốn" (bỏ ngỏ quyết định) và đề xuất làm màn quản trị, trái hoàn toàn với `team-answers.md` ("Không làm màn quản trị"). Phải xóa câu này và đưa "Không làm màn quản trị" vào phần Không làm. |
| 6 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` (Hành vi) | Bỏ ngỏ & Thiếu | (a) "báo lỗi phù hợp" là bỏ ngỏ/mơ hồ -> khi đặt ngày quá xa phải **ghi rõ ngày xa nhất còn đặt được**; với ngày đã qua cần chốt thông báo từ chối rõ ràng. (b) "web từ chối" chưa khẳng định **máy chủ phải từ chối, không chỉ chặn trên màn hình**. (c) Thiếu quy tắc **hôm nay đặt được**. |
| 7 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` (Hành vi) | Bỏ ngỏ (nói hai đường) & Đổi điều đã chốt | Nói hai đường "bị hủy hoặc giữ nguyên", trong khi `team-answers.md` đã chốt: **Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày.** |
| 8 | `Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` (Trường hợp biên) | Bỏ ngỏ (nói hai đường) & Đổi điều đã chốt | Nói hai đường "có thể được tính hoặc không", trong khi `team-answers.md` đã chốt: **tính cả ngày thứ 14** (và hôm nay đặt được). |
| 9 | `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` (Trường hợp biên) | Tự thêm (chưa có câu trả lời) | `team-answers.md` không có câu trả lời về việc đổi giờ (`reschedule`). Cần tự chốt rõ ràng và ghi lý do (xem Phần 3). |
| 10 | `Giới hạn được kiểm ở màn Đặt phòng.` (Trường hợp biên) | Đổi điều đã chốt & Thiếu | Làm lệch quy tắc "Máy chủ phải từ chối, không chỉ chặn trên màn hình". Phải chốt: **giới hạn được kiểm bắt buộc ở máy chủ (API)**; màn Đặt phòng chỉ hỗ trợ kiểm tra/hiển thị thêm cho người dùng. |
| 11 | `1. Đặt một ngày trong khoảng cho phép thì thành công.` & `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` (Tiêu chí nghiệm thu) | Bỏ ngỏ & Thiếu | "xử lý hợp lý" là bỏ ngỏ, không thể nghiệm thu. Thiếu tiêu chí cụ thể cho: hôm nay & ngày thứ 14 đặt được; ngày thứ 15 bị máy chủ từ chối và lời báo ghi rõ ngày xa nhất còn đặt được; ngày đã qua bị máy chủ từ chối; gọi trực tiếp API máy chủ vẫn từ chối; lịch đã đặt từ trước vượt quá 14 ngày vẫn được giữ nguyên; không có màn quản trị. |

---

## Phần 2. Kết quả nhờ agent duyệt ở hội thoại mới & đối chiếu

Đã mở một hội thoại mới (subagent `b8b75daa-8675-4daf-8fc7-9facfdbd002f`, vai trò *Spec Reviewer (New Session)*) chỉ đọc 2 tệp gốc trong `homework-session-07-bank/ex04/docs/` và đối chiếu độc lập mà không biết trước bảng ở Phần 1.

### 2.1. Chỗ agent tìm thêm được (so với bảng tự lập ban đầu)
1. **Phân tích tính mơ hồ của `"một tháng tới"` (dòng 7)**: Ngoài lỗi "đổi điều đã chốt" (từ 14 ngày thành 1 tháng), agent chỉ thêm được rằng chính cụm `"một tháng tới"` cũng là một điểm **bỏ ngỏ/mơ hồ** (không rõ là 28, 30, 31 ngày hay cùng ngày tháng sau).
2. **Chỉ ra câu `"Có người giữ chỗ trước cả quý rồi không dùng."` (dòng 4) không nằm trong `team-answers.md`**: Agent nhận diện thêm được rằng dòng mô tả vấn đề này không xuất hiện trong `team-answers.md` (tuy nhiên cần phân biệt đây là bối cảnh đầu bài hay quy tắc tự thêm — xem mục 2.2).
3. **Tách rõ tiêu chí nghiệm thu dòng 21 (`Đặt một ngày trong khoảng cho phép thì thành công`) là chưa đủ chi tiết**: Agent nêu rõ cần tách thành kiểm thử từng biên (hôm nay đặt được, ngày thứ 14 đặt được).

### 2.2. Chỗ agent bỏ sót hoặc báo nhầm
1. **Báo nhầm / quá cứng nhắc ở dòng 4 (`Có người giữ chỗ trước cả quý rồi không dùng.`)**: Agent xếp câu này vào nhóm "tự thêm ngoài `team-answers.md`". Thực tế đây là phần **mô tả bối cảnh/vấn đề** giải thích vì sao cần tính năng giới hạn đặt trước (tương ứng mô tả bài toán), không phải quy tắc nghiệp vụ hay tính năng tự bịa thêm.
2. **Bỏ sót việc liệt kê thiếu mục `Không làm màn quản trị` trong phần `Phạm vi -> Không làm`**: Ở phần 4 (Các chỗ còn thiếu), agent có nhắc dòng 9 (`Nếu muốn, thêm màn quản trị...`) ở phần 1 và phần 3, nhưng bỏ sót không liệt kê rằng phần `Không làm:` đang thiếu khẳng định `Không làm màn quản trị`.
3. **Bỏ sót phân tích các trường hợp chưa có câu trả lời của thao tác đổi giờ (dòng 17)**: Agent chỉ dừng ở mức nhận xét dòng 17 (`Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi`) là "tự thêm", nhưng không chỉ ra lỗ hổng nghiệp vụ đi kèm: nếu đổi giờ một lịch ở **ngày đã qua** hoặc lịch cũ **xa hơn 14 ngày** thì xử lý ra sao.
4. **Bỏ sót yêu cầu về lời báo cho trường hợp "ngày đã qua"**: Agent mới chỉ ra thiếu quy định lời báo cho ngày quá xa (`Lời báo ghi rõ ngày xa nhất còn đặt được`), chưa chỉ ra việc `team-answers.md` cũng chưa chốt nội dung lời báo khi đặt vào ngày đã qua.
5. **Chưa nhấn mạnh kiểm thử gọi API trực tiếp và kiểm chứng không có màn quản trị trong tiêu chí nghiệm thu**: Agent có nêu "đặt ngày thứ 15 bị từ chối ở máy chủ", nhưng chưa nêu rõ tiêu chí kiểm thử gửi request trực tiếp tới API (bỏ qua giao diện) và xác nhận không làm màn quản trị.

---

## Phần 3. Chỗ chưa có câu trả lời đã tự chốt và lý do

Các điểm mà `team-answers.md` chưa nói rõ hoặc còn hở câu chữ, đã tự chốt như sau:

| STT | Tình huống chưa có câu trả lời | Phương án tự chốt | Lý do |
|---|---|---|---|
| 1 | **Đổi giờ một lịch hiện có (`reschedule`)** có kiểm giới hạn ngày không? | Lịch đã đặt từ trước có ngày ở hiện tại/tương lai (kể cả xa hơn 14 ngày) khi đổi giờ mà **không đổi ngày** thì vẫn cho phép đổi giờ; **từ chối** nếu ngày của lịch đó là **ngày đã qua**. | `team-answers.md` chốt *"Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày"* — cho đổi giờ trên lịch cũ tương lai giúp người dùng vẫn điều chỉnh được lịch đã giữ mà không vi phạm cam kết giữ nguyên lịch cũ; ngược lại, ngày đã qua không còn hợp lệ để đổi giờ sử dụng phòng. |
| 2 | **Nội dung lời báo khi đặt ngày đã qua** là gì? | Máy chủ từ chối và trả lời báo rõ ràng không thể đặt phòng cho ngày đã qua, kèm ngày hôm nay và ngày xa nhất còn đặt được (ví dụ: *"Không thể đặt phòng cho ngày đã qua. Chỉ đặt được từ YYYY-MM-DD đến hết YYYY-MM-DD."*). | `team-answers.md` chỉ chốt lời báo cho trường hợp quá xa; việc báo rõ không đặt được ngày đã qua và nêu khoảng ngày hợp lệ giúp người dùng hiểu ngay lý do và nhất quán với thông báo khi vượt 14 ngày. |
| 3 | **Cách tính mốc "14 ngày kể từ hôm nay"** theo ngày lịch hay theo giờ? | Tính theo **ngày dương lịch (`YYYY-MM-DD`)** theo múi giờ máy chủ: cho phép từ `hôm nay (D)` đến hết `D + 14 ngày` (tính cả ngày thứ 14). | Màn Đặt phòng và dữ liệu dùng trường `date` dạng `YYYY-MM-DD`; tính theo ngày lịch tránh nhầm lẫn lệch giờ/phút và dễ kiểm thử biên `D`, `D+14`, `D+15`. |
| 4 | **Hai mục tự thêm ở `Không làm`** (`hạn mức theo người; duyệt ngoại lệ`) có giữ lại không? | **Xóa khỏi spec**, mục `Không làm` chỉ ghi đúng điều đã chốt là **Không làm màn quản trị**. | Tuân thủ quy tắc bài toán: *"Spec không được đổi, thêm hoặc bỏ ngỏ điều nào."* |
| 5 | **Mã phản hồi HTTP** khi máy chủ từ chối ngày không hợp lệ? | Trả mã `400 Bad Request` kèm JSON `{error: "<lời báo>"}`. | Thống nhất với cơ chế xử lý lỗi dữ liệu đầu vào hiện có của máy chủ và giúp giao diện hiển thị trực tiếp thông báo từ máy chủ. |

---

## Phần 4. Kiểm tra lại phần spec đã sửa

Đã cập nhật `docs/specs/booking-window.md` (chỉ sửa tài liệu spec, **không viết code**) và đọc rà soát lại toàn bộ 37 dòng sau chỉnh sửa:

- **Đối chiếu đủ 6 điều đã chốt trong `docs/team-answers.md`**:
  1. Xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14 -> Đã ghi rõ ở *Phạm vi*, *Hành vi*, *Trường hợp biên* và *Tiêu chí nghiệm thu (1, 2, 3)*.
  2. Hôm nay đặt được. Ngày đã qua thì không -> Đã ghi rõ ở *Phạm vi*, *Hành vi*, *Trường hợp biên* và *Tiêu chí nghiệm thu (1, 4)*.
  3. Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày -> Đã ghi rõ ở *Hành vi* và *Tiêu chí nghiệm thu (6)*.
  4. Máy chủ phải từ chối, không chỉ chặn trên màn hình -> Đã ghi rõ ở *Phạm vi*, *Hành vi*, *Trường hợp biên* và *Tiêu chí nghiệm thu (3, 4, 5)*.
  5. Lời báo ghi rõ ngày xa nhất còn đặt được -> Đã ghi rõ ở *Phạm vi*, *Hành vi* và *Tiêu chí nghiệm thu (3)*.
  6. Không làm màn quản trị -> Đã ghi rõ ở *Phạm vi (Không làm)* và *Tiêu chí nghiệm thu (7)*.
- **Đã loại bỏ toàn bộ điểm bỏ ngỏ / nói hai đường / tự thêm**:
  - Xóa `"một tháng tới"`, `"Nếu muốn, thêm màn quản trị..."`, `"bị hủy hoặc giữ nguyên"`, `"có thể được tính hoặc không"`, `"báo lỗi phù hợp"`, `"xử lý hợp lý"`, `"hạn mức theo người; duyệt ngoại lệ"`.
  - Làm rõ các điểm chưa có câu trả lời (đổi giờ lịch cũ, lời báo ngày đã qua, mốc ngày dương lịch `YYYY-MM-DD`, mã HTTP `400`).
- **Xác nhận không sửa mã nguồn**: Không có tệp `.js` / `.jsx` hay tệp mã nguồn nào được tạo hoặc chỉnh sửa; thư mục gốc `homework-session-07-bank/ex04` giữ nguyên bản gốc để dễ đối chiếu.

