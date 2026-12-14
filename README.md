# YTPro Enhanced

Independent Android derivative of [YTPro by Prateek Chaubey](https://github.com/prateek-chaubey/YTPro), maintained by **khuongduyitvl**. This is the public distribution and support repository, not the upstream YTPro project or an official YouTube application.

**[Download V1.0.1 APK](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/YTPro-Enhanced-V1.0.1.apk) · [Latest release](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/latest) · [Report an issue](https://github.com/khuongduyitvl/YTPro-Enhanced/issues)**

## Release information / Thông tin phát hành

| Item | Details |
| --- | --- |
| Version | 1.0.1 Official (versionCode 3) |
| Release date | 14 December 2026 (UTC+7) |
| Package | `com.khuongduyitvl.ytpro` |
| Native ABIs | arm64-v8a, armeabi-v7a |
| Signing | RSA 3072-bit; APK v2/v3 signatures verified |
| Distribution | Signed APK, release notes and required third-party materials |

## Features / Tính năng

| English | Tiếng Việt |
| --- | --- |
| Vietnamese and English UI, AMOLED theme, customizable navigation | Giao diện Việt/Anh, nền AMOLED, tùy chỉnh điều hướng |
| Playback quality and speed preferences | Ghi nhớ chất lượng và tốc độ phát |
| Background playback, PiP, mini-player and gestures | Phát nền, PiP, mini player và cử chỉ |
| Audio enhancement, EQ, normalization, silence skipping and sleep timer | Tăng cường âm thanh, EQ, chuẩn hóa âm lượng, bỏ khoảng lặng và hẹn giờ |
| MP4, M4A and MP3 downloads where permitted and supported | Tải MP4, M4A và MP3 với nội dung được phép và nguồn tương thích |
| Native LAME MP3 encoding: 128/192/256/320 kbps | Mã hóa MP3 native bằng LAME |
| Download queue, history, retry and swipe-to-delete history | Hàng đợi, lịch sử, thử lại và vuốt xóa lịch sử |
| Live transfer, MP3 encoding and MP4 muxing progress | Tiến trình tải, mã hóa MP3 và ghép MP4 trực tiếp |
| Pause/resume and connection recovery in supported active sessions | Tạm dừng, tiếp tục và tự khôi phục kết nối trong phiên hỗ trợ |

## Installation / Cài đặt

1. Download the APK from the official Enhanced release page. / Tải APK từ trang Release của Enhanced.
2. Verify its SHA-256 using the checksum below. / Kiểm tra SHA-256.
3. Open the APK on Android and allow installation from the selected source if required; revoke that permission afterward. / Mở APK, cấp quyền cài từ nguồn ngoài nếu cần rồi tắt quyền sau khi cài.
4. Existing debug builds signed with a different key cannot be updated in place. Back up needed data before uninstalling. / Bản debug khác khóa ký không thể cài đè; sao lưu dữ liệu trước khi gỡ.
5. Future updates must retain the package and signing certificate. / Bản cập nhật phải dùng cùng package và chứng chỉ ký.

### Verify APK integrity / Xác minh APK

SHA-256:
```text
2cb170e44fc75221eb0305d8cc1ea42c43bc09a5a1af7dea510f3d34d3789f0f
```

Windows PowerShell:
```powershell
Get-FileHash .\YTPro-Enhanced-V1.0.1.apk -Algorithm SHA256
```

Signing certificate SHA-256:
```text
d15425cbac666422e0d1ac93d62292952b12963db915adb1b694c476ed583c1e
```

Compare both against trusted release information before installation. / Đối chiếu với thông tin phát hành đáng tin cậy trước khi cài.

## V1.0.1 Official / Bản phát hành mới

- Hide or restore 12 YouTube Settings items / Ẩn hoặc khôi phục 12 mục cài đặt YouTube.
- Default, cosmetic Premium or custom logo text; live preview / Logo mặc định, kiểu Premium hoặc chữ tùy chỉnh; xem trước trực tiếp.
- Explicit Apply and shared Vietnamese/English settings / Nút Áp dụng và cấu hình dùng chung Việt/Anh.
- True Black OLED; 6px gap before Enhanced Settings / Nền đen OLED; khoảng cách 6px trước nút cài đặt Enhanced.
- Settings Fix: 7/7 user-reported Android checks; final spacing confirmed before release / Kiểm thử Settings Fix 7/7 theo báo cáo người dùng; kiểm tra khoảng cách trước phát hành.
- [V1.0.0 archive / Phiên bản trước](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/tag/v1.0.0)

## Changelog / Nhật ký thay đổi

### V1.0.0 — 14 December 2026

Initial independent release based on YTPro. / Bản phát hành độc lập đầu tiên dựa trên YTPro.

- Added bilingual localization, AMOLED styling, adjustable navigation and playback preferences.
- Improved fullscreen controls, mini-player positioning, swipe gestures, background playback and PiP.
- Added audio enhancement, equalizer, normalization, silence skipping and sleep timer.
- Added native MP3 encoding, bitrate selection and format recommendations.
- Added a download queue, history, retry, swipe deletion and live transfer progress.
- Added live MP3 encoding and MP4 muxing progress, with completion shown after successful processing.
- Added pause/play controls, supported byte-range recovery and automatic reconnection in active sessions.
- Removed the JavaScript bridge method exposing WebView login cookies; integrated Gemini access was replaced with a link to the official Gemini service.
- Introduced an independent package, signing certificate and public release channel.

[Published changelog / Changelog đi kèm bản phát hành](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/CHANGELOG.md)

## Downloads & release assets / Tệp phát hành

| File | Purpose |
| --- | --- |
| [YTPro-Enhanced-V1.0.1.apk](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/YTPro-Enhanced-V1.0.1.apk) | Signed Android application |
| [SHA256.txt](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/SHA256.txt) | File integrity checks |
| [CHANGELOG.md](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/CHANGELOG.md) | Release changes |
| [LICENSE-YTPro-MIT.txt](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/LICENSE-YTPro-MIT.txt) | Original YTPro MIT license |
| [NOTICE.txt](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/NOTICE.txt) | Copyright attribution |
| [THIRD-PARTY-NOTICES.txt](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/THIRD-PARTY-NOTICES.txt) | Dependency notices |
| [LAME-LGPL-Source.zip](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/LAME-LGPL-Source.zip) | Corresponding LAME library source |

## Known limitations and security / Giới hạn và bảo mật

- Byte-range recovery applies only to compatible sources. SABR recovery is limited to supported active sessions; recovery after session expiration or application termination is not supported. / Resume theo byte chỉ hỗ trợ nguồn tương thích; không khôi phục phiên SABR đã hết hạn hoặc khi ứng dụng bị đóng hoàn toàn.
- External services and WebView capabilities can affect functionality. / Một số tính năng phụ thuộc dịch vụ bên ngoài và WebView.
- Only download content you own or have permission to download; protected or login-required content may be unavailable. / Chỉ tải nội dung bạn sở hữu hoặc có quyền tải.
- WebView security review remains incomplete, including CSP handling, externally hosted JavaScript and native-bridge hardening. Avoid using sensitive accounts until these issues are addressed. / Rà soát bảo mật WebView, CSP, JavaScript bên ngoài và Native Bridge chưa hoàn tất; tránh dùng tài khoản nhạy cảm.
- Functional tests were reported on development builds. The signed release APK has been checked for integrity and signatures, but a separate on-device smoke test has not been confirmed. / Bản phát triển đã được kiểm thử; APK Release đã ký chưa được xác nhận kiểm thử chạy riêng trên thiết bị.

## Support and updates / Hỗ trợ và cập nhật

Check [Releases](https://github.com/khuongduyitvl/YTPro-Enhanced/releases) for updates and [Issues](https://github.com/khuongduyitvl/YTPro-Enhanced/issues) for support. Include app version, Android version, device and reproducible steps. Do not submit passwords, cookies, tokens or other private information.

Theo dõi Releases để cập nhật; báo lỗi tại Issues của Enhanced, kèm phiên bản ứng dụng, Android, thiết bị và các bước tái hiện. Không gửi thông tin đăng nhập hoặc dữ liệu riêng tư. Không chuyển lỗi riêng của Enhanced sang tác giả YTPro gốc.

## Credits and licenses / Bản quyền và giấy phép

- Original YTPro: Copyright © 2022 Prateek Chaubey. [Upstream project](https://github.com/prateek-chaubey/YTPro).
- Enhanced modifications: Copyright © 2026 khuongduyitvl.
- Original MIT terms and attribution are preserved in the [MIT license notice](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/LICENSE-YTPro-MIT.txt).
- LAME 3.100 is distributed under its applicable LGPL terms: [corresponding library source](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/LAME-LGPL-Source.zip), including license materials.
- Other dependencies: [Third-party notices](https://github.com/khuongduyitvl/YTPro-Enhanced/releases/download/v1.0.1/THIRD-PARTY-NOTICES.txt).
- [Courtesy notification to the upstream author](https://github.com/prateek-chaubey/YTPro/issues/218).

This repository distributes the application as an APK. Full Enhanced application source is private; third-party license obligations continue to apply, and dependency licensing and library replacement review remain outstanding. No upstream endorsement is claimed.

Kho công khai chỉ phục vụ phân phối và hỗ trợ. Mã nguồn riêng của Enhanced không được công khai; mã nguồn thư viện và thông báo giấy phép được cung cấp theo điều kiện áp dụng. Việc rà soát giấy phép phụ thuộc và khả năng thay thế thư viện vẫn cần hoàn thiện. Không tuyên bố được tác giả gốc bảo trợ.



### True Black OLED refresh / Cap nhat True Black OLED

Version name and release tag remain **1.0.0**; Android versionCode is **2**. Option panels, download/history, settings and supported popups use pure black. System dialogs and external page UI may differ. Original signing certificate and download behavior are unchanged. See the updated release changelog.
