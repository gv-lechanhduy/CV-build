# Hồ sơ sản xuất – Trình tạo và kiểm tra CV v1.0.0

**CVB v1.0.0 · commit `26cbc0c` · 03/12/2026 — KHÔNG ĐẠT.** 14/14 câu chuyện đạt (0 tiếp nhận), 106/106 ca kiểm thử đạt, 0 lỗi S1/S2 còn mở.

Tác giả: © 2026 ciro4c · Giấy phép: Apache-2.0, chủ bản quyền THEVANCORP 1801808400

Gói bằng chứng: `bang-chung-v1.0.0.zip` · mã băm SHA-256 `0241316e4e398cbbf9a781af2e9847dba34562802f837b5b105ae70fa7f97ce2` (dấu vân tay của gói: tính lại bằng `sha256sum` hoặc `certutil -hashfile <file> SHA256`; khác một ký tự là gói đã bị sửa sau khi ký)

Xác nhận trong quá trình: C0 03/12/2026 · C2 chưa có · C4 03/12/2026

**Thiết kế lệch với code:**

- Bảng cv1 có trong thiết kế nhưng chưa có trong code: tạo migration hoặc model; nếu không lưu trong CSDL thì ghi cột 'Lưu ở' và 'Vị trí code' (file:hàm) trong mục Dữ liệu
- Bảng cvprofiles có trong thiết kế nhưng chưa có trong code: tạo migration hoặc model; nếu không lưu trong CSDL thì ghi cột 'Lưu ở' và 'Vị trí code' (file:hàm) trong mục Dữ liệu
- Bảng cvorig có trong thiết kế nhưng chưa có trong code: tạo migration hoặc model; nếu không lưu trong CSDL thì ghi cột 'Lưu ở' và 'Vị trí code' (file:hàm) trong mục Dữ liệu

## Bộ tài liệu

Mỗi tài liệu dưới đây lấy từ hồ sơ thiết kế và được đối chiếu với code thật của commit trên. Cột Thiết kế cho biết tài liệu đã đủ và khớp code chưa; kết quả đo (test, hiệu năng, bảo mật, UAT) nằm ở mục 13 và 15.

| Tài liệu | Trong hồ sơ | Thiết kế |
| --- | --- | --- |
| BRD – Yêu cầu kinh doanh | Mục 1 | Đủ, khớp code |
| SRS – Đặc tả yêu cầu, gồm JTBD | Mục 2 | Đủ, khớp code |
| UX – Trải nghiệm | Mục 3 | Đủ, khớp code |
| UI – Giao diện | Mục 4 | Đủ, khớp code |
| HLD – Kiến trúc tổng thể | Mục 5 | Đủ, khớp code |
| Auth – Xác thực và phân quyền | Mục 6 | Đủ, khớp code |
| ERD – Dữ liệu | Mục 7 | lệch code 3 chỗ |
| API spec | Mục 8 | Đủ, khớp code |
| DFD – Luồng dữ liệu | Mục 9 | Đủ, khớp code |
| LLD – Thiết kế chi tiết | Mục 10 | Đủ, khớp code |
| Logic nghiệp vụ | Mục 11 | Đủ, khớp code |
| Giải thuật | Mục 12 | Đủ, khớp code |
| Kiểm thử | Mục 13 | Đủ, khớp code |
| Bảo mật, vận hành, cấu hình | Mục 14 | Đủ, khớp code |

## 1. BRD – Yêu cầu kinh doanh

### 1.1 Bối cảnh

Ứng viên Việt Nam thường nộp CV dựng tay bằng Word, dễ sai chuẩn: quá 2 trang, thành tích không có số liệu, dùng mẫu hai cột hoặc biểu tượng làm phần mềm lọc hồ sơ (ATS) đọc lẫn nội dung, thiếu bộ giấy tờ đi kèm (thư xin việc, đơn xin việc, sơ yếu lý lịch). Phần mềm hiện có là một trang web chạy hoàn toàn trong trình duyệt: ứng viên soạn CV, xem trước khổ A4, được chấm điểm theo bộ tiêu chí ATS và nhà tuyển dụng (35% máy đọc, 40% nội dung, 25% trình bày), sửa nhanh chỗ yếu, nhập lại CV cũ, rồi xuất nhiều định dạng và lập cả bộ hồ sơ ứng tuyển theo từng công ty. Chưa có số liệu người dùng thật, chưa có test tự động nào.

| Canvas | Nội dung |
| --- | --- |
| Vấn đề | CV tự làm không đạt chuẩn ATS và nhà tuyển dụng, ứng viên không biết sai ở đâu |
| Khách hàng | Ứng viên đi làm và sinh viên mới ra trường ở Việt Nam, một phần nộp công ty nước ngoài |
| Giá trị | Soạn, chấm điểm, sửa và xuất bộ hồ sơ trong một nơi, dữ liệu không rời máy người dùng |
| Kênh | Chưa xác định (hỏi ở C0) |
| Thu | Chưa xác định (hỏi ở C0) |
| Chi | Gần như bằng không: trang tĩnh, không máy chủ |

### 1.2 Mục tiêu và ngưỡng dừng

| Mã | Chỉ số | Hiện tại | Cần đạt | Thời hạn | Ngưỡng dừng |
| --- | --- | --- | --- | --- | --- |
| MT-01 | Điểm CV mẫu theo ngành chấm bởi chính phần mềm | 87 đến 98 trên 7 mẫu (đo 03/12/2026) | Từ 85 cho cả 7 mẫu sau khi sửa lỗi | Chưa ấn định | Dưới 70 ở bất kỳ mẫu nào thì xem lại bộ tiêu chí |
| MT-02 | Tính năng xuất tệp chạy được ngoài môi trường nhúng | Txt, Html, Json, Word lỗi (LOI-001) | 7 trên 7 định dạng xuất được trên Chrome và Edge | Chưa ấn định | Dưới 5 trên 7 thì không phát hành |
| MT-03 | Số ca kiểm thử tự động đạt | 0 | Mọi quy tắc QT có ca kiểm, phủ hàm xử lý từ 80% | Chưa ấn định | Còn ca lỗi S1, S2 thì không phát hành |

### 1.3 Phạm vi

| Mã | Hạng mục | Bản đầu |
| --- | --- | --- |
| HM-01 | Soạn nội dung, thiết kế và xem trước CV | Trong |
| HM-02 | Chấm điểm, gợi ý sửa, so khớp tin tuyển dụng | Trong |
| HM-03 | Nhập CV cũ, lưu nhiều hồ sơ, hoàn tác | Trong |
| HM-04 | Xuất CV (PDF, Word, ảnh, Html, Txt, Json) | Trong |
| HM-05 | Bộ hồ sơ ứng tuyển (thư, đơn, sơ yếu lý lịch, tham chiếu, email, danh mục giấy tờ, gói ZIP) | Trong |
| HM-06 | Sửa lỗi, kiểm thử, đóng gói, tài liệu (hoàn thiện sản phẩm) | Trong |
| HM-07 | Tài khoản, đồng bộ đám mây, máy chủ | Ngoài (đợt sau) |

### 1.4 Ràng buộc

- Dữ liệu CV là dữ liệu cá nhân (họ tên, điện thoại, email, ảnh, số căn cước trong sơ yếu lý lịch): hiện chỉ nằm trong trình duyệt của người dùng, không gửi đi đâu.
- Công nghệ hiện có: một file HTML, JavaScript thuần, không bước build, không khung giao diện.
- Giữ dạng trang tĩnh chạy bằng cách mở file (theo hiện trạng), chờ chủ dự án xác nhận ở CH-04.

## 2. SRS – Đặc tả yêu cầu

### 2.1 Việc người dùng cần làm (JTBD)

Mỗi việc là lý do người dùng cần phần mềm: khi nào, muốn xong việc gì, để được gì, đo bằng chỉ số nào. Mọi yêu cầu bên dưới phục vụ ít nhất một việc ở đây.

| Mã | Ai | Khi (tình huống) | Tôi muốn (việc cần xong) | Để (kết quả mong muốn) | Hiện làm thế nào, vướng gì | Đo thành công |
| --- | --- | --- | --- | --- | --- | --- |
| JB-001 | Ứng viên | Vừa thấy tin tuyển dụng hấp dẫn, tối nay phải nộp | Lập một CV 1 đến 2 trang gọn, đúng chuẩn | Được gọi phỏng vấn thay vì bị loại ở vòng lọc hồ sơ | Sửa Word mất 1 đến 2 giờ, hay vỡ bố cục, không biết chuẩn | Từ lúc mở đến lúc có CV đủ điểm: dưới 30 phút |
| JB-002 | Ứng viên | Trước khi bấm nộp | Biết CV có đạt chuẩn ATS và nhà tuyển dụng không, và sửa ngay chỗ yếu | Tránh bị loại vì lỗi tránh được | Tự đọc lại, không có thước đo | Điểm CV từ 85 trở lên trước khi nộp |
| JB-003 | Ứng viên | Đã có CV cũ dạng Word, PDF hoặc ảnh chụp | Đưa CV cũ vào để chỉnh thay vì gõ lại từ đầu | Tiết kiệm thời gian, không sót nội dung | Gõ lại hoặc sao chép từng đoạn | Nhập đúng tên, liên hệ và các mục chính từ file |
| JB-004 | Ứng viên | Nộp cùng lúc nhiều công ty | Có bộ thư, đơn, email điền sẵn tên công ty và vị trí | Mỗi hồ sơ cá nhân hóa mà không làm lại | Sao chép, thay tên công ty thủ công, hay quên | Một lần bấm ra bộ hồ sơ cho n công ty |
| JB-005 | Ứng viên | Ứng tuyển công ty nước ngoài | Có bản Resume tiếng Anh cùng bộ thư, email tiếng Anh | Đúng thông lệ thị trường (không ảnh, không ngày sinh) | Dịch và dựng lại từ đầu | Chuyển giữa hai bản trong một thao tác |
| JB-006 | Ứng viên | Làm nhiều phiên bản CV cho các ngành khác nhau | Lưu, mở lại, quay lại bản trước, xóa sạch khi cần | Không mất dữ liệu, không lo lộ dữ liệu trên máy dùng chung | Nhiều file Word đặt tên lộn xộn | Mở lại đúng hồ sơ cũ; xóa sạch bằng hai lần bấm |

### 2.2 Yêu cầu chức năng

| Mã | Yêu cầu | JTBD | HM | Ưu tiên | Tiêu chí nghiệm thu |
| --- | --- | --- | --- | --- | --- |
| YC-001 | Soạn thông tin cá nhân và 11 mục nội dung, bật tắt, đổi thứ tự, thêm xóa mục | JB-001 | HM-01 | Must | Gõ đến đâu CV bên phải đổi ngay; mục trống không hiện trong CV |
| YC-002 | Xem trước khổ A4 đúng như bản in, có phân trang, phóng to thu nhỏ | JB-001 | HM-01 | Must | Số trang hiển thị đúng; mục không bị cắt ngang ở ranh giới trang |
| YC-003 | Chọn mẫu, màu, phông chữ, cỡ chữ, khoảng cách và thiết kế theo ngành | JB-001 | HM-01 | Should | Đổi lựa chọn thì CV đổi ngay và nhớ lại lần mở sau |
| YC-004 | Chấm điểm CV 0 đến 100 theo ba nhóm, nêu lỗi xếp theo mức ảnh hưởng | JB-002 | HM-02 | Must | Điểm khớp bảng ví dụ ở QT-001; mỗi lỗi có cách sửa |
| YC-005 | Gợi ý sửa tự động kèm điểm dự kiến; sửa tay từng ý yếu | JB-002 | HM-02 | Should | Điểm dự kiến bằng điểm thật sau khi áp dụng; hoàn tác được |
| YC-006 | Tạo bản tiếng Anh, chuyển qua lại với bản tiếng Việt, mẫu Resume theo ngành | JB-005 | HM-01 | Should | Chuyển bản không mất dữ liệu bản kia |
| YC-007 | Nhập CV từ Word, PDF (kể cả bản quét), ảnh, văn bản dán; chấm điểm hồ sơ gốc; đối chiếu cạnh nhau | JB-003 | HM-03 | Should | Nhận đúng họ tên, email, điện thoại và các mục có tiêu đề chuẩn |
| YC-008 | Lưu tối đa 10 hồ sơ, mở lại, xóa; hoàn tác lần thay đổi lớn gần nhất | JB-006 | HM-03 | Must | Mở hồ sơ đã lưu thì khôi phục đúng nội dung và thiết kế |
| YC-009 | Xuất CV: PDF chữ thật, Word, PDF ảnh màu, PDF ảnh đen trắng, Html, Txt, Json; mở lại Json | JB-001 | HM-04 | Must | Mỗi định dạng tải về được và mở được trên Chrome và Edge |
| YC-010 | Soạn thư xin việc, đơn xin việc, sơ yếu lý lịch, danh sách tham chiếu, email ứng tuyển, email cảm ơn, danh mục giấy tờ; ba thị trường | JB-004 | HM-05 | Should | Tên công ty, vị trí, người nhận được điền đúng vào mọi tài liệu |
| YC-011 | Tải gói ZIP cho nhiều công ty cùng lúc | JB-004 | HM-05 | Could | Mỗi công ty một thư mục đủ tài liệu, tên tệp không dấu |
| YC-012 | So khớp từ khóa tin tuyển dụng với CV | JB-002 | HM-02 | Could | Từ khóa có trong CV không bị báo thiếu |
| YC-013 | Thêm, cắt, xóa ảnh thẻ; tự lấy ảnh từ file nhập | JB-001 | HM-01 | Could | Ảnh hiện trong CV và khung 4x6 của sơ yếu lý lịch |
| YC-014 | Làm trống CV, xóa sạch dữ liệu, có xác nhận | JB-006 | HM-03 | Must | Phải bấm hai lần trong 5 giây mới xóa |

### 2.3 Câu chuyện: làm gì, làm thế nào, đạt khi nào, kết quả

| Mã | Làm gì | Làm thế nào (điểm then chốt) | Đạt khi | Kết quả |
| --- | --- | --- | --- | --- |
| CC-001 | Soạn nội dung CV (JB-001; YC-001; cv1) | Mọi ô nhập gắn đường dẫn dữ liệu data-k; mỗi lần gõ vẽ lại CV và lưu | Giả sử CV trống, Khi gõ họ tên và một mục, Thì CV bên phải hiện ngay; Giả sử mục trống, Khi mục được bật, Thì mục không hiện trong CV; Giả sử bấm Xuống ở một mục, Khi xem CV, Thì mục đổi chỗ | 6/6 Đạt (LOI-007 đã sửa) |
| CC-002 | Xem trước A4 và phân trang (JB-001; YC-002; cv1) | Tờ 794 px, trang 1122 px, chèn khoảng đệm trước mục | Giả sử mẫu Marketing đủ 11 mục, Khi xem trước, Thì hiện 2 trang A4; Giả sử một mục không vừa cuối trang, Khi phân trang, Thì mục nhảy sang đầu trang sau; Giả sử bấm Phóng to, Khi xem, Thì tờ A4 phóng 10% mỗi lần | 6/6 Đạt |
| CC-003 | Mẫu, màu, phông và thiết kế theo ngành (JB-001; YC-003; cv1) | Biến CSS --ac, --ff, --fs, --gap theo thiết kế | Giả sử chọn mẫu Hai cột, Khi xem thẻ mẫu, Thì có nhãn ATS kém hơn; Giả sử bấm ngành Thiết kế, Khi áp dụng, Thì mẫu, màu, phông đổi nhưng nội dung giữ nguyên; Giả sử cỡ chữ 11, Khi xem, Thì hiện cảnh báo cỡ chữ | 5/5 Đạt (LOI-008 đã sửa) |
| CC-004 | Chấm điểm CV (JB-002; YC-004; cv1) | Ba nhóm tiêu chí có trọng số, trần theo ô giữ chỗ | Giả sử mẫu Marketing đã gỡ ảnh mẫu, Khi chấm, Thì 98 điểm; Giả sử còn ô giữ chỗ [ ... ], Khi chấm, Thì tối đa 60; Giả sử CV có lỗi, Khi xem tab Đánh giá, Thì lỗi xếp theo mức ảnh hưởng kèm cách sửa | 16/16 Đạt (LOI-009 đã sửa) |
| CC-005 | Sửa nhanh để tăng điểm (JB-002; YC-005; cv1) | Mô phỏng từng sửa trên bản sao rồi chấm lại | Giả sử chọn các sửa, Khi chọn, Thì hiện điểm dự kiến; Giả sử bấm Xác nhận, Khi áp dụng, Thì hiện điểm trước sau và nút Hoàn tác; Giả sử sửa chèn ô giữ chỗ, Khi hiển thị, Thì mặc định không chọn và ghi cần cân nhắc | 6/6 Đạt |
| CC-006 | Phiên bản tiếng Anh (JB-005; YC-006; cv1) | Trạng thái có thêm trường alt giữ bản ngôn ngữ kia | Giả sử bấm English lần đầu, Khi tạo bản Anh, Thì tên mục đổi sang tiếng Anh và bản Việt giữ nguyên; Giả sử bấm Tiếng Việt, Khi chuyển, Thì quay lại bản Việt nguyên vẹn; Giả sử nạp Resume mẫu theo ngành, Khi áp dụng, Thì có nội dung tiếng Anh mẫu | 5/5 Đạt |
| CC-007 | Nhập CV cũ và đối chiếu (JB-003; YC-007; cv1; cvorig) | Đọc chữ từ tệp rồi nhận diện bằng quy tắc, không dùng dịch vụ ngoài | Giả sử văn bản dưới 80 ký tự, Khi phân tích, Thì báo nội dung quá ngắn; Giả sử văn bản đủ các mục chuẩn, Khi phân tích, Thì nhận đúng họ tên và các mục; Giả sử bản cũ đang soạn, Khi bấm phân tích, Thì bản cũ được tự lưu và hoàn tác được | 6/6 Đạt |
| CC-008 | Lưu nhiều hồ sơ và hoàn tác (JB-006; YC-008; cvprofiles) | Chụp chuỗi JSON của trạng thái trước mỗi thay đổi lớn | Giả sử lưu 12 hồ sơ, Khi xem danh sách, Thì còn 10 hồ sơ mới nhất; Giả sử mở một hồ sơ đã lưu, Khi mở, Thì nội dung và thiết kế khôi phục và có nút quay lại bản trước; Giả sử xóa hồ sơ, Khi bấm lần đầu, Thì chỉ nhắc xác nhận | 6/6 Đạt |
| CC-009 | Xuất CV nhiều định dạng (JB-001; YC-009; cv1) | PDF chữ thật qua hộp thoại in; các định dạng khác tạo Blob rồi tải | Giả sử chọn Word, Khi tải, Thì được tệp Nguyen_Van_An_CV.docx mở được; Giả sử chọn Txt, Html hoặc Json ngoài môi trường nhúng, Khi tải, Thì tệp tải về được; Giả sử mở Json thiếu phần thiết kế, Khi mở, Thì dữ liệu được bổ sung mặc định và không làm hỏng trạng thái | 13/13 Đạt (LOI-001, LOI-004, LOI-011 đã sửa) |
| CC-010 | Soạn bộ hồ sơ ứng tuyển (JB-004; YC-010; cv1) | Khung thư có biến điền theo công ty | Giả sử điền công ty và vị trí, Khi xem thư, Thì tên được điền đúng; Giả sử thị trường Mỹ, Canada, Anh, Úc, Khi xem danh sách tài liệu, Thì có 6 tài liệu và CV không ảnh; Giả sử chưa điền câu chuyện, Khi xem thư, Thì chỗ cần điền hiện ô giữ chỗ | 9/9 Đạt (LOI-006 đã sửa) |
| CC-011 | Gói ZIP nhiều công ty (JB-004; YC-011; cv1) | Dùng JSZip tạo gói trong trình duyệt | Giả sử một dòng Công ty ABC và Kế toán, Khi tải gói, Thì có thư mục Cong_ty_ABC_Ke_toan; Giả sử không có dòng nào và Công ty, Vị trí để trống, Khi tải, Thì báo phải nhập; Giả sử chọn ngôn ngữ Việt, Khi tải, Thì gói chỉ có tài liệu tiếng Việt | 7/7 Đạt |
| CC-012 | So khớp từ khóa tin tuyển dụng (JB-002; YC-012; cv1) | Đếm tần suất từ và cặp từ trong tin | Giả sử dán tin dài, Khi phân tích, Thì hiện tỷ lệ từ khóa có trong CV; Giả sử từ khóa cuối câu có dấu chấm và CV có từ đó, Khi phân tích, Thì không báo thiếu; Giả sử tin quá ngắn, Khi phân tích, Thì báo chưa đủ dữ liệu | 5/5 Đạt (LOI-005 đã sửa) |
| CC-013 | Ảnh thẻ (JB-001; YC-013; cv1) | Cắt ảnh bằng canvas | Giả sử chọn ảnh, Khi thêm, Thì tự cắt tỉ lệ 3x4 và hiện trong CV; Giả sử thị trường không ảnh, Khi xem CV, Thì ảnh không hiện; Giả sử nhập PDF có ảnh, Khi phân tích, Thì tự lấy ảnh nếu tìm thấy | 6/6 Đạt (LOI-010 đã sửa) |
| CC-014 | Dọn dữ liệu (JB-006; YC-014; cv1; cvprofiles; cvorig) | Xác nhận hai lần có hẹn giờ | Giả sử bấm Xóa sạch một lần, Khi chờ, Thì chỉ nhắc bấm thêm; Giả sử bấm lần hai trong 5 giây, Khi xóa, Thì dữ liệu trên trình duyệt bị xóa; Giả sử quá 5 giây, Khi bấm tiếp, Thì phải xác nhận lại | 8/8 Đạt (LOI-012 đã sửa) |

### 2.4 Luồng nghiệp vụ

**WF-001 Lập CV từ đầu đến khi xuất**

```mermaid
flowchart LR
  A[Mở trang] --> B[Điền thông tin và các mục]
  B --> C[Chọn mẫu, màu, phông]
  C --> D{Điểm từ 85}
  D -- Chưa --> E[Sửa nhanh hoặc sửa tay]
  E --> D
  D -- Rồi --> F[Tải xuống]
```

**WF-002 Chấm điểm và cải thiện**

```mermaid
flowchart LR
  A[Mở tab Đánh giá] --> B[Xem điểm và lỗi]
  B --> C[Chọn các sửa tự động]
  C --> D[Xem trước thay đổi]
  D --> E{Đồng ý}
  E -- Có --> F[Áp dụng, hiện điểm trước sau]
  E -- Không --> B
  F --> G[Sửa tay ý còn yếu, chấm lại]
```

**WF-003 Nhập CV cũ**

```mermaid
flowchart LR
  A[Chọn file hoặc dán văn bản] --> B{Đủ 80 ký tự}
  B -- Không --> A
  B -- Có --> C[Tự lưu bản trước, phân tích]
  C --> D[Xem điểm hồ sơ gốc và đối chiếu]
  D --> E[Xem đề xuất, chỉnh]
  E --> F[Hoàn tất, lưu hồ sơ]
```

**WF-004 Lập bộ hồ sơ ứng tuyển**

```mermaid
flowchart LR
  A[Chọn thị trường] --> B[Điền công ty, vị trí, người nhận]
  B --> C[Soạn thư, điền sơ yếu lý lịch]
  C --> D[Xem từng tài liệu]
  D --> E{Một công ty hay nhiều}
  E -- Một --> F[Tải từng tài liệu]
  E -- Nhiều --> G[Tải gói ZIP]
```


### 2.5 Yêu cầu phi chức năng

| Mã | Tiêu chí | Chỉ tiêu | Cách đo |
| --- | --- | --- | --- |
| PC-01 | Riêng tư | Dữ liệu CV chỉ nằm trong trình duyệt, không gửi đi; ngoại lệ duy nhất là tải thư viện, phông chữ, dữ liệu nhận dạng chữ từ mạng (xem Tích hợp) | Giám sát mạng khi soạn, chấm, xuất: không có yêu cầu mang dữ liệu CV ra ngoài |
| PC-02 | Chạy khi mất mạng | Bản phát hành mang sẵn JSZip, pdf.js, html2canvas, jsPDF: Word, ZIP, nhập PDF, PDF ảnh chạy khi mất mạng; ngoại lệ: nhận dạng chữ (OCR) cho PDF quét và ảnh cần tải bộ Tesseract và dữ liệu tiếng Việt, phông chữ trang rơi về phông hệ thống | Ngắt mạng, thử từng định dạng xuất (KT-044, KT-048, KT-049) |
| PC-03 | Hiệu năng gõ | Mỗi lần gõ vẽ lại CV và chấm lại điểm; chỉ tiêu 95% lần dưới 300 ms với CV 2 trang | Test KT-072 trên Chrome, ghi hieu-nang.json vào bằng chứng |
| PC-04 | Trình duyệt và màn hình | Chrome, Edge bản mới; kiểm ở 360, 768, 1280 px; chế độ sáng và tối | Chụp từng cỡ |
| PC-05 | Dung lượng lưu | Ảnh và trang hồ sơ gốc lưu trong localStorage (khoảng 5 MB); đầy thì báo "Không lưu được vì bộ nhớ trình duyệt đã đầy." | Thử lưu 10 hồ sơ có ảnh |
| PC-06 | Chất lượng mã | Kiểm tra code (ESLint) 0 lỗi; độ phủ mã ứng dụng đo bằng Chrome từ 60%; kiểm thử tự động đạt 100%; 0 lỗ hổng thư viện mức cao | Lệnh npm run kiem, ghi vào bằng chứng của commit |

## 3. UX – Trải nghiệm người dùng

**Luồng người dùng**

```mermaid
flowchart LR
  A[MH-001 Nội dung] -->|Xem CV, chọn tài liệu| F[MH-006 Xem trước]
  A -->|bấm tab Thiết kế| B[MH-002 Thiết kế]
  A -->|bấm điểm hoặc tab Đánh giá| C[MH-003 Đánh giá]
  C -->|sửa ý yếu| A
  A -->|tab Hồ sơ| D[MH-004 Bộ hồ sơ]
  D -->|bấm Xem| F
  A -->|tab Nhập hoặc Lưu| E[MH-005 Nhập và Lưu]
  E -->|Hoàn tất nhập| A
  F -->|bấm Tải xuống| G[MH-007 Menu tải]
  C -->|Điểm sau áp dụng| F
```

**Bản đồ màn hình**

```mermaid
flowchart LR
  MH1[MH-001 Nội dung] --> MH6[MH-006 Xem trước]
  MH2[MH-002 Thiết kế] --> MH6
  MH3[MH-003 Đánh giá] --> MH6
  MH4[MH-004 Bộ hồ sơ] --> MH6
  MH5[MH-005 Nhập và Lưu] --> MH1
  MH6 --> MH7[MH-007 Menu tải]
```

**Năm trạng thái của mỗi màn hình (chữ người dùng thấy)**

| Màn hình | Bình thường | Đang tải | Rỗng | Lỗi | Không có quyền |
| --- | --- | --- | --- | --- | --- |
| MH-001 Nội dung CV | Các mục hiện thông tin, chấm xanh khi có nội dung, giới hạn hiển thị dạng "165/500 ký tự" | Không có (xử lý tức thì) | Mục trống ghi "Trống"; ô nhập có chữ gợi ý | Dòng giới hạn đổi sang cam hoặc đỏ khi lệch chuẩn | Không áp dụng (không có phân quyền) |
| MH-002 Thiết kế | Mẫu đang chọn có viền màu | Không có (xử lý tức thì) | Không áp dụng | Dòng cảnh báo cỡ chữ, khoảng cách ngoài chuẩn | Không áp dụng (không có phân quyền) |
| MH-003 Đánh giá và cải thiện | Đồng hồ điểm màu xanh, cam hoặc đỏ kèm lời kết | Không có (chấm tức thì); nút phân tích từ khóa chưa có chữ chờ | "Không còn lỗi nào." và "Chưa đủ dữ liệu, hãy dán mô tả dài hơn." | Ô giữ chỗ chưa điền hạ trần điểm xuống 60 | Không áp dụng (không có phân quyền) |
| MH-004 Bộ hồ sơ ứng tuyển | Thẻ tài liệu có nhãn Sẵn sàng hoặc Cần điền | Không có; tải ZIP hiện "Đang tạo gói hồ sơ..." | Danh mục giấy tờ chưa tích ghi "0/12" | "Hãy nhập ít nhất một dòng công ty hoặc điền Công ty và Vị trí." | Không áp dụng (không có phân quyền) |
| MH-005 Nhập và Lưu | Bốn bước Nhập, Phân tích, Đề xuất và chỉnh, Hoàn tất; điểm hồ sơ gốc | "Đang đọc file...", "Đang đọc chữ: 40%" | "Chưa có hồ sơ nào được lưu." | "Nội dung quá ngắn, hãy chọn file hoặc dán toàn bộ CV." và "Không đọc được file này." | Không áp dụng (không có phân quyền) |
| MH-006 Xem trước tài liệu | Tờ A4 trắng với nội dung, số trang ở thanh trên | Chờ nạp phông; trong lúc đó dùng Arial | "Chưa có hồ sơ gốc. Hãy nhập một hồ sơ ở tab Nhập / Lưu." (chế độ xem gốc) | Đường đỏ ranh giới trang; cảnh báo "Vượt chuẩn độ dài" nếu trên 2 trang | Không áp dụng (không có phân quyền) |
| MH-007 Menu Tải xuống | Danh sách định dạng tải | "Đang tạo PDF dạng ảnh. Lưu ý: ATS không đọc được chữ trong file ảnh" | Không áp dụng | "Trình xem này chưa hỗ trợ tải tệp" và "Không tạo được file Word" (xem LOI-001, LOI-003) | Không áp dụng (không có phân quyền) |

## 4. UI – Giao diện

### 4.1 Danh mục màn hình, đối chiếu code

| Mã | Tên | Chức năng | Vai trò | API gọi | File trong code | Ảnh |
| --- | --- | --- | --- | --- | --- | --- |
| MH-001 | Nội dung CV | Điền thông tin và các mục, bật tắt, đổi thứ tự, ảnh thẻ, xóa dữ liệu | Ứng viên | – | `index.html` | MH-001-noi-dung-cv_1280.png, MH-001-noi-dung-cv_360.png, MH-001-noi-dung-cv_768.png, MH-001-noi-dung-cv_1280.txt, MH-001-noi-dung-cv_360.txt, MH-001-noi-dung-cv_768.txt |
| MH-002 | Thiết kế | Chọn mẫu, màu, phông, cỡ chữ, khoảng cách, thiết kế và nội dung mẫu theo ngành | Ứng viên | – | `index.html` | MH-002-thiet-ke_1280.png, MH-002-thiet-ke_360.png, MH-002-thiet-ke_768.png, MH-002-thiet-ke_1280.txt, MH-002-thiet-ke_360.txt, MH-002-thiet-ke_768.txt |
| MH-003 | Đánh giá và cải thiện | Xem điểm, sửa nhanh, sửa ý yếu, bản ATS thấy, so khớp từ khóa | Ứng viên | – | `index.html` | MH-003-danh-gia-va-cai-thien_1280.png, MH-003-danh-gia-va-cai-thien_360.png, MH-003-danh-gia-va-cai-thien_768.png, MH-003-danh-gia-va-cai-thien_1280.txt, MH-003-danh-gia-va-cai-thien_360.txt, MH-003-danh-gia-va-cai-thien_768.txt |
| MH-004 | Bộ hồ sơ ứng tuyển | Chọn thị trường, thông tin ứng tuyển, soạn thư, sơ yếu lý lịch, danh mục giấy tờ, gói ZIP | Ứng viên | – | `index.html` | MH-004-bo-ho-so-ung-tuyen_1280.png, MH-004-bo-ho-so-ung-tuyen_360.png, MH-004-bo-ho-so-ung-tuyen_768.png, MH-004-bo-ho-so-ung-tuyen_1280.txt, MH-004-bo-ho-so-ung-tuyen_360.txt, MH-004-bo-ho-so-ung-tuyen_768.txt |
| MH-005 | Nhập và Lưu | Nhập CV cũ, phân tích, đối chiếu, lưu và mở hồ sơ, hoàn tác | Ứng viên | – | `index.html` | MH-005-nhap-va-luu_1280.png, MH-005-nhap-va-luu_360.png, MH-005-nhap-va-luu_768.png, MH-005-nhap-va-luu_1280.txt, MH-005-nhap-va-luu_360.txt, MH-005-nhap-va-luu_768.txt |
| MH-006 | Xem trước tài liệu | Xem CV và 7 tài liệu khác khổ A4, chuyển Việt Anh, phóng to thu nhỏ, đổi ảnh thẻ | Ứng viên | – | `index.html` | MH-006-xem-truoc-tai-lieu_1280.png, MH-006-xem-truoc-tai-lieu_360.png, MH-006-xem-truoc-tai-lieu_768.png, MH-006-xem-truoc-tai-lieu_1280.txt, MH-006-xem-truoc-tai-lieu_360.txt, MH-006-xem-truoc-tai-lieu_768.txt |
| MH-007 | Menu Tải xuống | Tải CV các định dạng, lưu và mở dữ liệu Json | Ứng viên | – | `index.html` | MH-007-menu-tai-xuong_1280.png, MH-007-menu-tai-xuong_360.png, MH-007-menu-tai-xuong_768.png, MH-007-menu-tai-xuong_1280.txt, MH-007-menu-tai-xuong_360.txt, MH-007-menu-tai-xuong_768.txt |

### 4.2 Quy chuẩn giao diện

| Mục | Nội dung |
| --- | --- |
| Bản mô phỏng | file trong ho-so/1-thiet-ke/mo-phong/ (ảnh chụp ứng dụng thật) |
| Màu chính | #0f766e (chế độ tối #2dd4bf); nền #f3f5f8; chữ #111827; chữ trắng trên màu chính, tương đương độ tương phản từ 4,5:1 |
| Cỡ chữ | Thân 14 px, dòng 1,5; tiêu đề khung 19 px; tiêu đề thanh trên 16 px; chữ trong CV mặc định 13,5 px |
| Khoảng cách | Đơn vị 4 px (bố cục CV) và 8 px (giao diện) |
| Thành phần dùng lại | Nút .btn, mục gập .sec, thẻ .card và .dc, chip trạng thái, thanh chọn .seg, thông báo nổi .toast |
| Cỡ màn hình kiểm | 360, 768, 1280 px |

### 4.3 Đặc tả từng màn hình: thiết kế, bản mô phỏng, bản chạy thật

#### MH-001 Nội dung CV

Vai trò: Ứng viên · Câu chuyện: CC-001, CC-006, CC-013, CC-014 · Đường dẫn: `index.html (tab Nội dung)`

| Mục | Thiết kế |
| --- | --- |
| Mục đích | Ứng viên nhập toàn bộ nội dung CV và chỉnh từng mục |
| Vào từ / đi tới | Mở trang là vào đây; sang Thiết kế, Đánh giá, Hồ sơ, Nhập / Lưu bằng thanh tab (điện thoại: thanh dưới) |
| Bố cục | Thanh trên có tên, giờ lưu, điểm, nút Tải xuống; cột trái: dải Tình trạng CV, mục Thông tin cá nhân, 11 mục xếp dọc mở một lúc một mục, Cài đặt nhanh, Dọn dữ liệu; cột phải là MH-006; điện thoại tách hai chế độ Soạn và Xem |
| Hành vi | Gõ đến đâu CV cập nhật và tự lưu vào trình duyệt; Lên, Xuống đổi thứ tự mục; ô Hiện bật tắt mục; Thêm mục, Xóa mục với danh sách; Làm trống và Xóa sạch phải bấm hai lần |
| Kiểm tra nhập | Không chặn nhập; chỉ báo giới hạn từng mục theo QT-003; ảnh chấp nhận tệp ảnh, tự cắt tỉ lệ 3x4 |
| Thông báo | "Bấm thêm một lần nữa để xác nhận xóa. Việc này không hoàn tác được." · "Đã làm trống CV, thiết kế được giữ nguyên." · "Đã xóa sạch mọi dữ liệu trên trình duyệt này." |

| Trường hiển thị | Nút (quyền) | Lọc | Sắp xếp | Số dòng/trang |
| --- | --- | --- | --- | --- |
| Họ tên, vị trí, email, điện thoại, tỉnh, liên kết, ảnh; 11 mục (tên, nội dung, hiện) | Chọn ảnh, Xóa ảnh, Lên, Xuống, Thêm mục, Xóa mục, Làm trống, Xóa sạch: Ứng viên | Không | Thứ tự mục do người dùng đặt bằng nút Lên, Xuống | Không phân trang |

**Bản thiết kế (chụp từ mô phỏng đã duyệt ở C3):**

![Hình: MH-001 Nội dung CV, 1280 px](anh-thiet-ke/MH-001-noi-dung-cv_1280.png)

*Hình: MH-001 Nội dung CV, 1280 px*

![Hình: MH-001 Nội dung CV, 390 px](anh-thiet-ke/MH-001-noi-dung-cv_390.png)

*Hình: MH-001 Nội dung CV, 390 px*

**Bản chạy thật:**

![Hình: MH-001 Nội dung CV, 1280 px](anh-man-hinh/MH-001-noi-dung-cv_1280.png)

*Hình: MH-001 Nội dung CV, 1280 px*

![Hình: MH-001 Nội dung CV, 360 px](anh-man-hinh/MH-001-noi-dung-cv_360.png)

*Hình: MH-001 Nội dung CV, 360 px*

![Hình: MH-001 Nội dung CV, 768 px](anh-man-hinh/MH-001-noi-dung-cv_768.png)

*Hình: MH-001 Nội dung CV, 768 px*

Mô tả giao diện bản chạy (dạng chữ):

```
MH-001 Nội dung CV · rộng 1280 px

- heading "Trình tạo CV" [level=1]
- text: Đã lưu 11:32
- button "Điểm –"
- button "Tải xuống ▾"
- button "Nội dung"
- button "Thiết kế"
- button "Đánh giá"
- button "Hồ sơ"
- button "Nhập / Lưu"
- heading "Nội dung CV" [level=2]
- paragraph: Điền từng mục, CV bên phải cập nhật ngay.
- text: 11/11 mục
- group: Tình trạng CV Cấu trúc chuẩn 2 trang 1 điểm thiếu ▾
- group:
  - text: Thông tin cá nhân ▴
  - group: Hướng dẫn ghi mục này
  - text: Họ và tên
  - textbox "Họ và tên": Nguyễn Văn An
  - text: Vị trí ứng tuyển
  - textbox "Vị trí ứng tuyển": Chuyên viên Marketing
  - text: Email
  - textbox "Email": van.an@email.com
  - text: Số điện thoại
  - textbox "Số điện thoại": 0901 234 567
  - text: Tỉnh / thành phố
  - textbox "Tỉnh / thành phố": Cần Thơ
  - text: LinkedIn / Portfolio
  - textbox "LinkedIn / Portfolio": linkedin.com/in/vanan
  - text: Chọn ảnh thẻ
  - button "Dùng ảnh mẫu"
  - text: Tự cắt tỉ lệ 3×4, nên dùng ảnh nền sáng, nhìn thẳng. Ảnh được đưa vào CV và khung 4×6 của sơ yếu lý lịch.
- group:
  - text: Tóm tắt 165 ký tự
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Kinh nghiệm làm việc 2 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Học vấn 1 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Kỹ năng 7 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Ngoại ngữ 1 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Dự án 1 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Chứng chỉ 1 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
…
```

#### MH-002 Thiết kế

Vai trò: Ứng viên · Câu chuyện: CC-003, CC-006 · Đường dẫn: `index.html (tab Thiết kế)`

| Mục | Thiết kế |
| --- | --- |
| Mục đích | Chọn kiểu trình bày hợp ngành mà vẫn qua được máy đọc |
| Vào từ / đi tới | Từ thanh tab; áp dụng xong CV ở MH-006 đổi ngay |
| Bố cục | Bốn thẻ mẫu có hình thu nhỏ và nhãn "ATS tốt" hoặc "ATS kém hơn"; màu; phông chữ; hai thanh trượt; nút thiết kế theo ngành; nạp nội dung mẫu Việt và Anh |
| Hành vi | Bấm mẫu, màu, ngành thì đổi ngay; "Nạp nội dung mẫu" thay toàn bộ nội dung (có hoàn tác); "Đặt lại" đưa cỡ chữ, khoảng cách hoặc toàn bộ thiết kế về mặc định |
| Kiểm tra nhập | Cỡ chữ 11 đến 16, khoảng cách 6 đến 30; ngoài chuẩn hiện dòng cảnh báo |
| Thông báo | "Đã áp dụng thiết kế ngành <tên ngành>" · "Đã nạp nội dung mẫu, hãy sửa lại thành thông tin của bạn" |

| Trường hiển thị | Nút (quyền) | Lọc | Sắp xếp | Số dòng/trang |
| --- | --- | --- | --- | --- |
| Mẫu (4), màu (8 và chọn tự do), phông (4), cỡ chữ, khoảng cách | Chọn mẫu, Chọn ngành, Nạp nội dung mẫu, Đặt lại: Ứng viên | Không | Không | Không phân trang |

**Bản thiết kế (chụp từ mô phỏng đã duyệt ở C3):**

_Chưa có bằng chứng: đặt ảnh MH-002_<rộng>.png vào ho-so/1-thiet-ke/mo-phong/._

**Bản chạy thật:**

![Hình: MH-002 Thiết kế, 1280 px](anh-man-hinh/MH-002-thiet-ke_1280.png)

*Hình: MH-002 Thiết kế, 1280 px*

![Hình: MH-002 Thiết kế, 360 px](anh-man-hinh/MH-002-thiet-ke_360.png)

*Hình: MH-002 Thiết kế, 360 px*

![Hình: MH-002 Thiết kế, 768 px](anh-man-hinh/MH-002-thiet-ke_768.png)

*Hình: MH-002 Thiết kế, 768 px*

Mô tả giao diện bản chạy (dạng chữ):

```
MH-002 Thiết kế · rộng 1280 px

- heading "Trình tạo CV" [level=1]
- text: Đã lưu 11:32
- button "Điểm –"
- button "Tải xuống ▾"
- button "Nội dung"
- button "Thiết kế"
- button "Đánh giá"
- button "Hồ sơ"
- button "Nhập / Lưu"
- heading "Thiết kế" [level=2]
- paragraph: Chọn mẫu, màu và phông chữ phù hợp ngành.
- group:
  - text: 1. Mẫu CV ▴
  - button "Cổ điển Một cột, tiêu đề căn giữa ATS tốt"
  - button "Tối giản Một cột, tiêu đề gạch bên ATS tốt"
  - button "Hiện đại Một cột, đầu trang màu ATS tốt"
  - button "Hai cột Cột bên màu, đẹp mắt, ATS kém hơn ATS kém hơn"
- group: 2. Màu, phông chữ, cỡ chữ ▾
- group: 3. Thiết kế theo ngành ▾
- group: 4. Nội dung mẫu để sửa lại ▾
- button "Tiếng Việt"
- button "English"
- combobox "Tài liệu đang xem":
  - option "CV" [selected]
  - option "Thư xin việc"
  - option "Đơn xin việc"
  - option "Sơ yếu lý lịch tự thuật"
  - option "Danh sách người tham chiếu"
  - option "Email ứng tuyển"
  - option "Email cảm ơn sau phỏng vấn"
  - option "Danh mục giấy tờ"
- button "Ảnh thẻ"
- text: 2 trang A4
- button "Thu nhỏ": −
- button "100%"
- button "Phóng to": +
- banner:
  - heading "Nguyễn Văn An" [level=1]
  - text: Chuyên viên Marketing van.an@email.com | 0901 234 567 | Cần Thơ | linkedin.com/in/vanan
- heading "Tóm tắt" [level=2]
- paragraph: 4 năm kinh nghiệm xây dựng chiến dịch đa kênh cho ngành bán lẻ và thương mại điện tử. Thành thạo phân tích dữ liệu, tối ưu chi phí quảng cáo và dẫn dắt đội nội dung.
- heading "Kinh nghiệm làm việc" [level=2]
- text: Chuyên viên Marketing Công ty TNHH Thương mại ABC
- list:
  - listitem: Tăng doanh thu online 45% trong 12 tháng nhờ tối ưu phễu chuyển đổi
  - listitem: Giảm CPA 28% bằng thử nghiệm A/B trên 30 mẫu quảng cáo
  - listitem: Quản lý ngân sách quảng cáo 500 triệu đồng/tháng
- text: 03/2022 – nay Nhân viên Marketing Công ty CP Truyền thông Minh Phát
- list:
  - listitem: Triển khai 40 chiến dịch mạng xã hội, tăng 120% lượng theo dõi trong 18 tháng
  - listitem: Phối hợp bộ phận bán hàng, tạo 1.500 khách hàng tiềm năng mỗi quý
  - listitem: Lập báo cáo hiệu quả hàng tuần cho Ban Giám đốc
- text: 06/2019 – 02/2022
- heading "Học vấn" [level=2]
- text: Cử nhân Marketing, loại Khá (GPA 3,3/4) Đại học Kinh tế Thành phố Hồ Chí Minh
- list:
  - listitem: "Đồ án tốt nghiệp: Chiến lược thương hiệu cho doanh nghiệp bán lẻ, điểm 9,0"
- text: 2015 – 2019
- heading "Kỹ năng" [level=2]
- paragraph: Google Ads, Meta Ads, SEO, Google Analytics, Content Marketing, Excel, Quản lý dự án
- heading "Ngoại ngữ" [level=2]
- paragraph: "Tiếng Anh: giao tiếp công việc (IELTS 6.5); Tiếng Việt: bản ngữ"
- heading "Dự án" [level=2]
- text: Chiến dịch ra mắt sản phẩm mới Công ty TNHH Thương mại ABC
- list:
  - listitem: Dẫn dắt nhóm 5 người, đạt 2,3 triệu lượt tiếp cận và 3.200 đơn hàng trong 30 ngày
  - listitem: Quản lý ngân sách 300 triệu đồng, ROAS đạt 4,2
- text: "2023"
- heading "Chứng chỉ" [level=2]
- text: Google Analytics Certification Google 2023
- heading "Hoạt động" [level=2]
- text: Trưởng ban Truyền thông Câu lạc bộ Marketing, Đại học Kinh tế
- list:
  - listitem: Điều hành 12 thành viên, tổ chức 8 sự kiện thu hút 1.200 sinh viên
- text: 2016 – 2019
- heading "Giải thưởng" [level=2]
- text: Giải Nhì cuộc thi Marketing Challenge Đại học Kinh tế TP.HCM 2018
- heading "Sở thích" [level=2]
…
```

#### MH-003 Đánh giá và cải thiện

Vai trò: Ứng viên · Câu chuyện: CC-004, CC-005, CC-012 · Đường dẫn: `index.html (tab Đánh giá)`

| Mục | Thiết kế |
| --- | --- |
| Mục đích | Cho ứng viên biết CV đạt đến đâu và sửa trước khi nộp |
| Vào từ / đi tới | Từ thanh tab hoặc nút Điểm trên đầu trang; sửa ý yếu thì CV đổi ngay ở MH-006 |
| Bố cục | Đồng hồ điểm và lời kết; hai nhóm điểm; thẻ Cải thiện điểm có hộp tích; thẻ Sửa nhanh các ý còn yếu; mục chi tiết lỗi và điểm mạnh; mục ATS chi tiết, bản ATS thấy, so khớp tin tuyển dụng |
| Hành vi | Chọn các sửa muốn áp dụng, điểm dự kiến đổi theo lựa chọn; Xem trước thay đổi rồi Xác nhận; áp dụng xong hiện "điểm từ a lên b" và nút Hoàn tác; Chấm lại sau khi sửa tay; Phân tích từ khóa so với tin dán vào |
| Kiểm tra nhập | Ý yếu sửa trong ô nhập; xuống dòng tự đổi thành dấu cách |
| Thông báo | "Điểm CV: a → b" · "Hãy chọn ít nhất một mục để áp dụng." |

| Trường hiển thị | Nút (quyền) | Lọc | Sắp xếp | Số dòng/trang |
| --- | --- | --- | --- | --- |
| Điểm tổng, ba điểm nhóm, danh sách sửa tự động, ý yếu, lỗi, điểm mạnh, bản ATS thấy | Xem trước thay đổi, Xác nhận, Hủy, Hoàn tác, Chấm lại, Phân tích từ khóa: Ứng viên | Không | Lỗi xếp theo trọng số nhân điểm tiêu chí giảm dần | Tối đa 8 ý yếu một lần |

**Bản thiết kế (chụp từ mô phỏng đã duyệt ở C3):**

_Chưa có bằng chứng: đặt ảnh MH-003_<rộng>.png vào ho-so/1-thiet-ke/mo-phong/._

**Bản chạy thật:**

![Hình: MH-003 Đánh giá và cải thiện, 1280 px](anh-man-hinh/MH-003-danh-gia-va-cai-thien_1280.png)

*Hình: MH-003 Đánh giá và cải thiện, 1280 px*

![Hình: MH-003 Đánh giá và cải thiện, 360 px](anh-man-hinh/MH-003-danh-gia-va-cai-thien_360.png)

*Hình: MH-003 Đánh giá và cải thiện, 360 px*

![Hình: MH-003 Đánh giá và cải thiện, 768 px](anh-man-hinh/MH-003-danh-gia-va-cai-thien_768.png)

*Hình: MH-003 Đánh giá và cải thiện, 768 px*

Mô tả giao diện bản chạy (dạng chữ):

```
MH-003 Đánh giá và cải thiện · rộng 1280 px

- heading "Trình tạo CV" [level=1]
- text: Đã lưu 11:32
- button "Điểm –"
- button "Tải xuống ▾"
- button "Nội dung"
- button "Thiết kế"
- button "Đánh giá"
- button "Hồ sơ"
- button "Nhập / Lưu"
- heading "Đánh giá và cải thiện" [level=2]
- paragraph: Chấm điểm theo chuẩn ATS và nhà tuyển dụng, rồi sửa nhanh.
- text: 98 /100
- paragraph: Sẵn sàng nộp, CV đạt tiêu chuẩn tốt.
- text: 100/100 Máy đọc được (ATS) (trọng số 35%) 100/100 Nội dung thuyết phục (HR) (trọng số 40%) 91/100 Trình bày (trọng số 25%) Cải thiện điểm Dự kiến 98 → 100 Chọn các sửa muốn áp dụng. Mục chọn sẵn là sửa an toàn, không làm mất nội dung. Mục “cần cân nhắc” có thể xóa bớt nội dung hoặc tạm giảm điểm nên mặc định chưa chọn.
- checkbox "Ẩn bớt mục ít quan trọng +2 điểm CV có trên 9 mục sẽ loãng, nên giữ các mục quan trọng" [checked]: "on"
- text: Ẩn bớt mục ít quan trọng +2 điểm CV có trên 9 mục sẽ loãng, nên giữ các mục quan trọng
- checkbox "Thêm ô giữ chỗ cho phần còn thiếu -38 điểm cần cân nhắc Chèn [ ... ] để bạn điền. Điểm sẽ tạm giảm đến khi bạn điền xong": "on"
- text: Thêm ô giữ chỗ cho phần còn thiếu -38 điểm cần cân nhắc Chèn [ ... ] để bạn điền. Điểm sẽ tạm giảm đến khi bạn điền xong
- button "Xem trước thay đổi"
- text: Sửa nhanh các ý còn yếu 1 chỗ Viết lại trực tiếp ở đây, CV bên cạnh cập nhật ngay. Xong bấm “Chấm lại điểm”. Nhân viên Marketing
- 'textbox "Nhân viên Marketing Thêm con số: số báo cáo hoặc quy trình, tần suất, % cải thiện"': Lập báo cáo hiệu quả hàng tuần cho Ban Giám đốc Lập báo cáo hiệu quả hàng tuần cho Ban Giám đốc
- text: "Thêm con số: số báo cáo hoặc quy trình, tần suất, % cải thiện"
- button "Chấm lại điểm"
- group: "Chi tiết đánh giá: lỗi, điểm mạnh, nhận xét từng mục ▾"
- group: ATS chi tiết, bản ATS nhìn thấy và so khớp tin tuyển dụng ▾
- button "Tiếng Việt"
- button "English"
- combobox "Tài liệu đang xem":
  - option "CV" [selected]
  - option "Thư xin việc"
  - option "Đơn xin việc"
  - option "Sơ yếu lý lịch tự thuật"
  - option "Danh sách người tham chiếu"
  - option "Email ứng tuyển"
  - option "Email cảm ơn sau phỏng vấn"
  - option "Danh mục giấy tờ"
- button "Ảnh thẻ"
- text: 2 trang A4
- button "Thu nhỏ": −
- button "100%"
- button "Phóng to": +
- banner:
  - heading "Nguyễn Văn An" [level=1]
  - text: Chuyên viên Marketing van.an@email.com | 0901 234 567 | Cần Thơ | linkedin.com/in/vanan
- heading "Tóm tắt" [level=2]
- paragraph: 4 năm kinh nghiệm xây dựng chiến dịch đa kênh cho ngành bán lẻ và thương mại điện tử. Thành thạo phân tích dữ liệu, tối ưu chi phí quảng cáo và dẫn dắt đội nội dung.
- heading "Kinh nghiệm làm việc" [level=2]
- text: Chuyên viên Marketing Công ty TNHH Thương mại ABC
- list:
  - listitem: Tăng doanh thu online 45% trong 12 tháng nhờ tối ưu phễu chuyển đổi
  - listitem: Giảm CPA 28% bằng thử nghiệm A/B trên 30 mẫu quảng cáo
  - listitem: Quản lý ngân sách quảng cáo 500 triệu đồng/tháng
- text: 03/2022 – nay Nhân viên Marketing Công ty CP Truyền thông Minh Phát
- list:
  - listitem: Triển khai 40 chiến dịch mạng xã hội, tăng 120% lượng theo dõi trong 18 tháng
  - listitem: Phối hợp bộ phận bán hàng, tạo 1.500 khách hàng tiềm năng mỗi quý
  - listitem: Lập báo cáo hiệu quả hàng tuần cho Ban Giám đốc
- text: 06/2019 – 02/2022
- heading "Học vấn" [level=2]
- text: Cử nhân Marketing, loại Khá (GPA 3,3/4) Đại học Kinh tế Thành phố Hồ Chí Minh
- list:
  - listitem: "Đồ án tốt nghiệp: Chiến lược thương hiệu cho doanh nghiệp bán lẻ, điểm 9,0"
- text: 2015 – 2019
- heading "Kỹ năng" [level=2]
- paragraph: Google Ads, Meta Ads, SEO, Google Analytics, Content Marketing, Excel, Quản lý dự án
- heading "Ngoại ngữ" [level=2]
- paragraph: "Tiếng Anh: giao tiếp công việc (IELTS 6.5); Tiếng Việt: bản ngữ"
- heading "Dự án" [level=2]
- text: Chiến dịch ra mắt sản phẩm mới Công ty TNHH Thương mại ABC
- list:
  - listitem: Dẫn dắt nhóm 5 người, đạt 2,3 triệu lượt tiếp cận và 3.200 đơn hàng trong 30 ngày
  - listitem: Quản lý ngân sách 300 triệu đồng, ROAS đạt 4,2
- text: "2023"
- heading "Chứng chỉ" [level=2]
- text: Google Analytics Certification Google 2023
- heading "Hoạt động" [level=2]
- text: Trưởng ban Truyền thông Câu lạc bộ Marketing, Đại học Kinh tế
- list:
…
```

#### MH-004 Bộ hồ sơ ứng tuyển

Vai trò: Ứng viên · Câu chuyện: CC-010, CC-011 · Đường dẫn: `index.html (tab Hồ sơ)`

| Mục | Thiết kế |
| --- | --- |
| Mục đích | Ra đủ giấy tờ đi kèm CV cho từng công ty |
| Vào từ / đi tới | Từ thanh tab; Xem mở tài liệu ở MH-006 |
| Bố cục | Chọn Việt hay Anh; chọn thị trường; lưới thẻ tài liệu; các mục gập: Thông tin ứng tuyển, Soạn thư xin việc, Điền sơ yếu lý lịch, Danh mục giấy tờ, Gửi hàng loạt, Dọn dữ liệu hồ sơ |
| Hành vi | Điền công ty, vị trí, người nhận thì mọi tài liệu cập nhật; chọn giọng thư (ấm áp, ngắn gọn, mới ra trường); In mở hộp thoại in; Tải ZIP gom CV, sơ yếu lý lịch, tham chiếu, danh mục giấy tờ và thư mục từng công ty |
| Kiểm tra nhập | Danh sách hàng loạt: mỗi dòng "Công ty |
| Thông báo | "Đang tạo gói hồ sơ..." · "Không tạo được gói hồ sơ: <lý do>" · "Đã lưu <tên tệp>" |

| Trường hiển thị | Nút (quyền) | Lọc | Sắp xếp | Số dòng/trang |
| --- | --- | --- | --- | --- |
| Tài liệu (7 hoặc 5), trạng thái Sẵn sàng hoặc Cần điền, ô thông tin ứng tuyển | Xem, Tải, In, Tải gói ZIP, Tạo lại thư: Ứng viên | Chọn thị trường | Không | Không phân trang |

**Bản thiết kế (chụp từ mô phỏng đã duyệt ở C3):**

_Chưa có bằng chứng: đặt ảnh MH-004_<rộng>.png vào ho-so/1-thiet-ke/mo-phong/._

**Bản chạy thật:**

![Hình: MH-004 Bộ hồ sơ ứng tuyển, 1280 px](anh-man-hinh/MH-004-bo-ho-so-ung-tuyen_1280.png)

*Hình: MH-004 Bộ hồ sơ ứng tuyển, 1280 px*

![Hình: MH-004 Bộ hồ sơ ứng tuyển, 360 px](anh-man-hinh/MH-004-bo-ho-so-ung-tuyen_360.png)

*Hình: MH-004 Bộ hồ sơ ứng tuyển, 360 px*

![Hình: MH-004 Bộ hồ sơ ứng tuyển, 768 px](anh-man-hinh/MH-004-bo-ho-so-ung-tuyen_768.png)

*Hình: MH-004 Bộ hồ sơ ứng tuyển, 768 px*

Mô tả giao diện bản chạy (dạng chữ):

```
MH-004 Bộ hồ sơ ứng tuyển · rộng 1280 px

- heading "Trình tạo CV" [level=1]
- text: Đã lưu 11:32
- button "Điểm –"
- button "Tải xuống ▾"
- button "Nội dung"
- button "Thiết kế"
- button "Đánh giá"
- button "Hồ sơ"
- button "Nhập / Lưu"
- heading "Bộ hồ sơ ứng tuyển" [level=2]
- paragraph: Thư, đơn, sơ yếu lý lịch, email… bản Việt và Anh.
- button "Hồ sơ tiếng Việt"
- button "Hồ sơ English"
- text: Thị trường nộp hồ sơ
- button "Việt Nam"
- button "Mỹ, Canada, Anh, Úc"
- button "Đức, Pháp, EU"
- text: "Việt Nam: có ảnh thẻ, sơ yếu lý lịch, đơn xin việc. CV Sẵn sàng Bản chính của hồ sơ, nên dùng PDF chữ thật hoặc Word khi nộp online"
- button "Xem"
- button "Tải Word"
- button "In"
- text: Thư xin việc Cần điền Giới thiệu vì sao bạn phù hợp, ngắn và cụ thể
- button "Xem"
- button "Tải .docx"
- button "In"
- text: Đơn xin việc Cần điền Văn bản chính thức đi kèm hồ sơ giấy
- button "Xem"
- button "Tải .docx"
- button "In"
- text: Sơ yếu lý lịch tự thuật Cần điền Nhiều công ty yêu cầu, cần ký và có thể chứng thực
- button "Xem"
- button "Tải .docx"
- button "In"
- text: Danh sách người tham chiếu Chỉ gửi khi nhà tuyển dụng yêu cầu
- button "Xem"
- button "Tải .docx"
- button "In"
- text: Email ứng tuyển Cần điền Nội dung email gửi kèm file
- button "Xem"
- button "Tải .txt"
- button "In"
- text: Email cảm ơn sau phỏng vấn Cần điền Gửi trong vòng 24 giờ sau phỏng vấn
- button "Xem"
- button "Tải .txt"
- button "In"
- text: Danh mục giấy tờ Cần điền Tích từng loại giấy tờ đã chuẩn bị
- button "Xem"
- button "Tải .txt"
- button "In"
- group:
  - text: Thông tin ứng tuyển ▴ Công ty
  - textbox "Công ty"
  - text: Vị trí ứng tuyển
  - textbox "Vị trí ứng tuyển"
  - text: Tên người nhận (ví dụ Chị Lan)
  - textbox "Tên người nhận (ví dụ Chị Lan)"
  - text: Nơi viết đơn
  - textbox "Nơi viết đơn": Cần Thơ
  - text: Nguồn tin tuyển dụng (ví dụ TopCV, LinkedIn)
  - textbox "Nguồn tin tuyển dụng (ví dụ TopCV, LinkedIn)"
  - text: Có thể bắt đầu làm việc (ví dụ sau 2 tuần)
  - textbox "Có thể bắt đầu làm việc (ví dụ sau 2 tuần)"
  - text: Mức lương mong muốn (tùy chọn)
  - textbox "Mức lương mong muốn (tùy chọn)"
- group: Soạn thư xin việc ▾
- group: Điền sơ yếu lý lịch ▾
- group: Danh mục giấy tờ (0/12) ▾
- group: Gửi hàng loạt (.zip) ▾
- group: Dọn dữ liệu hồ sơ ▾
- button "Tiếng Việt"
- button "English"
- combobox "Tài liệu đang xem":
  - option "CV"
  - option "Thư xin việc"
  - option "Đơn xin việc"
  - option "Sơ yếu lý lịch tự thuật"
  - option "Danh sách người tham chiếu"
  - option "Email ứng tuyển" [selected]
…
```

#### MH-005 Nhập và Lưu

Vai trò: Ứng viên · Câu chuyện: CC-007, CC-008 · Đường dẫn: `index.html (tab Nhập / Lưu)`

| Mục | Thiết kế |
| --- | --- |
| Mục đích | Đưa CV cũ vào để chỉnh, và giữ nhiều bản hồ sơ |
| Vào từ / đi tới | Từ thanh tab hoặc menu Tải xuống; xong bước Hoàn tất thì sang MH-001 |
| Bố cục | Dải bốn bước; thẻ chọn file và ô dán văn bản; thẻ Phân tích; sau phân tích là báo cáo hồ sơ gốc, ảnh thẻ, điểm cần cải thiện, điểm mạnh; danh sách hồ sơ đã lưu |
| Hành vi | Chọn Word, PDF, ảnh hoặc txt thì đọc văn bản (OCR nếu là bản quét); Phân tích tự lưu bản cũ rồi thay nội dung; Tiếp tục xem đề xuất; Hoàn tất; Hủy thì khôi phục bản cũ |
| Kiểm tra nhập | Định dạng nhận: docx, pdf, txt, jpg, png, webp; văn bản dưới 80 ký tự bị từ chối |
| Thông báo | "Đã đọc <n> ký tự... Bấm phân tích" · "Đã phân tích hồ sơ. Xem kết quả bên dưới." · "Đã hủy nhập, giữ nguyên hồ sơ cũ." |

| Trường hiển thị | Nút (quyền) | Lọc | Sắp xếp | Số dòng/trang |
| --- | --- | --- | --- | --- |
| Chọn file hoặc ô dán văn bản, điểm hồ sơ gốc, nội dung nhận diện, danh sách hồ sơ đã lưu | Chọn file CV, Phân tích, Tiếp tục, Hoàn tất, Lưu hồ sơ, Mở, Xóa, Hoàn tác: Ứng viên | Không | Hồ sơ mới nhất trên cùng | Tối đa 10 hồ sơ |

**Bản thiết kế (chụp từ mô phỏng đã duyệt ở C3):**

_Chưa có bằng chứng: đặt ảnh MH-005_<rộng>.png vào ho-so/1-thiet-ke/mo-phong/._

**Bản chạy thật:**

![Hình: MH-005 Nhập và Lưu, 1280 px](anh-man-hinh/MH-005-nhap-va-luu_1280.png)

*Hình: MH-005 Nhập và Lưu, 1280 px*

![Hình: MH-005 Nhập và Lưu, 360 px](anh-man-hinh/MH-005-nhap-va-luu_360.png)

*Hình: MH-005 Nhập và Lưu, 360 px*

![Hình: MH-005 Nhập và Lưu, 768 px](anh-man-hinh/MH-005-nhap-va-luu_768.png)

*Hình: MH-005 Nhập và Lưu, 768 px*

Mô tả giao diện bản chạy (dạng chữ):

```
MH-005 Nhập và Lưu · rộng 1280 px

- heading "Trình tạo CV" [level=1]
- text: Đã lưu 11:32
- button "Điểm –"
- button "Tải xuống ▾"
- button "Nội dung"
- button "Thiết kế"
- button "Đánh giá"
- button "Hồ sơ"
- button "Nhập / Lưu"
- heading "Lưu và nhập CV" [level=2]
- paragraph: Lưu nhiều hồ sơ, nhập CV cũ, quay lại bản trước.
- text: "1 Nhập 2 Phân tích 3 Đề xuất và chỉnh 4 Hoàn tất Nhập hồ sơ: chọn file hoặc dán nội dung Hỗ trợ .docx, .pdf (kể cả bản quét), ảnh chụp, .txt. Nội dung CV hiện tại sẽ được thay, bạn có thể quay lại bản trước. Chọn file CV Hoặc dán toàn bộ văn bản CV"
- textbox "Hoặc dán toàn bộ văn bản CV"
- text: Phân tích hồ sơ Ứng dụng đọc hồ sơ, chấm điểm và nhận xét hồ sơ gốc trước. Sau đó bạn mới xem đề xuất và điều chỉnh. Hồ sơ hiện tại được tự lưu lại nên không bị mất.
- button "Phân tích hồ sơ"
- text: Hồ sơ đã lưu (0) Tên hồ sơ
- textbox "Tên hồ sơ": Nguyễn Văn An
- button "Lưu hồ sơ hiện tại"
- text: Chưa có hồ sơ nào được lưu. CV đang soạn vẫn tự lưu trong trình duyệt. Hồ sơ lưu trong trình duyệt này. Muốn mang sang máy khác, dùng Tải xuống, Lưu dữ liệu ra file (.json).
- button "Tiếng Việt"
- button "English"
- combobox "Tài liệu đang xem":
  - option "CV" [selected]
  - option "Thư xin việc"
  - option "Đơn xin việc"
  - option "Sơ yếu lý lịch tự thuật"
  - option "Danh sách người tham chiếu"
  - option "Email ứng tuyển"
  - option "Email cảm ơn sau phỏng vấn"
  - option "Danh mục giấy tờ"
- button "Ảnh thẻ"
- text: 2 trang A4
- button "Thu nhỏ": −
- button "100%"
- button "Phóng to": +
- banner:
  - heading "Nguyễn Văn An" [level=1]
  - text: Chuyên viên Marketing van.an@email.com | 0901 234 567 | Cần Thơ | linkedin.com/in/vanan
- heading "Tóm tắt" [level=2]
- paragraph: 4 năm kinh nghiệm xây dựng chiến dịch đa kênh cho ngành bán lẻ và thương mại điện tử. Thành thạo phân tích dữ liệu, tối ưu chi phí quảng cáo và dẫn dắt đội nội dung.
- heading "Kinh nghiệm làm việc" [level=2]
- text: Chuyên viên Marketing Công ty TNHH Thương mại ABC
- list:
  - listitem: Tăng doanh thu online 45% trong 12 tháng nhờ tối ưu phễu chuyển đổi
  - listitem: Giảm CPA 28% bằng thử nghiệm A/B trên 30 mẫu quảng cáo
  - listitem: Quản lý ngân sách quảng cáo 500 triệu đồng/tháng
- text: 03/2022 – nay Nhân viên Marketing Công ty CP Truyền thông Minh Phát
- list:
  - listitem: Triển khai 40 chiến dịch mạng xã hội, tăng 120% lượng theo dõi trong 18 tháng
  - listitem: Phối hợp bộ phận bán hàng, tạo 1.500 khách hàng tiềm năng mỗi quý
  - listitem: Lập báo cáo hiệu quả hàng tuần cho Ban Giám đốc
- text: 06/2019 – 02/2022
- heading "Học vấn" [level=2]
- text: Cử nhân Marketing, loại Khá (GPA 3,3/4) Đại học Kinh tế Thành phố Hồ Chí Minh
- list:
  - listitem: "Đồ án tốt nghiệp: Chiến lược thương hiệu cho doanh nghiệp bán lẻ, điểm 9,0"
- text: 2015 – 2019
- heading "Kỹ năng" [level=2]
- paragraph: Google Ads, Meta Ads, SEO, Google Analytics, Content Marketing, Excel, Quản lý dự án
- heading "Ngoại ngữ" [level=2]
- paragraph: "Tiếng Anh: giao tiếp công việc (IELTS 6.5); Tiếng Việt: bản ngữ"
- heading "Dự án" [level=2]
- text: Chiến dịch ra mắt sản phẩm mới Công ty TNHH Thương mại ABC
- list:
  - listitem: Dẫn dắt nhóm 5 người, đạt 2,3 triệu lượt tiếp cận và 3.200 đơn hàng trong 30 ngày
  - listitem: Quản lý ngân sách 300 triệu đồng, ROAS đạt 4,2
- text: "2023"
- heading "Chứng chỉ" [level=2]
- text: Google Analytics Certification Google 2023
- heading "Hoạt động" [level=2]
- text: Trưởng ban Truyền thông Câu lạc bộ Marketing, Đại học Kinh tế
- list:
  - listitem: Điều hành 12 thành viên, tổ chức 8 sự kiện thu hút 1.200 sinh viên
- text: 2016 – 2019
- heading "Giải thưởng" [level=2]
- text: Giải Nhì cuộc thi Marketing Challenge Đại học Kinh tế TP.HCM 2018
- heading "Sở thích" [level=2]
- paragraph: Đọc sách phát triển nghề nghiệp, chạy bộ, tham gia hoạt động thiện nguyện
…
```

#### MH-006 Xem trước tài liệu

Vai trò: Ứng viên · Câu chuyện: CC-002, CC-010, CC-013 · Đường dẫn: `index.html (khung bên phải)`

| Mục | Thiết kế |
| --- | --- |
| Mục đích | Xem đúng bản in trước khi tải |
| Vào từ / đi tới | Luôn hiện cột phải (điện thoại: chế độ Xem); đi tới MH-007 qua nút Tải xuống |
| Bố cục | Thanh công cụ: Việt Anh, danh sách tài liệu, Ảnh thẻ, Đối chiếu gốc, số trang, phóng thu; dưới là tờ A4 trên nền chấm; cảnh báo vượt chuẩn độ dài ở trên tờ |
| Hành vi | Chọn tài liệu thì vẽ lại; "Vừa khung" tự co theo bề rộng; Đối chiếu hiện hồ sơ gốc cạnh CV hiện tại |
| Kiểm tra nhập | Không có ô nhập |
| Thông báo | "CV dài <n> trang, chuẩn tối đa 2 trang" |

| Trường hiển thị | Nút (quyền) | Lọc | Sắp xếp | Số dòng/trang |
| --- | --- | --- | --- | --- |
| Khổ A4 của tài liệu đang chọn, số trang, mức phóng | Việt Anh, chọn tài liệu, Ảnh thẻ, Đối chiếu gốc, Thu nhỏ, Phóng to: Ứng viên | Không | Không | Số trang theo nội dung |

**Bản thiết kế (chụp từ mô phỏng đã duyệt ở C3):**

_Chưa có bằng chứng: đặt ảnh MH-006_<rộng>.png vào ho-so/1-thiet-ke/mo-phong/._

**Bản chạy thật:**

![Hình: MH-006 Xem trước tài liệu, 1280 px](anh-man-hinh/MH-006-xem-truoc-tai-lieu_1280.png)

*Hình: MH-006 Xem trước tài liệu, 1280 px*

![Hình: MH-006 Xem trước tài liệu, 360 px](anh-man-hinh/MH-006-xem-truoc-tai-lieu_360.png)

*Hình: MH-006 Xem trước tài liệu, 360 px*

![Hình: MH-006 Xem trước tài liệu, 768 px](anh-man-hinh/MH-006-xem-truoc-tai-lieu_768.png)

*Hình: MH-006 Xem trước tài liệu, 768 px*

Mô tả giao diện bản chạy (dạng chữ):

```
MH-006 Xem trước tài liệu · rộng 1280 px

- heading "Trình tạo CV" [level=1]
- text: Đã lưu 11:32
- button "Điểm –"
- button "Tải xuống ▾"
- button "Nội dung"
- button "Thiết kế"
- button "Đánh giá"
- button "Hồ sơ"
- button "Nhập / Lưu"
- heading "Nội dung CV" [level=2]
- paragraph: Điền từng mục, CV bên phải cập nhật ngay.
- text: 11/11 mục
- group: Tình trạng CV Cấu trúc chuẩn 2 trang 1 điểm thiếu ▾
- group:
  - text: Thông tin cá nhân ▴
  - group: Hướng dẫn ghi mục này
  - text: Họ và tên
  - textbox "Họ và tên": Nguyễn Văn An
  - text: Vị trí ứng tuyển
  - textbox "Vị trí ứng tuyển": Chuyên viên Marketing
  - text: Email
  - textbox "Email": van.an@email.com
  - text: Số điện thoại
  - textbox "Số điện thoại": 0901 234 567
  - text: Tỉnh / thành phố
  - textbox "Tỉnh / thành phố": Cần Thơ
  - text: LinkedIn / Portfolio
  - textbox "LinkedIn / Portfolio": linkedin.com/in/vanan
  - text: Chọn ảnh thẻ
  - button "Dùng ảnh mẫu"
  - text: Tự cắt tỉ lệ 3×4, nên dùng ảnh nền sáng, nhìn thẳng. Ảnh được đưa vào CV và khung 4×6 của sơ yếu lý lịch.
- group:
  - text: Tóm tắt 165 ký tự
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Kinh nghiệm làm việc 2 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Học vấn 1 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Kỹ năng 7 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Ngoại ngữ 1 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Dự án 1 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Chứng chỉ 1 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
…
```

#### MH-007 Menu Tải xuống

Vai trò: Ứng viên · Câu chuyện: CC-009 · Đường dẫn: `index.html (nút Tải xuống)`

| Mục | Thiết kế |
| --- | --- |
| Mục đích | Xuất CV ra định dạng ứng viên cần |
| Vào từ / đi tới | Nút Tải xuống ở thanh trên; đóng khi bấm ra ngoài |
| Bố cục | Menu thả hai phần: Tải CV (PDF chữ thật, Word, PDF ảnh màu, PDF ảnh đen trắng, Html, Txt) và Dữ liệu (Hồ sơ đã lưu, Lưu Json, Mở Json) |
| Hành vi | PDF chữ thật mở hộp thoại in; Word và các định dạng khác tải tệp; PDF ảnh chụp CV rồi ghép trang A4 |
| Kiểm tra nhập | Mở Json: tệp phải có thông tin cá nhân và danh sách mục |
| Thông báo | "Đã lưu <tên tệp>" · "Tệp không đúng định dạng dữ liệu CV" · "Trong hộp thoại in, chọn “Lưu dưới dạng PDF” và tắt “Đầu trang và chân trang”." |

| Trường hiển thị | Nút (quyền) | Lọc | Sắp xếp | Số dòng/trang |
| --- | --- | --- | --- | --- |
| Các mục tải: PDF chữ thật, Word, PDF ảnh màu, PDF ảnh đen trắng, Html, Txt, Json, Mở Json | Từng mục tải: Ứng viên | Không | Không | Không phân trang |

**Bản thiết kế (chụp từ mô phỏng đã duyệt ở C3):**

_Chưa có bằng chứng: đặt ảnh MH-007_<rộng>.png vào ho-so/1-thiet-ke/mo-phong/._

**Bản chạy thật:**

![Hình: MH-007 Menu Tải xuống, 1280 px](anh-man-hinh/MH-007-menu-tai-xuong_1280.png)

*Hình: MH-007 Menu Tải xuống, 1280 px*

![Hình: MH-007 Menu Tải xuống, 360 px](anh-man-hinh/MH-007-menu-tai-xuong_360.png)

*Hình: MH-007 Menu Tải xuống, 360 px*

![Hình: MH-007 Menu Tải xuống, 768 px](anh-man-hinh/MH-007-menu-tai-xuong_768.png)

*Hình: MH-007 Menu Tải xuống, 768 px*

Mô tả giao diện bản chạy (dạng chữ):

```
MH-007 Menu Tải xuống · rộng 1280 px

- heading "Trình tạo CV" [level=1]
- text: Đã lưu 11:32
- button "Điểm –"
- button "Tải xuống ▾"
- text: Tải CV
- button "PDF chữ thật ATS đọc được, nên dùng khi nộp online"
- button "Word (.docx) Dễ chỉnh sửa, ATS đọc tốt"
- button "PDF ảnh (màu) Như bản in, ATS không đọc được chữ"
- button "PDF ảnh quét (đen trắng) Giống bản scan, ATS không đọc được chữ"
- button "Trang HTML"
- button "Văn bản thuần (.txt) Để dán vào ô nhập trên web tuyển dụng"
- text: Dữ liệu
- button "Hồ sơ đã lưu, nhập CV cũ Lưu nhiều hồ sơ, mở lại, xóa hồ sơ vừa nhập"
- button "Lưu dữ liệu ra file (.json)"
- text: Mở dữ liệu (.json)
- button "Nội dung"
- button "Thiết kế"
- button "Đánh giá"
- button "Hồ sơ"
- button "Nhập / Lưu"
- heading "Nội dung CV" [level=2]
- paragraph: Điền từng mục, CV bên phải cập nhật ngay.
- text: 11/11 mục
- group: Tình trạng CV Cấu trúc chuẩn 2 trang 1 điểm thiếu ▾
- group:
  - text: Thông tin cá nhân ▴
  - group: Hướng dẫn ghi mục này
  - text: Họ và tên
  - textbox "Họ và tên": Nguyễn Văn An
  - text: Vị trí ứng tuyển
  - textbox "Vị trí ứng tuyển": Chuyên viên Marketing
  - text: Email
  - textbox "Email": van.an@email.com
  - text: Số điện thoại
  - textbox "Số điện thoại": 0901 234 567
  - text: Tỉnh / thành phố
  - textbox "Tỉnh / thành phố": Cần Thơ
  - text: LinkedIn / Portfolio
  - textbox "LinkedIn / Portfolio": linkedin.com/in/vanan
  - text: Chọn ảnh thẻ
  - button "Dùng ảnh mẫu"
  - text: Tự cắt tỉ lệ 3×4, nên dùng ảnh nền sáng, nhìn thẳng. Ảnh được đưa vào CV và khung 4×6 của sơ yếu lý lịch.
- group:
  - text: Tóm tắt 165 ký tự
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Kinh nghiệm làm việc 2 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Học vấn 1 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Kỹ năng 7 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
  - text: Ngoại ngữ 1 mục
  - checkbox "Hiện" [checked]: "on"
  - text: Hiện
  - button "↑"
  - button "↓"
  - text: ▾
- group:
…
```


## 5. HLD – Kiến trúc tổng thể

```mermaid
flowchart LR
  ND[Người dùng] --> FE[Trang ứng dụng index.html]
  FE --> LS[(localStorage)]
  FE -->|tải khi cần| CDN[Thư viện và phông từ mạng]
```

| Mã | Lớp | Tên | Công nghệ | Vai trò | Thư mục code | Trong code |
| --- | --- | --- | --- | --- | --- | --- |
| TP-01 | Front-end | Trang ứng dụng | HTML, CSS, JavaScript thuần, một file | Toàn bộ giao diện, xử lý, chấm điểm, xuất tệp | `index.html` | Có (1 file) |
| TP-02 | CSDL | Bộ nhớ trình duyệt | localStorage | Lưu CV đang soạn, hồ sơ đã lưu, hồ sơ gốc | `index.html` | Có (1 file) |
| TP-03 | Tích hợp | Thư viện mang sẵn trong bản phát hành (nạp từ mạng khi chạy bản nguồn) | JSZip 3.10.1, pdf.js 4.10.38, html2canvas 1.4.1, jsPDF 4.2.1; Tesseract.js 5.1.1 vẫn nạp từ mạng | Tạo Word và ZIP, đọc PDF, xuất PDF ảnh, nhận dạng chữ | `index.html` | Có (1 file) |
| TP-04 | Hạ tầng | Nơi chạy | Trình duyệt Chrome hoặc Edge | Chạy mở trực tiếp file hoặc từ host tĩnh | `index.html` | Có (1 file) |
| TP-05 | Hạ tầng | Công cụ dựng và kiểm thử | Node 22, playwright-core 1.49.1, ESLint 9 | Dựng file phát hành, chạy test, đo độ phủ, hiệu năng, chụp giao diện, diễn tập sao lưu | `tools` | Có (5 file) |
| TP-06 | Tích hợp | Giấy phép thư viện bên thứ ba | Tệp văn bản giấy phép của JSZip, pdf.js, html2canvas, jsPDF | Giữ nguyên văn giấy phép đi kèm bản phát hành | `third-party` | Có (4 file) |

### 5.1 Tích hợp với dịch vụ ngoài

| Mã | Dịch vụ | Dùng để | Địa chỉ | Khi lỗi | Bí mật lưu ở | Đối chiếu |
| --- | --- | --- | --- | --- | --- | --- |
| TH-01 | JSZip (cdnjs) | Tạo tệp Word và gói ZIP | cdnjs.cloudflare.com | Nạp tĩnh khi mở trang; lỗi thì xuất Word hiện "Không tạo được file Word", ZIP báo lỗi; không thử lại | Không có bí mật | Có trong code (index.html:9) |
| TH-02 | Google Fonts | Phông Be Vietnam Pro, Lora, Inter | fonts.googleapis.com | Dùng Arial thay thế, không báo | Không có bí mật | Có trong code (index.html:10) |
| TH-03 | pdf.js (cdnjs) | Đọc chữ và ảnh từ PDF khi nhập | cdnjs.cloudflare.com | Nạp khi cần; lỗi thì hiện "Không đọc được file này", gợi ý dán văn bản | Không có bí mật | Có trong code (index.html:9) |
| TH-04 | Tesseract.js và dữ liệu tiếng Việt (jsdelivr) | Nhận dạng chữ cho PDF quét và ảnh | cdn.jsdelivr.net | Hiện "Không chạy được OCR trong trang này vì bị chặn tải bộ OCR" | Không có bí mật | Có trong code (index.html:659) |
| TH-05 | html2canvas (cdnjs) | Chụp CV thành ảnh cho PDF ảnh | cdnjs.cloudflare.com | Hiện "Không tải được bộ tạo PDF ảnh, hãy kiểm tra mạng." | Không có bí mật | Có trong code (index.html:9) |
| TH-06 | jsPDF (cdnjs) | Ghép ảnh thành PDF | cdnjs.cloudflare.com | Như TH-05 | Không có bí mật | Có trong code (index.html:9) |

### 5.2 Quyết định kiến trúc

| Mã | Quyết định | Phương án đã cân nhắc | Lý do | Hệ quả |
| --- | --- | --- | --- | --- |
| QDKT-001 | Một file HTML, JavaScript thuần, không khung | React, Vue, tách nhiều file | Suy ra từ code: gửi và mở dễ, không cần build | Khó kiểm thử và bảo trì; hàm trùng tên, code chết |
| QDKT-002 | Dữ liệu chỉ ở localStorage của trình duyệt | Máy chủ, tài khoản | Suy ra từ code: riêng tư, không chi phí | Mất khi xóa dữ liệu trình duyệt; dung lượng khoảng 5 MB; không đồng bộ giữa máy |
| QDKT-003 | PDF chữ thật dùng hộp thoại in của trình duyệt | Thư viện tạo PDF | Suy ra từ code: ATS đọc được chữ, bản in giống bản xem | Phụ thuộc cách người dùng chọn "Lưu dưới dạng PDF" |
| QDKT-004 | Thư viện nặng nạp từ mạng khi cần | Nhúng sẵn vào file | Suy ra từ code: file nhẹ | Mất mạng thì Word, ZIP, nhập PDF, OCR hỏng (xem PC-02, LOI-003); chưa có kiểm tra toàn vẹn |
| QDKT-005 | Dùng JSZip theo giấy phép MIT (JSZip cho người dùng chọn MIT hoặc GPL-3.0); văn bản giấy phép các thư viện nhúng đặt ở source/third-party | Dùng theo GPL-3.0; thay JSZip bằng thư viện nén khác giấy phép MIT | Nhà xuất bản JSZip ghi rõ quyền chọn một trong hai; công cụ kiểm giấy phép chặn vì thấy chữ GPL trong cặp "MIT OR GPL" | Chờ chủ dự án xác nhận ở C4; nếu không đồng ý thì thay thư viện, tốn sửa hàm tạo Word, ZIP và đọc Word |
| QDKT-005 | Bộ tiêu chí chấm điểm tự đặt theo hướng dẫn công khai | Gọi dịch vụ ATS thật | Suy ra từ code: không có dịch vụ ATS thật để gọi | Điểm chỉ là ước lượng của ứng dụng (ghi rõ trên giao diện) |

### 5.3 Tính năng theo lớp

| Mã | Tính năng | Front-end (màn hình) | Back-end (API) | Dữ liệu | Giải thuật |
| --- | --- | --- | --- | --- | --- |
| CC-001 | Soạn nội dung CV | MH-001 Nội dung CV | – | – | – |
| CC-002 | Xem trước A4 và phân trang | MH-006 Xem trước tài liệu | – | – | GT-002 Phân trang A4 |
| CC-003 | Mẫu, màu, phông và thiết kế theo ngành | MH-002 Thiết kế | – | – | – |
| CC-004 | Chấm điểm CV | MH-003 Đánh giá và cải thiện | – | – | GT-001 Chấm điểm CV |
| CC-005 | Sửa nhanh để tăng điểm | MH-003 Đánh giá và cải thiện | – | – | GT-004 Gợi ý sửa tự động kèm mô phỏng điểm |
| CC-006 | Phiên bản tiếng Anh | MH-001 Nội dung CV; MH-002 Thiết kế; MH-006 Xem trước tài liệu | – | – | – |
| CC-007 | Nhập CV cũ và đối chiếu | MH-005 Nhập và Lưu | – | – | GT-003 Nhận diện CV nhập vào |
| CC-008 | Lưu nhiều hồ sơ và hoàn tác | MH-005 Nhập và Lưu | – | – | – |
| CC-009 | Xuất CV nhiều định dạng | MH-007 Menu Tải xuống | – | – | GT-007 Dựng tệp Word |
| CC-010 | Soạn bộ hồ sơ ứng tuyển | MH-004 Bộ hồ sơ ứng tuyển; MH-006 Xem trước tài liệu | – | – | GT-006 Soạn thư và điền biến |
| CC-011 | Gói ZIP nhiều công ty | MH-004 Bộ hồ sơ ứng tuyển | – | – | GT-007 Dựng tệp Word |
| CC-012 | So khớp từ khóa tin tuyển dụng | MH-003 Đánh giá và cải thiện | – | – | GT-005 So khớp từ khóa tin tuyển dụng |
| CC-013 | Ảnh thẻ | MH-001 Nội dung CV; MH-005 Nhập và Lưu; MH-006 Xem trước tài liệu | – | – | – |
| CC-014 | Dọn dữ liệu | MH-001 Nội dung CV | – | – | – |

## 6. Auth – Xác thực và phân quyền

_Không có sơ đồ xác thực._

### 6.1 Cơ chế xác thực và kiểm quyền

| Mục | Thiết kế | Kiểm bằng | Kết quả |
| --- | --- | --- | --- |
| Đăng nhập | Không áp dụng: không có tài khoản | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt | KT-070 Đạt |
| Mật khẩu | Không áp dụng: không có mật khẩu | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt | KT-070 Đạt |
| Phiên | Không áp dụng; dữ liệu giữ trong localStorage đến khi người dùng xóa | Ca kiểm KT-077 (xóa sạch mọi dữ liệu thì khóa cv1, cvprofiles, cvorig bị xóa) | KT-077 Đạt |
| Kiểm quyền giao diện | Không áp dụng: chỉ một vai trò | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt | KT-070 Đạt |
| Kiểm quyền API | Không áp dụng: không có API | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt | KT-070 Đạt |
| Kiểm quyền bản ghi | Không áp dụng: dữ liệu thuộc trình duyệt của chính người dùng | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt | KT-070 Đạt |

### 6.2 Ma trận phân quyền

| Vai trò | Soạn CV | Chấm điểm | Nhập CV | Lưu hồ sơ | Xuất tài liệu | Xóa dữ liệu |
| --- | --- | --- | --- | --- | --- | --- |
| Ứng viên | Có | Có | Có | Có | Có | Có |

## 7. ERD – Dữ liệu

### 7.1 Thiết kế

_Chưa có bằng chứng._

| Bảng | Mục đích | Trường chính | Quan hệ | Đối chiếu |
| --- | --- | --- | --- | --- |
| cv1 | CV đang soạn và thông tin hồ sơ ứng tuyển | p, secs, d, lang, alt, app | Gồm p (cá nhân), secs (mục), d (thiết kế), app (ứng tuyển); alt là bản ngôn ngữ kia | Chưa có trong code |
| cvprofiles | Hồ sơ đã lưu (tối đa 10) | id, name, at, data | data là bản sao của cv1 | Chưa có trong code |
| cvorig | Hồ sơ gốc giữ để đối chiếu | text, pages, at | Một bản duy nhất | Chưa có trong code |

### 7.2 Dữ liệu chi tiết, đối chiếu từng cột trong code

| Bảng | Trường | Kiểu | Bắt buộc | Ràng buộc | Nhạy cảm | Trong code |
| --- | --- | --- | --- | --- | --- | --- |
| cv1 | p.name | chuỗi | Có | Không giới hạn độ dài | Cá nhân | – |
| cv1 | p.title | chuỗi | Không | Không giới hạn | Không | – |
| cv1 | p.email | chuỗi | Không | Kiểm dạng email khi chấm điểm | Cá nhân | – |
| cv1 | p.phone | chuỗi | Không | Từ 9 chữ số khi chấm điểm | Cá nhân | – |
| cv1 | p.addr, p.link | chuỗi | Không | Không giới hạn | Cá nhân | – |
| cv1 | p.photo | chuỗi dữ liệu ảnh (data URL) | Không | Ảnh JPEG, cắt 3x4 | Cá nhân | – |
| cv1 | p.nophoto | số 0 hoặc 1 | Không | Đặt 1 khi bỏ ảnh | Không | – |
| cv1 | secs[].id | chuỗi | Có | Một trong 11 mã mục chuẩn | Không | – |
| cv1 | secs[].title | chuỗi | Có | Tên mục hiển thị | Không | – |
| cv1 | secs[].type | chuỗi | Có | text, items hoặc tags | Không | – |
| cv1 | secs[].on | số 0 hoặc 1 | Có | 1 là hiện | Không | – |
| cv1 | secs[].v | chuỗi hoặc danh sách {a,b,c,d} | Có | Danh sách chỉ với type items | Cá nhân | – |
| cv1 | d.tpl | chuỗi | Có | classic, minimal, banner, sidebar | Không | – |
| cv1 | d.ac | chuỗi | Có | Mã màu #rrggbb | Không | – |
| cv1 | d.ff | chuỗi | Có | bevn, lora, inter, arial | Không | – |
| cv1 | d.fs, d.gap | số | Có | Cỡ chữ 11 đến 16, khoảng cách 6 đến 30 | Không | – |
| cv1 | lang | chuỗi | Không | "en" khi đang ở bản Anh | Không | – |
| cv1 | alt | đối tượng cv1 | Không | Bản ngôn ngữ còn lại | Cá nhân | – |
| cv1 | app.co, app.pos, app.hr, app.city | chuỗi | Không | Thông tin ứng tuyển | Không | – |
| cv1 | app.ly.* | chuỗi | Không | Ngày sinh, nơi sinh, giới tính, hôn nhân, dân tộc, tôn giáo, quê quán, nơi cư trú, số căn cước, ngày và nơi cấp, gia đình | Cá nhân | – |
| cv1 | app.letter, app.letterEn, app.why, app.story, app.plan | chuỗi | Không | Nội dung thư và ba câu chuyện | Cá nhân | – |
| cv1 | app.market | chuỗi | Không | vn, intl hoặc eu | Không | – |
| cvprofiles | id | số | Có | Mốc thời gian lúc lưu | Không | – |
| cvprofiles | name | chuỗi | Có | Tên hồ sơ | Cá nhân | – |
| cvprofiles | at | chuỗi | Có | Ngày giờ lưu | Không | – |
| cvprofiles | data | đối tượng cv1 | Có | Bản sao đầy đủ | Cá nhân | – |
| cvorig | text | chuỗi | Có | Văn bản CV gốc | Cá nhân | – |
| cvorig | pages | danh sách ảnh | Không | Tối đa 3 trang, JPEG | Cá nhân | – |
| cvorig | at | số | Có | Mốc thời gian | Không | – |

### 7.3 ERD sinh từ code

_Không tìm thấy bảng dữ liệu trong code (SQL, Prisma, Django, SQLAlchemy, TypeORM)._

## 8. API spec

Mọi API tìm thấy trong code (openapi, route khai báo, chú thích mã trên hàm xử lý), đối chiếu với thiết kế.

_Dự án không có API._

### 8.1 Đầu vào, đầu ra, lỗi



## 9. DFD – Luồng dữ liệu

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

## 10. LLD – Thiết kế chi tiết

| Module | Vị trí code | Lớp, hàm chính | Nhận gì, trả gì | Gọi tới | Dùng bảng | Đối chiếu |
| --- | --- | --- | --- | --- | --- | --- |
| Trạng thái và lưu | `index.html` | S, save, normState, profs, putProfs, saveProf, loadProf | Nhận thay đổi của người dùng, ghi localStorage | Không | cv1, cvprofiles | Có trong code |
| Dựng CV | `index.html` | cvHTML, secHTML, desc, draw, fit | Trạng thái → HTML khổ A4 | paginate, evalCV | cv1 | Có trong code |
| Phân trang | `index.html` | paginate, paginateDoc, pages | Cây giao diện → khoảng đệm, số trang | Không | Không | Có trong code |
| Chấm điểm | `index.html` | evalCV, secLim, orderOk, expYears | Trạng thái → điểm, lỗi, nhận xét | heur, isVerb, pages | cv1 | Có trong code |
| Sửa nhanh | `index.html` | FXS, fxData, predict, applyFixes, weakList, suggest | Trạng thái → đề xuất, điểm dự kiến | evalCV, simulate | cv1 | Có trong code |
| Nhập CV | `index.html` | heur, parseItems, doImport, pdfText, ocrImgs, docxPhoto | Tệp hoặc chữ → trạng thái mới | pdf.js, Tesseract.js | cv1, cvorig | Có trong code |
| Soạn tài liệu | `index.html` | defLetter, letterBody, appBody, lyBody, refsBody, emailText, thanksText, fill | CV, thông tin ứng tuyển → văn bản | Không | cv1 | Có trong code |
| Xuất tệp | `index.html` | exp, dl, docxBlob, pkgX, imgPdf, htmlDoc, txt, bundle | CV → tệp tải về | JSZip, html2canvas, jsPDF | cv1 | Có trong code |
| Giao diện | `index.html` | drawPane, paneC, paneD3, paneE3, paneK, paneI, drawPvt và các bộ lắng nghe sự kiện | Sự kiện bấm, gõ → cập nhật trạng thái và vẽ lại | Mọi module trên | Không | Có trong code |

### 10.1 Sơ đồ trình tự theo luồng nghiệp vụ

**Trình tự WF-001**

```mermaid
sequenceDiagram
  actor ND as Ứng viên
  ND->>FE: gõ vào ô nội dung
  FE->>FE: cập nhật trạng thái S
  FE->>FE: dựng CV, phân trang, chấm điểm
  FE->>LS: lưu cv1
  FE-->>ND: CV và điểm mới
  ND->>FE: bấm Tải xuống
  FE-->>ND: tệp CV
```

**Trình tự WF-002**

```mermaid
sequenceDiagram
  actor ND as Ứng viên
  ND->>FE: mở tab Đánh giá
  FE->>FE: chấm điểm, mô phỏng từng đề xuất
  FE-->>ND: điểm và danh sách sửa
  ND->>FE: chọn sửa, bấm xem trước, xác nhận
  FE->>FE: chụp bản trước, áp dụng sửa
  FE-->>ND: điểm trước sau, nút hoàn tác
```

**Trình tự WF-003**

```mermaid
sequenceDiagram
  actor ND as Ứng viên
  ND->>FE: chọn tệp CV cũ
  FE->>TV: nạp pdf.js hoặc Tesseract nếu cần
  TV-->>FE: văn bản
  ND->>FE: bấm Phân tích
  FE->>LS: tự lưu bản trước, lưu cvorig
  FE->>FE: nhận diện, chấm điểm hồ sơ gốc
  FE-->>ND: báo cáo và đối chiếu
```

**Trình tự WF-004**

```mermaid
sequenceDiagram
  actor ND as Ứng viên
  ND->>FE: điền công ty, vị trí, người nhận
  FE->>FE: soạn thư, đơn, email, điền biến
  FE-->>ND: xem từng tài liệu
  ND->>FE: tải gói ZIP
  FE->>TV: dùng JSZip
  FE-->>ND: tệp ZIP
```


## 11. Logic nghiệp vụ

Mỗi dòng là một ca kiểm thử tự động: quy tắc và code không thể lệch nhau.

| Ca | Quy tắc | Đầu vào | Kết quả đúng | Kết quả |
| --- | --- | --- | --- | --- |
| KT-001 | QT-001: Tổng điểm = làm tròn tổng của (trọng số nhóm × điểm nhóm). N… | Mẫu Marketing, mẫu Cổ điển, một cột, không ảnh, cỡ chữ 13,5, khoảng cách 16 | 98 | Đạt |
| KT-002 | QT-001 | Như KT-001 và thêm "[điền thêm]" vào Tóm tắt | 60 (trần vì còn ô giữ chỗ) | Đạt |
| KT-003 | QT-001 | CV trống (chỉ họ tên và bốn mục bật, không nội dung) | 55 | Đạt |
| KT-004 | QT-001 | Như KT-001 nhưng đổi sang mẫu Hai cột | 89 | Đạt |
| KT-005 | QT-002: Gạch đầu dòng ở Kinh nghiệm và Dự án: ít nhất 60% có chữ số,… | "Tăng doanh thu 45%" | Có số, mở bằng động từ | Đạt |
| KT-006 | QT-002 | "Phụ trách chạy quảng cáo cho công ty" | Không số, không mở bằng động từ trong danh sách (Phụ trách không có trong danh sách) | Đạt |
| KT-007 | QT-002 | "Chăm sóc 12 bệnh nhân" | Có số, mở bằng động từ | Đạt |
| KT-008 | QT-003: Giới hạn từng mục: Tóm tắt 150 đến 500 ký tự (dưới 150 cảnh … | Tóm tắt 100 ký tự | Cảnh báo "100/500 ký tự (nên 150–500)" | Đạt |
| KT-009 | QT-003 | Tóm tắt 501 ký tự | Vượt chuẩn | Đạt |
| KT-010 | QT-003 | Kỹ năng: 5 mục / 16 mục | Cảnh báo / Vượt chuẩn | Đạt |
| KT-011 | QT-003 | Một vị trí Kinh nghiệm có 7 ý | Vượt chuẩn, điểm mẫu Marketing giảm từ 98 xuống 91 | Đạt |
| KT-012 | QT-004: CV tối đa 2 trang A4 (mỗi trang 1122 px ở bề rộng 794 px). M… | Mẫu Marketing đầy đủ 11 mục, cỡ chữ 13,5 | 2 trang | Đạt |
| KT-013 | QT-004 | Mẫu Thiết kế (Hai cột) đầy đủ | 1 trang | Đạt |
| KT-014 | QT-005: Cỡ chữ chuẩn 12 đến 14 px, khoảng cách mục chuẩn 12 đến 20 p… | Cỡ chữ 11, các thứ khác như KT-001 | 95 (mất tiêu chí cỡ chữ ở nhóm Trình bày) | Đạt |
| KT-015 | QT-005 | Cỡ chữ 13,5, khoảng cách 16 | Dòng cảnh báo: "Cỡ chữ và khoảng cách nằm trong chuẩn" | Đạt |
| KT-016 | QT-006: Số năm kinh nghiệm = năm hiện tại trừ năm bắt đầu sớm nhất t… | Kinh nghiệm bắt đầu 03/2022, năm hiện tại 2026 | 4 năm, thứ tự chuẩn Kinh nghiệm trước Học vấn | Đạt |
| KT-017 | QT-006 | Kinh nghiệm bắt đầu 2025, năm hiện tại 2026 | 1 năm, thứ tự chuẩn Học vấn trước Kinh nghiệm | Đạt |
| KT-018 | QT-007: Thị trường Việt Nam: 8 tài liệu, có ảnh. Mỹ, Canada, Anh, Úc… | Thị trường Việt Nam | 8 tài liệu, CV có ảnh | Đạt |
| KT-019 | QT-007 | Thị trường Mỹ, Canada, Anh, Úc | 6 tài liệu, CV không ảnh | Đạt |
| KT-020 | QT-007 | Thị trường Đức, Pháp, EU | 6 tài liệu, CV có ảnh | Đạt |
| KT-021 | QT-008: Hồ sơ đã lưu tối đa 10, hồ sơ mới nhất đứng đầu, quá 10 thì … | Lưu liên tiếp 12 hồ sơ P0 đến P11 | Còn 10 hồ sơ, đầu danh sách là P11 | Đạt |
| KT-022 | QT-009: Nhập CV: văn bản dưới 80 ký tự bị từ chối. Dòng đầu là họ tê… | Văn bản 79 ký tự | "Nội dung quá ngắn, hãy chọn file hoặc dán toàn bộ CV." | Đạt |
| KT-023 | QT-009 | Văn bản có tên "Nguyễn Văn B", mục KINH NGHIỆM LÀM VIỆC với công ty ABC, 2019 - nay, một gạch đầu dòng | Họ tên "Nguyễn Văn B", 1 vị trí: Kế toán tổng hợp tại Công ty ABC, thời gian "2019 - nay" | Đạt |
| KT-024 | QT-010: Xóa dữ liệu (làm trống, xóa sạch, xóa hồ sơ) phải bấm hai lầ… | Bấm "Làm trống CV" một lần | Chưa xóa, hiện nhắc bấm thêm lần nữa | Đạt |
| KT-025 | QT-010 | Bấm lần hai trong vòng 5 giây | Xóa, hiện "Đã làm trống CV, thiết kế được giữ nguyên." | Đạt |
| KT-026 | QT-011: Tên người nhận: để trống thì chào "Bộ phận Tuyển dụng"; có s… | Người nhận "Lan" | "Chào Anh/Chị Lan" | Đạt |
| KT-027 | QT-011 | Người nhận để trống | "Chào Bộ phận Tuyển dụng" | Đạt |
| KT-028 | QT-011 | Người nhận "Chị Lan" | "Chào Chị Lan" | Đạt |
| KT-029 | QT-012: Từ khóa tin tuyển dụng: từ chữ không dấu từ 3 ký tự tính 2 đ… | Tin: "Cần lập trình viên Node.js, PostgreSQL, Docker. Kinh nghiệm Node.js và PostgreSQL, Redis. Docker là lợi thế. Node.js PostgreSQL"; CV mẫu CNTT | Không từ khóa nào dính dấu chấm cuối; "docker" được tính là có trong CV (LOI-005) | Đạt |
| KT-030 | QT-013: Gói ZIP: mỗi dòng "Công ty | Một dòng "Công ty ABC | Kế toán | Đạt |
| KT-031 | QT-013 | Không có dòng nào, Công ty và Vị trí cùng để trống | "Hãy nhập ít nhất một dòng công ty hoặc điền Công ty và Vị trí." | Đạt |
| KT-032 | QT-014: Tên tệp tải về = họ tên bỏ dấu, nối bằng gạch dưới, cộng "_C… | Họ tên "Nguyễn Văn An", bản Việt | "Nguyen_Van_An_CV" | Đạt |
| KT-033 | QT-014 | Họ tên "Đỗ Đình Thi" | Code trả "do_dinh_Thi_CV": sai hoa thường, phải là "Do_Dinh_Thi_CV" (LOI-011) | Đạt |

## 12. Giải thuật

### GT-001 Chấm điểm CV

- **Mục đích:** Cho điểm 0 đến 100 theo QT-001, QT-002, QT-003, QT-004, QT-005, QT-006 cho CC-004
- **Đầu vào:** Trạng thái CV đang soạn (cá nhân, mục, thiết kế), số trang, văn bản thuần
- **Đầu ra:** Ba nhóm điểm, điểm tổng, danh sách tiêu chí đạt và không đạt kèm cách sửa, nhận xét từng mục
- **Các bước:**
    1. Dựng văn bản thuần, đếm số trang.
    2. Thu mọi gạch đầu dòng của Kinh nghiệm và Dự án, tính tỷ lệ có số và có động từ.
    3. Với mỗi nhóm, mỗi tiêu chí có trọng số, cộng trọng số tiêu chí đạt.
    4. Điểm nhóm = tổng đạt chia tổng trọng số.
    5. Tổng = làm tròn tổng có trọng số nhóm.
    6. Áp trần theo ô giữ chỗ và số tiêu chí nội dung trượt
- **Trường hợp biên:** Không có gạch đầu dòng thì tiêu chí số liệu và động từ trượt; mục không bật thì bỏ qua; CV trống vẫn trả điểm (55) thay vì lỗi; kinh nghiệm không có năm làm tiêu chí mốc thời gian trượt
- **Độ phức tạp:** Tuyến tính theo độ dài văn bản; chạy lại sau mỗi lần gõ (mọi lần vẽ) và nhân lên khi mô phỏng gợi ý sửa
- **Vị trí code:** `index.html:evalCV` (đã đối chiếu, có trong code)
- **Kiểm thử:** KT-001 Đạt, KT-002 Đạt, KT-003 Đạt, KT-004 Đạt, KT-005 Đạt, KT-006 Đạt, KT-007 Đạt, KT-011 Đạt, KT-014 Đạt

### GT-002 Phân trang A4

- **Mục đích:** Chia CV và tài liệu thành các trang A4 không cắt ngang mục, theo QT-004, cho CC-002
- **Đầu vào:** Cây giao diện của CV hoặc tài liệu đã dựng, bề rộng chuẩn 794 px
- **Đầu ra:** Các khoảng đệm chèn trước mục để mục nhảy sang trang kế, chiều cao tổng là bội số của 1122 px
- **Các bước:**
    1. Đặt phóng về 1.
    2. Với từng khối (tiêu đề cùng khối đầu của mục, từng hàng bảng), tính trang chứa đầu khối.
    3. Nếu đáy khối vượt đáy trang trừ lề dưới và khối nhỏ hơn một trang thì chèn đệm đưa khối xuống đầu trang kế cộng lề trên.
    4. Chiều cao CV làm tròn lên bội số của 1122.
    5. Khôi phục phóng
- **Trường hợp biên:** Khối cao hơn một trang thì để nguyên cho cắt; mẫu hai cột phân trang từng cột; phông tải xong sau đó thì phải chạy lại
- **Độ phức tạp:** Tuyến tính theo số khối; mỗi khối một lần đo bố cục
- **Vị trí code:** `index.html:paginate` (đã đối chiếu, có trong code)
- **Kiểm thử:** KT-012 Đạt, KT-013 Đạt

### GT-003 Nhận diện CV nhập vào

- **Mục đích:** Tách văn bản CV thô thành họ tên, liên hệ và các mục theo QT-009, cho CC-007
- **Đầu vào:** Văn bản thuần từ Word, PDF, OCR hoặc dán, tối thiểu 80 ký tự
- **Đầu ra:** Thông tin cá nhân và các mục (đoạn chữ, thẻ, hoặc danh sách vị trí gồm chức danh, đơn vị, thời gian, mô tả)
- **Các bước:**
    1. Dòng đầu là họ tên, dòng hai là chức danh nếu hợp lệ.
    2. Tìm email, điện thoại, liên kết bằng biểu thức chính quy.
    3. Quét từng dòng ngắn, khớp tên mục chuẩn thì mở mục.
    4. Với mục dạng danh sách: tách vị trí mới khi gặp tiêu đề mới, nhận thời gian bằng mẫu năm, nhận gạch đầu dòng, đổi chỗ chức danh và đơn vị nếu đảo.
    5. Mục có nội dung thì bật
- **Trường hợp biên:** Ký hiệu đầu dòng lạ từ Word và PDF; dòng bị ngắt giữa câu được nối lại; tiêu đề tiếng Anh cũng nhận; tên mục không chuẩn thì nội dung bị bỏ qua
- **Độ phức tạp:** Tuyến tính theo số dòng
- **Vị trí code:** `index.html:heur` (đã đối chiếu, có trong code)
- **Kiểm thử:** KT-022 Đạt, KT-023 Đạt

### GT-004 Gợi ý sửa tự động kèm mô phỏng điểm

- **Mục đích:** Liệt kê các sửa an toàn và dự báo điểm trước khi áp dụng, cho CC-005
- **Đầu vào:** Trạng thái CV
- **Đầu ra:** Danh sách sửa (nhãn, mô tả, điểm chênh), điểm dự kiến theo lựa chọn, kết quả áp dụng
- **Các bước:**
    1. Với mỗi loại lỗi có sửa tự động, tạo một đề xuất.
    2. Mô phỏng: sao chép trạng thái, áp dụng sửa, chấm lại, lấy chênh lệch so với điểm gốc.
    3. Mặc định chọn các sửa không xóa nội dung và không làm giảm điểm.
    4. Áp dụng: chụp bản trước để hoàn tác, chạy các sửa đã chọn, hiện điểm trước sau
- **Trường hợp biên:** Sửa chèn ô giữ chỗ làm điểm giảm (ví dụ -23) nên mặc định không chọn; không còn sửa nào thì hiện "Đã tối ưu"
- **Độ phức tạp:** Mỗi đề xuất tốn một lần chấm điểm và một lần vẽ, khoảng 15 đề xuất
- **Vị trí code:** `index.html:FXS` (đã đối chiếu, có trong code)
- **Kiểm thử:** KT-001 Đạt, KT-002 Đạt, KT-004 Đạt

### GT-005 So khớp từ khóa tin tuyển dụng

- **Mục đích:** Tìm từ khóa quan trọng của tin tuyển dụng chưa có trong CV theo QT-012, cho CC-012
- **Đầu vào:** Văn bản tin tuyển dụng, văn bản CV
- **Đầu ra:** Danh sách từ khóa, nhóm có trong CV, nhóm còn thiếu
- **Các bước:**
    1. Tách từ bằng chữ, số và ký hiệu + # .
    2. Từ không dấu từ 3 ký tự, không thuộc danh sách từ bỏ qua, tính 2 điểm; cặp liền kề tính 1 điểm.
    3. Giữ từ từ 2 điểm, 25 từ cao nhất.
    4. Đối chiếu chuỗi con với văn bản CV
- **Trường hợp biên:** Từ dính dấu chấm cuối câu bị coi là từ khác (LOI-005); mảnh tiếng Việt không dấu như "kinh" thành từ khóa; tin quá ngắn thì "chưa đủ dữ liệu"
- **Độ phức tạp:** Tuyến tính theo độ dài tin
- **Vị trí code:** `index.html:jdMatch` (đã đối chiếu, có trong code)
- **Kiểm thử:** KT-029 Đạt

### GT-006 Soạn thư và điền biến

- **Mục đích:** Sinh thư xin việc, email, đơn xin việc có tên công ty, vị trí, người nhận theo QT-011, cho CC-010
- **Đầu vào:** CV, ba câu chuyện, giọng thư, thông tin ứng tuyển, ngôn ngữ
- **Đầu ra:** Văn bản thư, email, đơn
- **Các bước:**
    1. Lấy tối đa 3 gạch đầu dòng có số liệu đứng đầu.
    2. Ghép khung thư theo giọng và ngôn ngữ; chỗ chưa có thì chèn ô giữ chỗ.
    3. Thay biến công ty, vị trí, người nhận
- **Trường hợp biên:** Không có câu chuyện thì ô giữ chỗ; bản Anh khi CV chưa có bản Anh thì ô giữ chỗ; người nhận đã có đại từ
- **Độ phức tạp:** Tuyến tính theo độ dài thư
- **Vị trí code:** `index.html:defLetter` (đã đối chiếu, có trong code)
- **Kiểm thử:** KT-026 Đạt, KT-027 Đạt, KT-028 Đạt

### GT-007 Dựng tệp Word

- **Mục đích:** Tạo tệp .docx từ CV và tài liệu, cho CC-009 và CC-011
- **Đầu vào:** Trạng thái CV, ảnh thẻ nếu có
- **Đầu ra:** Tệp .docx (một gói nén chứa phần văn bản và ảnh)
- **Các bước:**
    1. Dựng đoạn văn bản từng mục bằng phông Arial.
    2. Nếu có ảnh thì cắt 3x4 thành JPEG.
    3. Ghi các phần tệp, nén bằng JSZip
- **Trường hợp biên:** Không nạp được JSZip thì lỗi ("Không tạo được file Word"); ảnh mẫu không đưa vào
- **Độ phức tạp:** Tuyến tính theo nội dung
- **Vị trí code:** `index.html:docxBlob` (đã đối chiếu, có trong code)
- **Kiểm thử:** KT-032 Đạt


## 13. Kiểm thử

### 13.1 Kế hoạch và kết quả đo theo từng mức

| Mức | Phạm vi | Công cụ | Tiêu chí đạt | Kết quả đo |
| --- | --- | --- | --- | --- |
| Đơn vị | Hàm xử lý thuần: evalCV, secLim, expYears, orderOk, heur, parseItems, jdMatch, fill, slug; theo QT-001 đến QT-014 | Trình duyệt tự động chạy hàm trong trang | 100% đạt; phủ hàm xử lý từ 80% | 106/106 → Đạt; 78.8% → Đạt |
| Tích hợp | Không có CSDL hay API; thay bằng chuỗi thao tác đầu cuối: nhập, lưu localStorage, mở lại, xuất | Trình duyệt tự động | 100% đạt | 106/106 → Đạt |
| Giao diện | Mở từng MH, 5 trạng thái, 3 cỡ màn hình 360, 768, 1280 px, sáng và tối | Trình duyệt tự động | Mọi MH mở được, không lỗi trong console | Chỉ thử Chrome (Chromium); Firefox, WebKit không tải được ở môi trường này; Edge chưa thử → Không đạt |
| Hiệu năng | Thời gian vẽ lại và chấm điểm sau mỗi lần gõ với CV 2 trang | Đo bằng trình duyệt | 95% lần dưới 300 ms | 16 ms → Đạt |
| Bảo mật | Chèn mã qua tên, ảnh, tệp Json; thư viện bên ngoài; bí mật trong code | Ca kiểm thử và quét mã | 0 lỗi mức cao | thư viện: Đạt; quét code: 0 lỗi mức cao/trung bình; test bảo mật: 12/12 đạt → Đạt; 0 → Đạt |
| Sao lưu | Lưu Json, mở lại, so sánh dữ liệu; đầy bộ nhớ localStorage | Ca kiểm thử | Dữ liệu sau khi mở lại giống ban đầu | 3/3 bước thành công, khôi phục 0.0 phút → Đạt |
| UAT | Kịch bản Must: soạn CV, chấm điểm, xuất PDF và Word, lưu và mở hồ sơ, xóa dữ liệu | Phiếu UAT | 100% Must đạt, chủ dự án chấp nhận | 18/18 việc đạt; người thử: ciro4c → Đạt |

### 13.2 Truy vết việc cần làm → yêu cầu → câu chuyện → kết quả test

| JTBD | YC | Yêu cầu | Ưu tiên | Câu chuyện | Kết quả test |
| --- | --- | --- | --- | --- | --- |
| JB-001 | YC-001 | Soạn thông tin cá nhân và 11 mục nội dung, bật tắt, đổi thứ tự, thêm xóa mục | Must | CC-001 | CC-001: 6/6 Đạt (LOI-007 đã sửa) |
| JB-001 | YC-002 | Xem trước khổ A4 đúng như bản in, có phân trang, phóng to thu nhỏ | Must | CC-002 | CC-002: 6/6 Đạt |
| JB-001 | YC-003 | Chọn mẫu, màu, phông chữ, cỡ chữ, khoảng cách và thiết kế theo ngành | Should | CC-003 | CC-003: 5/5 Đạt (LOI-008 đã sửa) |
| JB-002 | YC-004 | Chấm điểm CV 0 đến 100 theo ba nhóm, nêu lỗi xếp theo mức ảnh hưởng | Must | CC-004 | CC-004: 16/16 Đạt (LOI-009 đã sửa) |
| JB-002 | YC-005 | Gợi ý sửa tự động kèm điểm dự kiến; sửa tay từng ý yếu | Should | CC-005 | CC-005: 6/6 Đạt |
| JB-005 | YC-006 | Tạo bản tiếng Anh, chuyển qua lại với bản tiếng Việt, mẫu Resume theo ngành | Should | CC-006 | CC-006: 5/5 Đạt |
| JB-003 | YC-007 | Nhập CV từ Word, PDF (kể cả bản quét), ảnh, văn bản dán; chấm điểm hồ sơ gốc; đối chiếu cạnh nhau | Should | CC-007 | CC-007: 6/6 Đạt |
| JB-006 | YC-008 | Lưu tối đa 10 hồ sơ, mở lại, xóa; hoàn tác lần thay đổi lớn gần nhất | Must | CC-008 | CC-008: 6/6 Đạt |
| JB-001 | YC-009 | Xuất CV: PDF chữ thật, Word, PDF ảnh màu, PDF ảnh đen trắng, Html, Txt, Json; mở lại Json | Must | CC-009 | CC-009: 13/13 Đạt (LOI-001, LOI-004, LOI-011 đã sửa) |
| JB-004 | YC-010 | Soạn thư xin việc, đơn xin việc, sơ yếu lý lịch, danh sách tham chiếu, email ứng tuyển, email cảm ơn, danh mục giấy tờ; ba thị trường | Should | CC-010 | CC-010: 9/9 Đạt (LOI-006 đã sửa) |
| JB-004 | YC-011 | Tải gói ZIP cho nhiều công ty cùng lúc | Could | CC-011 | CC-011: 7/7 Đạt |
| JB-002 | YC-012 | So khớp từ khóa tin tuyển dụng với CV | Could | CC-012 | CC-012: 5/5 Đạt (LOI-005 đã sửa) |
| JB-001 | YC-013 | Thêm, cắt, xóa ảnh thẻ; tự lấy ảnh từ file nhập | Could | CC-013 | CC-013: 6/6 Đạt (LOI-010 đã sửa) |
| JB-006 | YC-014 | Làm trống CV, xóa sạch dữ liệu, có xác nhận | Must | CC-014 | CC-014: 8/8 Đạt (LOI-012 đã sửa) |

## 14. Bảo mật, vận hành, cấu hình

### 14.1 Bảo mật

| Mục | Thiết kế | Kiểm bằng | Kết quả |
| --- | --- | --- | --- |
| Lưu bí mật | Không có bí mật hay khóa trong code | Quét bí mật tự động | – |
| Dữ liệu cá nhân | Họ tên, điện thoại, email, ảnh, số căn cước trong localStorage, không mã hóa; xóa bằng nút Xóa sạch; không gửi đi | Ca kiểm KT-070 (không có yêu cầu mạng nào, PC-01); kiểm tay xóa dữ liệu trong UAT | KT-070 Đạt |
| Nhật ký thao tác | Không có | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt | KT-070 Đạt |
| Tấn công phổ biến | Hàm esc thoát cả dấu nháy đơn và ảnh đi qua esc (LOI-002); bản phát hành mang sẵn thư viện, mã băm SHA-256 từng thư viện ghi ở dist/thu-vien.sha256; pdf.js tắt eval phông chữ (PTD-004); chưa có chính sách nội dung (CSP), tồn dư chấp nhận vì thư viện chạy từ Blob nội bộ | Ca kiểm KT-038, KT-039, KT-045, KT-046; công cụ quét thư viện | KT-038 Đạt, KT-039 Đạt, KT-045 Đạt, KT-046 Đạt |

### 14.2 Vận hành

| Mục | Thiết kế |
| --- | --- |
| Nơi chạy | Trình duyệt người dùng; mở trực tiếp file hoặc từ host tĩnh (chờ CH-05) |
| Tên miền và HTTPS | Chưa có; nếu đặt lên host tĩnh thì dùng HTTPS của nền tảng host |
| Sao lưu | Không có tự động; người dùng tự bấm Lưu dữ liệu ra file Json |
| Khôi phục | Mở lại tệp Json; mất tối đa phần thay đổi sau lần lưu Json gần nhất |
| Giám sát và cảnh báo | Chưa có |
| Ghi log | Chưa có, không ghi gì ra ngoài trình duyệt |
| Triển khai và lùi bản | Chép file index.html lên nơi chạy; lùi bản bằng cách chép lại bản trước (chưa có quy trình) |
| Chi phí hằng tháng | 0 đồng nếu dùng host tĩnh miễn phí; chưa có tên miền riêng |

### 14.3 Cấu hình (biến môi trường), đối chiếu code

| Biến | Dùng để | Bí mật | Giá trị mẫu | Đối chiếu |
| --- | --- | --- | --- | --- |
| CVB_FILE | Đường dẫn tệp HTML mà test và công cụ chụp giao diện mở (mặc định index.html trong source) | Không | dist/index.html | Code đọc ở tools/chup-giao-dien.mjs:22 |
| CHROME_PATH | Đường dẫn Chrome dùng khi kiểm thử (mặc định /usr/bin/google-chrome) | Không | /usr/bin/google-chrome | Code đọc ở tools/chup-giao-dien.mjs:26 |

## 15. Chất lượng cuối

| Tiêu chí | Chỉ tiêu | Đo được | Kết quả |
| --- | --- | --- | --- |
| Kiểm thử tự động | 100% đạt | 106/106 | Đạt |
| Kiểm tra code | 0 lỗi | 0 lỗi | Đạt |
| Lỗ hổng thư viện | 0 mức cao | 0 | Đạt |
| Dọn code | 0 mục chặn, 0 bí mật | 0 chặn, 44 cảnh báo | Đạt |
| Độ phủ code | Từ 60% | 78.8% | Đạt |
| Hiệu năng (PC-HN) | 95% dưới 500 ms ở tải dự kiến | 16 ms | Đạt |
| Bảo mật (PC-BM) | 0 lỗ hổng mức cao; đạt danh mục OWASP cơ bản | thư viện: Đạt; quét code: 0 lỗi mức cao/trung bình; test bảo mật: 12/12 đạt | Đạt |
| Sao lưu (PC-SL) | Khôi phục trong 4 giờ | 3/3 bước thành công, khôi phục 0.0 phút | Đạt |
| Trình duyệt (PC-TD) | Chrome, Edge, Safari, Firefox | Chỉ thử Chrome (Chromium); Firefox, WebKit không tải được ở môi trường này; Edge chưa thử | Không đạt |
| Riêng tư (PC-01) | Dữ liệu CV chỉ nằm trong trình duyệt, không gửi đi; ngoại lệ duy nhất là tải thư viện, phông chữ, dữ liệu nhận dạng chữ từ mạng (xem Tích hợp) | 14/14 ca KT-070 đạt | Đạt |
| Chạy khi mất mạng (PC-02) | Bản phát hành mang sẵn JSZip, pdf.js, html2canvas, jsPDF: Word, ZIP, nhập PDF, PDF ảnh chạy khi mất mạng; ngoại lệ: nhận dạng chữ (OCR) cho PDF quét và ảnh cần tải bộ Tesseract và dữ liệu tiếng Việt, phông chữ trang rơi về phông hệ thống | 3/3 ca KT-044 đến KT-046 đạt | Đạt |
| Hiệu năng gõ (PC-03) | Mỗi lần gõ vẽ lại CV và chấm lại điểm; chỉ tiêu 95% lần dưới 300 ms với CV 2 trang | p95 16 ms (60 lần gõ) | Đạt |
| Trình duyệt và màn hình (PC-04) | Chrome, Edge bản mới; kiểm ở 360, 768, 1280 px; chế độ sáng và tối | Chrome: 7 màn hình × 3 cỡ, 0 lỗi trang; Edge chưa thử | Không đạt |
| Dung lượng lưu (PC-05) | Ảnh và trang hồ sơ gốc lưu trong localStorage (khoảng 5 MB); đầy thì báo "Không lưu được vì bộ nhớ trình duyệt đã đầy." | 1/1 ca KT-076 đạt | Đạt |
| Chất lượng mã (PC-06) | Kiểm tra code (ESLint) 0 lỗi; độ phủ mã ứng dụng đo bằng Chrome từ 60%; kiểm thử tự động đạt 100%; 0 lỗ hổng thư viện mức cao | 0 lỗi; 78.8%; 106/106; 0 | Đạt |
| UAT | 100% kịch bản Must | 18/18 việc đạt; người thử: ciro4c | Đạt |
| Lỗi S1, S2 còn mở | 0 | 0 | Đạt |
| Tài liệu bàn giao | Mô tả sản phẩm, hướng dẫn sử dụng, hướng dẫn vận hành; không còn chỗ trống | 3/3 đủ | Đạt |
| Điểm mẫu theo ngành | Tối thiểu 85 | 89 | Đạt |
| Giấy phép | LICENSE đúng giấy phép đã chọn; không thư viện copyleft mạnh; mọi thư viện rõ giấy phép | Apache-2.0, chủ bản quyền THEVANCORP 1801808400; 4 thư viện, copyleft mạnh 1, copyleft yếu 0, chưa rõ 0 | Không đạt |

- Thay đổi sau chốt đầu tiên: Không có
- Lỗi còn mở: Không có
- Triển khai: Chưa triển khai
- Bằng chứng gốc do công cụ sinh, gắn commit `26cbc0c`, trong gói bằng chứng ở trên.

## 16. Tiếp nhận và cải tạo

Nhận code tại commit `7520db9` (03/12/2026, tác giả trước: tiep-nhan). Từ mốc đến v1.0.0: 25 commit, 395 file thay đổi, 28000 dòng thêm, 46 dòng xóa. Chi tiết từng commit: phụ lục kỹ thuật mục 6.

**Chất lượng trước và sau**

| Tiêu chí | Lúc tiếp nhận | Bản v1.0.0 |
| --- | --- | --- |
| Kiểm thử tự động | Chưa có bằng chứng | 106/106 (Đạt) |
| Độ phủ code | Chưa có bằng chứng | 78.8% (Đạt) |
| Kiểm tra code | 0 lỗi (Đạt) | 0 lỗi (Đạt) |
| Lỗ hổng thư viện | Chưa có bằng chứng | 0 (Đạt) |
| Dọn code | 1 chặn, 1 cảnh báo (Không đạt) | 0 chặn, 44 cảnh báo (Đạt) |

**Vấn đề phát hiện khi tiếp nhận và cách xử lý**

| Mã | Mức | Vấn đề | Cách xử lý | Trạng thái |
| --- | --- | --- | --- | --- |
| LOI-001 | S2 | Tải Txt, Html, Json, Word chỉ chạy khi có đối tượng lưu tệp của môi trường nhúng; ngoài đó báo "Trình xem này chưa hỗ trợ tải tệp" (hàm exp không dùng đường tải thông thường dl). Đã tái hiện trên Chrome | exp dùng dl cho Txt, Html, Json, Word (commit 5281406) | Đã sửa |
| LOI-002 | S2 | Chèn mã: hàm esc không thoát dấu nháy đơn trong thuộc tính viết bằng nháy đơn (tên hồ sơ, ô thông tin ứng tuyển, ô sơ yếu lý lịch), và ảnh p.photo chèn thẳng vào src. Mở tệp Json hoặc nhập CV có nội dung độc hại thì chạy mã tùy ý. Đã tái hiện cả hai | esc thoát dấu nháy đơn; ảnh qua esc ở mọi src (commit 5281406) | Đã sửa |
| LOI-003 | S3 | JSZip nạp tĩnh từ mạng, thư viện khác nạp khi cần, không có kiểm tra toàn vẹn; mất mạng hoặc bị chặn thì xuất Word, ZIP, nhập PDF, OCR hỏng; lỗi báo chung chung | Dựng bản phát hành nhúng 4 thư viện; OCR vẫn cần mạng (xem PC-02) (commit 5281406) | Đã sửa |
| LOI-004 | S3 | Mở Json thiếu phần thiết kế hoặc mục: gán trạng thái trước khi kiểm, vẽ lỗi, báo "không đúng định dạng" nhưng trạng thái đã hỏng (S.d rỗng), ứng dụng không dùng được cho đến khi xóa dữ liệu. Đã tái hiện | Nhập Json qua normState; sai cấu trúc giữ nguyên CV (commit 5281406) | Đã sửa |
| LOI-005 | S3 | So khớp từ khóa: từ dính dấu chấm cuối câu ("docker.", "redis.") bị báo thiếu dù CV có; mảnh tiếng Việt không dấu ("kinh") thành từ khóa. Đã tái hiện | Bỏ dấu chấm đầu cuối từ khóa; mảnh "kinh" coi là nhiễu nhỏ, giữ (commit 5281406) | Đã sửa |
| LOI-006 | S4 | Hàm expYears khai báo hai lần (bản đầu có tham số CV, bản sau không); bản sau thắng nên thư và email bản ngôn ngữ kia tính năm kinh nghiệm theo CV đang xem. Đã xác nhận bản đang dùng không có tham số | Một expYears nhận CV truyền vào (commit 5281406) | Đã sửa |
| LOI-007 | S4 | Code chết: fromInd bản đầu, expYears bản đầu, paneA, paneD2, paneE2 không được gọi | Gỡ mã chết (commit 5281406) | Đã sửa |
| LOI-008 | S4 | Chuẩn cỡ chữ và khoảng cách không thống nhất giữa các chỗ (cảnh báo dưới 12 hoặc trên 14, khoảng cách dưới 10 hoặc trên 24; nút đưa về chuẩn kẹp 12,5 đến 14 và 12 đến 20; chữ hướng dẫn 12 đến 14, 12 đến 20) | Chuẩn duy nhất 12-14 px, 12-20 px (commit 5281406) | Đã sửa |
| LOI-009 | S2 | Chưa có test tự động nào; chấm điểm, nhận diện, xuất tệp không có lưới an toàn | 36 ca test trên Chrome thật (commit 5281406) | Đã sửa |
| LOI-010 | S4 | Lớp CSS .ph của tiêu đề khung trùng với ảnh thẻ trong CV (img.ph): ảnh bị display flex và lề dưới 16 px, lề trái 2 px không chủ ý | Đổi lớp tiêu đề thành phd (commit 5281406) | Đã sửa |
| LOI-011 | S4 | Tên tệp: chữ Đ bị đổi thành "d" thường ("Đỗ Đình Thi" thành "do_dinh_Thi"). Đã tái hiện | Chữ Đ đổi thành D trước khi bỏ dấu (commit 5281406) | Đã sửa |

Quy tắc dựng lại từ code: QT-001 (suy ra từ index.html:evalCV, cần xác nhận); QT-002 (suy ra từ index.html:evalCV, isVerb, cần xác nhận); QT-003 (suy ra từ index.html:secLim, cần xác nhận); QT-004 (suy ra từ index.html:paginate, cần xác nhận); QT-006 (suy ra từ index.html:expYears, stdOrd, cần xác nhận); QT-007 (suy ra từ index.html:DKEYS, showPhoto, cần xác nhận); QT-008 (suy ra từ index.html:saveProf, autoPrev, cần xác nhận); QT-009 (suy ra từ index.html:doImport, heur, cần xác nhận); QT-010 (suy ra từ index.html:confirmClr, cần xác nhận); QT-011 (suy ra từ index.html:fill, cần xác nhận); QT-014 (suy ra từ index.html:slug, exp, cần xác nhận (xem LOI-011)).

## Ký nghiệm thu

| Vai trò | Họ tên | Chữ ký | Ngày |
| --- | --- | --- | --- |
| Chủ dự án | ciro4c | | |
| Khách hàng | Không áp dụng | | |
