# Trình tạo CV chuyên nghiệp v1.0.0

**Giúp ứng viên ở Việt Nam soạn, chấm điểm, sửa và xuất CV cùng bộ hồ sơ ứng tuyển trong một file duy nhất, dữ liệu không rời khỏi máy của họ.**

| Mục | Nội dung |
| --- | --- |
| Phiên bản | v1.0.0, phát hành 03/12/2026 |
| Chủ bản quyền | THEVANCORP 1801808400 |
| Tác giả | ciro4c (ciro4c@gmail.com) |
| Giấy phép | Apache-2.0 |
| Cách dùng | Mở file CVB-v1.0.0.html bằng Chrome hoặc Edge, không cần cài đặt, không cần tài khoản |

## 1. Giải quyết vấn đề gì

Ứng viên thường dựng CV bằng Word, dễ vượt 2 trang, thành tích không có số liệu, dùng mẫu hai cột hoặc biểu tượng làm phần mềm lọc hồ sơ (ATS) đọc lẫn nội dung, và quên bộ giấy tờ đi kèm. Sửa một bản CV mất 1 đến 2 giờ và không có thước đo.

| Mục tiêu | Trước đây | Mục tiêu | Kết quả đo |
| --- | --- | --- | --- |
| Điểm CV mẫu theo ngành do chính phần mềm chấm | 87 đến 98 trên 7 mẫu | Từ 85 cho cả 7 mẫu | 89 đến 98 (thấp nhất: mẫu Thiết kế, 89) |
| Định dạng tải xuống chạy được ngoài môi trường nhúng | Word, Txt, Html, Json lỗi | 7 trên 7 | Cả 7 chạy, kể cả khi mất mạng (trừ nhận dạng chữ) |
| Ca kiểm thử tự động | 0 | Mọi quy tắc có ca kiểm, phủ từ 60% | 91 ca đạt, phủ 78,6% |

## 2. Ai dùng, để xong việc gì

| Vai trò | Khi | Sản phẩm giúp xong việc | Kết quả |
| --- | --- | --- | --- |
| Ứng viên | Vừa thấy tin tuyển dụng, tối nay phải nộp | Lập CV 1 đến 2 trang đúng chuẩn | CV hiện ngay khi gõ, có số trang A4 |
| Ứng viên | Trước khi bấm nộp | Biết CV đạt chuẩn ATS và nhà tuyển dụng chưa, sửa chỗ yếu | Điểm 0 đến 100 kèm sửa nhanh có điểm dự kiến |
| Ứng viên | Đã có CV cũ dạng Word, PDF, ảnh | Đưa CV cũ vào chỉnh tiếp | Nhận tên, liên hệ và các mục chính |
| Ứng viên | Nộp nhiều công ty | Có bộ thư, đơn, email điền sẵn | Một lần bấm ra gói ZIP cho nhiều công ty |
| Ứng viên | Ứng tuyển công ty nước ngoài | Có Resume tiếng Anh và bộ thư tiếng Anh | Chuyển Việt, Anh bằng một nút |
| Ứng viên | Làm nhiều bản CV | Lưu, mở lại, hoàn tác, xóa sạch | Tối đa 10 hồ sơ lưu trên trình duyệt |

## 3. Tính năng

| Nhóm | Tính năng | Ai dùng |
| --- | --- | --- |
| Soạn CV | Điền thông tin và 11 mục, bật tắt và đổi thứ tự mục, ảnh thẻ tự cắt 3x4 | Ứng viên |
| Xem trước | Xem đúng khổ A4, phân trang không cắt ngang mục, phóng to thu nhỏ | Ứng viên |
| Thiết kế | Mẫu, màu, phông, cỡ chữ, khoảng cách; mẫu và nội dung mẫu theo 7 ngành | Ứng viên |
| Chấm điểm | Điểm theo ATS, nhà tuyển dụng, trình bày; cảnh báo độ dài từng mục | Ứng viên |
| Sửa nhanh | Chọn các sửa có điểm dự kiến, áp dụng và hoàn tác | Ứng viên |
| So khớp tin tuyển dụng | Dán tin, xem từ khóa còn thiếu trong CV | Ứng viên |
| Tiếng Anh | Tạo bản Anh, chuyển qua lại, nạp Resume mẫu theo ngành | Ứng viên |
| Nhập CV cũ | Từ Word, PDF, ảnh hoặc dán chữ; đối chiếu với bản gốc | Ứng viên |
| Bộ hồ sơ | Thư xin việc, đơn, sơ yếu lý lịch, người tham chiếu, email, danh mục giấy tờ theo thị trường | Ứng viên |
| Gói ZIP | Nhiều công ty, mỗi công ty một thư mục | Ứng viên |
| Tải xuống | PDF chữ thật, Word, PDF ảnh màu, PDF ảnh quét, Html, Txt, Json | Ứng viên |
| Dữ liệu | Lưu nhiều hồ sơ, quay lại bản trước, xóa dữ liệu | Ứng viên |

**Chưa có ở phiên bản này:** không có tính năng mới nào so với bản tiếp nhận; phiên bản này chỉ sửa lỗi, kiểm thử và đóng gói.

## 4. Quy tắc chính

- **Điểm CV:** gồm ba nhóm với trọng số ATS 35%, nhà tuyển dụng 40%, trình bày 25%. Còn ô giữ chỗ "[ ... ]" thì điểm tối đa 60. Ví dụ: CV mẫu Marketing sạch được 98 điểm; thêm "[điền thêm]" vào Tóm tắt còn 60.
- **Độ dài chuẩn:** Tóm tắt 150 đến 500 ký tự, Kỹ năng không quá 15 mục, mỗi vị trí không quá 6 ý, CV tối đa 2 trang.
- **Cỡ chữ chuẩn** 12 đến 14 px, khoảng cách mục 12 đến 20 px; ngoài khoảng này có cảnh báo.
- **Xóa dữ liệu** phải bấm hai lần trong 5 giây vì không hoàn tác được.
- **Thị trường:** Việt Nam 8 tài liệu có ảnh; Mỹ, Canada, Anh, Úc 6 tài liệu không ảnh; Đức, Pháp, EU 6 tài liệu có ảnh.

## 5. Thông số kỹ thuật

| Mục | Nội dung |
| --- | --- |
| Kiến trúc | Một file HTML, JavaScript thuần; thư viện nhúng sẵn: JSZip, pdf.js, html2canvas, jsPDF |
| Thiết bị dùng | Máy tính và điện thoại, đã chụp ở 360, 768, 1280 px |
| Trình duyệt | Chrome đã kiểm (360, 768, 1280 px, 0 lỗi); Edge dùng cùng nhân Chromium, chưa thử riêng; Firefox, Safari chưa thử |
| Hiệu năng | Gõ vào CV 2 trang: 95% lần vẽ lại dưới 300 ms, đo được 16 ms |
| Bảo mật | Không có tài khoản, không có máy chủ, không gửi dữ liệu đi (kiểm bằng ca kiểm trên mọi câu chuyện); chống chèn mã qua mọi ô nhập; 0 lỗ hổng thư viện mức cao |
| Lưu trữ | localStorage của trình duyệt, khoảng 5 MB, không mã hóa |
| Dung lượng file | Khoảng 2,5 MB |

## 6. Giới hạn đã biết

- Nhận dạng chữ (OCR) cho PDF quét và ảnh cần mạng để tải bộ nhận dạng; mất mạng thì chức năng này báo lỗi, các chức năng khác vẫn chạy.
- Phông chữ trang (Be Vietnam Pro, Lora, Inter) tải từ mạng; mất mạng thì dùng phông hệ thống.
- Dữ liệu chỉ nằm trong trình duyệt đang dùng: xóa dữ liệu trình duyệt là mất; hãy dùng "Lưu dữ liệu ra file (.json)" để sao lưu.
- Chỉ lưu tối đa 10 hồ sơ; hồ sơ thứ 11 đẩy hồ sơ cũ nhất ra.
- Giấy phép thư viện JSZip (MIT hoặc GPL-3.0, người dùng chọn) đang chờ chủ dự án xác nhận chọn MIT.

## 7. Hỗ trợ

ciro4c, ciro4c@gmail.com. Khi báo lỗi, gửi kèm ảnh chụp màn hình và tên trình duyệt.
