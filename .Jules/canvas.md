## 2024-05-09 — Bootstrap 4 Skip Link Accessibility
**Learning:** This site uses Bootstrap 4 instead of a standard WordPress theme system. Standard WordPress skip link classes (`.screen-reader-text`) don't work correctly out of the box here.
**Action:** Use Bootstrap 4's built-in `.sr-only sr-only-focusable` classes for skip links instead to ensure they are visually hidden but become visible when focused via keyboard navigation.
