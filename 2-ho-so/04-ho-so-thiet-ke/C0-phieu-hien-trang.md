# C0 · Phiếu hiện trạng · Trình tạo và kiểm tra CV (CVB)

Ngày 03/12/2026 · Cỡ: Vừa · Nguồn: đọc toàn bộ index.html (748 dòng, 211 KB) và chạy thử trên Chrome.

## 1. Phần mềm làm gì

Trang web một file, chạy hoàn toàn trong trình duyệt, không máy chủ. Ứng viên soạn CV, xem trước khổ A4, được chấm điểm theo chuẩn ATS và nhà tuyển dụng, sửa nhanh chỗ yếu, nhập CV cũ (Word, PDF, ảnh), lưu tối đa 10 hồ sơ, xuất 7 định dạng, và lập bộ hồ sơ ứng tuyển (thư, đơn, sơ yếu lý lịch, tham chiếu, email, danh mục giấy tờ) cho từng công ty, kèm gói ZIP. Có bản tiếng Anh và ba thị trường (Việt Nam, Mỹ Canada Anh Úc, EU).

Quy mô dựng lại: 14 câu chuyện (CC), 7 màn hình (MH), 7 giải thuật (GT), 14 quy tắc (QT), 3 khóa dữ liệu trong trình duyệt, 0 API.

## 2. Thành phần dựng lại từ code

| Mã | Lớp | Tên | Công nghệ | Thư mục |
| --- | --- | --- | --- | --- |
| TP-01 | Front-end | Trang ứng dụng | HTML, CSS, JavaScript thuần | index.html |
| TP-02 | CSDL | Bộ nhớ trình duyệt | localStorage: cv1, cvprofiles, cvorig | index.html |
| TP-03 | Tích hợp | Thư viện nạp từ mạng | JSZip, pdf.js, Tesseract.js, html2canvas, jsPDF, Google Fonts | index.html |

```mermaid
flowchart LR
  ND[Ứng viên] --> FE[index.html]
  FE --> LS[(localStorage)]
  FE -->|tải khi cần| CDN[Thư viện và phông]
```

## 3. Tính năng đã có (14 CC, tất cả "Đã có")

| Mã | Tính năng | Ưu tiên | MH |
| --- | --- | --- | --- |
| CC-001 | Soạn nội dung CV | Must | MH-001 |
| CC-002 | Xem trước A4, phân trang | Must | MH-006 |
| CC-003 | Mẫu, màu, phông, thiết kế theo ngành | Should | MH-002 |
| CC-004 | Chấm điểm CV | Must | MH-003 |
| CC-005 | Sửa nhanh để tăng điểm | Should | MH-003 |
| CC-006 | Bản tiếng Anh | Should | MH-001, 002, 006 |
| CC-007 | Nhập CV cũ, đối chiếu | Should | MH-005 |
| CC-008 | Lưu nhiều hồ sơ, hoàn tác | Must | MH-005 |
| CC-009 | Xuất CV nhiều định dạng | Must | MH-007 |
| CC-010 | Bộ hồ sơ ứng tuyển | Should | MH-004, 006 |
| CC-011 | Gói ZIP nhiều công ty | Could | MH-004 |
| CC-012 | So khớp từ khóa tin tuyển dụng | Could | MH-003 |
| CC-013 | Ảnh thẻ | Could | MH-001, 005, 006 |
| CC-014 | Dọn dữ liệu | Must | MH-001 |

## 4. Chất lượng mốc ban đầu (commit 7520db9)

| Chỉ tiêu | Kết quả |
| --- | --- |
| Test tự động | 0 (chưa có), độ phủ chưa đo |
| Lỗi tải trang | Không có lỗi JavaScript khi mở; chỉ lỗi tải phông khi không có mạng |
| Duyệt qua mọi tab và tài liệu (5 tab, 10 chế độ xem, bản Việt, Anh, CV trống và đầy) | Không ném lỗi |
| Điểm 7 mẫu theo ngành (chính phần mềm chấm) | 87 đến 98 |
| Lỗ hổng thư viện | Không có thư viện cài; 5 thư viện nạp từ mạng, không kiểm toàn vẹn |
| Dọn code | Chưa quét được tệp HTML; có 4 hàm chết hoặc khai báo trùng (xem dưới) |

## 5. Quy tắc và giải thuật suy ra từ code

Chi tiết và ví dụ số theo kết quả code đang trả ở các mục Quy tắc nghiệp vụ (QT-001 đến QT-014) và Giải thuật (GT-001 đến GT-007) của hồ sơ thiết kế.

## 6. Vấn đề theo mức

| Mã | Mức | Vấn đề | Bằng chứng |
| --- | --- | --- | --- |
| LOI-001 | S2 | Tải Txt, Html, Json, Word chỉ chạy trong môi trường nhúng; ngoài đó báo "chưa hỗ trợ tải tệp" | Tái hiện trên Chrome |
| LOI-002 | S2 | Chèn mã (XSS) qua dấu nháy đơn trong thuộc tính và qua ảnh; mở tệp Json hoặc nhập CV độc hại chạy mã | Tái hiện cả hai chỗ |
| LOI-009 | S2 | Không có test tự động | Mốc đo |
| LOI-003 | S3 | Thư viện nạp từ mạng không có kiểm toàn vẹn; mất mạng thì Word, ZIP, PDF, OCR hỏng | Tái hiện: không có JSZip thì xuất Word lỗi |
| LOI-004 | S3 | Mở Json thiếu phần thiết kế làm hỏng trạng thái, báo lỗi sai | Tái hiện |
| LOI-005 | S3 | So khớp từ khóa báo thiếu nhầm ("docker." với dấu chấm), lấy mảnh "kinh" làm từ khóa | Tái hiện |
| LOI-006 | S4 | expYears khai báo hai lần, bản sau ghi đè | Xác nhận |
| LOI-007 | S4 | Code chết: fromInd bản đầu, expYears bản đầu, paneA, paneD2, paneE2 | Quét |
| LOI-008 | S4 | Chuẩn cỡ chữ và khoảng cách không thống nhất giữa các chỗ | Đọc code |
| LOI-010 | S4 | Ảnh thẻ trong CV dính kiểu của tiêu đề khung (lề thừa) | Xác nhận |
| LOI-011 | S4 | Tên tệp: "Đỗ Đình Thi" thành "do_dinh_Thi" | Tái hiện |

Không có bí mật lộ trong code; không có S1.

## 7. Thứ tự xử lý đề xuất

1. S2: LOI-001, LOI-002, rồi dựng bộ kiểm thử (LOI-009) làm lưới an toàn trước khi sửa tiếp.
2. S3: LOI-004, LOI-005, LOI-003 (nhúng sẵn thư viện vào file, giữ một file duy nhất).
3. S4: LOI-006 đến LOI-011, dọn code chết.
4. Phần mới (nếu anh/chị muốn) đi qua C2 và C3 riêng.

## 8. Câu hỏi cần quyết

| Mã câu | Câu hỏi | Đề xuất | Chủ dự án chọn | Ngày |
| --- | --- | --- | --- | --- |
| C0-01 | "Hoàn thiện" gồm những gì (CH-02)? | Sửa hết lỗi S2 đến S4, thêm bộ kiểm thử, nhúng sẵn thư viện, bàn giao đầy đủ; chưa thêm tính năng mới | Sửa lỗi, kiểm thử, bàn giao; không có tính năng mới | 03/12/2026 |
| C0-02 | QT-001 đến QT-014 suy ra từ code có đúng ý chưa? Nhất là QT-001 (trọng số 35, 40, 25 và các mức trần 60, 64, 84) và QT-003 (giới hạn từng mục) | Giữ nguyên như code | Không nêu sửa, giữ như code | 03/12/2026 |
| C0-03 | Thư xin việc, đơn xin việc, sơ yếu lý lịch hiện soạn sẵn nội dung mẫu; có giữ nguyên không | Giữ nguyên | | |
| C0-04 | Mở trang lần đầu đang nạp CV mẫu "Nguyễn Văn An" (CH-06); đổi thành CV trống? | Giữ mẫu nhưng đánh dấu rõ đây là dữ liệu mẫu và trừ điểm nếu nộp nguyên (đã trừ riêng ảnh mẫu) | Mở lên là CV trống | 03/12/2026 |
| C0-05 | Phần nào được sửa sâu, phần nào giữ nguyên? | Sửa sâu: xuất tệp, nhập Json, hàm thoát ký tự; giữ nguyên: bộ tiêu chí điểm, bố cục mẫu | | |
| C0-06 | Đóng gói (CH-04): giữ một file duy nhất nhúng sẵn thư viện, hay tách nhiều file? | Một file duy nhất, thêm thư mục kiểm thử riêng ngoài sản phẩm giao | Một file HTML duy nhất | 03/12/2026 |
| C0-07 | Tác giả, email commit, chủ bản quyền, giấy phép (CH-01) | Không có đề xuất, cần anh/chị khai | ciro4c · ciro4c@gmail.com · THEVANCORP 1801808400 · Apache-2.0 | 03/12/2026 |
| C0-08 | Hạn chót, ngân sách, nơi phát hành (CH-03, CH-05) | Chưa ấn định | | |
