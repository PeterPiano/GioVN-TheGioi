# Giờ Việt Nam & Thế Giới v3.1 (`gio-vn-the-gioi.apk`)

Ứng dụng Android so sánh trực tiếp **Giờ Việt Nam (UTC+7)** với toàn bộ các quốc gia và vùng lãnh thổ trên thế giới theo thời gian thực 24/24, tự động cập nhật **Giờ Mùa Hè (DST)** theo chuẩn IANA, hỗ trợ song ngữ **Tiếng Việt / English**.

## Tính năng mới trong phiên bản v3.1 (Nhắc trước 15 phút & Bật màn hình thông báo)
- **Tự động nhắc trước 15 phút (và tùy chọn 5 / 15 / 30 / 60 phút):** Khi đặt lịch hẹn theo giờ nước ngoài, ứng dụng tự động lên lịch **2 mốc thông báo hệ thống Android** (`@capacitor/local-notifications` kênh ưu tiên cao *Heads-up*):
  1. **Nhắc trước 15 phút:** Bật thông báo nổi trên màn hình điện thoại, rung và đổ chuông báo trước 15 phút để bạn chuẩn bị.
  2. **Nhắc đúng giờ hẹn:** Báo thức đúng thời điểm diễn ra cuộc hẹn.
- **Hộp thoại nhắc nhở nổi bật ngay trên màn hình (In-app Modal Popup):** Đúng mốc 15 phút trước giờ hẹn hoặc đúng giờ hẹn, bảng thông báo lớn tự động bật lên giữa màn hình hiển thị rõ tiêu đề, giờ Việt Nam và giờ địa phương của nước đối tác kèm nút **Nhắc lại 5p** hoặc **Đã biết / Tắt**.

## Cách xuất file `gio-vn-the-gioi.apk` trên GitHub
1. Giải nén file ZIP này.
2. Đẩy toàn bộ các file và thư mục bên trong thư mục `gio-vn-the-gioi` (gồm cả `.github` và `assets`) lên nhánh `main` của Repository trên GitHub.
3. Vào tab **Actions** trên GitHub, chờ tiến trình **Build Android APK** chạy xong (hiện dấu tích xanh).
4. Tải gói **gio-vn-the-gioi** trong mục **Artifacts**, giải nén lấy file **`gio-vn-the-gioi.apk`** và cài lên điện thoại Android.
