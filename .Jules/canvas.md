## 2024-05-18 — Accessible Skip-to-Content Pattern with Fixed Navigation
**Learning:** Bootstrap 4's default `.sr-only-focusable` classes change `position` to `static` upon focus. For themes with fixed navigation headers, a statically positioned skip link disrupts the page flow and can be hidden under the navigation.
**Action:** Always override `.sr-only-focusable:focus` for skip links when a fixed header is present, using `position: absolute` and a high `z-index` so the skip link appears properly layered above the nav without causing unexpected layout shifts.
