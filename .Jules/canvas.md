## 2024-11-20 — Using Bootstrap 4 Screen Reader Classes for Skip Links
**Learning:** For older Bootstrap 4 themes like this static HTML freelancer site, using the built-in `.sr-only sr-only-focusable` classes is the most native way to hide a skip link accessibly. However, you still need custom CSS for the `:focus` state to make it look good and handle layering (`z-index: 100000` is needed to pop over the fixed `navbar` which sits at 1030).
**Action:** When adding skip links to Bootstrap 4/5 projects, leverage their existing `.sr-only` (or `.visually-hidden` in BS5) classes instead of writing custom `.screen-reader-text` blocks. Always verify the maximum `z-index` in the project to ensure the skip link is not obscured by fixed headers.
## 2024-05-18 — Accessible Icon-Only Links
**Learning:** Icon-only links (e.g., social links, scroll-to-top buttons) containing only an `<i>`, `<svg>`, or `<img>` element with no inner text are inaccessible to screen readers.
**Action:** Always explicitly include an `aria-label` attribute on the parent `<a>` tag of icon-only links so screen readers can interpret the link's destination or purpose.
