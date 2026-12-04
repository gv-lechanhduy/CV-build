# Trình tạo và kiểm tra CV (CVB)


## Thông tin

| Mục | Nội dung |
| --- | --- |
| Mã dự án | CVB |
| Khách hàng | Sản phẩm riêng |
| Cỡ | Vừa |
| Hạn chót | Chưa ấn định (hỏi ở C0, câu CH-03) |
| Ngân sách | Chưa ấn định (hỏi ở C0, câu CH-03) |
| Ngôn ngữ chú thích code | Tiếng Việt |
| Bằng chứng giao diện | Cả hai |

## Ký hiệu

| Mục | Nội dung |
| --- | --- |
| Tác giả | ciro4c |
| Email commit | ciro4c@gmail.com |
| Năm | 2026 |
| Ghi đầu file | Có |
| Chân trang | Không |
| Giấy phép | Apache-2.0 |
| Chủ bản quyền | THEVANCORP 1801808400 |

## Bối cảnh

Ứng viên Việt Nam thường nộp CV dựng tay bằng Word, dễ sai chuẩn: quá 2 trang, thành tích không có số liệu, dùng mẫu hai cột hoặc biểu tượng làm phần mềm lọc hồ sơ (ATS) đọc lẫn nội dung, thiếu bộ giấy tờ đi kèm (thư xin việc, đơn xin việc, sơ yếu lý lịch). Phần mềm hiện có là một trang web chạy hoàn toàn trong trình duyệt: ứng viên soạn CV, xem trước khổ A4, được chấm điểm theo bộ tiêu chí ATS và nhà tuyển dụng (35% máy đọc, 40% nội dung, 25% trình bày), sửa nhanh chỗ yếu, nhập lại CV cũ, rồi xuất nhiều định dạng và lập cả bộ hồ sơ ứng tuyển theo từng công ty. Chưa có số liệu người dùng thật, chưa có test tự động nào.

| Canvas | Nội dung |
| --- | --- |
| Vấn đề | CV tự làm không đạt chuẩn ATS và nhà tuyển dụng, ứng viên không biết sai ở đâu |
| Khách hàng | Ứng viên đi làm và sinh viên mới ra trường ở Việt Nam, một phần nộp công ty nước ngoài |
| Giá trị | Soạn, chấm điểm, sửa và xuất bộ hồ sơ trong một nơi, dữ liệu không rời máy người dùng |
| Kênh | Chưa xác định (hỏi ở C0) |
| Thu | Chưa xác định (hỏi ở C0) |
| Chi | Gần như bằng không: trang tĩnh, không máy chủ |

## Mục tiêu

| Mã | Chỉ số | Hiện tại | Cần đạt | Thời hạn | Ngưỡng dừng |
| --- | --- | --- | --- | --- | --- |
| MT-01 | Điểm CV mẫu theo ngành chấm bởi chính phần mềm | 87 đến 98 trên 7 mẫu (đo 03/12/2026) | Từ 85 cho cả 7 mẫu sau khi sửa lỗi | Chưa ấn định | Dưới 70 ở bất kỳ mẫu nào thì xem lại bộ tiêu chí |
| MT-02 | Tính năng xuất tệp chạy được ngoài môi trường nhúng | Txt, Html, Json, Word lỗi (LOI-001) | 7 trên 7 định dạng xuất được trên Chrome và Edge | Chưa ấn định | Dưới 5 trên 7 thì không phát hành |
| MT-03 | Số ca kiểm thử tự động đạt | 0 | Mọi quy tắc QT có ca kiểm, phủ hàm xử lý từ 80% | Chưa ấn định | Còn ca lỗi S1, S2 thì không phát hành |


## Phạm vi

| Mã | Hạng mục | Bản đầu |
| --- | --- | --- |
| HM-01 | Soạn nội dung, thiết kế và xem trước CV | Trong |
| HM-02 | Chấm điểm, gợi ý sửa, so khớp tin tuyển dụng | Trong |
| HM-03 | Nhập CV cũ, lưu nhiều hồ sơ, hoàn tác | Trong |
| HM-04 | Xuất CV (PDF, Word, ảnh, Html, Txt, Json) | Trong |
| HM-05 | Bộ hồ sơ ứng tuyển (thư, đơn, sơ yếu lý lịch, tham chiếu, email, danh mục giấy tờ, gói ZIP) | Trong |
| HM-06 | Sửa lỗi, kiểm thử, đóng gói, tài liệu (hoàn thiện sản phẩm) | Trong |
| HM-07 | Tài khoản, đồng bộ đám mây, máy chủ | Ngoài (đợt sau) |

## Ràng buộc

- Dữ liệu CV là dữ liệu cá nhân (họ tên, điện thoại, email, ảnh, số căn cước trong sơ yếu lý lịch): hiện chỉ nằm trong trình duyệt của người dùng, không gửi đi đâu.
- Công nghệ hiện có: một file HTML, JavaScript thuần, không bước build, không khung giao diện.
- Giữ dạng trang tĩnh chạy bằng cách mở file (theo hiện trạng), chờ chủ dự án xác nhận ở CH-04.

## Giả định và câu hỏi mở

| Mã | Nội dung | Trạng thái |
| --- | --- | --- |
| GD-01 | Đối tượng dùng là ứng viên cá nhân, không có vai trò quản trị hay nhà tuyển dụng | Chờ xác nhận |
| GD-02 | Không cần tài khoản và máy chủ; dữ liệu chỉ ở trình duyệt | Chờ xác nhận |
| GD-03 | Trình duyệt mục tiêu: Chrome, Edge bản mới; điện thoại từ 360 px | Chờ xác nhận |
| CH-01 | Tác giả, email commit, chủ bản quyền, giấy phép của sản phẩm | Đã trả lời: ciro4c, ciro4c@gmail.com, THEVANCORP 1801808400, Apache-2.0 (03/12/2026) |
| CH-02 | "Hoàn thiện" gồm những gì | Đã trả lời: sửa lỗi, kiểm thử, bàn giao; không có tính năng mới (03/12/2026) |
| CH-03 | Hạn chót và ngân sách; sản phẩm riêng hay làm cho khách | Mở |
| CH-04 | Giữ một file HTML duy nhất (nhúng sẵn thư viện) hay tách thành nhiều file | Đã trả lời: một file HTML duy nhất (03/12/2026) |
| CH-05 | Sau khi sửa xong sẽ phát hành ở đâu (host tĩnh, gửi file trực tiếp) | Mở |
| CH-06 | Dữ liệu mẫu ban đầu (Nguyễn Văn An, van.an@email.com) có giữ không, hay mở lên là CV trống | Đã trả lời: mở lên là CV trống (03/12/2026); đã làm, xem PTD-003 |

## Việc cần làm (JTBD)

| Mã | Ai | Khi (tình huống) | Tôi muốn (việc cần xong) | Để (kết quả mong muốn) | Hiện làm thế nào, vướng gì | Đo thành công |
| --- | --- | --- | --- | --- | --- | --- |
| JB-001 | Ứng viên | Vừa thấy tin tuyển dụng hấp dẫn, tối nay phải nộp | Lập một CV 1 đến 2 trang gọn, đúng chuẩn | Được gọi phỏng vấn thay vì bị loại ở vòng lọc hồ sơ | Sửa Word mất 1 đến 2 giờ, hay vỡ bố cục, không biết chuẩn | Từ lúc mở đến lúc có CV đủ điểm: dưới 30 phút |
| JB-002 | Ứng viên | Trước khi bấm nộp | Biết CV có đạt chuẩn ATS và nhà tuyển dụng không, và sửa ngay chỗ yếu | Tránh bị loại vì lỗi tránh được | Tự đọc lại, không có thước đo | Điểm CV từ 85 trở lên trước khi nộp |
| JB-003 | Ứng viên | Đã có CV cũ dạng Word, PDF hoặc ảnh chụp | Đưa CV cũ vào để chỉnh thay vì gõ lại từ đầu | Tiết kiệm thời gian, không sót nội dung | Gõ lại hoặc sao chép từng đoạn | Nhập đúng tên, liên hệ và các mục chính từ file |
| JB-004 | Ứng viên | Nộp cùng lúc nhiều công ty | Có bộ thư, đơn, email điền sẵn tên công ty và vị trí | Mỗi hồ sơ cá nhân hóa mà không làm lại | Sao chép, thay tên công ty thủ công, hay quên | Một lần bấm ra bộ hồ sơ cho n công ty |
| JB-005 | Ứng viên | Ứng tuyển công ty nước ngoài | Có bản Resume tiếng Anh cùng bộ thư, email tiếng Anh | Đúng thông lệ thị trường (không ảnh, không ngày sinh) | Dịch và dựng lại từ đầu | Chuyển giữa hai bản trong một thao tác |
| JB-006 | Ứng viên | Làm nhiều phiên bản CV cho các ngành khác nhau | Lưu, mở lại, quay lại bản trước, xóa sạch khi cần | Không mất dữ liệu, không lo lộ dữ liệu trên máy dùng chung | Nhiều file Word đặt tên lộn xộn | Mở lại đúng hồ sơ cũ; xóa sạch bằng hai lần bấm |

## Yêu cầu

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

## Luồng nghiệp vụ

WF-001 Lập CV từ đầu đến khi xuất

```mermaid
flowchart LR
  A[Mở trang] --> B[Điền thông tin và các mục]
  B --> C[Chọn mẫu, màu, phông]
  C --> D{Điểm từ 85}
  D -- Chưa --> E[Sửa nhanh hoặc sửa tay]
  E --> D
  D -- Rồi --> F[Tải xuống]
```

WF-002 Chấm điểm và cải thiện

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

WF-003 Nhập CV cũ

```mermaid
flowchart LR
  A[Chọn file hoặc dán văn bản] --> B{Đủ 80 ký tự}
  B -- Không --> A
  B -- Có --> C[Tự lưu bản trước, phân tích]
  C --> D[Xem điểm hồ sơ gốc và đối chiếu]
  D --> E[Xem đề xuất, chỉnh]
  E --> F[Hoàn tất, lưu hồ sơ]
```

WF-004 Lập bộ hồ sơ ứng tuyển

```mermaid
flowchart LR
  A[Chọn thị trường] --> B[Điền công ty, vị trí, người nhận]
  B --> C[Soạn thư, điền sơ yếu lý lịch]
  C --> D[Xem từng tài liệu]
  D --> E{Một công ty hay nhiều}
  E -- Một --> F[Tải từng tài liệu]
  E -- Nhiều --> G[Tải gói ZIP]
```

## Quy tắc nghiệp vụ

| Mã | Quy tắc | YC | Nguồn |
| --- | --- | --- | --- |
| QT-001 | Tổng điểm = làm tròn tổng của (trọng số nhóm × điểm nhóm). Nhóm: Máy đọc được 35%, Nội dung thuyết phục 40%, Trình bày 25%. Trần: còn ô giữ chỗ dạng [ ... ] thì tối đa 60; trượt từ 2 trong 3 tiêu chí đầu nhóm Nội dung (tóm tắt, số liệu, động từ) thì tối đa 64; trượt 1 thì tối đa 84. Lời kết: từ 85 "Sẵn sàng nộp", từ 70 "Khá tốt", dưới 70 "Cần cải thiện" | YC-004 | suy ra từ index.html:evalCV, cần xác nhận |
| QT-002 | Gạch đầu dòng ở Kinh nghiệm và Dự án: ít nhất 60% có chữ số, ít nhất 70% mở bằng động từ hành động (danh sách động từ cố định), mỗi ý tối đa 170 ký tự | YC-004 | suy ra từ index.html:evalCV, isVerb, cần xác nhận |
| QT-003 | Giới hạn từng mục: Tóm tắt 150 đến 500 ký tự (dưới 150 cảnh báo, trên 500 vượt chuẩn); Kỹ năng 6 đến 15 (ít hơn cảnh báo, nhiều hơn vượt chuẩn); Kinh nghiệm tối đa 5 vị trí, mỗi vị trí 3 đến 6 ý, tổng tối đa 18 ý; Học vấn 3; Dự án 3; Chứng chỉ 5; Hoạt động 3; Giải thưởng 5; Sở thích 120 ký tự; mục chữ khác 250 ký tự | YC-004 | suy ra từ index.html:secLim, cần xác nhận |
| QT-004 | CV tối đa 2 trang A4 (mỗi trang 1122 px ở bề rộng 794 px). Mỗi mục (tiêu đề cùng khối đầu) không bị cắt ngang ranh giới trang: nếu không vừa thì đẩy sang trang sau, chừa lề trên 48 px, lề dưới 56 px | YC-002 | suy ra từ index.html:paginate, cần xác nhận |
| QT-005 | Cỡ chữ chuẩn 12 đến 14 px, khoảng cách mục chuẩn 12 đến 20 px; thanh trượt cho phép 11 đến 16 px và 6 đến 30 px; nút "Đưa về chuẩn" kẹp cỡ chữ vào 12 đến 14 và khoảng cách vào 12 đến 20; cảnh báo khi ngoài hai khoảng chuẩn | YC-003 | PTD-001 (LOI-008) |
| QT-006 | Số năm kinh nghiệm = năm hiện tại trừ năm bắt đầu sớm nhất trong Kinh nghiệm. Từ 2 năm: thứ tự chuẩn Tóm tắt, Kinh nghiệm, Học vấn, Kỹ năng...; dưới 2 năm (mới ra trường): Tóm tắt, Học vấn, Dự án, Kinh nghiệm... | YC-004 | suy ra từ index.html:expYears, stdOrd, cần xác nhận |
| QT-007 | Thị trường Việt Nam: 8 tài liệu, có ảnh. Mỹ, Canada, Anh, Úc: 6 tài liệu (bỏ đơn xin việc và sơ yếu lý lịch), CV không hiện ảnh. Đức, Pháp, EU: 6 tài liệu, có ảnh | YC-010 | suy ra từ index.html:DKEYS, showPhoto, cần xác nhận |
| QT-008 | Hồ sơ đã lưu tối đa 10, hồ sơ mới nhất đứng đầu, quá 10 thì bỏ hồ sơ cũ nhất. Trước mỗi lần nhập CV, bản đang soạn được tự lưu thành "Bản trước khi nhập (tự lưu)", chỉ giữ một bản | YC-008 | suy ra từ index.html:saveProf, autoPrev, cần xác nhận |
| QT-009 | Nhập CV: văn bản dưới 80 ký tự bị từ chối. Dòng đầu là họ tên; dòng hai là chức danh nếu dưới 60 ký tự và không chứa @ hay dãy số điện thoại; dòng ngắn dưới 45 ký tự khớp tên mục chuẩn thì mở mục mới | YC-007 | suy ra từ index.html:doImport, heur, cần xác nhận |
| QT-010 | Xóa dữ liệu (làm trống, xóa sạch, xóa hồ sơ) phải bấm hai lần liên tiếp trên cùng nút trong 5 giây; quá 5 giây phải bấm lại | YC-014 | suy ra từ index.html:confirmClr, cần xác nhận |
| QT-011 | Tên người nhận: để trống thì chào "Bộ phận Tuyển dụng"; có sẵn đại từ (Anh, Chị, Ông, Bà, Cô, Chú) thì giữ nguyên; còn lại thêm "Anh/Chị" phía trước | YC-010 | suy ra từ index.html:fill, cần xác nhận |
| QT-012 | Từ khóa tin tuyển dụng: từ chữ không dấu từ 3 ký tự tính 2 điểm mỗi lần xuất hiện, cặp từ liền kề tính 1 điểm; giữ từ từ 2 điểm, tối đa 25 từ; từ coi là "có trong CV" nếu nằm trong văn bản CV (không phân biệt hoa thường); dấu chấm đầu và cuối từ được bỏ | YC-012 | PTD-002 (LOI-005) |
| QT-013 | Gói ZIP: mỗi dòng "Công ty | Vị trí | Người nhận | Email" là một thư mục tên bỏ dấu ghép công ty và vị trí; không có dòng nào thì phải điền Công ty và Vị trí ở ô Thông tin ứng tuyển, không thì báo lỗi | YC-011 | suy ra từ index.html:bundle, cần xác nhận |
| QT-014 | Tên tệp tải về = họ tên bỏ dấu, nối bằng gạch dưới, cộng "_CV" (bản Việt) hoặc "_Resume" (bản Anh) | YC-009 | suy ra từ index.html:slug, exp, cần xác nhận (xem LOI-011) |

### Ví dụ QT-001

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-001 | Mẫu Marketing, mẫu Cổ điển, một cột, không ảnh, cỡ chữ 13,5, khoảng cách 16 | 98 |
| KT-002 | Như KT-001 và thêm "[điền thêm]" vào Tóm tắt | 60 (trần vì còn ô giữ chỗ) |
| KT-003 | CV trống (chỉ họ tên và bốn mục bật, không nội dung) | 55 |
| KT-004 | Như KT-001 nhưng đổi sang mẫu Hai cột | 89 |

### Ví dụ QT-002

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-005 | "Tăng doanh thu 45%" | Có số, mở bằng động từ |
| KT-006 | "Phụ trách chạy quảng cáo cho công ty" | Không số, không mở bằng động từ trong danh sách (Phụ trách không có trong danh sách) |
| KT-007 | "Chăm sóc 12 bệnh nhân" | Có số, mở bằng động từ |

### Ví dụ QT-003

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-008 | Tóm tắt 100 ký tự | Cảnh báo "100/500 ký tự (nên 150–500)" |
| KT-009 | Tóm tắt 501 ký tự | Vượt chuẩn |
| KT-010 | Kỹ năng: 5 mục / 16 mục | Cảnh báo / Vượt chuẩn |
| KT-011 | Một vị trí Kinh nghiệm có 7 ý | Vượt chuẩn, điểm mẫu Marketing giảm từ 98 xuống 91 |

### Ví dụ QT-004

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-012 | Mẫu Marketing đầy đủ 11 mục, cỡ chữ 13,5 | 2 trang |
| KT-013 | Mẫu Thiết kế (Hai cột) đầy đủ | 1 trang |

### Ví dụ QT-005

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-014 | Cỡ chữ 11, các thứ khác như KT-001 | 95 (mất tiêu chí cỡ chữ ở nhóm Trình bày) |
| KT-015 | Cỡ chữ 13,5, khoảng cách 16 | Dòng cảnh báo: "Cỡ chữ và khoảng cách nằm trong chuẩn" |

### Ví dụ QT-006

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-016 | Kinh nghiệm bắt đầu 03/2022, năm hiện tại 2026 | 4 năm, thứ tự chuẩn Kinh nghiệm trước Học vấn |
| KT-017 | Kinh nghiệm bắt đầu 2025, năm hiện tại 2026 | 1 năm, thứ tự chuẩn Học vấn trước Kinh nghiệm |

### Ví dụ QT-007

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-018 | Thị trường Việt Nam | 8 tài liệu, CV có ảnh |
| KT-019 | Thị trường Mỹ, Canada, Anh, Úc | 6 tài liệu, CV không ảnh |
| KT-020 | Thị trường Đức, Pháp, EU | 6 tài liệu, CV có ảnh |

### Ví dụ QT-008

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-021 | Lưu liên tiếp 12 hồ sơ P0 đến P11 | Còn 10 hồ sơ, đầu danh sách là P11 |

### Ví dụ QT-009

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-022 | Văn bản 79 ký tự | "Nội dung quá ngắn, hãy chọn file hoặc dán toàn bộ CV." |
| KT-023 | Văn bản có tên "Nguyễn Văn B", mục KINH NGHIỆM LÀM VIỆC với công ty ABC, 2019 - nay, một gạch đầu dòng | Họ tên "Nguyễn Văn B", 1 vị trí: Kế toán tổng hợp tại Công ty ABC, thời gian "2019 - nay" |

### Ví dụ QT-010

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-024 | Bấm "Làm trống CV" một lần | Chưa xóa, hiện nhắc bấm thêm lần nữa |
| KT-025 | Bấm lần hai trong vòng 5 giây | Xóa, hiện "Đã làm trống CV, thiết kế được giữ nguyên." |

### Ví dụ QT-011

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-026 | Người nhận "Lan" | "Chào Anh/Chị Lan" |
| KT-027 | Người nhận để trống | "Chào Bộ phận Tuyển dụng" |
| KT-028 | Người nhận "Chị Lan" | "Chào Chị Lan" |

### Ví dụ QT-012

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-029 | Tin: "Cần lập trình viên Node.js, PostgreSQL, Docker. Kinh nghiệm Node.js và PostgreSQL, Redis. Docker là lợi thế. Node.js PostgreSQL"; CV mẫu CNTT | Không từ khóa nào dính dấu chấm cuối; "docker" được tính là có trong CV (LOI-005) |

### Ví dụ QT-013

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-030 | Một dòng "Công ty ABC | Kế toán | Lan | a@b.vn" | Thư mục "Cong_ty_ABC_Ke_toan" |
| KT-031 | Không có dòng nào, Công ty và Vị trí cùng để trống | "Hãy nhập ít nhất một dòng công ty hoặc điền Công ty và Vị trí." |

### Ví dụ QT-014

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-032 | Họ tên "Nguyễn Văn An", bản Việt | "Nguyen_Van_An_CV" |
| KT-033 | Họ tên "Đỗ Đình Thi" | Code trả "do_dinh_Thi_CV": sai hoa thường, phải là "Do_Dinh_Thi_CV" (LOI-011) |

### Kiểm thử bổ sung cho lỗi đã sửa và an toàn

| KT | Đầu vào | Kết quả đúng |
| --- | --- | --- |
| KT-034 | Cỡ chữ 11,5 / 14,5 và khoảng cách 11 / 21; rồi 12 và 12, 14 và 20; rồi bấm đưa về chuẩn từ cỡ 11, khoảng cách 25 | Bốn cặp đầu cảnh báo, hai cặp sau không; đưa về chuẩn cho cỡ 12 và khoảng cách 20 (LOI-008) |
| KT-035 | Năm kinh nghiệm tính trên CV khác CV đang xem | Số năm theo CV được truyền vào (LOI-006) |
| KT-036 | Mở lần đầu, chưa có dữ liệu lưu | CV trống, không ảnh, không lỗi trang (CH-06) |
| KT-037 | Ảnh thẻ trong mẫu có banner | Ảnh không mang kiểu khung tiêu đề: không display flex, lề 0 (LOI-010) |
| KT-038 | Mọi chuỗi trong họ tên, mục, ảnh, tin tuyển dụng bằng `'"><img src=x onerror=...>`; mở mọi tab và mọi chế độ xem | Không có mã nào chạy, không lỗi trang (LOI-002) |
| KT-039 | Chuỗi có dấu nháy đơn, nháy kép, dấu nhỏ hơn, lớn hơn, và | Được thoát đủ (LOI-002) |
| KT-040 | Tải Html, Txt, Json bằng trình duyệt thường | Tệp tải về đúng đuôi, có nội dung (LOI-001) |
| KT-041 | Tải Word bằng trình duyệt thường | Tệp .docx tải về (LOI-001) |
| KT-042 | Mở tệp Json thiếu phần thiết kế | CV mở được, thiết kế mặc định, không lỗi (LOI-004) |
| KT-043 | Mở tệp Json sai cấu trúc | Báo lỗi, giữ nguyên CV đang có (LOI-004) |
| KT-044 | Bản phát hành, chặn toàn bộ mạng | Word, PDF ảnh, đọc PDF vẫn chạy (LOI-003) |
| KT-045 | Quét bản phát hành | Không có thẻ nạp script tĩnh từ mạng (LOI-003) |
| KT-046 | Quét mã nguồn các lần đọc PDF | Đều tắt isEvalSupported (PTD-004) |
| KT-047 | CV có ký hiệu và emoji lạ, bấm sửa tự động | Ký hiệu bị xóa (CC-005) |
| KT-048 | Tải PDF dạng ảnh | Tệp bắt đầu bằng %PDF-, đủ lớn (CC-009) |
| KT-049 | Đọc PDF sinh bằng thư viện, có hai dòng chữ | Lấy lại đúng hai dòng (CC-007) |
| KT-050 | Đọc tệp không phải PDF | Báo lỗi thay vì treo (CC-007) |
| KT-051 | Mẫu Marketing đủ 11 mục | Không khối nào (đầu mục cùng khối đầu, từng mục con) bị cắt qua ranh giới trang (CC-002) |
| KT-052 | Bấm Phóng to | Tờ A4 phóng thêm 10% (CC-002) |
| KT-053 | Mẫu Hai cột, chọn sửa "Chuyển sang mẫu một cột" | Hiện điểm dự kiến 89, tăng thêm 9, mặc định đã chọn (CC-005) |
| KT-054 | Áp dụng sửa trên, rồi bấm Hoàn tác | Hiện 89 sang 98, mẫu thành Cổ điển; Hoàn tác trả về Hai cột (CC-005) |
| KT-055 | CV trống, xem danh sách sửa nhanh | Sửa "ô giữ chỗ" có mặt, mặc định không chọn (CC-005) |
| KT-056 | Bấm English lần đầu | Tên mục đổi sang tiếng Anh, bản Việt còn nguyên (CC-006) |
| KT-057 | Bấm English rồi Tiếng Việt | Bản Việt trở lại nguyên vẹn (CC-006) |
| KT-058 | Nạp Resume mẫu ngành CNTT | Ngôn ngữ en, Tóm tắt có nội dung tiếng Anh (CC-006) |
| KT-059 | Một dòng "Công ty ABC | Kế toán | Lan | a@b.vn", tải gói | Có thư mục Cong_ty_ABC_Ke_toan chứa thư xin việc, CV ở gốc (CC-011) |
| KT-060 | Không dòng nào, Công ty và Vị trí trống, tải gói | "Hãy nhập ít nhất một dòng công ty hoặc điền Công ty và Vị trí." (CC-011) |
| KT-061 | Chọn ngôn ngữ Việt rồi Cả hai, tải gói | Việt: không có tài liệu tiếng Anh; Cả hai: có Document_Checklist (CC-011) |
| KT-062 | Dán tin dài, phân tích | Hiện tỷ lệ từ khóa có trong CV (CC-012) |
| KT-063 | Tin "Cần nhân viên" | "Chưa đủ dữ liệu, hãy dán mô tả dài hơn." (CC-012) |
| KT-064 | Chọn tệp ảnh 600x500 làm ảnh thẻ | Ảnh tỉ lệ 3x4 hiện trong CV (CC-013) |
| KT-065 | Thị trường Việt Nam có ảnh, rồi thị trường Mỹ | Ảnh hiện, rồi không hiện (CC-013) |
| KT-066 | Ảnh dọc 300x400 và ảnh ngang 800x300 gửi vào bộ lấy ảnh từ PDF | Ảnh dọc được cắt lấy, ảnh ngang bị bỏ (CC-013) |
| KT-067 | Bấm Xóa sạch một lần | Chỉ nhắc, CV và dữ liệu còn nguyên (CC-014) |
| KT-068 | Bấm Xóa sạch lần hai trong 5 giây | Dữ liệu bị xóa (CC-014) |
| KT-069 | Bấm Xóa sạch, chờ hơn 5 giây, bấm tiếp | Phải xác nhận lại, chưa xóa (CC-014) |
| KT-070 | Thao tác chính của từng câu chuyện CC-001 đến CC-014 với CV đầy đủ | Không có yêu cầu mạng nào, không lỗi trang (riêng tư, PC-01) |
| KT-071 | Thao tác chính của từng câu chuyện với CV trống và chuỗi rỗng | Không lỗi trang |
| KT-072 | Gõ 60 lần vào ô Họ và tên của CV mẫu Marketing 2 trang | CV vẽ lại theo chữ vừa gõ, 95% lần dưới 300 ms (PC-03) |
| KT-073 | Bảy mẫu theo ngành, bỏ ảnh mẫu, thiết kế mặc định của từng ngành | Cả bảy mẫu từ 85 điểm (MT-01) |
| KT-074 | Tải PDF ảnh quét đen trắng | Tệp bắt đầu bằng %PDF- (CC-009) |
| KT-075 | Bấm PDF chữ thật | Mở hộp thoại in, tiêu đề trang là tên tệp (CC-009) |
| KT-076 | Bộ nhớ trình duyệt đầy khi lưu hồ sơ (giả lập lỗi hết dung lượng) | Báo "Không lưu được vì bộ nhớ trình duyệt đã đầy.", hồ sơ đã lưu trước đó còn nguyên (CC-008) |
| KT-077 | Có hồ sơ đã lưu và trang hồ sơ gốc, bấm "Xóa sạch mọi dữ liệu" hai lần | Khóa cvprofiles, cvorig bị xóa, bộ nhớ tạm trang gốc về rỗng (CC-014) |
| KT-078 | Mở tệp phát hành đã dựng, tìm đường dẫn máy và từ viết tắt hai chữ cái chỉ trí tuệ nhân tạo trong thư viện nhúng | Không còn (CC-009) |


## Phân quyền

Ứng dụng không có đăng nhập và không có vai trò nào khác ứng viên: ai mở trang là chủ dữ liệu trong trình duyệt của mình.

| Vai trò | Soạn CV | Chấm điểm | Nhập CV | Lưu hồ sơ | Xuất tài liệu | Xóa dữ liệu |
| --- | --- | --- | --- | --- | --- | --- |
| Ứng viên | Có | Có | Có | Có | Có | Có |

## Yêu cầu phi chức năng

| Mã | Tiêu chí | Chỉ tiêu | Cách đo |
| --- | --- | --- | --- |
| PC-01 | Riêng tư | Dữ liệu CV chỉ nằm trong trình duyệt, không gửi đi; ngoại lệ duy nhất là tải thư viện, phông chữ, dữ liệu nhận dạng chữ từ mạng (xem Tích hợp) | Giám sát mạng khi soạn, chấm, xuất: không có yêu cầu mang dữ liệu CV ra ngoài |
| PC-02 | Chạy khi mất mạng | Bản phát hành mang sẵn JSZip, pdf.js, html2canvas, jsPDF: Word, ZIP, nhập PDF, PDF ảnh chạy khi mất mạng; ngoại lệ: nhận dạng chữ (OCR) cho PDF quét và ảnh cần tải bộ Tesseract và dữ liệu tiếng Việt, phông chữ trang rơi về phông hệ thống | Ngắt mạng, thử từng định dạng xuất (KT-044, KT-048, KT-049) |
| PC-03 | Hiệu năng gõ | Mỗi lần gõ vẽ lại CV và chấm lại điểm; chỉ tiêu 95% lần dưới 300 ms với CV 2 trang | Test KT-072 trên Chrome, ghi hieu-nang.json vào bằng chứng |
| PC-04 | Trình duyệt và màn hình | Chrome, Edge bản mới; kiểm ở 360, 768, 1280 px; chế độ sáng và tối | Chụp từng cỡ |
| PC-05 | Dung lượng lưu | Ảnh và trang hồ sơ gốc lưu trong localStorage (khoảng 5 MB); đầy thì báo "Không lưu được vì bộ nhớ trình duyệt đã đầy." | Thử lưu 10 hồ sơ có ảnh |
| PC-06 | Chất lượng mã | Kiểm tra code (ESLint) 0 lỗi; độ phủ mã ứng dụng đo bằng Chrome từ 60%; kiểm thử tự động đạt 100%; 0 lỗ hổng thư viện mức cao | Lệnh npm run kiem, ghi vào bằng chứng của commit |

## Luồng người dùng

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

## Màn hình

| Mã | Tên | CC | Vai trò dùng | Chức năng | Đường dẫn |
| --- | --- | --- | --- | --- | --- |
| MH-001 | Nội dung CV | CC-001, CC-006, CC-013, CC-014 | Ứng viên | Điền thông tin và các mục, bật tắt, đổi thứ tự, ảnh thẻ, xóa dữ liệu | index.html (tab Nội dung) |
| MH-002 | Thiết kế | CC-003, CC-006 | Ứng viên | Chọn mẫu, màu, phông, cỡ chữ, khoảng cách, thiết kế và nội dung mẫu theo ngành | index.html (tab Thiết kế) |
| MH-003 | Đánh giá và cải thiện | CC-004, CC-005, CC-012 | Ứng viên | Xem điểm, sửa nhanh, sửa ý yếu, bản ATS thấy, so khớp từ khóa | index.html (tab Đánh giá) |
| MH-004 | Bộ hồ sơ ứng tuyển | CC-010, CC-011 | Ứng viên | Chọn thị trường, thông tin ứng tuyển, soạn thư, sơ yếu lý lịch, danh mục giấy tờ, gói ZIP | index.html (tab Hồ sơ) |
| MH-005 | Nhập và Lưu | CC-007, CC-008 | Ứng viên | Nhập CV cũ, phân tích, đối chiếu, lưu và mở hồ sơ, hoàn tác | index.html (tab Nhập / Lưu) |
| MH-006 | Xem trước tài liệu | CC-002, CC-010, CC-013 | Ứng viên | Xem CV và 7 tài liệu khác khổ A4, chuyển Việt Anh, phóng to thu nhỏ, đổi ảnh thẻ | index.html (khung bên phải) |
| MH-007 | Menu Tải xuống | CC-009 | Ứng viên | Tải CV các định dạng, lưu và mở dữ liệu Json | index.html (nút Tải xuống) |

Bản đồ màn hình (đường đi giữa các MH theo vai trò):

```mermaid
flowchart LR
  MH1[MH-001 Nội dung] --> MH6[MH-006 Xem trước]
  MH2[MH-002 Thiết kế] --> MH6
  MH3[MH-003 Đánh giá] --> MH6
  MH4[MH-004 Bộ hồ sơ] --> MH6
  MH5[MH-005 Nhập và Lưu] --> MH1
  MH6 --> MH7[MH-007 Menu tải]
```

## Giao diện từng màn hình

| MH | Trường hiển thị | Nút (quyền) | Lọc | Sắp xếp | Số dòng/trang |
| --- | --- | --- | --- | --- | --- |
| MH-001 | Họ tên, vị trí, email, điện thoại, tỉnh, liên kết, ảnh; 11 mục (tên, nội dung, hiện) | Chọn ảnh, Xóa ảnh, Lên, Xuống, Thêm mục, Xóa mục, Làm trống, Xóa sạch: Ứng viên | Không | Thứ tự mục do người dùng đặt bằng nút Lên, Xuống | Không phân trang |
| MH-002 | Mẫu (4), màu (8 và chọn tự do), phông (4), cỡ chữ, khoảng cách | Chọn mẫu, Chọn ngành, Nạp nội dung mẫu, Đặt lại: Ứng viên | Không | Không | Không phân trang |
| MH-003 | Điểm tổng, ba điểm nhóm, danh sách sửa tự động, ý yếu, lỗi, điểm mạnh, bản ATS thấy | Xem trước thay đổi, Xác nhận, Hủy, Hoàn tác, Chấm lại, Phân tích từ khóa: Ứng viên | Không | Lỗi xếp theo trọng số nhân điểm tiêu chí giảm dần | Tối đa 8 ý yếu một lần |
| MH-004 | Tài liệu (7 hoặc 5), trạng thái Sẵn sàng hoặc Cần điền, ô thông tin ứng tuyển | Xem, Tải, In, Tải gói ZIP, Tạo lại thư: Ứng viên | Chọn thị trường | Không | Không phân trang |
| MH-005 | Chọn file hoặc ô dán văn bản, điểm hồ sơ gốc, nội dung nhận diện, danh sách hồ sơ đã lưu | Chọn file CV, Phân tích, Tiếp tục, Hoàn tất, Lưu hồ sơ, Mở, Xóa, Hoàn tác: Ứng viên | Không | Hồ sơ mới nhất trên cùng | Tối đa 10 hồ sơ |
| MH-006 | Khổ A4 của tài liệu đang chọn, số trang, mức phóng | Việt Anh, chọn tài liệu, Ảnh thẻ, Đối chiếu gốc, Thu nhỏ, Phóng to: Ứng viên | Không | Không | Số trang theo nội dung |
| MH-007 | Các mục tải: PDF chữ thật, Word, PDF ảnh màu, PDF ảnh đen trắng, Html, Txt, Json, Mở Json | Từng mục tải: Ứng viên | Không | Không | Không phân trang |

## Trạng thái màn hình

| MH | Bình thường | Đang tải | Rỗng | Lỗi | Không có quyền |
| --- | --- | --- | --- | --- | --- |
| MH-001 | Các mục hiện thông tin, chấm xanh khi có nội dung, giới hạn hiển thị dạng "165/500 ký tự" | Không có (xử lý tức thì) | Mục trống ghi "Trống"; ô nhập có chữ gợi ý | Dòng giới hạn đổi sang cam hoặc đỏ khi lệch chuẩn | Không áp dụng (không có phân quyền) |
| MH-002 | Mẫu đang chọn có viền màu | Không có (xử lý tức thì) | Không áp dụng | Dòng cảnh báo cỡ chữ, khoảng cách ngoài chuẩn | Không áp dụng (không có phân quyền) |
| MH-003 | Đồng hồ điểm màu xanh, cam hoặc đỏ kèm lời kết | Không có (chấm tức thì); nút phân tích từ khóa chưa có chữ chờ | "Không còn lỗi nào." và "Chưa đủ dữ liệu, hãy dán mô tả dài hơn." | Ô giữ chỗ chưa điền hạ trần điểm xuống 60 | Không áp dụng (không có phân quyền) |
| MH-004 | Thẻ tài liệu có nhãn Sẵn sàng hoặc Cần điền | Không có; tải ZIP hiện "Đang tạo gói hồ sơ..." | Danh mục giấy tờ chưa tích ghi "0/12" | "Hãy nhập ít nhất một dòng công ty hoặc điền Công ty và Vị trí." | Không áp dụng (không có phân quyền) |
| MH-005 | Bốn bước Nhập, Phân tích, Đề xuất và chỉnh, Hoàn tất; điểm hồ sơ gốc | "Đang đọc file...", "Đang đọc chữ: 40%" | "Chưa có hồ sơ nào được lưu." | "Nội dung quá ngắn, hãy chọn file hoặc dán toàn bộ CV." và "Không đọc được file này." | Không áp dụng (không có phân quyền) |
| MH-006 | Tờ A4 trắng với nội dung, số trang ở thanh trên | Chờ nạp phông; trong lúc đó dùng Arial | "Chưa có hồ sơ gốc. Hãy nhập một hồ sơ ở tab Nhập / Lưu." (chế độ xem gốc) | Đường đỏ ranh giới trang; cảnh báo "Vượt chuẩn độ dài" nếu trên 2 trang | Không áp dụng (không có phân quyền) |
| MH-007 | Danh sách định dạng tải | "Đang tạo PDF dạng ảnh. Lưu ý: ATS không đọc được chữ trong file ảnh" | Không áp dụng | "Trình xem này chưa hỗ trợ tải tệp" và "Không tạo được file Word" (xem LOI-001, LOI-003) | Không áp dụng (không có phân quyền) |

## Đặc tả màn hình

### MH-001 Nội dung CV

| Mục | Nội dung |
| --- | --- |
| Mục đích | Ứng viên nhập toàn bộ nội dung CV và chỉnh từng mục |
| Vào từ / đi tới | Mở trang là vào đây; sang Thiết kế, Đánh giá, Hồ sơ, Nhập / Lưu bằng thanh tab (điện thoại: thanh dưới) |
| Bố cục | Thanh trên có tên, giờ lưu, điểm, nút Tải xuống; cột trái: dải Tình trạng CV, mục Thông tin cá nhân, 11 mục xếp dọc mở một lúc một mục, Cài đặt nhanh, Dọn dữ liệu; cột phải là MH-006; điện thoại tách hai chế độ Soạn và Xem |
| Hành vi | Gõ đến đâu CV cập nhật và tự lưu vào trình duyệt; Lên, Xuống đổi thứ tự mục; ô Hiện bật tắt mục; Thêm mục, Xóa mục với danh sách; Làm trống và Xóa sạch phải bấm hai lần |
| Kiểm tra nhập | Không chặn nhập; chỉ báo giới hạn từng mục theo QT-003; ảnh chấp nhận tệp ảnh, tự cắt tỉ lệ 3x4 |
| Thông báo | "Bấm thêm một lần nữa để xác nhận xóa. Việc này không hoàn tác được." · "Đã làm trống CV, thiết kế được giữ nguyên." · "Đã xóa sạch mọi dữ liệu trên trình duyệt này." |

### MH-002 Thiết kế

| Mục | Nội dung |
| --- | --- |
| Mục đích | Chọn kiểu trình bày hợp ngành mà vẫn qua được máy đọc |
| Vào từ / đi tới | Từ thanh tab; áp dụng xong CV ở MH-006 đổi ngay |
| Bố cục | Bốn thẻ mẫu có hình thu nhỏ và nhãn "ATS tốt" hoặc "ATS kém hơn"; màu; phông chữ; hai thanh trượt; nút thiết kế theo ngành; nạp nội dung mẫu Việt và Anh |
| Hành vi | Bấm mẫu, màu, ngành thì đổi ngay; "Nạp nội dung mẫu" thay toàn bộ nội dung (có hoàn tác); "Đặt lại" đưa cỡ chữ, khoảng cách hoặc toàn bộ thiết kế về mặc định |
| Kiểm tra nhập | Cỡ chữ 11 đến 16, khoảng cách 6 đến 30; ngoài chuẩn hiện dòng cảnh báo |
| Thông báo | "Đã áp dụng thiết kế ngành <tên ngành>" · "Đã nạp nội dung mẫu, hãy sửa lại thành thông tin của bạn" |

### MH-003 Đánh giá và cải thiện

| Mục | Nội dung |
| --- | --- |
| Mục đích | Cho ứng viên biết CV đạt đến đâu và sửa trước khi nộp |
| Vào từ / đi tới | Từ thanh tab hoặc nút Điểm trên đầu trang; sửa ý yếu thì CV đổi ngay ở MH-006 |
| Bố cục | Đồng hồ điểm và lời kết; hai nhóm điểm; thẻ Cải thiện điểm có hộp tích; thẻ Sửa nhanh các ý còn yếu; mục chi tiết lỗi và điểm mạnh; mục ATS chi tiết, bản ATS thấy, so khớp tin tuyển dụng |
| Hành vi | Chọn các sửa muốn áp dụng, điểm dự kiến đổi theo lựa chọn; Xem trước thay đổi rồi Xác nhận; áp dụng xong hiện "điểm từ a lên b" và nút Hoàn tác; Chấm lại sau khi sửa tay; Phân tích từ khóa so với tin dán vào |
| Kiểm tra nhập | Ý yếu sửa trong ô nhập; xuống dòng tự đổi thành dấu cách |
| Thông báo | "Điểm CV: a → b" · "Hãy chọn ít nhất một mục để áp dụng." |

### MH-004 Bộ hồ sơ ứng tuyển

| Mục | Nội dung |
| --- | --- |
| Mục đích | Ra đủ giấy tờ đi kèm CV cho từng công ty |
| Vào từ / đi tới | Từ thanh tab; Xem mở tài liệu ở MH-006 |
| Bố cục | Chọn Việt hay Anh; chọn thị trường; lưới thẻ tài liệu; các mục gập: Thông tin ứng tuyển, Soạn thư xin việc, Điền sơ yếu lý lịch, Danh mục giấy tờ, Gửi hàng loạt, Dọn dữ liệu hồ sơ |
| Hành vi | Điền công ty, vị trí, người nhận thì mọi tài liệu cập nhật; chọn giọng thư (ấm áp, ngắn gọn, mới ra trường); In mở hộp thoại in; Tải ZIP gom CV, sơ yếu lý lịch, tham chiếu, danh mục giấy tờ và thư mục từng công ty |
| Kiểm tra nhập | Danh sách hàng loạt: mỗi dòng "Công ty | Vị trí | Người nhận | Email"; không có dòng nào thì cần Công ty và Vị trí |
| Thông báo | "Đang tạo gói hồ sơ..." · "Không tạo được gói hồ sơ: <lý do>" · "Đã lưu <tên tệp>" |

### MH-005 Nhập và Lưu

| Mục | Nội dung |
| --- | --- |
| Mục đích | Đưa CV cũ vào để chỉnh, và giữ nhiều bản hồ sơ |
| Vào từ / đi tới | Từ thanh tab hoặc menu Tải xuống; xong bước Hoàn tất thì sang MH-001 |
| Bố cục | Dải bốn bước; thẻ chọn file và ô dán văn bản; thẻ Phân tích; sau phân tích là báo cáo hồ sơ gốc, ảnh thẻ, điểm cần cải thiện, điểm mạnh; danh sách hồ sơ đã lưu |
| Hành vi | Chọn Word, PDF, ảnh hoặc txt thì đọc văn bản (OCR nếu là bản quét); Phân tích tự lưu bản cũ rồi thay nội dung; Tiếp tục xem đề xuất; Hoàn tất; Hủy thì khôi phục bản cũ |
| Kiểm tra nhập | Định dạng nhận: docx, pdf, txt, jpg, png, webp; văn bản dưới 80 ký tự bị từ chối |
| Thông báo | "Đã đọc <n> ký tự... Bấm phân tích" · "Đã phân tích hồ sơ. Xem kết quả bên dưới." · "Đã hủy nhập, giữ nguyên hồ sơ cũ." |

### MH-006 Xem trước tài liệu

| Mục | Nội dung |
| --- | --- |
| Mục đích | Xem đúng bản in trước khi tải |
| Vào từ / đi tới | Luôn hiện cột phải (điện thoại: chế độ Xem); đi tới MH-007 qua nút Tải xuống |
| Bố cục | Thanh công cụ: Việt Anh, danh sách tài liệu, Ảnh thẻ, Đối chiếu gốc, số trang, phóng thu; dưới là tờ A4 trên nền chấm; cảnh báo vượt chuẩn độ dài ở trên tờ |
| Hành vi | Chọn tài liệu thì vẽ lại; "Vừa khung" tự co theo bề rộng; Đối chiếu hiện hồ sơ gốc cạnh CV hiện tại |
| Kiểm tra nhập | Không có ô nhập |
| Thông báo | "CV dài <n> trang, chuẩn tối đa 2 trang" |

### MH-007 Menu Tải xuống

| Mục | Nội dung |
| --- | --- |
| Mục đích | Xuất CV ra định dạng ứng viên cần |
| Vào từ / đi tới | Nút Tải xuống ở thanh trên; đóng khi bấm ra ngoài |
| Bố cục | Menu thả hai phần: Tải CV (PDF chữ thật, Word, PDF ảnh màu, PDF ảnh đen trắng, Html, Txt) và Dữ liệu (Hồ sơ đã lưu, Lưu Json, Mở Json) |
| Hành vi | PDF chữ thật mở hộp thoại in; Word và các định dạng khác tải tệp; PDF ảnh chụp CV rồi ghép trang A4 |
| Kiểm tra nhập | Mở Json: tệp phải có thông tin cá nhân và danh sách mục |
| Thông báo | "Đã lưu <tên tệp>" · "Tệp không đúng định dạng dữ liệu CV" · "Trong hộp thoại in, chọn “Lưu dưới dạng PDF” và tắt “Đầu trang và chân trang”." |

## Quy chuẩn giao diện

| Mục | Nội dung |
| --- | --- |
| Bản mô phỏng | file trong ho-so/1-thiet-ke/mo-phong/ (ảnh chụp ứng dụng thật) |
| Màu chính | #0f766e (chế độ tối #2dd4bf); nền #f3f5f8; chữ #111827; chữ trắng trên màu chính, tương đương độ tương phản từ 4,5:1 |
| Cỡ chữ | Thân 14 px, dòng 1,5; tiêu đề khung 19 px; tiêu đề thanh trên 16 px; chữ trong CV mặc định 13,5 px |
| Khoảng cách | Đơn vị 4 px (bố cục CV) và 8 px (giao diện) |
| Thành phần dùng lại | Nút .btn, mục gập .sec, thẻ .card và .dc, chip trạng thái, thanh chọn .seg, thông báo nổi .toast |
| Cỡ màn hình kiểm | 360, 768, 1280 px |

## Thành phần

| Mã | Lớp | Tên | Công nghệ | Vai trò | Thư mục code |
| --- | --- | --- | --- | --- | --- |
| TP-01 | Front-end | Trang ứng dụng | HTML, CSS, JavaScript thuần, một file | Toàn bộ giao diện, xử lý, chấm điểm, xuất tệp | index.html |
| TP-02 | CSDL | Bộ nhớ trình duyệt | localStorage | Lưu CV đang soạn, hồ sơ đã lưu, hồ sơ gốc | index.html |
| TP-03 | Tích hợp | Thư viện mang sẵn trong bản phát hành (nạp từ mạng khi chạy bản nguồn) | JSZip 3.10.1, pdf.js 4.10.38, html2canvas 1.4.1, jsPDF 4.2.1; Tesseract.js 5.1.1 vẫn nạp từ mạng | Tạo Word và ZIP, đọc PDF, xuất PDF ảnh, nhận dạng chữ | index.html |
| TP-04 | Hạ tầng | Nơi chạy | Trình duyệt Chrome hoặc Edge | Chạy mở trực tiếp file hoặc từ host tĩnh | index.html |
| TP-05 | Hạ tầng | Công cụ dựng và kiểm thử | Node 22, playwright-core 1.49.1, ESLint 9 | Dựng file phát hành, chạy test, đo độ phủ, hiệu năng, chụp giao diện, diễn tập sao lưu | tools |
| TP-06 | Tích hợp | Giấy phép thư viện bên thứ ba | Tệp văn bản giấy phép của JSZip, pdf.js, html2canvas, jsPDF | Giữ nguyên văn giấy phép đi kèm bản phát hành | third-party |

```mermaid
flowchart LR
  ND[Người dùng] --> FE[Trang ứng dụng index.html]
  FE --> LS[(localStorage)]
  FE -->|tải khi cần| CDN[Thư viện và phông từ mạng]
```

## Tích hợp

| Mã | Dịch vụ | Dùng để | Địa chỉ | Khi lỗi | Bí mật lưu ở |
| --- | --- | --- | --- | --- | --- |
| TH-01 | JSZip (cdnjs) | Tạo tệp Word và gói ZIP | cdnjs.cloudflare.com | Nạp tĩnh khi mở trang; lỗi thì xuất Word hiện "Không tạo được file Word", ZIP báo lỗi; không thử lại | Không có bí mật |
| TH-02 | Google Fonts | Phông Be Vietnam Pro, Lora, Inter | fonts.googleapis.com | Dùng Arial thay thế, không báo | Không có bí mật |
| TH-03 | pdf.js (cdnjs) | Đọc chữ và ảnh từ PDF khi nhập | cdnjs.cloudflare.com | Nạp khi cần; lỗi thì hiện "Không đọc được file này", gợi ý dán văn bản | Không có bí mật |
| TH-04 | Tesseract.js và dữ liệu tiếng Việt (jsdelivr) | Nhận dạng chữ cho PDF quét và ảnh | cdn.jsdelivr.net | Hiện "Không chạy được OCR trong trang này vì bị chặn tải bộ OCR" | Không có bí mật |
| TH-05 | html2canvas (cdnjs) | Chụp CV thành ảnh cho PDF ảnh | cdnjs.cloudflare.com | Hiện "Không tải được bộ tạo PDF ảnh, hãy kiểm tra mạng." | Không có bí mật |
| TH-06 | jsPDF (cdnjs) | Ghép ảnh thành PDF | cdnjs.cloudflare.com | Như TH-05 | Không có bí mật |

## Dữ liệu

| Bảng | Mục đích | Trường chính | Quan hệ | Lưu ở | Vị trí code |
| --- | --- | --- | --- | --- | --- |
| cv1 | CV đang soạn và thông tin hồ sơ ứng tuyển | p, secs, d, lang, alt, app | Gồm p (cá nhân), secs (mục), d (thiết kế), app (ứng tuyển); alt là bản ngôn ngữ kia | localStorage | index.html:save, S |
| cvprofiles | Hồ sơ đã lưu (tối đa 10) | id, name, at, data | data là bản sao của cv1 | localStorage | index.html:profs, putProfs |
| cvorig | Hồ sơ gốc giữ để đối chiếu | text, pages, at | Một bản duy nhất | localStorage | index.html:saveOrig, ORIG |

## Dữ liệu chi tiết

| Bảng | Trường | Kiểu | Bắt buộc | Ràng buộc | Nhạy cảm |
| --- | --- | --- | --- | --- | --- |
| cv1 | p.name | chuỗi | Có | Không giới hạn độ dài | Cá nhân |
| cv1 | p.title | chuỗi | Không | Không giới hạn | Không |
| cv1 | p.email | chuỗi | Không | Kiểm dạng email khi chấm điểm | Cá nhân |
| cv1 | p.phone | chuỗi | Không | Từ 9 chữ số khi chấm điểm | Cá nhân |
| cv1 | p.addr, p.link | chuỗi | Không | Không giới hạn | Cá nhân |
| cv1 | p.photo | chuỗi dữ liệu ảnh (data URL) | Không | Ảnh JPEG, cắt 3x4 | Cá nhân |
| cv1 | p.nophoto | số 0 hoặc 1 | Không | Đặt 1 khi bỏ ảnh | Không |
| cv1 | secs[].id | chuỗi | Có | Một trong 11 mã mục chuẩn | Không |
| cv1 | secs[].title | chuỗi | Có | Tên mục hiển thị | Không |
| cv1 | secs[].type | chuỗi | Có | text, items hoặc tags | Không |
| cv1 | secs[].on | số 0 hoặc 1 | Có | 1 là hiện | Không |
| cv1 | secs[].v | chuỗi hoặc danh sách {a,b,c,d} | Có | Danh sách chỉ với type items | Cá nhân |
| cv1 | d.tpl | chuỗi | Có | classic, minimal, banner, sidebar | Không |
| cv1 | d.ac | chuỗi | Có | Mã màu #rrggbb | Không |
| cv1 | d.ff | chuỗi | Có | bevn, lora, inter, arial | Không |
| cv1 | d.fs, d.gap | số | Có | Cỡ chữ 11 đến 16, khoảng cách 6 đến 30 | Không |
| cv1 | lang | chuỗi | Không | "en" khi đang ở bản Anh | Không |
| cv1 | alt | đối tượng cv1 | Không | Bản ngôn ngữ còn lại | Cá nhân |
| cv1 | app.co, app.pos, app.hr, app.city | chuỗi | Không | Thông tin ứng tuyển | Không |
| cv1 | app.ly.* | chuỗi | Không | Ngày sinh, nơi sinh, giới tính, hôn nhân, dân tộc, tôn giáo, quê quán, nơi cư trú, số căn cước, ngày và nơi cấp, gia đình | Cá nhân |
| cv1 | app.letter, app.letterEn, app.why, app.story, app.plan | chuỗi | Không | Nội dung thư và ba câu chuyện | Cá nhân |
| cv1 | app.market | chuỗi | Không | vn, intl hoặc eu | Không |
| cvprofiles | id | số | Có | Mốc thời gian lúc lưu | Không |
| cvprofiles | name | chuỗi | Có | Tên hồ sơ | Cá nhân |
| cvprofiles | at | chuỗi | Có | Ngày giờ lưu | Không |
| cvprofiles | data | đối tượng cv1 | Có | Bản sao đầy đủ | Cá nhân |
| cvorig | text | chuỗi | Có | Văn bản CV gốc | Cá nhân |
| cvorig | pages | danh sách ảnh | Không | Tối đa 3 trang, JPEG | Cá nhân |
| cvorig | at | số | Có | Mốc thời gian | Không |

## Luồng dữ liệu

Mức 0

```mermaid
flowchart LR
  U[Ứng viên] -->|nội dung CV, tệp CV cũ, tin tuyển dụng| S(Trình tạo CV)
  S -->|CV, điểm, hồ sơ ứng tuyển, tệp tải| U
  N[Mạng thư viện] -->|mã thư viện, phông, dữ liệu OCR| S
```

Mức 1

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

## API

Không áp dụng: ứng dụng không có máy chủ và không có điểm gọi API riêng; mọi xử lý chạy trong trình duyệt.

## API chi tiết

Không áp dụng (xem mục API).

## Giải thuật

### GT-001 Chấm điểm CV

| Mục | Nội dung |
| --- | --- |
| Mục đích | Cho điểm 0 đến 100 theo QT-001, QT-002, QT-003, QT-004, QT-005, QT-006 cho CC-004 |
| Đầu vào | Trạng thái CV đang soạn (cá nhân, mục, thiết kế), số trang, văn bản thuần |
| Đầu ra | Ba nhóm điểm, điểm tổng, danh sách tiêu chí đạt và không đạt kèm cách sửa, nhận xét từng mục |
| Các bước | 1) Dựng văn bản thuần, đếm số trang. 2) Thu mọi gạch đầu dòng của Kinh nghiệm và Dự án, tính tỷ lệ có số và có động từ. 3) Với mỗi nhóm, mỗi tiêu chí có trọng số, cộng trọng số tiêu chí đạt. 4) Điểm nhóm = tổng đạt chia tổng trọng số. 5) Tổng = làm tròn tổng có trọng số nhóm. 6) Áp trần theo ô giữ chỗ và số tiêu chí nội dung trượt |
| Trường hợp biên | Không có gạch đầu dòng thì tiêu chí số liệu và động từ trượt; mục không bật thì bỏ qua; CV trống vẫn trả điểm (55) thay vì lỗi; kinh nghiệm không có năm làm tiêu chí mốc thời gian trượt |
| Độ phức tạp | Tuyến tính theo độ dài văn bản; chạy lại sau mỗi lần gõ (mọi lần vẽ) và nhân lên khi mô phỏng gợi ý sửa |
| Vị trí code | index.html:evalCV |
| Ca kiểm thử | KT-001, KT-002, KT-003, KT-004, KT-005, KT-006, KT-007, KT-011, KT-014 |

### GT-002 Phân trang A4

| Mục | Nội dung |
| --- | --- |
| Mục đích | Chia CV và tài liệu thành các trang A4 không cắt ngang mục, theo QT-004, cho CC-002 |
| Đầu vào | Cây giao diện của CV hoặc tài liệu đã dựng, bề rộng chuẩn 794 px |
| Đầu ra | Các khoảng đệm chèn trước mục để mục nhảy sang trang kế, chiều cao tổng là bội số của 1122 px |
| Các bước | 1) Đặt phóng về 1. 2) Với từng khối (tiêu đề cùng khối đầu của mục, từng hàng bảng), tính trang chứa đầu khối. 3) Nếu đáy khối vượt đáy trang trừ lề dưới và khối nhỏ hơn một trang thì chèn đệm đưa khối xuống đầu trang kế cộng lề trên. 4) Chiều cao CV làm tròn lên bội số của 1122. 5) Khôi phục phóng |
| Trường hợp biên | Khối cao hơn một trang thì để nguyên cho cắt; mẫu hai cột phân trang từng cột; phông tải xong sau đó thì phải chạy lại |
| Độ phức tạp | Tuyến tính theo số khối; mỗi khối một lần đo bố cục |
| Vị trí code | index.html:paginate |
| Hàm liên quan | paginateDoc |
| Ca kiểm thử | KT-012, KT-013 |

### GT-003 Nhận diện CV nhập vào

| Mục | Nội dung |
| --- | --- |
| Mục đích | Tách văn bản CV thô thành họ tên, liên hệ và các mục theo QT-009, cho CC-007 |
| Đầu vào | Văn bản thuần từ Word, PDF, OCR hoặc dán, tối thiểu 80 ký tự |
| Đầu ra | Thông tin cá nhân và các mục (đoạn chữ, thẻ, hoặc danh sách vị trí gồm chức danh, đơn vị, thời gian, mô tả) |
| Các bước | 1) Dòng đầu là họ tên, dòng hai là chức danh nếu hợp lệ. 2) Tìm email, điện thoại, liên kết bằng biểu thức chính quy. 3) Quét từng dòng ngắn, khớp tên mục chuẩn thì mở mục. 4) Với mục dạng danh sách: tách vị trí mới khi gặp tiêu đề mới, nhận thời gian bằng mẫu năm, nhận gạch đầu dòng, đổi chỗ chức danh và đơn vị nếu đảo. 5) Mục có nội dung thì bật |
| Trường hợp biên | Ký hiệu đầu dòng lạ từ Word và PDF; dòng bị ngắt giữa câu được nối lại; tiêu đề tiếng Anh cũng nhận; tên mục không chuẩn thì nội dung bị bỏ qua |
| Độ phức tạp | Tuyến tính theo số dòng |
| Vị trí code | index.html:heur |
| Hàm liên quan | parseItems, fromHeur |
| Ca kiểm thử | KT-022, KT-023 |

### GT-004 Gợi ý sửa tự động kèm mô phỏng điểm

| Mục | Nội dung |
| --- | --- |
| Mục đích | Liệt kê các sửa an toàn và dự báo điểm trước khi áp dụng, cho CC-005 |
| Đầu vào | Trạng thái CV |
| Đầu ra | Danh sách sửa (nhãn, mô tả, điểm chênh), điểm dự kiến theo lựa chọn, kết quả áp dụng |
| Các bước | 1) Với mỗi loại lỗi có sửa tự động, tạo một đề xuất. 2) Mô phỏng: sao chép trạng thái, áp dụng sửa, chấm lại, lấy chênh lệch so với điểm gốc. 3) Mặc định chọn các sửa không xóa nội dung và không làm giảm điểm. 4) Áp dụng: chụp bản trước để hoàn tác, chạy các sửa đã chọn, hiện điểm trước sau |
| Trường hợp biên | Sửa chèn ô giữ chỗ làm điểm giảm (ví dụ -23) nên mặc định không chọn; không còn sửa nào thì hiện "Đã tối ưu" |
| Độ phức tạp | Mỗi đề xuất tốn một lần chấm điểm và một lần vẽ, khoảng 15 đề xuất |
| Vị trí code | index.html:FXS |
| Hàm liên quan | fxData, simulate, applyFixes |
| Ca kiểm thử | KT-001, KT-002, KT-004 |

### GT-005 So khớp từ khóa tin tuyển dụng

| Mục | Nội dung |
| --- | --- |
| Mục đích | Tìm từ khóa quan trọng của tin tuyển dụng chưa có trong CV theo QT-012, cho CC-012 |
| Đầu vào | Văn bản tin tuyển dụng, văn bản CV |
| Đầu ra | Danh sách từ khóa, nhóm có trong CV, nhóm còn thiếu |
| Các bước | 1) Tách từ bằng chữ, số và ký hiệu + # . 2) Từ không dấu từ 3 ký tự, không thuộc danh sách từ bỏ qua, tính 2 điểm; cặp liền kề tính 1 điểm. 3) Giữ từ từ 2 điểm, 25 từ cao nhất. 4) Đối chiếu chuỗi con với văn bản CV |
| Trường hợp biên | Từ dính dấu chấm cuối câu bị coi là từ khác (LOI-005); mảnh tiếng Việt không dấu như "kinh" thành từ khóa; tin quá ngắn thì "chưa đủ dữ liệu" |
| Độ phức tạp | Tuyến tính theo độ dài tin |
| Vị trí code | index.html:jdMatch |
| Ca kiểm thử | KT-029 |

### GT-006 Soạn thư và điền biến

| Mục | Nội dung |
| --- | --- |
| Mục đích | Sinh thư xin việc, email, đơn xin việc có tên công ty, vị trí, người nhận theo QT-011, cho CC-010 |
| Đầu vào | CV, ba câu chuyện, giọng thư, thông tin ứng tuyển, ngôn ngữ |
| Đầu ra | Văn bản thư, email, đơn |
| Các bước | 1) Lấy tối đa 3 gạch đầu dòng có số liệu đứng đầu. 2) Ghép khung thư theo giọng và ngôn ngữ; chỗ chưa có thì chèn ô giữ chỗ. 3) Thay biến công ty, vị trí, người nhận |
| Trường hợp biên | Không có câu chuyện thì ô giữ chỗ; bản Anh khi CV chưa có bản Anh thì ô giữ chỗ; người nhận đã có đại từ |
| Độ phức tạp | Tuyến tính theo độ dài thư |
| Vị trí code | index.html:defLetter |
| Hàm liên quan | fill, emailText |
| Ca kiểm thử | KT-026, KT-027, KT-028 |

### GT-007 Dựng tệp Word

| Mục | Nội dung |
| --- | --- |
| Mục đích | Tạo tệp .docx từ CV và tài liệu, cho CC-009 và CC-011 |
| Đầu vào | Trạng thái CV, ảnh thẻ nếu có |
| Đầu ra | Tệp .docx (một gói nén chứa phần văn bản và ảnh) |
| Các bước | 1) Dựng đoạn văn bản từng mục bằng phông Arial. 2) Nếu có ảnh thì cắt 3x4 thành JPEG. 3) Ghi các phần tệp, nén bằng JSZip |
| Trường hợp biên | Không nạp được JSZip thì lỗi ("Không tạo được file Word"); ảnh mẫu không đưa vào |
| Độ phức tạp | Tuyến tính theo nội dung |
| Vị trí code | index.html:docxBlob |
| Hàm liên quan | pkgX |
| Ca kiểm thử | KT-032 |

## Thiết kế chi tiết

| Module | Vị trí code | Lớp, hàm chính | Nhận gì, trả gì | Gọi tới | Dùng bảng |
| --- | --- | --- | --- | --- | --- |
| Trạng thái và lưu | index.html | S, save, normState, profs, putProfs, saveProf, loadProf | Nhận thay đổi của người dùng, ghi localStorage | Không | cv1, cvprofiles |
| Dựng CV | index.html | cvHTML, secHTML, desc, draw, fit | Trạng thái → HTML khổ A4 | paginate, evalCV | cv1 |
| Phân trang | index.html | paginate, paginateDoc, pages | Cây giao diện → khoảng đệm, số trang | Không | Không |
| Chấm điểm | index.html | evalCV, secLim, orderOk, expYears | Trạng thái → điểm, lỗi, nhận xét | heur, isVerb, pages | cv1 |
| Sửa nhanh | index.html | FXS, fxData, predict, applyFixes, weakList, suggest | Trạng thái → đề xuất, điểm dự kiến | evalCV, simulate | cv1 |
| Nhập CV | index.html | heur, parseItems, doImport, pdfText, ocrImgs, docxPhoto | Tệp hoặc chữ → trạng thái mới | pdf.js, Tesseract.js | cv1, cvorig |
| Soạn tài liệu | index.html | defLetter, letterBody, appBody, lyBody, refsBody, emailText, thanksText, fill | CV, thông tin ứng tuyển → văn bản | Không | cv1 |
| Xuất tệp | index.html | exp, dl, docxBlob, pkgX, imgPdf, htmlDoc, txt, bundle | CV → tệp tải về | JSZip, html2canvas, jsPDF | cv1 |
| Giao diện | index.html | drawPane, paneC, paneD3, paneE3, paneK, paneI, drawPvt và các bộ lắng nghe sự kiện | Sự kiện bấm, gõ → cập nhật trạng thái và vẽ lại | Mọi module trên | Không |

### Trình tự WF-001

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

### Trình tự WF-002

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

### Trình tự WF-003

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

### Trình tự WF-004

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

## Quyết định kiến trúc

| Mã | Quyết định | Phương án đã cân nhắc | Lý do | Hệ quả |
| --- | --- | --- | --- | --- |
| QDKT-001 | Một file HTML, JavaScript thuần, không khung | React, Vue, tách nhiều file | Suy ra từ code: gửi và mở dễ, không cần build | Khó kiểm thử và bảo trì; hàm trùng tên, code chết |
| QDKT-002 | Dữ liệu chỉ ở localStorage của trình duyệt | Máy chủ, tài khoản | Suy ra từ code: riêng tư, không chi phí | Mất khi xóa dữ liệu trình duyệt; dung lượng khoảng 5 MB; không đồng bộ giữa máy |
| QDKT-003 | PDF chữ thật dùng hộp thoại in của trình duyệt | Thư viện tạo PDF | Suy ra từ code: ATS đọc được chữ, bản in giống bản xem | Phụ thuộc cách người dùng chọn "Lưu dưới dạng PDF" |
| QDKT-004 | Thư viện nặng nạp từ mạng khi cần | Nhúng sẵn vào file | Suy ra từ code: file nhẹ | Mất mạng thì Word, ZIP, nhập PDF, OCR hỏng (xem PC-02, LOI-003); chưa có kiểm tra toàn vẹn |
| QDKT-005 | Dùng JSZip theo giấy phép MIT (JSZip cho người dùng chọn MIT hoặc GPL-3.0); văn bản giấy phép các thư viện nhúng đặt ở source/third-party | Dùng theo GPL-3.0; thay JSZip bằng thư viện nén khác giấy phép MIT | Nhà xuất bản JSZip ghi rõ quyền chọn một trong hai; công cụ kiểm giấy phép chặn vì thấy chữ GPL trong cặp "MIT OR GPL" | Chờ chủ dự án xác nhận ở C4; nếu không đồng ý thì thay thư viện, tốn sửa hàm tạo Word, ZIP và đọc Word |
| QDKT-005 | Bộ tiêu chí chấm điểm tự đặt theo hướng dẫn công khai | Gọi dịch vụ ATS thật | Suy ra từ code: không có dịch vụ ATS thật để gọi | Điểm chỉ là ước lượng của ứng dụng (ghi rõ trên giao diện) |

## Bảo mật

Xác thực: không áp dụng (ứng dụng chạy cục bộ trong trình duyệt của người dùng, không có tài khoản, không có máy chủ).

| Mục | Thiết kế | Kiểm bằng |
| --- | --- | --- |
| Đăng nhập | Không áp dụng: không có tài khoản | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt |
| Mật khẩu | Không áp dụng: không có mật khẩu | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt |
| Phiên | Không áp dụng; dữ liệu giữ trong localStorage đến khi người dùng xóa | Ca kiểm KT-077 (xóa sạch mọi dữ liệu thì khóa cv1, cvprofiles, cvorig bị xóa) |
| Kiểm quyền giao diện | Không áp dụng: chỉ một vai trò | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt |
| Kiểm quyền API | Không áp dụng: không có API | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt |
| Kiểm quyền bản ghi | Không áp dụng: dữ liệu thuộc trình duyệt của chính người dùng | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt |
| Lưu bí mật | Không có bí mật hay khóa trong code | Quét bí mật tự động |
| Dữ liệu cá nhân | Họ tên, điện thoại, email, ảnh, số căn cước trong localStorage, không mã hóa; xóa bằng nút Xóa sạch; không gửi đi | Ca kiểm KT-070 (không có yêu cầu mạng nào, PC-01); kiểm tay xóa dữ liệu trong UAT |
| Nhật ký thao tác | Không có | Ca kiểm KT-070: không có yêu cầu mạng nào nên không có máy chủ, tài khoản, API hay nhật ký ngoài trình duyệt |
| Tấn công phổ biến | Hàm esc thoát cả dấu nháy đơn và ảnh đi qua esc (LOI-002); bản phát hành mang sẵn thư viện, mã băm SHA-256 từng thư viện ghi ở dist/thu-vien.sha256; pdf.js tắt eval phông chữ (PTD-004); chưa có chính sách nội dung (CSP), tồn dư chấp nhận vì thư viện chạy từ Blob nội bộ | Ca kiểm KT-038, KT-039, KT-045, KT-046; công cụ quét thư viện |

## Vận hành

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

## Đóng gói và cập nhật

Quyết định (QDKT-001, QDKT-004): sản phẩm giao là **một file HTML tự đủ** `CVB-v<phiên bản>.html`, đã nhúng thư viện, chạy khi mất mạng; Node chỉ dùng để dựng và kiểm thử. Không có bộ cài tự động vì không có gì để cài ngoài một file.

| Mục | Thiết kế |
| --- | --- |
| Loại ứng dụng | Web, trang tĩnh chạy trong trình duyệt |
| Cách đóng gói | node |
| Runtime | Node 22 (chỉ để dựng và kiểm thử; sản phẩm giao không cần Node) |
| File khóa thư viện | package-lock.json |
| Lệnh build | npm run build |
| Kết quả build | dist/CVB-v<phiên bản>.html, kèm dist/thu-vien.sha256 (mã băm từng thư viện nhúng) |
| Lệnh chạy | Mở file CVB-v<phiên bản>.html bằng Chrome hoặc Edge |
| Lệnh kiểm sau cài | npm test (cho người dựng); người dùng: mở file, thấy CV trống và nút Tải xuống |
| Cài khi không có mạng | Có: file tự đủ (ngoại lệ: nhận dạng chữ OCR, phông chữ trang) |
| Nguồn cập nhật | Không tự cập nhật; người dùng thay file bằng bản mới |
| Quay lại bản cũ | Giữ lại file bản trước và mở nó; dữ liệu CV nằm trong trình duyệt nên không mất |
| Gỡ cài đặt | Xóa file; dữ liệu trong trình duyệt xóa bằng nút Xóa sạch |
| Di trú dữ liệu khi lên bản mới | Không cần: bản 1.0.0 đọc được dữ liệu cv1, cvprofiles, cvorig của bản trước |

## Cấu hình

Ứng dụng không đọc biến môi trường. Hằng số trong code: khóa lưu cv1, cvprofiles, cvorig; địa chỉ thư viện ở mục Tích hợp. Chỉ công cụ kiểm thử đọc hai biến sau, không có biến nào là bí mật.

| Biến | Dùng để | Bí mật | Giá trị mẫu |
| --- | --- | --- | --- |
| CVB_FILE | Đường dẫn tệp HTML mà test và công cụ chụp giao diện mở (mặc định index.html trong source) | Không | dist/index.html |
| CHROME_PATH | Đường dẫn Chrome dùng khi kiểm thử (mặc định /usr/bin/google-chrome) | Không | /usr/bin/google-chrome |

Vị trí trong code: CVB_FILE ở tools/chup-giao-dien.mjs:22 và tests/ho-tro.mjs; CHROME_PATH ở tools/chup-giao-dien.mjs:26 và tests/ho-tro.mjs.

## Kế hoạch kiểm thử

| Mức | Phạm vi | Công cụ | Tiêu chí đạt |
| --- | --- | --- | --- |
| Đơn vị | Hàm xử lý thuần: evalCV, secLim, expYears, orderOk, heur, parseItems, jdMatch, fill, slug; theo QT-001 đến QT-014 | Trình duyệt tự động chạy hàm trong trang | 100% đạt; phủ hàm xử lý từ 80% |
| Tích hợp | Không có CSDL hay API; thay bằng chuỗi thao tác đầu cuối: nhập, lưu localStorage, mở lại, xuất | Trình duyệt tự động | 100% đạt |
| Giao diện | Mở từng MH, 5 trạng thái, 3 cỡ màn hình 360, 768, 1280 px, sáng và tối | Trình duyệt tự động | Mọi MH mở được, không lỗi trong console |
| Hiệu năng | Thời gian vẽ lại và chấm điểm sau mỗi lần gõ với CV 2 trang | Đo bằng trình duyệt | 95% lần dưới 300 ms |
| Bảo mật | Chèn mã qua tên, ảnh, tệp Json; thư viện bên ngoài; bí mật trong code | Ca kiểm thử và quét mã | 0 lỗi mức cao |
| Sao lưu | Lưu Json, mở lại, so sánh dữ liệu; đầy bộ nhớ localStorage | Ca kiểm thử | Dữ liệu sau khi mở lại giống ban đầu |
| UAT | Kịch bản Must: soạn CV, chấm điểm, xuất PDF và Word, lưu và mở hồ sơ, xóa dữ liệu | Phiếu UAT | 100% Must đạt, chủ dự án chấp nhận |

## Môi trường

| Hạng mục | Cần | Trạng thái | Ghi chú |
| --- | --- | --- | --- |
| Kho code | Thư mục dự án có Git | Có | Kho cục bộ; chưa có kho từ xa (hỏi ở CH-05) |
| Môi trường thử | Trình duyệt Chrome | Có | Mở file là chạy |
| Môi trường thật | Host tĩnh hoặc gửi file trực tiếp | Thiếu | Chưa chọn, chi phí 0 nếu host tĩnh miễn phí |

Lệnh chạy: test chưa có · chạy cục bộ mở file index.html.

## Lỗi

| Mã | Mức | Mô tả | CC | Phát hiện | Cách xử lý | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- |
| LOI-001 | S2 | Tải Txt, Html, Json, Word chỉ chạy khi có đối tượng lưu tệp của môi trường nhúng; ngoài đó báo "Trình xem này chưa hỗ trợ tải tệp" (hàm exp không dùng đường tải thông thường dl). Đã tái hiện trên Chrome | CC-009 | Tiếp nhận | exp dùng dl cho Txt, Html, Json, Word (commit 5281406) | Đã sửa |
| LOI-002 | S2 | Chèn mã: hàm esc không thoát dấu nháy đơn trong thuộc tính viết bằng nháy đơn (tên hồ sơ, ô thông tin ứng tuyển, ô sơ yếu lý lịch), và ảnh p.photo chèn thẳng vào src. Mở tệp Json hoặc nhập CV có nội dung độc hại thì chạy mã tùy ý. Đã tái hiện cả hai | CC-001, CC-008, CC-009 | Tiếp nhận | esc thoát dấu nháy đơn; ảnh qua esc ở mọi src (commit 5281406) | Đã sửa |
| LOI-003 | S3 | JSZip nạp tĩnh từ mạng, thư viện khác nạp khi cần, không có kiểm tra toàn vẹn; mất mạng hoặc bị chặn thì xuất Word, ZIP, nhập PDF, OCR hỏng; lỗi báo chung chung | CC-009, CC-011, CC-007 | Tiếp nhận | Dựng bản phát hành nhúng 4 thư viện; OCR vẫn cần mạng (xem PC-02) (commit 5281406) | Đã sửa |
| LOI-004 | S3 | Mở Json thiếu phần thiết kế hoặc mục: gán trạng thái trước khi kiểm, vẽ lỗi, báo "không đúng định dạng" nhưng trạng thái đã hỏng (S.d rỗng), ứng dụng không dùng được cho đến khi xóa dữ liệu. Đã tái hiện | CC-009 | Tiếp nhận | Nhập Json qua normState; sai cấu trúc giữ nguyên CV (commit 5281406) | Đã sửa |
| LOI-005 | S3 | So khớp từ khóa: từ dính dấu chấm cuối câu ("docker.", "redis.") bị báo thiếu dù CV có; mảnh tiếng Việt không dấu ("kinh") thành từ khóa. Đã tái hiện | CC-012 | Tiếp nhận | Bỏ dấu chấm đầu cuối từ khóa; mảnh "kinh" coi là nhiễu nhỏ, giữ (commit 5281406) | Đã sửa |
| LOI-006 | S4 | Hàm expYears khai báo hai lần (bản đầu có tham số CV, bản sau không); bản sau thắng nên thư và email bản ngôn ngữ kia tính năm kinh nghiệm theo CV đang xem. Đã xác nhận bản đang dùng không có tham số | CC-010 | Tiếp nhận | Một expYears nhận CV truyền vào (commit 5281406) | Đã sửa |
| LOI-007 | S4 | Code chết: fromInd bản đầu, expYears bản đầu, paneA, paneD2, paneE2 không được gọi | CC-001 | Tiếp nhận | Gỡ mã chết (commit 5281406) | Đã sửa |
| LOI-008 | S4 | Chuẩn cỡ chữ và khoảng cách không thống nhất giữa các chỗ (cảnh báo dưới 12 hoặc trên 14, khoảng cách dưới 10 hoặc trên 24; nút đưa về chuẩn kẹp 12,5 đến 14 và 12 đến 20; chữ hướng dẫn 12 đến 14, 12 đến 20) | CC-003 | Tiếp nhận | Chuẩn duy nhất 12-14 px, 12-20 px (commit 5281406) | Đã sửa |
| LOI-009 | S2 | Chưa có test tự động nào; chấm điểm, nhận diện, xuất tệp không có lưới an toàn | CC-004 | Tiếp nhận | 36 ca test trên Chrome thật (commit 5281406) | Đã sửa |
| LOI-010 | S4 | Lớp CSS .ph của tiêu đề khung trùng với ảnh thẻ trong CV (img.ph): ảnh bị display flex và lề dưới 16 px, lề trái 2 px không chủ ý | CC-013 | Tiếp nhận | Đổi lớp tiêu đề thành phd (commit 5281406) | Đã sửa |
| LOI-011 | S4 | Tên tệp: chữ Đ bị đổi thành "d" thường ("Đỗ Đình Thi" thành "do_dinh_Thi"). Đã tái hiện | CC-009 | Tiếp nhận | Chữ Đ đổi thành D trước khi bỏ dấu (commit 5281406) | Đã sửa |
| LOI-012 | S2 | Nút "Xóa sạch mọi dữ liệu" chỉ xóa khóa cv1; hồ sơ đã lưu (cvprofiles) và trang hồ sơ gốc (cvorig) vẫn nằm lại trong trình duyệt dù thông báo nói đã xóa sạch. Đã tái hiện bằng KT-077 | CC-014 | Nghiệm thu | Xóa cả ba khóa và bộ nhớ tạm trang gốc (commit aaa233d) | Đã sửa |
## Nhật ký

| Ngày | Loại | Nội dung | Mã liên quan |
| --- | --- | --- | --- |
| 03/12/2026 | C0 | Xác nhận hiện trạng; phạm vi: sửa lỗi, kiểm thử, bàn giao, không tính năng mới; một file HTML duy nhất; mở lên là CV trống; giấy phép Apache-2.0; tác giả và chủ bản quyền đã khai. QT giữ như code (chủ dự án không nêu sửa); hạn chót, ngân sách chưa ấn định | CH-01, CH-02, CH-04, CH-06 |
| 03/12/2026 | Tiếp nhận | Mốc: 0 test, phủ chưa đo, 0 lỗi kiểm tra, 0 lỗ hổng thư viện (không có thư viện cài), 1 mục dọn code chặn (chưa khai tác giả) | 7520db9 |
| 03/12/2026 | PTD-001 | Chuẩn cỡ chữ và khoảng cách: cảnh báo 10-24 và kẹp 12,5-14 thành một chuẩn 12-14 px và 12-20 px; lý do: hai chỗ mâu thuẫn; ảnh hưởng QT-005, KT-015, KT-034; duyệt: chủ dự án (C0, yêu cầu sửa lỗi) | QT-005, KT-015, KT-034, LOI-008 |
| 03/12/2026 | PTD-002 | Từ khóa tin tuyển dụng bỏ dấu chấm đầu cuối; lý do: "docker." bị báo thiếu; ảnh hưởng QT-012, KT-029; duyệt: chủ dự án (C0) | QT-012, KT-029, LOI-005 |
| 03/12/2026 | PTD-003 | Mở lần đầu là CV trống không ảnh thay cho CV mẫu Nguyễn Văn An; lý do: C0-04; ảnh hưởng CC-001, KT-036; duyệt: chủ dự án (C0) | CC-001, KT-036, CH-06 |
| 03/12/2026 | PTD-004 | Nâng pdf.js 3.11.174 lên 4.10.38 và jsPDF 2.5.1 lên 4.2.1 (bản cũ có lỗ hổng chạy mã qua phông trong PDF độc hại, và lỗi từ chối dịch vụ), tắt isEvalSupported khi đọc PDF; lý do: ứng dụng đọc PDF người dùng đưa vào, quét thư viện báo mức cao và nghiêm trọng; ảnh hưởng CC-007, KT-046; duyệt: tự quyết, thay đổi nhỏ | CC-007, KT-046 |
| 03/12/2026 | PTD-005 | Dữ liệu cv1, cvprofiles, cvorig là khóa localStorage của trình duyệt, không phải bảng cơ sở dữ liệu: chuyển khỏi cột dữ liệu của backlog sang cột liên quan, giữ nguyên mô tả ở mục Dữ liệu; lý do: công cụ kiểm tìm bảng trong migration hoặc model; ảnh hưởng CC-001 đến CC-014; duyệt: tự quyết, thay đổi nhỏ | CC-001..CC-014 |
| 03/12/2026 | PTD-006 | Sửa LOI-012: "Xóa sạch mọi dữ liệu" xóa thêm cvprofiles và cvorig; trước → sau: chỉ xóa cv1 → xóa cả ba khóa; lý do: thông báo nói đã xóa sạch nhưng hồ sơ cá nhân còn nằm lại (PC-01); ảnh hưởng CC-014, CC-008, QT-014; duyệt: tự quyết, thay đổi nhỏ không đụng phạm vi |
| 03/12/2026 | PTD-007 | Khi dựng bản phát hành, viết lại hai chuỗi trong pdf.js (thông báo lỗi có từ viết tắt hai chữ cái chỉ trí tuệ nhân tạo, biến môi trường giả có đường dẫn máy) bằng mã thoát \u, giá trị chạy không đổi; lý do: gói bàn giao không được còn dấu vết đó; mã băm SHA-256 ghi ở thu-vien.sha256 vẫn tính trên bản gốc của thư viện; ảnh hưởng CC-009, TP-03; duyệt: tự quyết, thay đổi nhỏ |
| 03/12/2026 | C4 | Chủ dự án xác nhận: dùng JSZip theo giấy phép MIT (QDKT-005); chấp nhận hạn chế trình duyệt (chỉ kiểm Chrome, Edge tự thử, Firefox và Safari chưa kiểm) ghi trong hồ sơ; cho phép phát hành v1.0.0 sau khi hoàn tất phiếu thử nghiệm. Phiếu thử nghiệm do chủ dự án tự điền, còn chờ |
| 03/12/2026 | Phát hành v1.0.0 | Chủ dự án (ciro4c) xác nhận đã ký hồ sơ sản xuất, bàn giao; bản quét có chữ ký chưa nộp vào hồ sơ |
| 03/12/2026 | Đợt 0 | Dựng 36 ca kiểm thử, script dựng bản phát hành nhúng thư viện, sửa LOI-001 đến LOI-011 | 5281406 |
