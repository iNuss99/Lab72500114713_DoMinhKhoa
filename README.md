# Lab 7 - CameraX, Runtime Permissions & ImageCapture

- **Sinh viên thực hiện:** Đỗ Minh Khoa
- **MSSV:** 2500114713
- **Môn học:** Phát triển Ứng dụng Di động Tích hợp AI (Buổi 09)
- **Trường:** Cao đẳng Văn Lang Sài Gòn

## Giới thiệu bài làm
Đây là bài thực hành Lab 7 xây dựng ứng dụng chụp ảnh trực tiếp trong app bằng Kotlin và thư viện CameraX thay vì gọi app camera mặc định của máy.

Các chức năng đã hoàn thiện trong bài:
- **Xin quyền Runtime:** Kiểm tra và xin quyền Camera cùng quyền đọc bộ nhớ/ảnh trước khi mở camera. Nếu người dùng bấm từ chối thì hiện thông báo hướng dẫn chứ app không bị văng (crash).
- **Camera Preview:** Dùng `PreviewView` gắn với vòng đời của `MainActivity` (`LifecycleOwner`) để tự động bật/tắt camera khi mở hoặc thoát app, tránh lỗi chiếm dụng camera.
- **Chụp ảnh & Xử lý Bitmap:** Dùng `ImageCapture` để chụp ảnh, đọc dữ liệu từ `ImageProxy` chuyển thành `Bitmap` (có giảm kích thước bằng `inSampleSize = 2` và xoay lại góc ảnh cho đúng chiều dọc), sau đó hiển thị lên góc dưới màn hình và gọi `image.close()` để giải phóng bộ nhớ đệm.
- **Đổi Camera:** Hỗ trợ chuyển đổi qua lại giữa camera trước và camera sau.

## Công nghệ sử dụng
- Ngôn ngữ: Kotlin
- Giao diện: XML, ConstraintLayout, ViewBinding
- Thư viện: Jetpack CameraX (`1.4.1`)
- Min SDK: 24 | Target SDK: 35

## Ảnh chụp màn hình thực tế

**1. Màn hình mở Camera Preview:**
![preview.png](screenshots/preview.png)

**2. Sau khi bấm chụp ảnh (hiện ảnh nhỏ ở góc dưới):**
![capture.png](screenshots/capture.png)

**3. Thông báo khi từ chối quyền Camera:**
![denied.png](screenshots/denied.png)
## Cách chạy project
1. Clone repo về máy hoặc tải source code.
2. Mở bằng Android Studio và đợi Gradle Sync xong.
3. Chạy trên điện thoại Android thật hoặc máy ảo AVD (nhớ bật sẵn Camera trong cài đặt của máy ảo).

## Lưu ý bảo mật
Ảnh chụp trong bài lab này chỉ giữ tạm trên RAM để hiển thị xem trước trên giao diện, không tự động lưu vào máy hay gửi đi đâu.