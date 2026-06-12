# Flutter 3.44 — Breaking Changes & Deprecations

> **Cách dùng**: Skill đọc file này khi cần tra cứu requirements và breaking changes.
> **Cập nhật**: Khi upgrade lên Flutter version mới, append section mới vào file này thay vì overwrite.
> **Nguồn chính thức**: https://docs.flutter.dev/release/release-notes

---

## Flutter 3.44.x (June 2026)

### iOS / macOS — SwiftPM

| Thay đổi | Mức độ | Chi tiết |
|----------|--------|----------|
| SwiftPM là default build system cho iOS/macOS | 🟡 Warning | CocoaPods vẫn hoạt động nhưng deprecated. Podfile không còn được tạo tự động cho project mới. |
| CocoaPods removal timeline | ❗ Xem official docs | Chưa xác nhận date remove hoàn toàn — kiểm tra https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers |

**Dấu hiệu project vẫn dùng CocoaPods**: còn file `ios/Podfile`.

**Migrate sang SwiftPM**:
```bash
# Xóa CocoaPods artifacts
cd ios
rm -rf Pods Podfile.lock
# Nếu muốn giữ CocoaPods tạm thời (backward compat):
# Không cần làm gì thêm — Flutter vẫn dùng Podfile nếu file còn tồn tại
# Nếu muốn switch hoàn toàn sang SwiftPM:
# Xóa Podfile, chạy flutter clean, flutter pub get
```

### iOS Deployment Target

| Flutter version | Minimum iOS | Ghi chú |
|----------------|-------------|---------|
| 3.19.x | iOS 12.0 | |
| 3.22.x | iOS 12.0 | |
| 3.27.x | iOS 13.0 | Raised minimum |
| 3.32.x | iOS 13.0 | |
| 3.44.x | iOS 13.0 | Verify tại release notes chính thức |

> ⚠️ Số liệu trên dựa trên trajectory lịch sử. **Luôn verify** tại: https://docs.flutter.dev/release/breaking-changes

**Fix nếu deployment target thấp hơn minimum:**

`ios/Podfile`:
```ruby
platform :ios, '13.0'  # nâng lên nếu cần
```

`ios/Runner.xcodeproj/project.pbxproj` — tìm và thay:
```
IPHONEOS_DEPLOYMENT_TARGET = 12.0;
```
thành:
```
IPHONEOS_DEPLOYMENT_TARGET = 13.0;
```

### Xcode Requirements

| Flutter version | Xcode minimum |
|----------------|---------------|
| 3.27.x | Xcode 15 |
| 3.32.x | Xcode 15 |
| 3.44.x | Xcode 16 (verify tại release notes) |

### UIScene Lifecycle Migration [Flutter 3.44 warning]

Flutter 3.44 cảnh báo trong build log:
```
To ensure your app continues to launch on upcoming iOS versions, UIScene lifecycle support will soon be required.
```

**Dấu hiệu chưa migrate**: Không có `UIApplicationSceneManifest` trong `Info.plist` và không có `SceneDelegate`.

**Migration gồm 3 bước:**

**Bước 1 — Tạo `ios/Runner/SceneDelegate.swift`:**
```swift
import Flutter
import UIKit

class SceneDelegate: FlutterSceneDelegate {
}
```

**Bước 2 — Thêm `configurationForConnecting` vào `AppDelegate.swift`:**
```swift
override func application(
  _ application: UIApplication,
  configurationForConnecting connectingSceneSession: UISceneSession,
  options: UIScene.ConnectionOptions
) -> UISceneConfiguration {
  return UISceneConfiguration(name: "Default Configuration", sessionRole: connectingSceneSession.role)
}
```

**Bước 3 — Thêm `UIApplicationSceneManifest` vào `Info.plist`** (đặt trước `UILaunchStoryboardName`):
```xml
<key>UIApplicationSceneManifest</key>
<dict>
    <key>UIApplicationSupportsMultipleScenes</key>
    <false/>
    <key>UISceneConfigurations</key>
    <dict>
        <key>UIWindowSceneSessionRoleApplication</key>
        <array>
            <dict>
                <key>UISceneConfigurationName</key>
                <string>Default Configuration</string>
                <key>UISceneDelegateClassName</key>
                <string>$(PRODUCT_MODULE_NAME).SceneDelegate</string>
                <key>UISceneStoryboardFile</key>
                <string>Main</string>
            </dict>
        </array>
    </dict>
</dict>
```

**Bước 4 — Thêm `SceneDelegate.swift` vào `project.pbxproj`** (3 chỗ: PBXBuildFile, PBXFileReference, PBXGroup + PBXSourcesBuildPhase).

> ⚠️ Firebase `configure()` vẫn giữ trong `didFinishLaunchingWithOptions` của AppDelegate — không di chuyển sang SceneDelegate.

**Guide chính thức**: https://flutter.dev/to/uiscene-migration

---

### Android SDK Requirements

| Flutter version | compileSdk min | targetSdk min | minSdk min | NDK |
|----------------|----------------|---------------|------------|-----|
| 3.19.x | 34 | 34 | 21 | 26.1.10909125 |
| 3.22.x | 34 | 34 | 21 | 27.0.11902837 |
| 3.27.x | 35 | 34 | 21 | 27.0.11902837 |
| 3.32.x | 35 | 35 | 21 | 27.0.11902837 |
| 3.44.x | 35 | 35 | 21 | verify tại release notes |

**Google Play targetSdk deadline**: Google yêu cầu targetSdk ≥ 35 cho app mới từ August 2025, app update từ November 2025. Source: https://developer.android.com/google/play/requirements/target-sdk

**Fix `android/app/build.gradle`**:
```groovy
android {
    compileSdk 35

    defaultConfig {
        minSdk 21
        targetSdk 35
    }
}
```

**Fix `android/app/build.gradle.kts`**:
```kotlin
android {
    compileSdk = 35

    defaultConfig {
        minSdk = 21
        targetSdk = 35
    }
}
```

---

### Dart SDK — Flutter 3.44.x

| | Version |
|-|---------|
| Dart SDK | 3.12.x (verify tại `flutter --version`) |
| Null safety | Mandatory (Dart ≥ 3.0) |

**pubspec.yaml SDK constraint tối thiểu nên dùng:**
```yaml
environment:
  sdk: '>=3.5.0 <4.0.0'
```

---

### Breaking Changes Flutter 3.44.x

> File này cần được cập nhật thủ công sau khi đọc release notes chính thức.
> URL: https://docs.flutter.dev/release/breaking-changes

**Cách tra cứu nhanh breaking changes:**
```bash
# Xem changelog từ Git
git -C $(flutter --version --machine | python -c "import sys,json; print(json.load(sys.stdin)['flutterRoot'])") log --oneline --since="2025-01-01" -- CHANGELOG.md | head -20
```

**Known deprecations đến Flutter 3.x:**

| API cũ | API mới | Từ version | Removed version |
|--------|---------|------------|-----------------|
| `ThemeData.colorScheme` constructor (một số params) | `ColorScheme.fromSeed()` | 3.10 | TBD |
| `MaterialStateProperty<T>` | `WidgetStateProperty<T>` | 3.16 | TBD |
| `MaterialState` enum | `WidgetState` enum | 3.16 | TBD |
| `TextTheme.headline1`..`headline6` | `TextTheme.displayLarge`..`titleMedium` | 3.0 | TBD |
| `WillPopScope` | `PopScope` | 3.12 | TBD |
| `showDatePicker` locale param changes | Xem migration guide | 3.x | — |

---

### 🔴 `IconData` trở thành `final` class — Flutter 3.44

Flutter 3.44 đánh dấu `IconData` là `final`, không cho phép extend. Các packages dùng cách cũ (tạo subclass của `IconData`) sẽ **fail build** ngay lập tức.

**Packages bị ảnh hưởng và version fix:**

| Package | Version cũ (broken) | Version fix | Ghi chú |
|---------|---------------------|-------------|---------|
| `material_symbols_icons` | < 4.2928.0 | `^4.2928.0` | Đã dùng API mới `Symbols.xxx` |
| `font_awesome_flutter` | < 11.0.0 | `^11.0.0` | Đã dùng API mới `FaIcon()` |

**Dấu hiệu lỗi trong build log:**
```
error: The class 'IconDataOutlined' can't extend 'IconData'
  because 'IconData' is a final class.
error: The class 'IconDataBrands' can't extend 'IconData'
  because 'IconData' is a final class.
```

**Fix trong `pubspec.yaml`:**
```yaml
material_symbols_icons: ^4.2928.0  # từ ^4.2874.0 hoặc thấp hơn
font_awesome_flutter: ^11.0.0       # từ ^10.x
```

**API migration** (thường không cần nếu project đã dùng API mới):
- `material_symbols_icons`: dùng `Symbols.icon_name` (không phải `MaterialSymbols.icon_name` cũ)
- `font_awesome_flutter`: dùng `FaIcon(FontAwesomeIcons.xxx)` (không phải extend IconData)

---

### Android — Built-in Kotlin Migration (Flutter 3.44)

Flutter 3.44 yêu cầu app không tự apply KGP nữa — Flutter's Gradle plugin sẽ inject Kotlin tự động.

**Cách migrate đúng (verified qua thực tế):**

**Bước 1 — `android/settings.gradle.kts`**: Khai báo version, KHÔNG xóa hoàn toàn:
```kotlin
plugins {
    id("dev.flutter.flutter-plugin-loader") version "1.0.0"
    id("com.android.application") version "8.11.1" apply false
    id("com.google.gms.google-services") version("4.3.15") apply false  // nếu dùng Firebase
    id("org.jetbrains.kotlin.android") version "2.2.20" apply false     // pin version, apply false
}
```

> ⚠️ **Quan trọng**: Nếu xóa hoàn toàn dòng Kotlin ở đây, Flutter sẽ inject Kotlin 2.0.0 mặc định. Điều này gây lỗi `incompatible metadata version` khi các packages mới (vd: Firebase 12.4.x) kéo vào `kotlin-stdlib 2.2.10`. Luôn pin version Kotlin ≥ 2.2.20 ở đây.

**Bước 2 — `android/app/build.gradle.kts`**: XÓA `id("kotlin-android")` khỏi plugins block:
```kotlin
// TRƯỚC (gây warning "your app applies KGP"):
plugins {
    id("com.android.application")
    id("com.google.gms.google-services")
    id("kotlin-android")                    // ← XÓA dòng này
    id("dev.flutter.flutter-gradle-plugin")
}

// SAU (đúng):
plugins {
    id("com.android.application")
    id("com.google.gms.google-services")
    id("dev.flutter.flutter-gradle-plugin")
}
```

**Kết quả sau migrate:**
- ✅ Warning "your Android app project applies KGP" biến mất
- ⚠️ Warning về 3rd-party plugins (app_settings, audioplayers_android, firebase_analytics, mobile_scanner, package_info_plus, shared_preferences_android) vẫn còn — chờ plugin authors migrate

---

### Android — Gradle / AGP / Kotlin Version Matrix (Flutter 3.44)

| Component | Version | Ghi chú |
|-----------|---------|---------|
| Gradle | 8.13 | AGP 8.11.1 yêu cầu tối thiểu 8.13 |
| AGP (Android Gradle Plugin) | 8.11.1 | Được recommend bởi Flutter 3.44 |
| Kotlin | 2.2.20 | Tối thiểu tương thích với Firebase 12.4.x |
| Flutter built-in Kotlin (mặc định) | 2.0.0 | Không đủ nếu packages dùng 2.2.x stdlib |

**`android/gradle/wrapper/gradle-wrapper.properties`:**
```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.13-all.zip
```

> ⚠️ **Gradle 8.14.0**: Flutter 3.44 warn "support for 8.13 will be dropped, upgrade to 8.14.0". Nhưng tính đến tháng 6/2026, **Gradle 8.14.0 chưa được release**. Đừng cố upgrade lên 8.14.0 — sẽ fail download. Chờ Gradle team release version đó.

---

### Known Package Conflicts (Flutter 3.44 + Firebase 12.4.x)

| Conflict | Nguyên nhân | Giải pháp |
|----------|-------------|-----------|
| `package_info_plus ^10.x` + `flutter_secure_storage ^9.x` | `package_info_plus 10.x` cần `win32 ^6.0.1`; `flutter_secure_storage 9.x` cần `win32 ^5.0.0` | Giữ `package_info_plus ^9.0.0` hoặc upgrade `flutter_secure_storage` lên `^10.x` cùng lúc |
| Kotlin 2.0.0 + `firebase_analytics ^12.4.x` | Firebase 12.4.x kéo vào `kotlin-stdlib 2.2.10`; compiler 2.0.0 không đọc được metadata 2.2.0 | Pin Kotlin `2.2.20` trong `settings.gradle.kts` (xem Built-in Kotlin section) |

---

## Flutter 3.32.x — Quick Reference

### iOS
- Minimum iOS: 13.0
- Minimum Xcode: 15
- SwiftPM: available as opt-in (`--enable-swift-package-manager`)

### Android  
- compileSdk: 35 required
- targetSdk: 35 required

### Breaking changes đáng chú ý
- `MaterialStateProperty` deprecated → dùng `WidgetStateProperty`
- `Colors.transparent` thay đổi rendering trong một số context

---

## Cách cập nhật file này

Khi có Flutter version mới, thêm section theo format:

```markdown
## Flutter X.Y.Z (Month Year)

### iOS / macOS
[changes]

### Android
[changes]

### Breaking Changes
[table]
```

Nguồn tham khảo:
- https://docs.flutter.dev/release/release-notes
- https://docs.flutter.dev/release/breaking-changes
- https://github.com/flutter/flutter/blob/stable/CHANGELOG.md
