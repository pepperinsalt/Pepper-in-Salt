## 2026-05-13 — Accessible Skip Link with Bootstrap

**Learning:** When adding a skip-to-content link in a Bootstrap-based static site (like this one), we should use Bootstrap's built-in `.sr-only .sr-only-focusable` classes instead of WordPress-specific classes like `.screen-reader-text`. The target container should have an `id` that matches the skip link's `href`. Additionally, the custom `:focus` state must use `position: absolute` and a high `z-index` to appear properly above fixed elements like the navbar.

**Action:** Add `<a class="skip-link sr-only sr-only-focusable" href="#main">Skip to main content</a>` directly after the opening `<body>` tag. Add `id="main"` to the main content wrapper (e.g., `<header>`). Ensure the CSS for `.skip-link.sr-only-focusable:focus` overrides the positioning to be visible and accessible on top of fixed headers without using `!important`.
