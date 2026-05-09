## 2024-10-24 — Accessible Skip Links in Bootstrap Themes
**Learning:** For visually hiding elements accessibly (like skip links) in a Bootstrap 4 static site, use Bootstrap's built-in `.sr-only sr-only-focusable` classes instead of WordPress-specific classes like `.screen-reader-text`.
**Action:** When adding skip links, apply these Bootstrap classes and ensure a custom `:focus` state provides a high enough `z-index` to appear above any fixed navigation bars.
