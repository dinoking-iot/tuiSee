<div align="center">
<h1>📺 tuiSee</h1>
<p>
<img src="https://img.shields.io/badge/Platform-Android_Mobile_%26_TV-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
<img src="https://img.shields.io/badge/Core-Rust_Native-DEA584?style=for-the-badge&logo=rust&logoColor=white" alt="Core" />
<img src="https://img.shields.io/github/v/release/dinoking-iot/tuiSee?style=for-the-badge&label=Version&color=blue&display_name=release" alt="Version" />
   
<img src="https://img.shields.io/badge/Codec-AVC_%2F_H.264_First-brightgreen?style=for-the-badge" alt="Codec" />
<img src="https://img.shields.io/badge/Control-Full_D--Pad_Ready-orange?style=for-the-badge" alt="Control" />
</p>
</div>


> EN: A lightweight open-source video client for Android phones and TV boxes featuring a Rust core, hardware-friendly H.264 playback, and complete D-pad remote support.

> VI: Ứng dụng xem video mã nguồn mở siêu nhẹ dành cho điện thoại và TV Box Android, tích hợp lõi Rust, tối ưu giải mã H.264 phần cứng và hỗ trợ điều khiển D-pad toàn diện.

---

📱 Screenshots / Giao diện thực tế

---

<p align="center">
<img src="./tuisee1.png" width="300" alt="tuiSee Screenshot 1" />

<img src="./tuisee2.png" width="300" alt="tuiSee Screenshot 2" />

<img src="./tuisee3.png" width="300" alt="tuiSee Screenshot 3" />

<img src="./tuisee4.png" width="300" alt="tuiSee Screenshot 4" />
</p>

---

📊 Technical Specs / Thông số kỹ thuật

---

• OS Support / Hệ điều hành: Android Mobile & Android TV / TV Box

• Core Engine / Lõi xử lý: Rust Native + MSE Codec Support

• Video Priority / Ưu tiên giải mã: AVC/H.264 hardware decoding up to 4K (Giải mã phần cứng H.264 hỗ trợ tới 4K)

• APK Signature / Chữ ký gói: v1, v2, v3 signed APK

---

✨ Key Highlights / Điểm nổi bật

---

• Instant Startup / Khởi động tức thì: Restores the last active server node right away while updating node lists silently in the background. (Khôi phục ngay máy chủ hoạt động gần nhất khi mở ứng dụng và tự cập nhật danh sách ngầm.)

• Fast Stream Switching / Chuyển luồng nhanh: Probes top 5 candidate nodes with shorter timeouts to minimize buffering delays. (Kiểm tra 5 máy chủ tốt nhất với thời gian chờ ngắn, giảm tối đa độ trễ tải video.)

• Smart Video Decoding / Giải mã thông minh: Defaults to smooth 1080p playback with automatic 720p fallback on older hardware, while keeping manual 4K selection open. (Mặc định phát 1080p mượt mà, tự hạ 720p trên máy yếu và cho phép chọn thủ công lên tới 4K.)

• TV Remote Navigation / Điều khiển chuẩn TV: Supports D-pad focus, dedicated Play/Pause media keys, and Back button overlay dismissal. (Hỗ trợ điều hướng phím mũi tên, nút cứng Play/Pause và ẩn thanh công cụ bằng nút Back.)

• Clean Diagnostics / Nhật ký gọn gàng: Filters out routine network probe status codes so system logs only record genuine playback errors. (Loại bỏ các mã phản hồi dò tìm thông thường, giúp nhật ký chỉ ghi lại lỗi phát thực tế.)

---

🚀 Installation Guide / Hướng dẫn cài đặt

---

1. Download Package / Tải gói cài đặt: Grab the newest signed APK file from the Releases panel on the right sidebar. (Tải tệp cài đặt APK mới nhất từ mục Releases ở thanh bên phải.)
   
2. Allow Permissions / Cấp quyền cho phép: Install on your phone, tablet, or TV box and allow unknown sources when asked. (Cài đặt lên điện thoại, máy tính bảng hoặc TV Box và bật quyền nguồn không xác định nếu được yêu cầu.)

3. Start Watching / Bắt đầu trải nghiệm: Open the app to connect automatically to your previous working node with zero extra configuration. (Mở ứng dụng để tự động kết nối máy chủ gần nhất mà không cần thiết lập thêm.)

---

<div align="center">
<a href="https://github.com/dinoking-iot/tuiSee/releases/latest">
<img src="https://img.shields.io/badge/DOWNLOAD_LATEST_APK-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest APK" />
</a>
</div>

---

🤝 Community & Feedback / Cộng đồng & Phản hồi

• Developer / Tác giả: dinoking

• Issue Reports / Báo cáo sự cố: Share playback logs or feedback directly via facebook.com/biglinuxviet. (Gửi nhật ký lỗi hoặc góp ý trực tiếp qua trang facebook.com.)

---

If you find this project helpful, please click Star at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn Star ở góc trên để ủng hộ các bản cập nhật tiếp theo!
