# SỔ THU CHI

Ứng dụng PWA quản lý thu chi cá nhân bằng tiếng Việt. Giao diện chạy trên trình duyệt, dữ liệu giao dịch được lưu cục bộ bằng IndexedDB và không gửi lên máy chủ. Ứng dụng có thể cài lên màn hình chính iPhone và dùng ngoại tuyến sau lần mở đầu tiên.

## Chạy thử trên máy tính

Mở terminal tại thư mục dự án và chạy một máy chủ tĩnh, ví dụ:

```bash
python -m http.server 8000
```

Mở `http://localhost:8000`. Service Worker cần HTTP hoặc HTTPS; không mở trực tiếp `index.html` bằng `file://`.

## Tính năng

- Tạo, sửa, xóa giao dịch thu, chi và chuyển tiền giữa các ví.
- Xem số dư từng ví, tổng thu chi, tìm kiếm và lọc giao dịch.
- Báo cáo ngày, tuần, tháng, năm hoặc khoảng ngày tùy chọn; so sánh thu chi 6 tháng và phân loại chi tiêu.
- Ngân sách theo tháng và cảnh báo khi phát sinh chi vượt giới hạn.
- Danh mục và ví tùy chỉnh, giao diện sáng/tối.
- Xuất CSV UTF-8 có BOM để mở bằng Excel; sao lưu/khôi phục JSON.
- Không có dữ liệu mẫu hoặc giao dịch thật được dùng để chạy thử.

## Triển khai miễn phí bằng GitHub Pages

1. Tạo một repository GitHub mới và đưa toàn bộ nội dung thư mục này vào nhánh `main`.
2. Mở **Settings → Pages**.
3. Trong **Build and deployment**, chọn **Deploy from a branch**, chọn nhánh `main` và thư mục `/ (root)`, rồi bấm **Save**.
4. Chờ GitHub Pages triển khai và mở URL được cung cấp (dạng `https://ten-tai-khoan.github.io/ten-repository/`). PWA dùng đường dẫn tương đối nên cũng hoạt động trong đường dẫn repository.

GitHub Pages cung cấp HTTPS miễn phí. Hosting là cần thiết để ứng dụng truy cập được khi máy tính cá nhân đã tắt; dữ liệu thu chi vẫn nằm trong IndexedDB trên từng thiết bị và không đồng bộ giữa iPhone với máy tính. Hãy sao lưu JSON và lưu vào iCloud Drive/Google Drive qua bảng chia sẻ hoặc ứng dụng Tệp để chuyển dữ liệu.

## Cài trên iPhone

1. Mở URL GitHub Pages bằng **Safari** trên iPhone.
2. Chạm nút **Chia sẻ** (hình vuông có mũi tên lên).
3. Chọn **Thêm vào MH chính** (Add to Home Screen), chỉnh tên nếu muốn rồi chọn **Thêm**.
4. Khởi chạy từ biểu tượng Sổ Thu Chi. Mở ứng dụng khi có mạng ít nhất một lần để tải tài nguyên offline.

Safari chỉ cài PWA từ HTTPS (hoặc localhost trong môi trường phát triển). Giao dịch được giữ khi đóng ứng dụng thông thường, nhưng việc xóa dữ liệu trang web Safari có thể xóa IndexedDB. Sao lưu JSON định kỳ để khôi phục khi đổi máy hoặc xóa dữ liệu trình duyệt.

## Quyền riêng tư và cập nhật

Ứng dụng không tích hợp analytics, CDN, quảng cáo hay máy chủ lưu giao dịch. Khi phát hành phiên bản mới, tăng tên cache `so-thu-chi-v2` trong `sw.js`; Service Worker xóa cache giao diện cũ khi kích hoạt nhưng không xóa IndexedDB.
