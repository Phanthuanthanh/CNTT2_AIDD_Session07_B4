# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm:
  - Giới hạn khoảng ngày được phép đặt phòng: cho phép đặt từ **hôm nay** đến **xa nhất 14 ngày kể từ hôm nay, tính cả ngày thứ 14**.
  - Kiểm tra và từ chối tại **máy chủ** (không chỉ chặn trên màn hình) khi đặt ngày đã qua hoặc vượt quá 14 ngày.
  - Trả về và hiển thị lời báo lỗi ghi rõ **ngày xa nhất còn đặt được** khi vượt giới hạn.
- Không làm:
  - Không làm màn quản trị để cấu hình số ngày.

## Hành vi
- Khi người dùng đặt phòng với ngày từ **hôm nay (D)** đến hết **ngày thứ 14 (D + 14)** theo ngày dương lịch (`YYYY-MM-DD`) trên máy chủ, hệ thống cho phép tạo lịch như bình thường.
- Khi đặt phòng với ngày **vượt quá 14 ngày (từ D + 15 trở đi)** hoặc **ngày đã qua (trước D)**:
  - **Máy chủ bắt buộc từ chối** yêu cầu đặt phòng với mã HTTP `400` và nội dung `{error: "..."}`, không chỉ kiểm tra trên giao diện màn Đặt phòng.
  - Nếu ngày vượt quá 14 ngày: lời báo phải **ghi rõ ngày xa nhất còn đặt được** (ví dụ: *"Chỉ được đặt phòng xa nhất đến hết ngày YYYY-MM-DD."*).
  - Nếu ngày đã qua: lời báo ghi rõ không thể đặt phòng cho ngày đã qua và nêu khoảng ngày hợp lệ từ hôm nay đến ngày xa nhất còn đặt được (ví dụ: *"Không thể đặt phòng cho ngày đã qua. Chỉ đặt được từ YYYY-MM-DD đến hết YYYY-MM-DD."*).
- **Lịch đã đặt từ trước được giữ nguyên**, kể cả các lịch có ngày xa hơn 14 ngày kể từ hôm nay (không tự động hủy hay ẩn).

## Trường hợp biên
- **Ngày hôm nay (D)**: được phép đặt phòng bình thường.
- **Ngày cuối cùng của khoảng cho phép (D + 14)**: **tính cả** ngày thứ 14 (được phép đặt); từ **ngày thứ 15 (D + 15)** trở đi bị từ chối.
- **Mốc tính ngày**: so sánh theo ngày dương lịch (`YYYY-MM-DD`) theo múi giờ địa phương của máy chủ, không phụ thuộc giờ phút trong ngày.
- **Kiểm tra ở máy chủ và màn hình**: máy chủ luôn là nơi bắt buộc kiểm tra và từ chối yêu cầu đặt phòng không hợp lệ (kể cả khi gọi API trực tiếp không qua giao diện); màn Đặt phòng có thể hiển thị cảnh báo hoặc giới hạn chọn ngày để hỗ trợ người dùng, nhưng không được thay thế kiểm tra ở máy chủ.
- **Đổi giờ một lịch hiện có (ngày không đổi)**: lịch đã đặt từ trước có ngày từ hôm nay trở về sau (kể cả xa hơn 14 ngày) được phép đổi giờ mà không bị chặn bởi giới hạn 14 ngày; nếu lịch thuộc ngày đã qua thì máy chủ từ chối đổi giờ.

## Tiêu chí nghiệm thu
1. Đặt phòng cho **ngày hôm nay (D)** thành công.
2. Đặt phòng cho **đúng ngày thứ 14 (D + 14)** thành công.
3. Đặt phòng cho **ngày thứ 15 (D + 15)** trở đi bị máy chủ từ chối (HTTP `400`), và lời báo ghi rõ ngày xa nhất còn đặt được (`D + 14`).
4. Đặt phòng cho **ngày đã qua (trước D)** bị máy chủ từ chối (HTTP `400`) với lời báo nêu rõ không thể đặt ngày đã qua.
5. Gửi yêu cầu đặt phòng trực tiếp tới API máy chủ (bỏ qua màn Đặt phòng) với ngày đã qua hoặc từ `D + 15` trở đi vẫn bị máy chủ từ chối và không tạo bản ghi mới.
6. Các lịch đã đặt từ trước có ngày xa hơn 14 ngày vẫn được giữ nguyên trong danh sách và dữ liệu.
7. Hệ thống không có màn quản trị để thay đổi số ngày giới hạn.
8. Đổi giờ một lịch đã đặt từ trước (ngày không đổi, từ hôm nay trở về sau, kể cả xa hơn 14 ngày) thành công; đổi giờ một lịch có ngày đã qua bị máy chủ từ chối (HTTP `400`).
