DEEP CONVERSATION FOR TWO
=========================

Cách chạy trên máy tính (Windows / macOS / Linux)
1. Giải nén thư mục.
2. Mở Terminal / PowerShell tại thư mục có file index.html.
3. Chạy lệnh:
   python -m http.server 8000 --bind 0.0.0.0
4. Trên máy tính mở: http://127.0.0.1:8000

Để điện thoại cùng Wi-Fi truy cập:
1. Tìm địa chỉ IPv4 của máy tính:
   - Windows: chạy `ipconfig`, xem dòng IPv4 Address của Wi-Fi.
   - macOS: System Settings > Wi-Fi > Details, xem IP Address.
   - Linux: chạy `hostname -I`.
2. Trên điện thoại đang dùng cùng mạng Wi-Fi, mở:
   http://DIA-CHI-IP-MAY-TINH:8000
   Ví dụ: http://192.168.1.15:8000
3. Nếu Windows Firewall hỏi, cho phép Python trên mạng Private.

Lưu ý:
- 127.0.0.1 chỉ trỏ về chính thiết bị đang mở trình duyệt. Vì vậy điện thoại cần dùng IP LAN của máy tính, không dùng 127.0.0.1.
- Máy tính phải đang bật và server đang chạy thì điện thoại mới truy cập được.
- Đây là trang tĩnh, không cần cài thư viện, không gửi dữ liệu lên Internet.
- Tiến độ đánh dấu câu hỏi chỉ lưu trong phiên trang hiện tại; tải lại trang sẽ reset.
- Dừng server bằng Ctrl+C trong cửa sổ Terminal / PowerShell.
