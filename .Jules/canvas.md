## 2024-05-18 — Accessible skip links over fixed navbars in Bootstrap 4
**Learning:** Bootstrap 4's `.sr-only.sr-only-focusable` classes are perfect for skip links, but when a fixed navigation bar (`.fixed-top` z-index: 1030) is present, the default focus styling may render beneath it.
**Action:** When implementing skip links on themes with fixed navbars, always set a higher z-index (e.g. 1040) and explicitly set `position: absolute` along with top/left positioning so the skip link appears visibly when focused via keyboard.
