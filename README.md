# Điều khiển Android bằng giọng nói

## Cách 1: Lấy APK không cần cài gì (GitHub Actions)
1. Tạo repo mới trên GitHub, đẩy toàn bộ thư mục này lên nhánh `main`.
2. Vào tab **Actions** > workflow **Build APK** > chờ chạy xong (~3-5 phút).
3. Cuộn xuống mục **Artifacts**, tải `VoiceControl-debug-apk`, giải nén ra file `app-debug.apk`.
4. Chép sang điện thoại, cho phép cài từ nguồn không xác định, cài đặt.

## Cách 2: Android Studio
Mở thư mục này bằng Android Studio > Build > Build APK(s).
APK ở `app/build/outputs/apk/debug/app-debug.apk`.

## Sử dụng
Mở app > cấp quyền micro > bật dịch vụ trong Cài đặt > Trợ năng.
Lệnh: "quay lại", "trang chủ", "cuộn xuống", "nhấn Đăng nhập", "mở YouTube", "gõ xin chào"...
