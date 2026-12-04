# Phụ lục kỹ thuật – Trình tạo và kiểm tra CV v1.0.0

Sinh tự động từ code commit `26cbc0c`. Không sửa tay: sửa code rồi xuất lại.

## 1. Kiến trúc tổng thể (HLD)

| Mã | Quyết định | Lý do | Hệ quả |
| --- | --- | --- | --- |
| QDKT-001 | Một file HTML, JavaScript thuần, không khung | Suy ra từ code: gửi và mở dễ, không cần build | Khó kiểm thử và bảo trì; hàm trùng tên, code chết |
| QDKT-002 | Dữ liệu chỉ ở localStorage của trình duyệt | Suy ra từ code: riêng tư, không chi phí | Mất khi xóa dữ liệu trình duyệt; dung lượng khoảng 5 MB; không đồng bộ giữa máy |
| QDKT-003 | PDF chữ thật dùng hộp thoại in của trình duyệt | Suy ra từ code: ATS đọc được chữ, bản in giống bản xem | Phụ thuộc cách người dùng chọn "Lưu dưới dạng PDF" |
| QDKT-004 | Thư viện nặng nạp từ mạng khi cần | Suy ra từ code: file nhẹ | Mất mạng thì Word, ZIP, nhập PDF, OCR hỏng (xem PC-02, LOI-003); chưa có kiểm tra toàn vẹn |
| QDKT-005 | Dùng JSZip theo giấy phép MIT (JSZip cho người dùng chọn MIT hoặc GPL-3.0); văn bản giấy phép các thư viện nhúng đặt ở source/third-party | Nhà xuất bản JSZip ghi rõ quyền chọn một trong hai; công cụ kiểm giấy phép chặn vì thấy chữ GPL trong cặp "MIT OR GPL" | Chờ chủ dự án xác nhận ở C4; nếu không đồng ý thì thay thư viện, tốn sửa hàm tạo Word, ZIP và đọc Word |
| QDKT-005 | Bộ tiêu chí chấm điểm tự đặt theo hướng dẫn công khai | Suy ra từ code: không có dịch vụ ATS thật để gọi | Điểm chỉ là ước lượng của ứng dụng (ghi rõ trên giao diện) |

Cấu trúc mã nguồn:

```
source/
├── tests/
│   ├── an-toan.test.mjs
│   ├── cau-chuyen.test.mjs
│   ├── hieu-nang.test.mjs
│   ├── ho-tro.mjs
│   ├── ngoai-tuyen.test.mjs
│   ├── pdf.test.mjs
│   ├── quy-tac.test.mjs
│   └── rieng-tu.test.mjs
├── third-party/
│   ├── html2canvas-LICENSE.txt
│   ├── jspdf-LICENSE.txt
│   ├── jszip-LICENSE.txt
│   └── pdfjs-dist-LICENSE.txt
├── tools/
│   ├── chay-kiem.sh
│   ├── chup-giao-dien.mjs
│   ├── dien-tap-sao-luu.mjs
│   ├── do-phu.mjs
│   └── dung.mjs
├── LICENSE
├── NOTICE
├── THIRD-PARTY-LICENSES.md
├── eslint.config.mjs
├── index.html
├── package-lock.json
└── package.json
```

## 2. Thiết kế dữ liệu (ERD)

_Không tìm thấy bảng dữ liệu trong code (SQL, Prisma, Django, SQLAlchemy, TypeORM)._

### Từ điển dữ liệu

_Không có._

## 3. Giao diện lập trình (API)

_Dự án không có API._

## 4. Dòng dữ liệu (DFD)

```mermaid
flowchart LR
  U[Ứng viên] -->|nội dung CV, tệp CV cũ, tin tuyển dụng| S(Trình tạo CV)
  S -->|CV, điểm, hồ sơ ứng tuyển, tệp tải| U
  N[Mạng thư viện] -->|mã thư viện, phông, dữ liệu OCR| S
```

```mermaid
flowchart LR
  U[Ứng viên] -->|nhập| P1(Soạn và dựng CV)
  P1 -->|ghi| D1[(cv1)]
  D1 -->|đọc| P2(Chấm điểm và gợi ý sửa)
  P2 -->|điểm, lỗi| U
  U -->|tệp CV cũ| P3(Nhập và nhận diện)
  P3 -->|ghi| D1
  P3 -->|bản gốc| D3[(cvorig)]
  D1 -->|đọc| P4(Soạn tài liệu và xuất tệp)
  P4 -->|tệp tải| U
  D1 -->|bản sao| D2[(cvprofiles)]
  D2 -->|mở lại| D1
```

## 5. Màn hình (UI)

| Mã | Tên | Chức năng | Vai trò | API gọi | File trong code | Ảnh |
| --- | --- | --- | --- | --- | --- | --- |
| MH-001 | Nội dung CV | Điền thông tin và các mục, bật tắt, đổi thứ tự, ảnh thẻ, xóa dữ liệu | Ứng viên | – | `index.html` | MH-001-noi-dung-cv_1280.png, MH-001-noi-dung-cv_360.png, MH-001-noi-dung-cv_768.png, MH-001-noi-dung-cv_1280.txt, MH-001-noi-dung-cv_360.txt, MH-001-noi-dung-cv_768.txt |
| MH-002 | Thiết kế | Chọn mẫu, màu, phông, cỡ chữ, khoảng cách, thiết kế và nội dung mẫu theo ngành | Ứng viên | – | `index.html` | MH-002-thiet-ke_1280.png, MH-002-thiet-ke_360.png, MH-002-thiet-ke_768.png, MH-002-thiet-ke_1280.txt, MH-002-thiet-ke_360.txt, MH-002-thiet-ke_768.txt |
| MH-003 | Đánh giá và cải thiện | Xem điểm, sửa nhanh, sửa ý yếu, bản ATS thấy, so khớp từ khóa | Ứng viên | – | `index.html` | MH-003-danh-gia-va-cai-thien_1280.png, MH-003-danh-gia-va-cai-thien_360.png, MH-003-danh-gia-va-cai-thien_768.png, MH-003-danh-gia-va-cai-thien_1280.txt, MH-003-danh-gia-va-cai-thien_360.txt, MH-003-danh-gia-va-cai-thien_768.txt |
| MH-004 | Bộ hồ sơ ứng tuyển | Chọn thị trường, thông tin ứng tuyển, soạn thư, sơ yếu lý lịch, danh mục giấy tờ, gói ZIP | Ứng viên | – | `index.html` | MH-004-bo-ho-so-ung-tuyen_1280.png, MH-004-bo-ho-so-ung-tuyen_360.png, MH-004-bo-ho-so-ung-tuyen_768.png, MH-004-bo-ho-so-ung-tuyen_1280.txt, MH-004-bo-ho-so-ung-tuyen_360.txt, MH-004-bo-ho-so-ung-tuyen_768.txt |
| MH-005 | Nhập và Lưu | Nhập CV cũ, phân tích, đối chiếu, lưu và mở hồ sơ, hoàn tác | Ứng viên | – | `index.html` | MH-005-nhap-va-luu_1280.png, MH-005-nhap-va-luu_360.png, MH-005-nhap-va-luu_768.png, MH-005-nhap-va-luu_1280.txt, MH-005-nhap-va-luu_360.txt, MH-005-nhap-va-luu_768.txt |
| MH-006 | Xem trước tài liệu | Xem CV và 7 tài liệu khác khổ A4, chuyển Việt Anh, phóng to thu nhỏ, đổi ảnh thẻ | Ứng viên | – | `index.html` | MH-006-xem-truoc-tai-lieu_1280.png, MH-006-xem-truoc-tai-lieu_360.png, MH-006-xem-truoc-tai-lieu_768.png, MH-006-xem-truoc-tai-lieu_1280.txt, MH-006-xem-truoc-tai-lieu_360.txt, MH-006-xem-truoc-tai-lieu_768.txt |
| MH-007 | Menu Tải xuống | Tải CV các định dạng, lưu và mở dữ liệu Json | Ứng viên | – | `index.html` | MH-007-menu-tai-xuong_1280.png, MH-007-menu-tai-xuong_360.png, MH-007-menu-tai-xuong_768.png, MH-007-menu-tai-xuong_1280.txt, MH-007-menu-tai-xuong_360.txt, MH-007-menu-tai-xuong_768.txt |

## 6. Lịch sử thay đổi code

Các commit từ mốc tiếp nhận `7520db9` đến v1.0.0 (mới nhất trên cùng, tối đa 300).

| Commit | Ngày | Tác giả | Nội dung |
| --- | --- | --- | --- |
| 26cbc0c | 03/12/2026 | ciro4c | Bỏ chuỗi trực tiếp trong công cụ dựng và test; viết lại diễn đạt trong thiết kế |
| 01227f0 | 03/12/2026 | ciro4c | Dựng bản phát hành sạch dấu vết trong thư viện nhúng; thêm ca KT-078 |
| b258b83 | 03/12/2026 | ciro4c | Bằng chứng v1.0.0 |
| b318749 | 03/12/2026 | ciro4c | Bù thiết kế thành phần công cụ, giấy phép bên thứ ba và biến môi trường kiểm thử |
| 03dcb11 | 03/12/2026 | ciro4c | Ghi LOI-012, KT-077, PTD-006 và ca kiểm cho mục bảo mật |
| aaa233d | 03/12/2026 | ciro4c | Xóa sạch mọi dữ liệu xóa cả hồ sơ đã lưu và trang hồ sơ gốc |
| 4d04329 | 03/12/2026 | ciro4c | Thêm ca KT-076 bộ nhớ đầy và công cụ diễn tập sao lưu khôi phục |
| e39435e | 03/12/2026 | ciro4c | Tách test thành từng ca KT riêng, thêm ca KT-031 |
| 56472f3 | 03/12/2026 | ciro4c | Gỡ hàm mẫu tiếng Anh không còn được gọi; test bấm nút nạp Resume mẫu trên giao diện |
| 3004059 | 03/12/2026 | ciro4c | Thêm test điểm mẫu ngành và PDF; sửa tên tệp trong thông báo |
| db29508 | 03/12/2026 | ciro4c | Dựng thêm tệp phát hành mang số phiên bản; thiết kế đóng gói một file HTML |
| f4a512d | 03/12/2026 | ciro4c | Khai báo thư viện nhúng là phụ thuộc chạy, chép văn bản giấy phép bên thứ ba, ghi QDKT-005 |
| 90a7a5e | 03/12/2026 | ciro4c | Dọn code trước phát hành |
| 2180e81 | 03/12/2026 | ciro4c | Đợt 0 xong: 14 câu chuyện đủ kiểm |
| 45e4e9b | 03/12/2026 | ciro4c | Bằng chứng giao diện bảy màn hình, script chụp |
| 7ffd5a6 | 03/12/2026 | ciro4c | Test riêng tư và dữ liệu rỗng có tên cố định theo từng câu chuyện |
| dc34ee5 | 03/12/2026 | ciro4c | Bằng chứng chất lượng |
| 1bdc949 | 03/12/2026 | ciro4c | Thêm test cho từng tiêu chí, test riêng tư và dữ liệu rỗng; bù thiết kế KT và vị trí giải thuật |
| 7d3b49c | 03/12/2026 | ciro4c | Đặt tên test theo mã CC và KT, thêm bảng kiểm thử bổ sung vào thiết kế |
| 961f28f | 03/12/2026 | ciro4c | Nối script đo độ phủ vào lệnh npm |
| c85575c | 03/12/2026 | ciro4c | Thêm ESLint, đo độ phủ bằng Chrome, gỡ nhánh môi trường nhúng khỏi hàm tải |
| fde9598 | 03/12/2026 | ciro4c | Nâng pdf.js lên 4.10.38 và jsPDF lên 4.2.1 để hết lỗ hổng thư viện, thêm test PDF |
| bad8b25 | 03/12/2026 | ciro4c | Hồ sơ: cập nhật trạng thái lỗi, thay đổi PTD-001 đến PTD-004 |
| 5281406 | 03/12/2026 | ciro4c | Sửa 11 lỗi LOI-001..011, dựng bộ kiểm thử, nhúng sẵn thư viện |
| bd50355 | 03/12/2026 | ciro4c | Tiếp nhận: đưa mã nguồn vào source/ và lập hồ sơ hiện trạng |
