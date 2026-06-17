## 2024-11-20 — Using Bootstrap 4 Screen Reader Classes for Skip Links
**Learning:** For older Bootstrap 4 themes like this static HTML freelancer site, using the built-in `.sr-only sr-only-focusable` classes is the most native way to hide a skip link accessibly. However, you still need custom CSS for the `:focus` state to make it look good and handle layering (`z-index: 100000` is needed to pop over the fixed `navbar` which sits at 1030).
**Action:** When adding skip links to Bootstrap 4/5 projects, leverage their existing `.sr-only` (or `.visually-hidden` in BS5) classes instead of writing custom `.screen-reader-text` blocks. Always verify the maximum `z-index` in the project to ensure the skip link is not obscured by fixed headers.
## 2024-05-18 — Accessible Icon-Only Links
**Learning:** This static Bootstrap 4 theme had multiple icon-only links (social media icons in the footer and a scroll-to-top button) lacking accessible names, which are critical for screen reader users.
**Action:** Explicitly added `aria-label` attributes to the parent `<a>` tags for all icon-only links to ensure they meet WCAG 2.1 AA accessibility standards and provide clear context.
