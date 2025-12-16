# Palette's Journal

This journal tracks critical UX and accessibility learnings for this repository.

## 2024-05-22 - GitHub Profile Accessibility
**Learning:** GitHub Profile READMEs are often read by screen readers. Pure emojis (like 👋) can be ambiguous or ignored depending on the reader settings.
**Action:** Wrap decorative or semantic emojis in `<span>` tags with `role="img"` and descriptive `aria-label` attributes even in Markdown files.
