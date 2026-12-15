# Lab 7: CameraX, Runtime Permissions & ImageCapture

## 👤 Thông tin sinh viên
- **Họ và tên:** *Điền tên của bạn*
- **Mã số sinh viên (MSSV):** 2500114656
- **Lớp / Trường:** Trường Cao đẳng Văn Lang Sài Gòn (VLSC)
- **Môn học:** Phát triển Ứng dụng Di động Tích hợp AI (Buổi 09 - Lab 7)

---

## 📱 Mô tả ứng dụng
Ứng dụng Android phát triển bằng **Kotlin** sử dụng **Jetpack CameraX** để quản lý camera thời gian thực và xử lý ảnh chụp tĩnh:
1. **Runtime Permissions:** Xin quyền truy cập `CAMERA` chuẩn từ Android 6.0 trở lên sử dụng `ActivityResultLauncher`.
2. **Preview Surface:** Hiển thị khung xem trước camera thời gian thực trên `PreviewView`.
3. **ImageCapture & Bitmap Conversion:** Chụp ảnh chất lượng cao, tự động giải phóng bộ đệm khung hình (`ImageProxy.close()`), giảm mẫu (`inSampleSize = 2`) tránh tràn bộ nhớ (OOM) và xoay đúng chiều dọc thiết bị dựa trên `rotationDegrees`.
4. **Đổi Camera (Switch Camera):** Cho phép chuyển đổi linh hoạt giữa Camera trước (Front) và Camera sau (Back).
5. **Giao diện chuẩn:** Xây dựng bằng `ConstraintLayout`, `ViewBinding`, và toàn bộ chuỗi ký tự được khai báo trong `strings.xml`.

---

## 📸 Hình ảnh minh chứng (Screenshots)

> *Lưu ý: Tạo thư mục `screenshots/` ở thư mục gốc project và lưu ảnh với các tên tương ứng bên dưới.*

| 1. Xin quyền Camera | 2. Xem trước (Preview) | 3. Đã chụp ảnh (Thumbnail) | 4. Từ chối quyền |
| :---: | :---: | :---: | :---: |
| ![Permission Dialog](screenshots/01_permission_dialog.png) | ![Camera Preview](screenshots/02_camera_preview.png) | ![Captured Image](screenshots/03_capture_success.png) | ![Permission Denied](screenshots/04_permission_denied.png) |

---

## 🚀 Hướng dẫn cài đặt và chạy ứng dụng

### 1. Yêu cầu hệ thống
- **Android Studio:** Koala / Ladybug / 2024.x trở lên.
- **JDK:** Java 11.
- **Android SDK:** Compile SDK 35, Min SDK 24.
- **Thiết bị chạy:** 
  - Android Emulator (AVD): Cần bật tính năng Camera (Vào *Device Manager > Edit > Show Advanced Settings > Camera Back/Front: Emulated/VirtualScene*).
  - Hoặc thiết bị thật (Real Device) chạy Android 7.0 (API 24) trở lên.

### 2. Các bước khởi chạy
1. Mở dự án trong Android Studio.
2. Chờ Gradle Sync hoàn tất (dự án đã được cấu hình sẵn `android.useAndroidX=true` và các thư viện `camerax:1.4.1`).
3. Chọn thiết bị ảo hoặc thiết bị thật.
4. Bấm **Run 'app'** (phím tắt `Shift + F10`).

---

## 🛠 Hướng dẫn các bước chụp hình minh chứng cho báo cáo

Để tạo đủ bộ ảnh minh chứng đưa vào file `README.md` và nộp bài:

1. **Ảnh 1 - Hộp thoại xin quyền (`01_permission_dialog.png`):**
   - Đỡ hoặc xóa app khỏi máy/AVD, rồi cài mới và mở ứng dụng lần đầu.
   - Khi hộp thoại `"Allow Lab7 CameraX to take pictures and record video?"` xuất hiện, nhấn tổ hợp phím **`Ctrl + S`** (trên Emulator) hoặc nút **Volume Down + Power** (trên máy thật) để chụp ảnh màn hình.

2. **Ảnh 2 - Khung xem trước Camera thời gian thực (`02_camera_preview.png`):**
   - Bấm chọn **"While using the app"** để cấp quyền.
   - CameraX khởi tạo thành công và luồng Preview hình ảnh thời gian thực hiển thị trên màn hình. Thực hiện chụp màn hình.

3. **Ảnh 3 - Chụp ảnh thành công và hiển thị Thumbnail (`03_capture_success.png`):**
   - Bấm nút **"Chụp ảnh"**.
   - Ảnh chụp xuất hiện ở `ImageView` thumbnail góc dưới bên trái, đồng thời xuất hiện thông báo Toast (ví dụ: `Đã chụp ảnh 960 x 1280 px`). Thực hiện chụp màn hình.

4. **Ảnh 4 - Chuyển đổi Camera Trước/Sau (`04_switch_camera.png`):**
   - Bấm nút **"Đổi Camera (Trước/Sau)"** góc trên bên phải để chuyển sang camera trước (hoặc ngược lại). Thực hiện chụp màn hình.

5. **Ảnh 5 - Từ chối quyền Camera (`05_permission_denied.png`):**
   - Vào **Cài đặt (Settings) > Ứng dụng (Apps) > Lab7 CameraX > Quyền (Permissions) > Camera > Deny (Từ chối)**.
   - Mở lại ứng dụng, màn hình sẽ hiển thị Toast thông báo từ chối quyền. Thực hiện chụp màn hình.

6. **Lưu ảnh và dán vào thư mục `screenshots/`:**
   - Đặt tên các tệp ảnh dạng `01_permission_dialog.png`, `02_camera_preview.png`, `03_capture_success.png`, `04_permission_denied.png`.
   - Copy tệp vào thư mục `screenshots/` trong dự án trước khi push lên GitHub.

---

## 📋 Kiểm thử Checklist (5 phút)
- [x] Xin quyền đúng quy trình Runtime Permission.
- [x] Hiển thị Preview thời gian thực mượt mà.
- [x] Chụp ảnh thành công, xoay đúng chiều dọc, hiển thị lên Thumbnail.
- [x] Gọi `image.close()` đúng chỗ trong `finally` (chụp liên tiếp 5-10 lần không bị đè/treo bộ đệm).
- [x] Nút Đổi camera trước/sau hoạt động ổn định.
- [x] Xử lý mượt khi từ chối quyền, không bị sập (crash) ứng dụng.
