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
