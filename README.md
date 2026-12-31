# ThanhBui CAN Logger: nơi lưu phiên bản

Kho này chỉ lưu file cài của app Android ThanhBui CAN Logger. App tự tìm bản mới tại đây.

- **Cài lần đầu:** tải file `.apk` mới nhất trong thư mục [apk](apk) rồi cài trên điện thoại (Android 12 trở lên).
- **Những lần sau:** mở app, vào thẻ **Cập nhật** và bấm **Kiểm tra bản mới**.
- Phần mềm cho mạch ESP32-S3 đi kèm sẵn trong app.

File `phien-ban.json` cho app biết bản mới nhất là bản nào và tải ở đâu. Mỗi file `.apk` phải ký cùng khóa với bản trước. Không đưa mật khẩu Wi-Fi hay khóa ký lên kho này.

File `bang-ma.cbt` là dữ liệu đã mã hóa cho thẻ Phân tích log và thẻ Hỏi BMS. App cần mã mở khóa để đọc.
