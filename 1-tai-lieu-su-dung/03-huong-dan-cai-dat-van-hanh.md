# Hướng dẫn cài đặt và vận hành Trình tạo CV chuyên nghiệp 1.0.0

## 1. Tổng quan hệ thống

Sản phẩm là một tệp HTML duy nhất, chạy hoàn toàn trong trình duyệt của người dùng. Không có máy chủ, không có cơ sở dữ liệu, không có tài khoản. Dữ liệu CV lưu trong bộ nhớ cục bộ của trình duyệt (localStorage) trên máy đang dùng.

| Thành phần | Chạy ở | Cổng / địa chỉ |
| --- | --- | --- |
| Ứng dụng CVB-v1.0.0.html (kèm JSZip, pdf.js, html2canvas, jsPDF) | Trình duyệt của người dùng | Không có (mở tệp trực tiếp) |
| Nhận dạng chữ trong ảnh (Tesseract OCR) | Tải từ mạng khi dùng đến | Cần Internet |
| Phông chữ | Tải từ mạng khi dùng đến | Cần Internet |

## 2. Yêu cầu hệ thống

| Mục | Tối thiểu |
| --- | --- |
| Máy | Máy tính cá nhân, hệ điều hành bất kỳ có trình duyệt hiện đại |
| Phần mềm | Chrome hoặc Edge bản mới. Firefox và Safari chưa được kiểm thử |
| Mạng | Không cần để tạo, sửa, đọc PDF, tải PDF và Word. Cần để dùng nhận dạng chữ trong ảnh và tải phông chữ |

## 3. Cài đặt mới

Không có trình cài đặt. Cài đặt là chép một tệp.

1. Chép `CVB-v1.0.0.html` vào một thư mục trên máy, hoặc lên chỗ lưu chung của nhóm.
2. Kiểm tệp nguyên vẹn: so mã SHA-256 của tệp với mã trong `CVB-v1.0.0.html.sha256` đi kèm gói.
   - Linux, macOS: `sha256sum CVB-v1.0.0.html`
   - Windows: `certutil -hashfile CVB-v1.0.0.html SHA256`
3. Mở tệp bằng Chrome hoặc Edge (nhấp đúp, hoặc kéo vào cửa sổ trình duyệt). Ứng dụng mở lên là một CV trống.

## 4. Cấu hình

Không có biến môi trường, không có tệp cấu hình. Mọi thiết lập (mẫu, màu, cỡ chữ) nằm trong ứng dụng và được lưu cùng dữ liệu CV.

## 5. Vận hành hằng ngày

- **Khởi động, dừng:** mở hoặc đóng thẻ trình duyệt. Dữ liệu tự lưu mỗi khi sửa.
- **Nhật ký:** không có. Khi cần tìm lỗi, mở công cụ nhà phát triển của trình duyệt (F12), thẻ Console.
- **Giám sát:** không cần.
- **Dữ liệu:** nằm trong localStorage của trình duyệt, theo từng trình duyệt và từng địa chỉ mở tệp. Mở cùng tệp từ thư mục khác, hoặc dùng trình duyệt khác, sẽ thấy dữ liệu khác.

## 6. Sao lưu và khôi phục

- **Sao lưu:** trong ứng dụng, thẻ **Nhập và Lưu**, bấm tải bản **.json**. Cất tệp này cẩn thận, trong đó có thông tin cá nhân của người có CV.
- **Khôi phục:** cũng ở thẻ **Nhập và Lưu**, chọn tệp .json đã lưu. Tệp sai định dạng sẽ bị từ chối và dữ liệu hiện tại được giữ nguyên.
- **Lưu ý:** xóa dữ liệu duyệt web hoặc dùng cửa sổ ẩn danh sẽ làm mất dữ liệu chưa sao lưu.

## 7. Nâng cấp và lùi bản

1. Sao lưu .json như mục 6.
2. **Cập nhật:** chép tệp phiên bản mới (ví dụ `CVB-v1.1.0.html`) cạnh tệp cũ và mở tệp mới. Dữ liệu cũ chỉ hiện ra nếu tệp mới mở từ cùng thư mục và cùng trình duyệt; nếu không thấy, nhập lại từ tệp .json.
3. **Quay lại bản trước:** giữ lại tệp phiên bản cũ, mở lại tệp đó. Nhập lại .json nếu cần.
4. **Gỡ cài đặt:** xóa tệp HTML. Muốn xóa cả dữ liệu, xóa dữ liệu trang trong cài đặt trình duyệt.

## 8. Dựng lại và kiểm thử từ mã nguồn

Dành cho người bảo trì, cần Node.js và Google Chrome. Chạy trong thư mục `source`.

| Việc | Lệnh |
| --- | --- |
| Cài công cụ (khóa đúng phiên bản) | `npm ci` |
| Dựng tệp phát hành vào `dist/` | `npm run build` |
| Chạy toàn bộ kiểm thử | `npm test` |
| Kiểm thử kèm độ phủ, kiểm code, hiệu năng, điểm mẫu | `npm run kiem` |
| Kiểm tra mã nguồn | `npm run lint` |

Kết quả dựng: `dist/CVB-v1.0.0.html (số phiên bản lấy từ package.json)` và `dist/thu-vien.sha256` (mã SHA-256 của từng thư viện đã nhúng, dùng để so khi nâng cấp thư viện). Giấy phép các thư viện bên thứ ba nằm trong `THIRD-PARTY-LICENSES.md` và thư mục `third-party/`.

## 9. Sự cố thường gặp

| Hiện tượng | Nguyên nhân | Xử lý |
| --- | --- | --- |
| Mở tệp lên mất dữ liệu cũ | Mở từ thư mục khác, trình duyệt khác, hoặc đã xóa dữ liệu duyệt web | Nhập lại từ tệp .json |
| Không đọc được tệp PDF | PDF là ảnh quét, hoặc bị khóa mật khẩu | Dùng nhận dạng chữ trong ảnh (cần Internet) hoặc gỡ khóa rồi nhập lại |
| Nhận dạng chữ trong ảnh không chạy | Không có mạng | Kết nối Internet rồi thử lại |
| Chữ hiển thị khác phông mong muốn | Không có mạng nên phông không tải được | Kết nối Internet, tải lại trang |
| Nhập tệp .json báo lỗi | Tệp không phải bản sao lưu của ứng dụng | Dùng đúng tệp .json đã tải từ thẻ Nhập và Lưu |
| Tải Word hoặc PDF không ra tệp | Trình duyệt chặn tải xuống | Cho phép tải xuống cho trang, thử lại |

## 10. Liên hệ kỹ thuật

ciro4c, ciro4c@gmail.com. Khi báo lỗi, gửi kèm ảnh chụp màn hình, tên và phiên bản trình duyệt.
