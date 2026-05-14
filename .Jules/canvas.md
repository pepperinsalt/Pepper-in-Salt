## 2024-05-14 — Accessible Skip Links with Fixed Headers

**Learning:** When using Bootstrap 4's built-in `.sr-only-focusable` class for skip-to-content links, the default `:focus` state changes `position` to `static`. If the theme has a fixed navigation bar (`fixed-top`), the skip link appears *behind* or *below* the navigation due to stacking contexts, making it invisible to keyboard users when focused.

**Action:** Override the `.sr-only-focusable:focus` state to use `position: absolute` with explicit coordinates (`top: 1rem; left: 1rem;`) and an extremely high `z-index` (e.g., `100000`). This ensures the skip link breaks out of normal flow and sits visually above the fixed header.