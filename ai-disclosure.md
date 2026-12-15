# Tuyên bố Sử dụng Trợ lý AI (AI Disclosure)

## 1. Thông tin chung
- **Sinh viên thực hiện:** Đỗ Minh Khoa
- **MSSV:** 2500114713
- **Môn học:** Phát triển Ứng dụng Di động Tích hợp AI (Buổi 09)
- **Bài tập:** Lab 7 - CameraX, Runtime Permissions & ImageCapture
- **Trường:** Cao đẳng Văn Lang Sài Gòn

---

## 2. Công cụ AI đã sử dụng
- **Công cụ AI:** Gemini / Trợ lý AI tích hợp trong Android Studio IDE.
- **Mục đích:** Hỗ trợ tư vấn giải thuật, tối ưu hóa code Kotlin CameraX, phát hiện lỗi giao diện/cấu hình máy ảo AVD và hỗ trợ viết tài liệu dự án.

---

## 3. Chi tiết các nội dung AI hỗ trợ

### a. Tối ưu hóa & Kiểm tra luồng CameraX
- Hỗ trợ xây dựng luồng liên kết camera với vòng đời ứng dụng (`ProcessCameraProvider.bindToLifecycle`).
- Hỗ trợ xử lý tính năng chuyển đổi Camera trước/sau (`CameraSelector.DEFAULT_FRONT_CAMERA` và `CameraSelector.DEFAULT_BACK_CAMERA`) đảm bảo an toàn khi kiểm tra thiết bị hỗ trợ (`hasCamera`).

### b. Xử lý lưu ảnh vào Bộ sưu tập (MediaStore)
- Tư vấn và chuyển đổi cơ chế chụp ảnh từ lưu RAM tạm thời (`OnImageCapturedCallback`) sang tự động ghi file vào Bộ sưu tập thiết bị thông qua `ImageCapture.OutputFileOptions` và `MediaStore`.
- Hỗ trợ quản lý đường dẫn `Pictures/Lab7-CameraX` tương thích trên Android 10+ (Scoped Storage) cũng như các phiên bản Android cũ hơn.

### c. Gỡ lỗi (Debugging) & Tối ưu giao diện (UI)
- Phân tích nguyên nhân và hướng dẫn xử lý lỗi không bấm chuyển đổi camera được trên máy ảo AVD (cấu hình `Front Camera` từ `None` sang `Emulated`).
- Điều chỉnh lề trên (`layout_marginTop`) cho nút chuyển đổi camera để không bị che đè bởi thanh trạng thái (Status Bar) hoặc notch màn hình.

---

## 4. Cam kết của sinh viên
- Sinh viên hiểu rõ và làm chủ toàn bộ mã nguồn của dự án Lab 7.
- Công cụ AI được sử dụng đúng mục đích như một trợ lý hỗ trợ học tập và gỡ lỗi, không thay thế hoàn toàn tư duy lập trình độc lập.
- Tất cả các chức năng đã được sinh viên trực tiếp kiểm thử thành công trên ứng dụng.
