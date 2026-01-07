# Palette's Journal - Critical UX/Accessibility Learnings

This journal records CRITICAL learnings about this specific codebase's UX and accessibility patterns.
Only add entries for:
- Accessibility issue patterns specific to this project
- UX enhancements that were surprisingly well/poorly received
- Rejected UX changes with important design constraints
- Surprising user behavior patterns
- Reusable UX patterns for this design system

## 2024-05-22 - GitHub Profile README Constraints
**Learning:** GitHub Profile READMEs have specific rendering constraints. HTML support is limited, and interactive elements (like JavaScript) are stripped. Accessibility relies heavily on semantic Markdown and permitted HTML attributes (like `aria-label` on `<a>` tags if supported, or `alt` text on images).
**Action:** When improving UX for this repo, focus on:
1. Clear, semantic Markdown structure.
2. Descriptive `alt` text for all images/badges.
3. Logical content hierarchy.
4. "Skip to" links or table of contents if long.
5. High contrast images/badges.
