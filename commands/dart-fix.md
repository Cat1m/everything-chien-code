---
description: Clean codebase Dart/Flutter qua subagent dart-fixer — pub get + dart fix + analyze, tóm tắt lỗi còn lại.
---

# /dart-fix

Delegate sang **subagent `dart-fixer`** (context riêng → không phình context chính kể cả khi analyzer in vài trăm dòng).

## Pipeline

1. `flutter pub get` — đảm bảo deps resolved
2. `dart fix --apply` — auto-fix lints có sẵn
3. `flutter analyze` — đo kết quả
4. Tóm tắt top 10 issue còn lại (nếu có) — **không tự fix tiếp**

## Khi dùng

- Trước khi `git commit` (clean nhanh cosmetic issue).
- Sau khi `git pull` / merge branch → check codebase chưa vỡ.
- Onboard project lạ — biết "noise level" hiện tại.

## Khi KHÔNG dùng

- Lỗi compile nặng (cần debug logic) → dùng agent debug riêng.
- Muốn fix tay từng lỗi → không cần command này, mở file đọc analyze trực tiếp.

## Output

Agent trả về 1 trong 3 status:
- `CLEAN` — sẵn sàng commit.
- `NEEDS-MANUAL-FIX` — còn lỗi, xem top 10 trong output rồi quyết định.
- `FAILED` — pipeline đứt giữa chừng, xem lỗi.
