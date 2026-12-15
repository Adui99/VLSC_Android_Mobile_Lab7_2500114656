# Báo cáo Sử dụng Công cụ AI (AI Disclosure Log)

- **Họ và tên:** *Điền tên của bạn*
- **MSSV:** 2500114656
- **Dự án:** Lab 7 - CameraX, Runtime Permissions & ImageCapture

---

## 1. Các công cụ AI đã sử dụng
- **Android Studio Agent / Gemini Assistant**: Hỗ trợ phân tích mã nguồn, kiểm tra file PDF yêu cầu đề bài, phát hiện lỗi biên dịch Gradle và gỡ lỗi (debug) mã nguồn.

---

## 2. Các câu lệnh (Prompts) chính đã sử dụng
1. `"kiểm tra log lỗi project lab7 và tiến hành debug, đảm bảo chạy đúng và đủ theo file @Session 09 – Lab 7 CameraX, Runtime Permissions & ImageCapture.pdf . Viết file README.md. Hướng dẫn các bước chụp hình minh chứng. Tôi sẽ tự up lên github sau"`

---

## 3. Nội dung AI hỗ trợ & phần sinh viên tiếp thu / điều chỉnh

| Nội dung hỗ trợ từ AI | Chi tiết mã nguồn / Cấu hình | Phần sinh viên tiếp thu / tự điều chỉnh |
| :--- | :--- | :--- |
| **Phát hiện & sửa lỗi biên dịch Gradle** | Thêm `android.useAndroidX=true` vào `gradle.properties` để giải quyết xung đột thư viện AndroidX với Gradle 8.7.3. | Hiểu rõ nguyên nhân do các thư viện CameraX và Material Components yêu cầu bật AndroidX flag trong `gradle.properties`. |
| **Dọn dẹp thư viện phụ thuộc (Dependencies)** | Loại bỏ bản khai báo trùng lặp `camera-view` không đúng chuẩn phiên bản trong `libs.versions.toml` và `build.gradle.kts`. | Nắm vững cách quản lý thư viện qua Version Catalog (`libs.versions.toml`). |
| **Sửa lỗi cú pháp dán mã nguồn** | Xóa các số trang thừa (`9`, `10`, `11`) trong file `MainActivity.kt` bị dán nhầm từ tài liệu PDF. | Đã đọc lại toàn bộ `MainActivity.kt`, kiểm tra logic các hàm `startCamera()`, `capturePhoto()`, `imageProxyToBitmap()`. |
| **Bổ sung alias Theme** | Thêm alias `<style name="Theme.Lab7">` trong `themes.xml` đồng bộ với tên chủ đề đề bài. | Hiểu cơ chế khai báo Theme trong `res/values/themes.xml` và liên kết trong `AndroidManifest.xml`. |
| **Viết tài liệu README.md & Hướng dẫn chụp ảnh** | Viết cấu trúc `README.md` theo thang điểm Rubric nghiệm thu Lab 7 và hướng dẫn từng bước chụp ảnh minh chứng. | Tự chụp ảnh trên ứng dụng thực tế và cập nhật lại thông tin cá nhân trước khi push lên GitHub. |

---

## 4. Cam kết tính chính xác & Bảo mật dữ liệu
- Sinh viên đã kiểm tra lại toàn bộ mã nguồn, thực hiện build ứng dụng thành công (`BUILD SUCCESSFUL`).
- Tuân thủ quy định quyền riêng tư (MĐTCTN1): Dữ liệu hình ảnh chụp từ Camera chỉ xử lý trên bộ nhớ RAM thiết bị (Bitmap), không tự động lưu trữ trái phép hoặc truyền tải ra bên ngoài.
