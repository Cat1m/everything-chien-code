---
name: flutter-upgrade-checker
description: >
  Kiểm tra Flutter project sau khi upgrade lên version mới — phát hiện vấn đề
  tương thích và đưa ra report 3 mức độ: Critical / Warning / OK kèm Action Plan.
  Trigger on: "check project sau khi upgrade flutter", "kiểm tra project flutter có
  bị lỗi gì sau khi update không", "migrate flutter project lên version mới",
  "check compatibility flutter project", "project flutter bị lỗi sau khi upgrade",
  "flutter upgrade checker", "check project flutter sau khi upgrade", hoặc bất kỳ
  khi nào user đề cập upgrade/update Flutter SDK và muốn kiểm tra project hiện tại.
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - WebFetch
---

<instructions>

# Flutter Upgrade Checker

Kiểm tra một Flutter project sau khi upgrade SDK, phân loại vấn đề theo mức độ nghiêm trọng, và đưa ra Action Plan cụ thể. Skill có thể chạy cả khi có và không có bash access.

## Reference files (đọc khi cần, không load toàn bộ mỗi lần)

- Breaking changes theo version: `C:\Users\Chien\.claude-hhh\skills\flutter-upgrade-checker\references\flutter-344-changes.md`
- Trạng thái SwiftPM của plugins: `C:\Users\Chien\.claude-hhh\skills\flutter-upgrade-checker\references\swiftpm-plugin-list.md`

---

## Phase 1 — Thu thập thông tin

### Nếu có bash access (ưu tiên — tự chạy, không hỏi user)

Chạy các lệnh sau từ root của Flutter project (tự detect bằng cách tìm `pubspec.yaml` ở CWD hoặc parent):

```bash
# Flutter version
flutter --version

# Danh sách dependencies với version
flutter pub deps --no-dev

# Detect targets
ls ios/ android/ web/ macos/ linux/ windows/ 2>/dev/null

# Dart analyze
flutter analyze --no-fatal-infos 2>&1 | head -100

# iOS: check Podfile
cat ios/Podfile 2>/dev/null | head -20

# Android build.gradle
cat android/app/build.gradle 2>/dev/null || cat android/app/build.gradle.kts 2>/dev/null

# Dart imports scan
grep -r "package:flutter/material.dart\|package:flutter/cupertino.dart" lib/ --include="*.dart" -l 2>/dev/null

# pubspec
cat pubspec.yaml
cat pubspec.lock 2>/dev/null | grep -E "^  [a-z]" | head -50
```

Nếu project không tìm thấy (`pubspec.yaml` không có ở CWD và parents): báo rõ và dừng.

### Nếu không có bash access

Hỏi user theo thứ tự (gộp vào một lần hỏi, không hỏi từng cái):

```
Để check project, tôi cần những thông tin sau:

1. Flutter version mới bạn vừa upgrade lên là bao nhiêu?
2. Paste nội dung `pubspec.yaml`
3. Paste output của: `flutter pub deps --no-dev`
4. Platform targets (iOS / Android / Web / Desktop / All)?
5. Nếu có iOS: paste `ios/Podfile` (nếu file còn tồn tại)
6. Paste output của: `flutter analyze --no-fatal-infos`
```

Không hỏi thêm gì khác cho đến khi user trả lời đủ các mục trên.

---

## Phase 2 — Parse thông tin

Từ dữ liệu thu thập được, xác định:

- `PROJECT_NAME`: từ `pubspec.yaml` → `name:`
- `FLUTTER_VERSION`: version đang dùng
- `DART_VERSION`: dart version đi kèm
- `PLATFORMS`: list platforms detect được
- `DEPENDENCIES`: map tên → version từ `pubspec.yaml` dependencies + dev_dependencies
- `HAS_PODFILE`: true/false
- `ANALYZE_ERRORS`: list errors từ `flutter analyze`
- `MATERIAL_FILES`: list dart files import material/cupertino

---

## Phase 3 — Kiểm tra từng hạng mục

Chạy **tất cả** các check bên dưới. Với mỗi check, phân loại kết quả:
- 🔴 **Critical**: block build hoặc runtime crash
- 🟡 **Warning**: không block ngay nhưng cần fix sớm (deprecated API, Google Play deadline, v.v.)
- 🟢 **OK**: pass
- ❓ **Unknown**: không đủ thông tin — ghi rõ cần thêm gì

---

### Check 1: SwiftPM / CocoaPods [chỉ khi PLATFORMS chứa iOS hoặc macOS]

**Đọc** `references/flutter-344-changes.md` để lấy thông tin SwiftPM policy của Flutter version hiện tại.

Logic:
- Nếu `HAS_PODFILE = true` và Flutter version ≥ version mà CocoaPods bị deprecated:
  → 🟡 Warning: "Podfile vẫn còn tồn tại. Flutter [version] dùng SwiftPM mặc định — CocoaPods vẫn hoạt động nhưng deprecated. Xem xét migrate."
- Nếu `HAS_PODFILE = true` và Flutter version ≥ version mà CocoaPods bị remove:
  → 🔴 Critical: "Podfile tồn tại nhưng Flutter [version] không còn hỗ trợ CocoaPods. Cần migrate sang SwiftPM."

Với mỗi plugin trong DEPENDENCIES liên quan iOS (plugin có platform `ios` trong pub.dev):
- **Đọc** `references/swiftpm-plugin-list.md` trước để check nhanh
- Nếu không có trong list: ghi ❓ Unknown + tên plugin, đề xuất user tự check trên pub.dev
- Phân loại kết quả theo 3 nhóm: ✅ SwiftPM ready / ⚠️ Chưa rõ / ❌ Chỉ CocoaPods

---

### Check 2: Deprecated imports [tất cả platforms]

Scan files dart import `package:flutter/material.dart` hoặc `package:flutter/cupertino.dart`.

**Đọc** `references/flutter-344-changes.md` để xác định: các imports này có bị deprecated/removed trong Flutter version hiện tại không?

- Nếu deprecated: 🟡 Warning — liệt kê số file + tên file bị ảnh hưởng + lệnh migrate cụ thể
- Nếu removed: 🔴 Critical — tương tự nhưng mức Critical
- Nếu chưa deprecated: 🟢 OK — ghi nhận số file dùng để tham khảo

---

### Check 3: pubspec.yaml SDK constraints

Parse `environment:` từ `pubspec.yaml`:
```yaml
environment:
  sdk: '>=X.Y.Z <A.B.C'
  flutter: '>=X.Y.Z'
```

So sánh với `DART_VERSION` và `FLUTTER_VERSION` hiện tại:
- Nếu dart version mới nằm ngoài constraint `sdk`: 🔴 Critical + snippet fix cụ thể
- Nếu flutter version mới nằm ngoài constraint `flutter`: 🔴 Critical + snippet fix
- Nếu constraint quá cũ (lower bound < 2 major versions): 🟡 Warning — nên nâng để loại bỏ compatibility shims

---

### Check 4: Dependency conflicts

Từ output `flutter pub deps` hoặc `pubspec.lock`:
- Tìm các package có version conflict (version resolution failure message)
- Tìm các package có `null_safety: false` nếu Dart version ≥ 3.0
- Flag packages đã biết có breaking change trong khoảng version nằm giữa pubspec.lock cũ và mới

Nếu không có output `flutter pub deps`: 🟡 Warning — "Chưa kiểm tra dependency conflicts. Chạy `flutter pub get` và paste output."

---

### Check 5: Android SDK versions [chỉ khi PLATFORMS chứa Android]

Đọc `android/app/build.gradle` hoặc `.kts`. Parse:
- `compileSdk` / `compileSdkVersion`
- `targetSdk` / `targetSdkVersion`  
- `minSdk` / `minSdkVersion`
- `ndkVersion`

**Đọc** `references/flutter-344-changes.md` để lấy minimum requirements của Flutter version hiện tại.

So sánh và flag:
- compileSdk thấp hơn requirement: 🔴 Critical
- targetSdk thấp hơn Google Play deadline gần nhất: 🟡 Warning + deadline date
- minSdk thấp hơn Flutter minimum mới: 🔴 Critical
- ndkVersion không đúng: 🟡 Warning

---

### Check 6: flutter analyze errors

Phân loại kết quả từ `flutter analyze`:
- Errors: → 🔴 Critical (list từng error với file:line)
- Warnings liên quan breaking changes: → 🟡 Warning
- Info/hints: → bỏ qua khỏi report (không làm noise)

Nếu không có output analyze: ghi ❓ Unknown — "Không có output `flutter analyze`. Tự chạy để check."

---

### Check 8: Icon packages — `IconData` final class [Flutter 3.44+]

**Đọc** `references/flutter-344-changes.md` section "IconData trở thành final class".

Scan `pubspec.yaml` tìm các packages đã biết bị ảnh hưởng:

```bash
grep -E "material_symbols_icons|font_awesome_flutter" pubspec.yaml
```

Logic:
- Nếu `material_symbols_icons` có version < 4.2928.0 → 🔴 Critical: upgrade lên `^4.2928.0`
- Nếu `font_awesome_flutter` có version < 11.0.0 → 🔴 Critical: upgrade lên `^11.0.0`
- Nếu có packages khác extend `IconData` (scan `extends IconData` trong lib/): → 🔴 Critical, list từng file

```bash
grep -r "extends IconData" lib/ --include="*.dart"
```

Sau khi upgrade packages, kiểm tra API migration có cần không:
- `material_symbols_icons 4.x+`: dùng `Symbols.icon_name` — nếu code đang dùng `MaterialSymbols.xxx` cần migrate
- `font_awesome_flutter 11.x+`: dùng `FaIcon(FontAwesomeIcons.xxx)` — thường không cần thay đổi

---

### Check 7: Apple Silicon / Rosetta [chỉ khi build trên macOS]

Chỉ chạy nếu user đề cập build trên macOS hoặc target macOS/iOS trên macOS machine.

Grep các file config tìm:
- `ARCHS = "x86_64"` trong `.pbxproj` hoặc Podfile
- `arch -x86_64` trong scripts
- Rosetta workarounds trong CI scripts (nếu có)

Nếu tìm thấy với Flutter version ≥ 3.x (không còn cần Rosetta):
- 🟡 Warning — "Còn Rosetta/x86 workaround không cần thiết. Có thể xóa để tăng build speed."

---

## Phase 4 — Tổng hợp report

Output theo format sau, **không bỏ section nào**, **không dùng placeholder chung chung**:

```markdown
# Flutter Upgrade Check Report

**Project**: <PROJECT_NAME>
**Flutter version**: <FLUTTER_VERSION> (Dart <DART_VERSION>)
**Platforms checked**: <PLATFORMS>
**Checked at**: <ngày giờ hiện tại>

---

## 🔴 Critical — Cần fix trước khi build

> Không có vấn đề Critical. ← dùng dòng này nếu không có issue nào

Hoặc mỗi issue theo format:
### [Tên hạng mục] — [mô tả ngắn]
**File(s)**: `path/to/file.dart`, `path/to/other.dart`
**Vấn đề**: [giải thích rõ ràng tại sao đây là vấn đề]
**Fix**:
```dart
// Trước
old_code_here

// Sau  
new_code_here
```
Hoặc lệnh bash:
```bash
specific_command_here
```

---

## 🟡 Warning — Nên fix sớm

> Không có Warning. ← dùng nếu trống

[format giống Critical]

---

## 🟢 OK — Các hạng mục đã pass

- ✅ Android SDK versions (compileSdk 35, targetSdk 35, minSdk 21)
- ✅ pubspec.yaml SDK constraints
- ✅ [hạng mục khác]

---

## ❓ Không đủ thông tin

- **[Tên hạng mục]**: Cần [X] để kết luận. Chạy: `lệnh_cụ_thể`

---

## 📋 Action Plan

Thứ tự ưu tiên đề xuất:

1. **[Issue Critical 1]** — fix ngay, block build
   ```bash
   lệnh_fix_cụ_thể
   ```

2. **[Issue Critical 2]** — ...

3. **[Warning 1]** — deadline: [date nếu có]

4. **[Warning 2]** — có thể làm sau build ổn định

---

## 💡 Quick Commands

```bash
# Verify fix sau khi sửa
flutter clean && flutter pub get

# Re-analyze
flutter analyze

# Check iOS pods (nếu vẫn còn Podfile)
cd ios && pod install --repo-update

# Check outdated packages
flutter pub outdated
```
```

---

## Behavior rules (bắt buộc tuân theo)

1. **Không đưa ra gợi ý chung chung** — mọi fix phải có code snippet hoặc lệnh bash cụ thể.
2. **Không bỏ section** trong report kể cả khi trống — dùng "Không có vấn đề [X]."
3. **Không hardcode chỉ cho 3.44** — đọc reference files và version hiện tại để suy luận.
4. **Nếu không đủ thông tin** để kết luận một hạng mục: ghi ❓ Unknown với lệnh cụ thể để lấy thêm data.
5. **Không hỏi thêm** sau khi đã có đủ dữ liệu phase 1 — chạy thẳng qua tất cả checks.
6. **Skip platform-specific checks** nếu platform đó không trong PLATFORMS (vd: không có iOS → skip SwiftPM/CocoaPods hoàn toàn).
7. **Tự chạy lệnh bash** khi có quyền — không hỏi user về thông tin có thể tự lấy được.

</instructions>
