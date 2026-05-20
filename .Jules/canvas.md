## 2026-05-20 — Accessibility skip link fix
**Learning:** When using Bootstrap 4's `.sr-only sr-only-focusable` classes for skip links, you need to add custom `:focus` styling. Also, it's very important to set a high `z-index` so that the focused link will overlay any fixed navigation bars (like `.fixed-top`).
**Action:** Always include a `z-index` adjustment in the skip link `:focus` CSS when dealing with fixed headers.
