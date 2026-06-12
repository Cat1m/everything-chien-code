# everything-chien-code

Bộ toolkit cá nhân cho Claude Code — tổng hợp cách Chien làm việc với Claude.

## Cấu trúc

```
everything-chien-code/
├── agents/          # Subagent definitions — chạy trong context riêng biệt
├── commands/        # Slash commands — invoke nhanh qua /tên-command
└── skills/          # Skills — workflows phức tạp nhiều bước, có reference data
```

### Phân biệt agents / commands / skills

| Loại | Dùng khi | Cài vào |
|------|----------|---------|
| **agent** | Cần context isolation, chạy độc lập (vd: analyzer, builder) | `.claude/agents/` trong project, hoặc `~/.claude/agents/` global |
| **command** | Shortcut đơn giản delegate sang agent hoặc chạy pipeline ngắn | `.claude/commands/` trong project, hoặc `~/.claude/commands/` global |
| **skill** | Workflow nhiều phase, có reference files, trigger theo ngữ cảnh tự nhiên | `~/.claude-hhh/skills/` (global, shared across all projects) |

---

## Skills

### `flutter-version-check`

Kiểm tra phiên bản Flutter mới nhất (stable) so với version đang dùng. Phân tích impact upgrade cho **iOS** (ưu tiên) và **Android**.

**Trigger**: `/flutter-version-check`, "flutter có version mới không", "nên upgrade flutter không"

**Cần**: Chạy từ trong Flutter project directory.

---

### `flutter-upgrade-checker`

Kiểm tra project Flutter **sau khi đã upgrade** SDK — phát hiện breaking changes, CocoaPods vs SwiftPM issues, Android SDK gaps, deprecated imports. Output: report 🔴/🟡/🟢 + Action Plan.

**Trigger**: "check project sau khi upgrade flutter", "project flutter bị lỗi sau khi upgrade"

**Reference files** (cập nhật khi có Flutter version mới):
- `skills/flutter-upgrade-checker/references/flutter-344-changes.md` — breaking changes theo version
- `skills/flutter-upgrade-checker/references/swiftpm-plugin-list.md` — status SwiftPM của ~40 plugins phổ biến

**Cần**: Chạy từ trong Flutter project directory (hoặc có bash access).

---

## Agents

### `dart-fixer`

Auto-fix codebase Dart/Flutter: `flutter pub get` → `dart fix --apply` → `flutter analyze`. Chỉ chạy auto-fix, **không sửa logic thủ công**.

**Dùng qua command**: `/dart-fix`

---

## Commands

### `/dart-fix`

Delegate sang `dart-fixer` agent. Dùng trước commit hoặc sau merge để clean nhanh.

---

## Cách cài vào Claude Code

### Global (dùng cho tất cả project)

```powershell
# Skills — copy vào .claude-hhh
xcopy /E /I skills\* "$env:USERPROFILE\.claude-hhh\skills\"

# Agents — copy vào ~/.claude/agents
xcopy /E /I agents\* "$env:USERPROFILE\.claude\agents\"

# Commands — copy vào ~/.claude/commands
xcopy /E /I commands\* "$env:USERPROFILE\.claude\commands\"
```

### Per-project

```powershell
# Từ root của project target
xcopy /E /I path\to\everything-chien-code\agents\* .claude\agents\
xcopy /E /I path\to\everything-chien-code\commands\* .claude\commands\
```

---

## Cập nhật reference files

Khi Flutter ra version mới, cập nhật:

1. `skills/flutter-upgrade-checker/references/flutter-344-changes.md` — append section mới theo format có sẵn trong file
2. `skills/flutter-upgrade-checker/references/swiftpm-plugin-list.md` — update status các plugin nếu có thay đổi
3. Sync lại vào `.claude-hhh`: `cp skills/flutter-upgrade-checker/references/* ~/.claude-hhh/skills/flutter-upgrade-checker/references/`
