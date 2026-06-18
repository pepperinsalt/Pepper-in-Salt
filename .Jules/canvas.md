## 2024-11-20 — Using Bootstrap 4 Screen Reader Classes for Skip Links
**Learning:** For older Bootstrap 4 themes like this static HTML freelancer site, using the built-in `.sr-only sr-only-focusable` classes is the most native way to hide a skip link accessibly. However, you still need custom CSS for the `:focus` state to make it look good and handle layering (`z-index: 100000` is needed to pop over the fixed `navbar` which sits at 1030).
**Action:** When adding skip links to Bootstrap 4/5 projects, leverage their existing `.sr-only` (or `.visually-hidden` in BS5) classes instead of writing custom `.screen-reader-text` blocks. Always verify the maximum `z-index` in the project to ensure the skip link is not obscured by fixed headers.
## 2026-06-18 — Icon-only Link Accessibility
**Learning:** Icon-only links (e.g. social media buttons using FontAwesome icons and scroll to top buttons) lacking visible text can be unreadable by screen readers, violating WCAG standards.
**Action:** Always include an `aria-label` attribute on the parent `<a>` tag for icon-only links to provide context for assistive technologies.
