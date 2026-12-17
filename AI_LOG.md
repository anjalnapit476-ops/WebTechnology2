# AI Usage Log — UpacharGo

This log transparently documents how AI assistance was used during the design and development of **UpacharGo** for academic integrity and viva review.

---

## 1. Summary of AI Assistance

| Date | Area | How AI Was Used | Human Review & Verification Required |
| :--- | :--- | :--- | :--- |
| 2026-12-07 | Architecture & Planning | Structured the zero-dependency file layout (`index.html`, `style.css`, `script.js`, `data.json`) and mapped every functional requirement to vanilla web APIs. | Review architecture diagram and confirm understanding of each module for the viva. |
| 2026-12-07 | Demonstration Dataset (`data.json`) | Generated 18 clearly labelled demonstration pharmacy entries (`(Demo)`, fictional `555` numbers) across Nepali cities to test search, filters, stats, and charts. | **Must be replaced** with field-verified local pharmacy data before final submission; update `sources.md` with actual verification evidence. |
| 2026-12-07 | Semantic HTML5 & Accessibility (`index.html`) | Authored semantic landmarks, skip link, ARIA attributes (`aria-live`, `aria-pressed`, `role="alert"`), and inline SVG logo/icons. | Inspect heading hierarchy, keyboard tab order, and run Lighthouse Accessibility audit. |
| 2026-12-07 | Visual Design & Responsive CSS (`style.css`) | Built the light/dark CSS custom property theme (emerald green, white, soft gray, deep charcoal), responsive grid breakpoints, and WCAG AA contrast tokens. | Verify visual appearance on mobile, tablet, and desktop viewports in both light and dark modes. |
| 2026-12-07 | Vanilla JavaScript (`script.js`) | Implemented `fetch()` loading/error states, `localStorage` persistence, `URLSearchParams` shareable views, dynamic statistics, native interactive bar chart, XSS-safe escaping, and form validation. | Walk through each function in `script.js` and be ready to explain how filtering, sorting, state management, and persistence work during the viva. |
| 2026-12-07 | Documentation (`README.md`, `NETWORK.md`, `sources.md`, `AI_LOG.md`) | Drafted project documentation, network flow explanation, and data transparency templates. | Add student name/ID, GitHub Pages live URL, and verified field-collection records in `sources.md`. |

---

## 2. Academic Integrity Statement

- AI was used as a development assistant for code scaffolding, styling, and documentation.
- **No real pharmacy data or field research was fabricated.** All initial entries are explicitly marked as demonstration data.
- Before submission, the author will verify all code behavior, run accessibility and responsiveness tests, and replace demonstration records with verified local pharmacy data.
