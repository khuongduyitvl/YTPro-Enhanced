# YTPro Enhanced

**[Tải APK V1.0.3 · Download APK](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.3/YTPro-Enhanced-V1.0.3.apk)** · [Release notes](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/tag/v1.0.3) · [Báo lỗi · Report an issue](https://github.com/khuongduyitvl/YTPro-Enhanced/issues)

Ứng dụng Android do **khuongduyitvl** phát triển độc lập từ [YTPro của Prateek Chaubey](https://github.com/prateek-chaubey/YTPro). Ứng dụng không thuộc YouTube hay Google.

**khuongduyitvl** maintains this independent Android app based on [Prateek Chaubey’s YTPro](https://github.com/prateek-chaubey/YTPro). YouTube and Google do not publish or endorse it.

## V1.0.3 Official · Settings & Cache

| Android | V1.0.3 |
| --- | --- |
| APK | `YTPro-Enhanced-V1.0.3.apk` |
| Package | `com.khuongduyitvl.ytpro` |
| versionCode | `5` |
| CPU | arm64-v8a, armeabi-v7a |
| Minimum Android | 5.0 (API 21); features depend on WebView and device |

### Có gì mới · What's new

- Cài đặt toàn màn hình, điều hướng quay lại, bố cục đồng nhất và dòng bản quyền/phiên bản rõ hơn. / Full-screen settings with back navigation, aligned layout and a clearer version/copyright footer.
- Hiển thị dung lượng cache có thể đo và nút xóa cache, không chủ đích xóa dữ liệu đăng nhập hay tải xuống. / Measured cache size and clear-cache control designed to preserve sign-in and downloads.
- Tự kiểm tra GitHub khi mở app (tối đa mỗi 24 giờ; thử lại sau lỗi mạng). / Automatic GitHub release checks at launch, throttled to 24 hours, with retry after network failures.
- Kiểm tra thủ công ngay trong app, không tự mở trình duyệt, thu nhỏ app hoặc gọi dừng phát. / Manual checks show an in-app result without launching a browser or requesting PiP/playback interruption.
- Duy trì Creator Mode, tùy chỉnh giao diện, phát nền và tải xuống. / Retains Creator Mode, UI customizations, background playback and downloads.

### Cài đặt · Installation

Tải APK, kiểm tra SHA-256, mở tệp và chọn **Cập nhật** nếu đã dùng bản Official. Không gỡ bản cũ. Chỉ cấp quyền cài từ nguồn này khi cần. / Download the APK, verify SHA-256 and choose **Update** if an Official version is already installed. Do not uninstall it. Only allow installation from the selected source when necessary.

**Không hỗ trợ x86 hoặc x86_64 (Intel/AMD).** / **x86 and x86_64 (Intel/AMD) are not supported.**

### Creator Mode

Chạm **+ Tạo / + Create** để chọn video hoặc Shorts; xác nhận đăng trong YouTube. Bật/tắt nút trong **Cài đặt Enhanced → Tùy biến thanh tab**. Các lối tắt Live, Post, Studio và hồ sơ kênh sử dụng ứng dụng/dịch vụ tương ứng. / Select video or Shorts, then confirm publishing in YouTube. Toggle Create in Enhanced settings → Customize tab bar. Live, Post, Studio and profile shortcuts use the respective services.

## Xác minh · Verification

**APK SHA-256**

```text
655451417b7025e3ee34f3808337723dec6fcc9aff4a74ebb96e9d4f15349067
```

**Chứng chỉ ký · Signing certificate SHA-256**

```text
d15425cbac666422e0d1ac93d62292952b12963db915adb1b694c476ed583c1e
```

```powershell
Get-FileHash .\YTPro-Enhanced-V1.0.3.apk -Algorithm SHA256
```

Nếu mã băm khác hoặc Android báo xung đột chữ ký, hãy dừng cài đặt và kiểm tra nguồn tải.  
If the hash differs or Android reports a signature conflict, stop and check the download source.

## Tính năng · Features

| Tiếng Việt | English |
| --- | --- |
| Giao diện Việt/Anh, OLED đen tuyệt đối và thanh tab Liquid Glass tùy chỉnh | Vietnamese and English UI, True Black OLED and a customizable Liquid Glass tab bar |
| Chọn chất lượng theo mạng, ghi nhớ tốc độ phát, phát nền, PiP và trình phát thu nhỏ | Network quality preferences, saved playback speed, background playback, PiP and mini player |
| Tăng cường âm thanh, EQ, chuẩn hóa âm lượng, bỏ khoảng lặng và hẹn giờ | Audio enhancement, EQ, volume normalization, silence skipping and sleep timer |
| Tải MP4, WebM, M4A và xuất MP3 bằng LAME ở 128, 192, 256 hoặc 320 kbps khi được phép và có nguồn tương thích | MP4, WebM, M4A and LAME MP3 encoding at 128, 192, 256 or 320 kbps for permitted, supported sources |
| Hàng đợi, tạm dừng, tiếp tục, thử lại, khôi phục kết nối và vuốt xóa lịch sử | Queue, pause, resume, retry, connection recovery and swipe to delete history |
| Theo dõi riêng tiến trình tải, mã hóa MP3 và ghép MP4 | Separate progress for downloading, MP3 encoding and MP4 muxing |

## Nhật ký thay đổi · Changelog

- **[V1.0.3](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/tag/v1.0.3)** — Settings toàn màn hình, quản lý cache, thông tin phiên bản và kiểm tra cập nhật trong app. / Full-screen settings, cache management, version footer and in-app update checks.

- **[V1.0.2](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/tag/v1.0.2)** — Thêm nút Tạo có thể ẩn, chọn video và mở công cụ quản lý kênh. Cài đè V1.0.1 Official. / Adds an optional Create button, video picker and channel shortcuts. Updates V1.0.1 Official in place.
- **[V1.0.1](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/tag/v1.0.1)** — Ẩn hoặc hiện 12 mục cài đặt, xem trước logo, tùy chỉnh chữ, thêm nút Áp dụng và chỉnh khoảng cách logo. / Adds controls for 12 settings, logo preview, custom text, Apply and improved logo spacing. The Premium style is cosmetic.
- **[V1.0.0](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/tag/v1.0.0)** — Bản độc lập đầu tiên với giao diện song ngữ, điều khiển phát, MP3, ghép MP4, hàng đợi và lịch sử. Bản cập nhật OLED dùng versionCode 2. / First standalone release with bilingual controls, MP3, MP4 muxing, download queue and history. The OLED refresh uses versionCode 2.

## Giới hạn và hỗ trợ · Limitations and support

- Chỉ tải nội dung bạn sở hữu hoặc được phép tải. Tải tiếp theo byte phụ thuộc nguồn. Phiên SABR hết hạn hoặc ứng dụng đã đóng hoàn toàn có thể khiến việc tải tiếp thất bại.
- WebView, dịch vụ bên ngoài và quyền của kênh có thể ảnh hưởng đến tính năng. Rà soát bảo mật WebView, CSP, JavaScript bên ngoài và cầu nối Android vẫn đang tiếp diễn. Tránh sử dụng tài khoản nhạy cảm.
- Chỉ gửi phiên bản ứng dụng, Android, thiết bị và các bước tái hiện lỗi tại [Issues](https://github.com/khuongduyitvl/YTPro-Enhanced/issues). Giữ riêng mật khẩu, cookie và mã truy cập.

Only download content you own or have permission to download. Byte-range recovery requires a compatible source. SABR sessions may fail to resume after expiration or app termination. Some features depend on WebView, external services and channel eligibility. Review of WebView security, CSP, remote scripts and the Android bridge remains ongoing. Avoid sensitive accounts. Report the app version, Android version, device and reproduction steps in Issues. Keep passwords, cookies and tokens private.

## Bản quyền và giấy phép · Credits and licenses

**Enhanced modifications © 2026 Khương Duy – khuongduyitvl.**

Original YTPro © 2022 Prateek Chaubey · [Upstream MIT project](https://github.com/prateek-chaubey/YTPro) · [Author notification](https://github.com/prateek-chaubey/YTPro/issues/218).

- [MIT license and attribution / Giấy phép và ghi nhận](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.3/LICENSES-AND-NOTICES.txt)
- [LAME 3.100 LGPL source and build materials](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.3/LAME-LGPL-Source.zip)

Kho này chỉ phân phối APK và tài liệu giấy phép cần thiết. Mã nguồn đầy đủ của Enhanced và khóa ký không được tải lên. Quyền theo giấy phép của các thành phần bên thứ ba vẫn được bảo toàn. / This repository distributes APKs and licensing materials only. The full Enhanced project source and signing key are not uploaded. Third-party license rights are preserved. This does not claim an exhaustive dependency/license audit.
