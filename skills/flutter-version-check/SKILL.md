---
name: flutter-version-check
description: >
  Kiểm tra phiên bản Flutter mới nhất (stable) và phân tích impact khi upgrade
  cho Flutter app hiện tại — ưu tiên iOS (breaking changes thường nặng hơn ở iOS),
  sau đó Android. Trigger on: "/flutter-version-check", "check flutter version",
  "kiểm tra phiên bản flutter", "flutter mới nhất", "upgrade flutter",
  "cập nhật flutter", "flutter có version mới không", "nên upgrade flutter không".
  Chạy từ thư mục gốc của Flutter project (hoặc bất kỳ subdir nào trong project).
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - WebFetch
---

<instructions>

# Flutter Version Check

Kiểm tra phiên bản Flutter mới nhất và phân tích toàn bộ impact trước khi user upgrade — trọng tâm **iOS**, sau đó Android.

## Hardcoded context

- Flutter SDK cục bộ: `C:\Users\Chien\dev\flutter\`
- FVM: `C:\Users\Chien\fvm\`
- Flutter releases JSON (Windows): `https://storage.googleapis.com/flutter_infra_release/releases/releases_windows.json`

---

## Workflow

### Bước 1 — Phiên bản hiện tại

Chạy lệnh sau để lấy version đang dùng:

```
flutter --version
```

Nếu project có file `.fvmrc` hoặc `.flutter-version` ở root: đọc file đó — đây là version FVM override cho project cụ thể, dùng nó thay vì global.

Parse ra: `CURRENT_VERSION` (vd: `3.44.2`), `DART_VERSION`, `CHANNEL` (stable/beta).

### Bước 2 — Phiên bản mới nhất (stable)

WebFetch URL: `https://storage.googleapis.com/flutter_infra_release/releases/releases_windows.json`

Từ JSON response:
1. Lấy `current_release.stable` → đây là hash của release stable mới nhất
2. Tìm entry trong mảng `releases` có `hash` = giá trị đó
3. Lấy `version` từ entry đó → `LATEST_VERSION`

So sánh `CURRENT_VERSION` vs `LATEST_VERSION`:
- Nếu bằng nhau → báo "Đã mới nhất, không cần upgrade."
- Nếu khác → báo cần upgrade, liệt kê số phiên bản bị bỏ qua nếu có.

### Bước 3 — Tìm Flutter project (nếu chưa ở root)

Tìm `pubspec.yaml` gần nhất bằng cách glob từ CWD ngược lên. Từ project root:
- Đọc `pubspec.yaml` → lấy `name`, `environment.sdk`, `environment.flutter` (nếu có)

### Bước 4 — Phân tích iOS impact (ưu tiên cao)

Đọc các file sau (bỏ qua file nào không tồn tại, không báo lỗi):

**`ios/Podfile`**
- Grep dòng `platform :ios,` → lấy iOS deployment target hiện tại (vd: `13.0`)

**`ios/Runner.xcodeproj/project.pbxproj`**
- Grep `IPHONEOS_DEPLOYMENT_TARGET` → confirm/lấy deployment target (có thể có nhiều dòng, lấy giá trị dưới `/* Debug */` và `/* Release */`)

**`ios/Runner/Info.plist`** (nếu có)
- Grep `MinimumOSVersion` để check thêm

**Đối chiếu với Flutter version mới:**

WebFetch changelog / release notes từ:
`https://docs.flutter.dev/release/release-notes/release-notes-LATEST_VERSION`
(replace `LATEST_VERSION` với version tìm được ở Bước 2, vd: `3.45.0`)

Nếu URL fail hoặc page không có nội dung rõ, thử:
`https://github.com/flutter/flutter/blob/stable/CHANGELOG.md`

Từ release notes, tìm và liệt kê:
- iOS minimum deployment target thay đổi không?
- Xcode minimum version required?
- Swift minimum version required?
- Breaking changes nào liên quan đến iOS platform channel / platform views / plugins?
- Deprecations quan trọng ảnh hưởng iOS?

### Bước 5 — Phân tích Android impact

Đọc file build.gradle (thử theo thứ tự này, dùng cái đầu tiên tồn tại):
1. `android/app/build.gradle.kts`
2. `android/app/build.gradle`

Grep/đọc các giá trị:
- `compileSdk` / `compileSdkVersion`
- `targetSdk` / `targetSdkVersion`
- `minSdk` / `minSdkVersion`
- `ndkVersion`

Từ release notes (đã fetch ở Bước 4), tìm:
- Flutter version mới có nâng `minSdkVersion` không?
- `compileSdk` / `targetSdk` requirements thay đổi không?
- NDK version thay đổi không?
- Breaking changes Android Gradle Plugin, AGP version?
- Google Play policy deadlines liên quan không?

### Bước 6 — Kiểm tra dependencies quan trọng

Đọc `pubspec.yaml`, grep các plugin hay bị breaking khi upgrade Flutter:
- `firebase_*`, `google_maps_flutter`, `camera`, `image_picker`, `flutter_local_notifications`, `url_launcher`

Với mỗi plugin tìm thấy, lưu ý: user nên chạy `flutter pub outdated` sau khi upgrade để check compat.

### Bước 7 — Tổng hợp báo cáo

Output markdown theo format sau, **không bỏ section nào**:

```markdown
## Flutter Version Check

**Hiện tại**: X.Y.Z (Dart A.B.C) | **Mới nhất stable**: P.Q.R
→ [Đã mới nhất ✅ | Cần upgrade ⚠️ — bỏ qua N phiên bản]

---

### iOS (Ưu tiên cao)

| Mục | Hiện tại | Yêu cầu mới | Trạng thái |
|-----|----------|-------------|------------|
| iOS deployment target | 13.0 | 13.0 | ✅ OK |
| Xcode minimum | 15.x | 16.x | ⚠️ Cần upgrade |
| Swift minimum | — | — | — |

**Breaking changes iOS:**
- [list từ release notes, hoặc "Không có breaking changes iOS đáng kể" nếu không tìm thấy]

**File cần update:**
- `ios/Podfile`: đổi `platform :ios, 'X'` → `'Y'` (nếu cần)
- `ios/Runner.xcodeproj/project.pbxproj`: đổi `IPHONEOS_DEPLOYMENT_TARGET` (nếu cần)

---

### Android

| Mục | Hiện tại | Yêu cầu mới | Trạng thái |
|-----|----------|-------------|------------|
| compileSdk | 35 | 35 | ✅ OK |
| targetSdk | 34 | 35 | ⚠️ Nên nâng |
| minSdk | 21 | 21 | ✅ OK |
| ndkVersion | — | — | — |

**Breaking changes Android:**
- [list, hoặc "Không có"]

---

### Khuyến nghị

1. [Ưu tiên nhất — thường là điều chỉnh iOS target nếu cần]
2. Chạy `flutter pub outdated` sau khi upgrade để check plugin compat
3. [Các bước cụ thể khác nếu có]

**Lệnh upgrade:**
```
flutter upgrade
# hoặc nếu dùng FVM:
fvm install P.Q.R && fvm use P.Q.R
```
```

---

## Lưu ý khi chạy

- Nếu **không tìm thấy Flutter project** (không có `pubspec.yaml` trong CWD hoặc parent dirs): báo rõ "Không tìm thấy Flutter project. Chạy skill này từ bên trong thư mục project." và dừng.
- Nếu **WebFetch release notes thất bại**: bỏ qua phần breaking changes, vẫn hiện table iOS/Android với dữ liệu đọc từ file local, thêm note "Không fetch được release notes — kiểm tra thủ công tại docs.flutter.dev/release/release-notes".
- Nếu project chỉ target **một platform** (chỉ có `ios/` hoặc chỉ có `android/`): bỏ section của platform kia.
- **Không tự chạy `flutter upgrade`** — chỉ báo cáo và đề xuất lệnh, để user tự quyết định.

</instructions>
