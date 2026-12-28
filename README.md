<div aglin="center">
<h1> 📺 tuiSee</h1>
<p>
 
> **Fast, Lightweight Video Client • Hardware-Friendly Playback • Android TV & Mobile Ready**

> **Trình phát video siêu nhẹ, mượt mà • Tối ưu phần cứng • Tương thích hoàn hảo Android TV & Điện thoại**
 
[![Version](https://img.shields.io/badge/Version-v3.9.12-E53935?style=for-the-badge&logo=github)](https://github.com/dinoking-iot/tuiSee/releases)
[![Core](https://img.shields.io/badge/Core-Rust__Native-DEA584?style=for-the-badge&logo=rust)](#highlights--điểm-nhấn-cập-nhật)
[![Android](https://img.shields.io/badge/Platform-Android_Mobile_%26_TV-3DDC84?style=for-the-badge&logo=android)](#installation--cài-đặt)
[![Signature](https://img.shields.io/badge/APK_Sign-v1__v2__v3-00B0FF?style=for-the-badge&logo=shield)](#)

[📥 **Download tuiSee APK Latest**](https://github.com/dinoking-iot/tuiSee/releases/latest)

</p>
 </div>

---

## 🌟 Overview / Tổng quan

---

🇬🇧 **tuiSee** builds upon the confirmed MSE codec fix to deliver noticeably faster app startup, smoother hardware-friendly video playback on TV boxes and older phones, full Android TV D-pad navigation, and cleaner diagnostic logs.

🇻🇳 **tuiSee** kế thừa bản vá codec MSE ổn định, mang đến tốc độ khởi động nhanh tức thì, khả năng phát video mượt mà nhẹ máy cho Android TV Box lẫn điện thoại cấu hình thấp, hỗ trợ điều khiển D-pad chuẩn TV và bộ lọc nhật ký lỗi thông minh hơn.

---

## ✨ Highlights / Điểm nhấn cập nhật 

---

### 🚀 Instant Boot & Smarter Server Failover / Khởi động tức thì & Chuyển node thông minh

- 🇬🇧 **Zero-Wait Startup:** No longer blocks app boot waiting for server pings or remote instance-list refreshes. Your last working node is restored immediately while list updates run quietly in the background.

- 🇻🇳 **Mở app không độ trễ:** Ứng dụng khôi phục ngay node hoạt động gần nhất thay vì chờ ping máy chủ hay tải danh sách instance; việc làm mới danh sách diễn ra ngầm sau khi khởi động.

- 🇬🇧 **Faster Stream Rotation:** Server probes use shorter timeouts and rotate across the top **5** candidates instead of 8, cutting down buffering wait times.

- 🇻🇳 **Chuyển luồng nhanh hơn:** Giảm thời gian chờ (timeout) khi dò máy chủ và tối ưu xoay vòng qua **5** node tốt nhất thay vì 8, giúp vào video nhanh hơn rõ rệt.

### 🎞️ Adaptive Quality & Hardware-Friendly Codecs / Tự động chất lượng & Ưu tiên giải mã phần cứng

- 🇬🇧 **Balanced Auto Quality:** Targets a rock-solid **1080p** by default (automatically stepping down to **720p** on very low-end hardware). **4K** remains available anytime via manual selection.

- 🇻🇳 **Chất lượng tự động thông minh:** Mặc định nhắm tới **1080p** ổn định (tự hạ về **720p** trên thiết bị cấu hình quá yếu). Độ phân giải **4K** vẫn sẵn sàng khi bạn chọn thủ công.

- 🇬🇧 **AVC/H.264 First:** Prioritizes `AVC/H.264` over `VP9/AV1` at matching resolutions, drastically lowering CPU/decoder load and heat on older phones and budget TV boxes.

- 🇻🇳 **Ưu tiên AVC/H.264:** Ưu tiên chọn luồng `AVC/H.264` trước `VP9/AV1` ở cùng độ phân giải, giảm tải tối đa cho bộ giải mã phần cứng và chống nóng máy trên TV Box hay máy đời cũ.

### 🎮 Native Android TV & D-Pad Control / Điều khiển chuẩn Android TV & Remote D-Pad

- 🇬🇧 **Full Remote Navigation:** The video player is now focusable—pressing directional arrow keys reveals on-screen controls, dedicated hardware `Play/Pause` media keys work natively, and pressing `Back` hides controls first before exiting the player.

- 🇻🇳 **Tương thích trọn vẹn Remote TV:** Khung phát video hỗ trợ focus trực tiếp—bấm phím điều hướng để hiện thanh điều khiển, hỗ trợ nút cứng `Play/Pause` trên điều khiển, và bấm `Back` lần đầu sẽ ẩn thanh điều khiển trước khi thoát trình phát.

### 🔇 Quieter, Cleaner Diagnostics / Nhật ký chẩn đoán gọn gàng, chính xác

- 🇬🇧 **Noise-Free Logs:** Expected public-instance probe errors (`401`, `403`, `404`, `410`, `429`, or request aborts on `/config`, test streams, instance lists, and SponsorBlock) no longer spam diagnostic logs, while real stream/playback failures remain strictly tracked.

- 🇻🇳 **Loại bỏ nhiễu log:** Các lỗi dò tìm node công cộng thông thường (`401`, `403`, `404`, `410`, `429` hoặc ngắt kết nối tạm thời ở `/config`, danh sách instance, SponsorBlock) không còn làm rác nhật ký hệ thống, chỉ giữ lại các lỗi phát video thực sự.

---

## 🚀 Installation / Cài đặt

---

1. 🇬🇧 Download the signed `tuiSee` latest `.apk` from the [**Releases**](https://github.com/dinoking-iot/tuiSee/releases/latest) page.
   
   🇻🇳 Tải tệp cài đặt `.apk` bản `latest` từ trang [**Releases**](https://github.com/dinoking-iot/tuiSee/releases/latest).
   
2. 🇬🇧 Install on your **Android Phone**, **Tablet**, or **Android TV / TV Box** (enable *"Install from unknown sources"* if prompted).

   
   🇻🇳 Cài đặt lên **Điện thoại Android**, **Máy tính bảng** hoặc **Android TV / TV Box** (cho phép *"Cài đặt ứng dụng từ nguồn không xác định"* nếu được hỏi).

3. 🇬🇧 Launch **tuiSee**—your last working server node loads immediately with zero setup required!  

   🇻🇳 Mở **tuiSee**—ứng dụng tự động khôi phục máy chủ hoạt động gần nhất và sẵn sàng phát ngay lập tức!

---

## 👤 Credits / Tác giả
- Designed & built by **dinoking** • [facebook.com/biglinuxviet](https://facebook.com/biglinuxviet)
