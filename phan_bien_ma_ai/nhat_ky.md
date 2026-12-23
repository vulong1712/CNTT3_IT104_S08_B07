# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Nguyễn Vũ  Long
Lớp: CNTT3

Đã đối chiếu mã với `yeu_cau_gui_ai.md`, chạy `python kiem_tra.py` và kiểm tra trang ở viewport 390 px, 1280 px, có cuộn trang. Các dòng ghi “trước sửa” mô tả lỗi ban đầu; CSS hiện tại đã được chỉnh cho hai lỗi đó.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Quy tắc `*` (`css/style.css`, dòng 2–6) | Giữ | Reset đúng yêu cầu; `border-box` tính đệm và viền trong kích thước thẻ. | Script báo mục `CSS reset` đạt. Computed của thẻ: `box-sizing: border-box`; hộp thẻ rộng 320 px. |
| `body` (`css/style.css`, dòng 8–14) | Giữ | Cỡ chữ, dòng cao, màu chữ và nền đúng bảng thiết kế. | Script báo cỡ chữ `rem`, màu HEX và phông dự phòng đạt. Computed: `font-size: 16px`, `line-height: 25.6px`, chữ `rgb(31, 42, 48)`, nền `rgb(244, 248, 249)`. |
| `.site-header` (`css/style.css`, dòng 17–24) | Giữ | Đầu trang luôn ở mép trên, có nền trắng và nằm trên các thẻ khi cuộn. | Computed: `position: sticky`, `top: 0px`, `z-index: 10`. Ở viewport 390 px, cuộn tới cuối trang thì đầu trang vẫn ở `y=0`, cao khoảng 87 px. |
| `main` và `.product-card` (`css/style.css`, dòng 39–42, 70–78) | Giữ | Nội dung chính rộng 90%; thẻ rộng 20rem, nằm giữa và có đệm/viền đúng yêu cầu. | Ở 390 px, thẻ rộng 320 px và nằm trong vùng nội dung; ở 1280 px, thẻ nằm giữa. `scrollWidth` bằng `clientWidth` ở cả hai viewport, không có cuộn ngang. |
| `.product-list` và `.badge` (trước sửa: `css/style.css`, dòng 71–73 và 111–122) | Sửa | Trước sửa, hai nhãn SALE cùng neo vào danh sách sản phẩm nên chồng lên nhau và không nằm trên từng thẻ. Đã bỏ điểm tựa ở danh sách, chuyển `position: relative` vào `.product-card` (hiện dòng 70–72). | Trước sửa, hai nhãn trùng tọa độ: khoảng `(262, -687)` ở viewport 390 px và `(1107, -557)` ở 1280 px. Sau sửa, tại 390 px mỗi nhãn nằm trong góc thẻ tương ứng; ví dụ nhãn đầu kết thúc ở `x=335`, thẻ kết thúc ở `x=347`. |
| `.product-card` (trước sửa: `css/style.css`, dòng 76–85; `height: 22rem` ở dòng 78) | Sửa | Chiều cao cố định 352 px không đủ cho mô tả dài và giá của cốc. Đã bỏ `height` cố định để thẻ tự cao theo nội dung. | Sau sửa, ở 390 px thẻ cốc cao khoảng 394 px; giá kết thúc tại `y=1492`, bên trong viền dưới thẻ ở `y=1508`. |
| Mô tả và giá cốc (`index.html`, dòng 44–48) | Giữ | Không xóa câu nào trong nội dung; xử lý phần tràn bằng cách để thẻ tự giãn. | Snapshot sau sửa vẫn có nguyên mô tả cốc và giá 240.000 đồng; giá nằm trong thẻ. |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| Hai nhãn SALE cùng neo vào `.product-list` thay vì từng thẻ (trước sửa `css/style.css`, dòng 71–73, 111–122) | Không: script đạt 37/37; xác nhận định vị hợp lệ nhưng không phát hiện vị trí trực quan sai. | Chưa chạy; chưa có kết quả. | Computed/hình hộp trước sửa cho thấy hai nhãn trùng tọa độ; sau sửa, mỗi nhãn nằm ở góc thẻ riêng. | Có: trước sửa nhãn chồng nhau/ở xa thẻ; sau sửa đã kiểm tra khi cuộn ở cả hai viewport. |
| `height: 22rem` làm thẻ cốc thiếu chỗ (trước sửa `css/style.css`, dòng 78) | Không: script đạt 37/37, không so nội dung với chiều cao thực tế cần dùng. | Chưa chạy; chưa có kết quả. | Chiều cao cũ là 352 px; sau bỏ giới hạn, thẻ cốc cao khoảng 394 px và chứa được giá. | Có: thẻ cốc có mô tả dài nhất; sau sửa nội dung và giá nằm gọn trong thẻ ở cả hai kích thước. |
| Nguy cơ cuộn ngang ở 390 px và 1280 px | Không: script không dựng trang để đo. | Chưa chạy; chưa có kết quả. | Hộp thẻ rộng 320 px, không vượt vùng chứa. | Đã đo: ở viewport 390 px `clientWidth = scrollWidth = 375`; ở 1280 px cả hai bằng 1265. Chênh lệch là thanh cuộn dọc, không phải cuộn ngang. |

## Việc dùng AI

- Tôi đã hỏi AI: đối chiếu đề bài, bản yêu cầu gửi AI và mã nguồn để điền lại nhật ký với các dòng mã và bằng chứng cụ thể.
- Đề xuất tôi giữ: đặt điểm tựa định vị trên từng `.product-card` và bỏ chiều cao cố định `22rem`; đối chiếu tọa độ nhãn và kích thước hộp sau sửa.
- Đề xuất tôi loại: không ghi rằng W3C đã báo 0 lỗi/cảnh báo khi chưa chạy trình kiểm. Script đạt 37/37 không thay thế kết quả W3C; cần chạy hai trình kiểm W3C và bổ sung kết quả trước khi nộp.
