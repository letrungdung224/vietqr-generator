# Tạo mã VietQR chuyển khoản — VietQR Bank Transfer Generator

🇻🇳 Tạo mã QR chuyển khoản đúng chuẩn VietQR (EMVCo/NAPAS, GUID `A000000727`, dịch vụ `QRIBFTTA`, mã kiểm tra CRC16-CCITT) cho 30 ngân hàng Việt Nam. Người quét mã chỉ cần xác nhận vì số tài khoản, số tiền và nội dung đã điền sẵn.

🇬🇧 Generate a standards-compliant VietQR bank-transfer QR code (EMVCo/NAPAS, GUID `A000000727`, service `QRIBFTTA`, CRC16-CCITT checksum) for 30 Vietnamese banks. Whoever scans it just confirms, because the account number, amount and message are pre-filled.

**Dùng trực tuyến / Use it online:** https://www.enterfun.app/tools/vietqr-generator

## Tính năng (Tiếng Việt)

- Chọn ngân hàng theo mã BIN chính xác (Vietcombank 970436, MB Bank 970422, Techcombank 970407, …)
- Tên chủ tài khoản tự chuyển thành chữ in hoa không dấu
- Số tiền và nội dung chuyển khoản không bắt buộc
- Tải mã QR dạng ảnh PNG, sao chép chuỗi payload VietQR
- Bộ mã hóa QR (byte mode, phiên bản 1–10, mức sửa lỗi M/L) viết ngay trong file — không thư viện ngoài
- Giao diện song ngữ Việt/Anh (nút VI/EN), chạy tốt trên điện thoại và máy tính
- Một file HTML duy nhất, không thư viện ngoài, không cần mạng sau khi tải

## Features (English)

- Pick a bank by its correct BIN (Vietcombank 970436, MB Bank 970422, Techcombank 970407, …)
- Account holder name auto-converted to uppercase without diacritics
- Optional amount and transfer message
- Download the QR as a PNG image, copy the VietQR payload string
- QR encoder (byte mode, versions 1–10, error-correction level M/L) written inside the file — no external libraries
- Bilingual Vietnamese/English interface (VI/EN toggle), responsive on phone and desktop
- A single HTML file, no external libraries, works offline after loading

## Cách dùng / How to use

🇻🇳 Chọn ngân hàng, nhập số tài khoản, bấm "Tạo mã VietQR", rồi tải ảnh PNG hoặc chụp màn hình để gửi cho người chuyển. Kiểm tra kỹ số tài khoản trước khi chia sẻ.

🇬🇧 Choose the bank, enter the account number, press "Generate VietQR code", then download the PNG or screenshot it for the payer. Double-check the account number before sharing.

Mở trực tiếp file `index.html` trong trình duyệt, hoặc dùng bản trực tuyến tại EnterFun ở liên kết trên.

Open `index.html` directly in a browser, or use the online version on EnterFun at the link above.

## Riêng tư / Privacy

🇻🇳 Mọi dữ liệu chỉ xử lý ngay trên trình duyệt của bạn. Không máy chủ, không theo dõi, không gửi dữ liệu đi đâu.

🇬🇧 Everything is computed locally in your browser. No server, no tracking, nothing is sent anywhere.

## Tác giả & giấy phép / Author & License

- Tác giả / Author: **Lê Trung Dũng**
- Giấy phép / License: [MIT](LICENSE)
- Một công cụ nhỏ của / A small tool by [EnterFun](https://www.enterfun.app/tools/vietqr-generator)
