# SwiftPM Plugin Support Status

> **Cách dùng**: Skill đọc file này để check nhanh SwiftPM support trước khi phải vào pub.dev.
> **Cập nhật**: Khi verify status mới của plugin nào, update dòng tương ứng + ghi ngày kiểm tra.
> **Nguồn**: pub.dev → tab "Platforms" → "iOS" → xem có mention SwiftPM không.

Format: `plugin_name | status | verified_date | notes`

Status values:
- ✅ SwiftPM ready — plugin có SwiftPM support (Package.swift hoặc .podspec với swift_sources)
- ⚠️ Unknown — chưa verify, kiểm tra pub.dev
- ❌ CocoaPods only — chỉ dùng được với CocoaPods, chưa có SwiftPM support

---

## Firebase

| Plugin | Status | Verified | Notes |
|--------|--------|----------|-------|
| `firebase_core` | ✅ SwiftPM ready | 2024-12 | Từ firebase_core 3.x |
| `firebase_auth` | ✅ SwiftPM ready | 2024-12 | |
| `cloud_firestore` | ✅ SwiftPM ready | 2024-12 | |
| `firebase_storage` | ✅ SwiftPM ready | 2024-12 | |
| `firebase_messaging` | ✅ SwiftPM ready | 2024-12 | |
| `firebase_analytics` | ✅ SwiftPM ready | 2024-12 | |
| `firebase_crashlytics` | ✅ SwiftPM ready | 2024-12 | |
| `firebase_remote_config` | ✅ SwiftPM ready | 2024-12 | |
| `firebase_performance` | ✅ SwiftPM ready | 2024-12 | |
| `firebase_dynamic_links` | ❌ CocoaPods only | 2024-12 | Deprecated by Firebase |
| `firebase_app_check` | ✅ SwiftPM ready | 2024-12 | |
| `firebase_database` | ✅ SwiftPM ready | 2024-12 | |

---

## Google Maps / Places

| Plugin | Status | Verified | Notes |
|--------|--------|----------|-------|
| `google_maps_flutter` | ✅ SwiftPM ready | 2024-12 | Từ 2.7.0+ |
| `google_maps_flutter_ios` | ✅ SwiftPM ready | 2024-12 | |

---

## Camera / Media

| Plugin | Status | Verified | Notes |
|--------|--------|----------|-------|
| `camera` | ✅ SwiftPM ready | 2024-12 | Từ camera 0.11.x |
| `image_picker` | ✅ SwiftPM ready | 2024-12 | |
| `video_player` | ✅ SwiftPM ready | 2024-12 | |
| `photo_manager` | ⚠️ Unknown | — | Verify tại pub.dev |
| `flutter_image_compress` | ⚠️ Unknown | — | Verify tại pub.dev |
| `cached_network_image` | ✅ SwiftPM ready | 2024-12 | Pure Dart / no native |

---

## Notifications

| Plugin | Status | Verified | Notes |
|--------|--------|----------|-------|
| `flutter_local_notifications` | ✅ SwiftPM ready | 2024-12 | Từ 17.x |
| `awesome_notifications` | ⚠️ Unknown | — | Verify tại pub.dev |

---

## Storage / Connectivity

| Plugin | Status | Verified | Notes |
|--------|--------|----------|-------|
| `shared_preferences` | ✅ SwiftPM ready | 2024-12 | First-party, official support |
| `sqflite` | ✅ SwiftPM ready | 2024-12 | |
| `hive` | ✅ SwiftPM ready | 2024-12 | Pure Dart mostly |
| `path_provider` | ✅ SwiftPM ready | 2024-12 | First-party |
| `connectivity_plus` | ✅ SwiftPM ready | 2024-12 | |
| `internet_connection_checker` | ✅ SwiftPM ready | 2024-12 | Pure Dart |

---

## URL / Deep Links

| Plugin | Status | Verified | Notes |
|--------|--------|----------|-------|
| `url_launcher` | ✅ SwiftPM ready | 2024-12 | First-party |
| `uni_links` | ⚠️ Unknown | — | Có thể dùng `go_router` deep links thay thế |
| `app_links` | ✅ SwiftPM ready | 2024-12 | |
| `go_router` | ✅ SwiftPM ready | 2024-12 | Pure Dart |

---

## UI / Device

| Plugin | Status | Verified | Notes |
|--------|--------|----------|-------|
| `flutter_svg` | ✅ SwiftPM ready | 2024-12 | Pure Dart |
| `lottie` | ✅ SwiftPM ready | 2024-12 | Pure Dart |
| `webview_flutter` | ✅ SwiftPM ready | 2024-12 | First-party |
| `flutter_inappwebview` | ⚠️ Unknown | — | Verify tại pub.dev, heavy iOS native |
| `device_info_plus` | ✅ SwiftPM ready | 2024-12 | |
| `package_info_plus` | ✅ SwiftPM ready | 2024-12 | |
| `permission_handler` | ✅ SwiftPM ready | 2024-12 | Từ 11.x |
| `sensors_plus` | ✅ SwiftPM ready | 2024-12 | |
| `local_auth` | ✅ SwiftPM ready | 2024-12 | |

---

## Payment / Billing

| Plugin | Status | Verified | Notes |
|--------|--------|----------|-------|
| `in_app_purchase` | ✅ SwiftPM ready | 2024-12 | First-party |
| `flutter_stripe` | ⚠️ Unknown | — | Heavy native, verify tại pub.dev |
| `pay` | ⚠️ Unknown | — | Apple Pay / Google Pay native |

---

## Analytics / Ads

| Plugin | Status | Verified | Notes |
|--------|--------|----------|-------|
| `google_mobile_ads` | ✅ SwiftPM ready | 2024-12 | Từ 5.x |
| `appsflyer_sdk` | ⚠️ Unknown | — | Third-party, verify tại pub.dev |
| `adjust_sdk` | ⚠️ Unknown | — | Third-party, verify tại pub.dev |
| `amplitude_flutter` | ⚠️ Unknown | — | Verify tại pub.dev |

---

## Cách verify thủ công một plugin

```bash
# Option 1: Xem pub.dev
# Vào https://pub.dev/packages/<plugin_name>
# Tab "Platforms" → iOS → xem "Swift Package Manager" có được mention không

# Option 2: Check GitHub repo
# Tìm file Package.swift ở root của iOS plugin
# Ví dụ: github.com/flutter/packages/tree/main/packages/camera/camera_avfoundation

# Option 3: Check pubspec của plugin
flutter pub deps | grep <plugin_name>
# Sau đó xem ~/.pub-cache/hosted/pub.dev/<plugin>-<version>/ios/
# Nếu có Package.swift → SwiftPM ready
```

---

## Cách cập nhật file này

Khi verify được status của plugin nào:
1. Tìm dòng plugin trong bảng tương ứng
2. Đổi status + cập nhật `Verified` date
3. Thêm notes nếu có thông tin đặc biệt (minimum version, workaround, v.v.)

Nếu plugin chưa có trong list: thêm vào section phù hợp theo format trên.
