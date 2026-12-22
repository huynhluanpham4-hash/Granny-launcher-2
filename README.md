# Granny PC Launcher

Ứng dụng Android (Kotlin, Compose) quản lý các bản Granny PC và mod. Yêu cầu Android 14+.

## Kiến trúc

| Phần | Nội dung |
|---|---|
| `core/Models.kt` | Game, cấu hình đồ họa, lưu trữ dạng văn bản |
| `core/Detect.kt` | Đọc header PE (x86/x64), tìm file exe, nhận diện Unity |
| `core/LaunchScript.kt` | Tạo `granny_launch.bat` |
| `core/LogAnalyzer.kt` | Phân tích log và kiểm tra cấu hình theo luật |
| `app/Storage.kt` | Storage Access Framework, lưu thư viện, nhật ký |
| `app/LauncherViewModel.kt` | Trạng thái và thao tác |
| `app/*Screens.kt`, `MainActivity.kt` | Giao diện |

## Build

**GitHub Actions (không cần máy tính):** tạo repo, tải toàn bộ file lên (kể cả `.github`), mở tab Actions,
chọn "Build debug APK" rồi "Run workflow". Tải APK ở mục Artifacts (file zip).

**Máy tính:** mở bằng Android Studio (SDK 35, JDK 17), hoặc với Gradle 8.14.3:

    gradle :core:test :app:assembleDebug

APK: `app/build/outputs/apk/debug/app-debug.apk`

## Kiểm thử

Unit test của `core`: `gradle :core:test`.

Kiểm thử tay trên điện thoại:

1. Chép bản game đã giải nén vào `Download/`.
2. Nhập game, chọn đúng thư mục và file exe. Kiểm tra kiến trúc và trạng thái Unity.
3. Đóng hẳn app rồi mở lại: game vẫn còn trong thư viện.
4. Đổi độ phân giải, bấm LAUNCH GAME, kiểm tra `granny_launch.bat` trong thư mục game.
5. Trong Winlator, mở ổ D: (thường là Download) và chạy file `.bat` đó.
6. Quay lại mục Log, đọc log của game.

## Trạng thái chức năng

| Yêu cầu | Trạng thái |
|---|---|
| Thư viện, nhập thư mục, sửa thông tin, mod, ảnh đại diện | Đã viết |
| Nhận diện exe và x86/x64 | Đã viết, có test |
| Độ phân giải, renderer, cửa sổ | Đã viết, chỉ cho game Unity |
| Giới hạn FPS | Đã viết, chỉ khi dùng DXVK |
| Render scale, chất lượng đồ họa/texture, VSync, RAM | Chưa có |
| Chạy game trực tiếp trong app (tích hợp Wine) | Chưa có |
| Tự chạy file `.bat` trong app khác | Chưa có, người dùng tự mở |
| Phím ảo, chuột ảo, chỉnh nút, tay cầm | Chưa có, dùng tính năng của app tương thích |
| Trợ lý AI | Chỉ có phân tích theo luật |

### Vì sao chưa tích hợp Wine

Cần bản build Wine, Box64, rootfs, driver đồ họa và một X server cho Android; đây là khối lượng lớn hơn
nhiều so với launcher. Ngoài ra Android chặn chạy file nhị phân từ thư mục ghi được của app với
targetSdk 29 trở lên, nên runtime phải được đóng gói và nạp theo cách riêng. Phím và chuột ảo cũng phụ
thuộc vào runtime này, vì app thường không thể gửi thao tác sang app khác.
