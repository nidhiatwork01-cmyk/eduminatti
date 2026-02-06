# Web Development Assessment Submission (Draft)

## 1) Scope & target page
- Target page: https://www.eduminatti.com/category/girls-boarding-schools-in-india
- Assessment context: web development assessment (as referenced in the provided Medium link).

## 2) Performance summary (from provided GTmetrix screenshot)
- GTmetrix Grade: **D**
- Performance: **47%**
- Structure: **79%**
- Web Vitals (mobile test):
  - LCP: **2.2s**
  - TBT: **597ms**
  - CLS: **0.19**

## 3) Key issues & likely causes (based on the metrics)
- **Total Blocking Time (TBT) at 597ms** suggests heavy main-thread work, likely from large JavaScript bundles, third‑party scripts, or long tasks.
- **CLS at 0.19** indicates visible layout shifts; common causes include images without dimensions, late-loading fonts, or injected content (ads/widgets).
- **LCP at 2.2s** is close to passing but could be improved by optimizing hero images, reducing render‑blocking resources, and improving server response.

## 4) Recommended fixes (prioritized)
### High impact (do first)
1. **Reduce JavaScript cost**
   - Defer or delay non‑critical JS.
   - Split bundles and remove unused scripts.
2. **Stabilize layout**
   - Add width/height for images and media.
   - Reserve space for ads/embeds.
3. **Optimize above‑the‑fold content**
   - Use responsive image formats (WebP/AVIF).
   - Preload the LCP image and critical CSS.

### Medium impact
4. **Improve caching**
   - Add long‑lived cache headers for static assets.
5. **Reduce third‑party impact**
   - Audit and remove unused trackers/widgets.

## 5) What to submit (packaged deliverables)
Provide a single PDF or doc with the following sections:
1. **Overview**
   - Goal of the assessment, target URL, and test environment (mobile).
2. **Baseline metrics**
   - GTmetrix grade, Performance/Structure scores, LCP/TBT/CLS.
3. **Problems identified**
   - Bullet list with explanations (e.g., TBT, CLS, render‑blocking resources).
4. **Recommendations**
   - Prioritized fixes with brief implementation hints.
5. **Evidence**
   - Screenshot of the GTmetrix report and the page being tested.

## 6) Notes on environment limitations
- External URLs could not be fetched programmatically in this environment (HTTP 403 via proxy).
- The browser automation tool crashed on launch, so this summary relies on the provided screenshot and general performance best practices.
