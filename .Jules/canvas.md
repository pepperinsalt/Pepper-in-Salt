## 2024-06-25 — Missing Skip Link and Main Landmark
**Learning:** This Bootstrap 4 static HTML theme lacked an accessible skip link and a semantic `<main>` landmark. This is a common accessibility issue (WCAG 2.4.1 Bypass Blocks) in older or simplified templates that don't rely on WordPress core features.
**Action:** Always verify the presence of a skip link as the first focusable element, ensure it links to a valid `<main id="main">` or equivalent landmark, and provide appropriate CSS to make it visually clear when focused.
