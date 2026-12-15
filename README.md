# Lab 7: CameraX, Runtime Permissions & ImageCapture

## Thông tin sinh viên

- **Họ và tên:** Hoàng Khương Duy
- **MSSV:** 2500114656
- **Môn học:** Phát triển Ứng dụng Di động Tích hợp AI (Buổi 09 - Lab 7)

---

## Mô tả ứng dụng

Ứng dụng Android phát triển bằng **Kotlin** sử dụng **Jetpack CameraX** để quản lý camera thời gian thực và xử lý ảnh chụp tĩnh:

1. **Runtime Permissions:** Xin quyền truy cập `CAMERA` chuẩn từ Android 6.0 trở lên sử dụng `ActivityResultLauncher`.
2. **Preview Surface:** Hiển thị khung xem trước camera thời gian thực trên `PreviewView`.
3. **ImageCapture & Bitmap Conversion:** Chụp ảnh chất lượng cao, tự động giải phóng bộ đệm khung hình (`ImageProxy.close()`), giảm mẫu (`inSampleSize = 2`) tránh tràn bộ nhớ (OOM) và xoay đúng chiều dọc thiết bị dựa trên `rotationDegrees`.
4. **Đổi Camera (Switch Camera):** Cho phép chuyển đổi linh hoạt giữa Camera trước (Front) và Camera sau (Back).
5. **Giao diện chuẩn:** Xây dựng bằng `ConstraintLayout`, `ViewBinding`, và toàn bộ chuỗi ký tự được khai báo trong `strings.xml`.

---

## Hình ảnh minh chứng (Screenshots)

### 1. Xin quyền Camera

<p>
  <img src="https://github.com/user-attachments/assets/554d1fae-c9e7-4e28-9d5e-bb3ba92cc490" width="380" alt="Xin quyền Camera" />
</p>

---

### 2. Xem trước (Preview)

<p>
  <img src="https://github.com/user-attachments/assets/b796ba4d-d799-40f5-84f9-184f9807dddf" width="380" alt="Xem trước Preview" />
</p>

---

### 3. Đã chụp ảnh (Thumbnail)

<p>
  <img src="https://github.com/user-attachments/assets/7d0f3669-5864-461a-b288-8897f3bae816" width="380" alt="Đã chụp ảnh Thumbnail" />
</p>

---

### 4. Từ chối quyền

<p>
  <img src="https://github.com/user-attachments/assets/d2b9a1e9-3bbb-460e-adc6-5f04f945daa0" width="380" alt="Từ chối quyền" />
</p>

---

## Hướng dẫn cài đặt và chạy ứng dụng

### 1. Yêu cầu hệ thống

- **Android Studio:** Koala / Ladybug / 2024.x trở lên.
- **JDK:** Java 11.
- **Android SDK:** Compile SDK 35, Min SDK 24.
- **Thiết bị chạy:**
  - **Android Emulator (AVD):** Cần bật tính năng Camera (Vào *Device Manager > Edit > Show Advanced Settings > Camera Back/Front: Emulated/VirtualScene*).
  - Hoặc **Thiết bị thật (Real Device)** chạy Android 7.0 (API 24) trở lên.

### 2. Các bước khởi chạy

1. Mở dự án trong Android Studio.
2. Chờ Gradle Sync hoàn tất (dự án đã được cấu hình sẵn `android.useAndroidX=true` và các thư viện `camerax:1.4.1`).
3. Chọn thiết bị ảo hoặc thiết bị thật.
4. Bấm **Run 'app'** (phím tắt `Shift + F10`).

---

## Kiểm thử Checklist (5 phút)

- [x] Xin quyền đúng quy trình Runtime Permission.
- [x] Hiển thị Preview thời gian thực mượt mà.
- [x] Chụp ảnh thành công, xoay đúng chiều dọc, hiển thị lên Thumbnail.
- [x] Gọi `image.close()` đúng chỗ trong `finally` (chụp liên tiếp 5-10 lần không bị đè/treo bộ đệm).
- [x] Nút Đổi camera trước/sau hoạt động ổn định.
- [x] Xử lý mượt khi từ chối quyền, không bị sập (crash) ứng dụng.
