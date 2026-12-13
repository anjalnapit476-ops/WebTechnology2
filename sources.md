# Sources & Data Transparency — UpacharGo

## 1. Demonstration Data Notice (Important)

The initial 18 records in [`data.json`](./data.json) are **clearly labelled demonstration entries** (each marked with `(Demo)` in the name, `"isDemo": true`, and fictional `555` placeholder phone numbers).

- **No real pharmacy information or field-collection evidence has been fabricated.**
- Before final academic submission, replace every demonstration entry in `data.json` with **personally verified local pharmacy records** collected through direct visits, official pharmacy signage, or verified phone calls, and update the verification table below.

---

## 2. Field Verification Template (To Complete Before Submission)

Replace the demonstration entries in `data.json` and log your actual verification evidence here:

| Pharmacy ID | Verified Pharmacy Name | City / Area | Verification Method (In-person / Phone / Official Listing) | Date Verified | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ph-01` | _[Enter verified name]_ | _[Area, City]_ | _[e.g. In-person visit]_ | _YYYY-MM-DD_ | _[e.g. Confirmed Saturday hours]_ |
| `ph-02` | _[Enter verified name]_ | _[Area, City]_ | _[e.g. Direct phone call]_ | _YYYY-MM-DD_ | _[e.g. Confirmed 24-hour counter]_ |

---

## 3. Policy, Health & Technical References

1. **United Nations Sustainable Development Goal 3 (Good Health and Well-being)**
   - Target 3.8: Achieve universal health coverage, including access to safe, effective, quality, and affordable essential medicines and vaccines for all.
   - Reference: https://sdgs.un.org/goals/goal3

2. **Department of Drug Administration (DDA), Ministry of Health and Population, Nepal**
   - Regulatory authority overseeing registered pharmacies and medicine distribution standards in Nepal.
   - Reference: https://www.dda.gov.np/

3. **MDN Web Docs — Web Platform APIs**
   - `Fetch API`: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
   - `URLSearchParams`: https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams
   - `Window.localStorage`: https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage

4. **W3C Web Content Accessibility Guidelines (WCAG) 2.1**
   - Semantic HTML landmarks, ARIA live regions, keyboard focus indicators, and AA colour contrast ratios (minimum 4.5:1 for normal text).
   - Reference: https://www.w3.org/TR/WCAG21/
