## 2024-05-24 — Skip Link Focus State with Bootstrap `.fixed-top`
**Learning:** When using Bootstrap 4's `.sr-only sr-only-focusable` classes for skip links in a static theme with a `.fixed-top` navigation bar (z-index 1030), the skip link may be hidden behind the nav bar when focused unless its `:focus` state explicitly overrides positioning and z-index.
**Action:** Always ensure the custom `:focus` state for `.skip-link.sr-only-focusable` uses `position: absolute` and a z-index higher than fixed elements (e.g., `z-index: 1040`) to remain visible during keyboard navigation.
