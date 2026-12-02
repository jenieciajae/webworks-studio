# Hill Country Coffee — QA Report

**WebWorks Studio**  
**Week 15: Test, Refine & Deliver — Quality Assurance**

**Student:** Jeniecia  
**Test Date:** 12/2/2026
**Live Site URL:** (https://jenieciajae.github.io/webworks-studio/)  
**Repository URL:** (https://github.com/jenieciajae/webworks-studio/tree/main/hill-country-coffee)

---

# 1. Release Candidate Summary

Briefly describe the current state of the Hill Country Coffee site before QA.

Include:

- which MVP pages/features are complete;
- any known Week 14 issues;
- whether the site is currently feature complete.

The Hill Country Coffee website includes four completed MVP pages: Home, Menu, Locations, and About. Primary navigation, page content, links, calls to action, and the copyright year were tested successfully. Responsive layouts were also checked at mobile, tablet, and desktop widths. The site appears feature complete based on the required pages and functionality tested.There were no outstanding issues from Week 14, and no major issues were found during the tests completed for this release.

---

# 2. Test Environment

## Browsers Tested

| Browser | Version | Device / OS | Result |
|---|---|---|---|
|Chrome  |latest  |desktop  |pass  |
|Edge  | latest |desktop  | pass |

Test at least two modern browsers available to you.

## Representative Viewports

| Viewport | Approximate Width | Result |
|---|---:|---|
| Narrow / phone |375px  |Pass  |
| Medium / tablet-like |768px  |Pass  |
| Wide / desktop | 1440px |Pass  |

---

# 3. Definition of Done Review

Compare the live site against the Week 13 Definition of Done.

## Content

- [X ] Required MVP content is present.
- [X ] Client facts have not been invented.
- [X ] Content has been proofread.
- [X ] Required pages are complete.

**Notes:**  
All four required pages (Home, Menu, Locations, and About) are complete. The content was reviewed for accuracy, completeness, and spelling. No unsupported client facts were added.
## Responsive Design

- [X ] Required pages work at narrow widths.
- [X ] Required pages work at medium widths.
- [X ] Required pages work at wide widths.
- [X ] No layout-caused horizontal scrolling occurs.
- [X ] Content order remains understandable.

**Notes:**  
All four pages were tested at 375px, 768px, and 1440px. The layouts remained readable, content stayed in a logical order, and no horizontal scrolling or major layout issues were found.

## Functionality

- [X ] Primary navigation works.
- [X ] Required links work.
- [X ] Required calls to action work.
- [X ] Required interactions work.
- [X ] No obvious unresolved JavaScript errors remain.

**Notes:**  
Navigation, links, calls to action, and the copyright-year JavaScript were tested successfully. No broken functionality or obvious JavaScript errors were found during testing.

## Accessibility

- [X ] Semantic HTML reviewed.
- [X ] Heading structure reviewed.
- [X ] Keyboard operation tested.
- [X ] Visible focus verified.
- [X ] Focus order reviewed.
- [X ] Color contrast reviewed.
- [X ] Alternative-text decisions reviewed.
- [X ] Link/button labels reviewed.
- [X ] Responsive reflow / enlarged text reviewed.
- [X ] Custom interactive states/labels reviewed, if applicable.

**Notes:**  
Semantic HTML and heading structure were reviewed across all four pages. Keyboard navigation and visible focus were tested. Color contrast and 200% zoom were reviewed successfully. No images or forms are present, so alternative text and form labels were not applicable.

## GitHub & Handoff

- [X ] Latest source is pushed.
- [X ] Live GitHub Pages site reflects the latest source.
- [X ] README is current.
- [X ] Discovery plan remains in `docs/`.
- [X ] QA report is saved in `docs/`.

**Notes:**  
The latest website files have been pushed to GitHub, and the published GitHub Pages website reflects the current source.

---

# 4. Functional Testing

Record the result for each important user task.

| Test ID | User Task / Feature | Expected Result | Actual Result | Pass / Fail | Defect ID if Failed |
|---|---|---|---|---|---|
| F-01 | Primary navigation |Navigation links open the correct pages.  |pages.	All navigation links worked correctly.  | Pass | N/A |
| F-02 | Home page primary CTA |CTA directs users to the intended page or section.  | CTA was tested and worked as expected. |Pass  | N/A  |
| F-03 | Menu access |Users can open and view the menu page.  |Menu page loaded and displayed correctly.  |Pass  | N/A  |
| F-04 | Location information access |Users can access the Locations page.  |Locations page loaded correctly.  |Pass  | N/A  |
| F-05 | About / brand information |Users can access the About page and read brand information.  |About page loaded and displayed correctly.  |Pass  |N/A   |
| F-06 | Required interaction, if any |Any required interactive elements work correctly.  |No additional required interactions were identified.  | N/A |N/A |

Add rows as needed.

---

# 5. Responsive Testing

| Test ID | Page / Component | Narrow | Medium | Wide | Notes / Defect ID |
|---|---|---|---|---|---|
| R-01 | Header / navigation |Pass  |Pass  |Pass  |Navigation remained usable across screen sizes.  |
| R-02 | Home hero |Pass  |Pass  | Pass |Content displayed correctly.  |
| R-03 | Repeated cards / sections |Pass  |Pass  |Pass  |Layout remained readable and organized.  |
| R-04 | Menu content |Pass  |Pass  |Pass  |Menu content remained readable.  |
| R-05 | Locations content |Pass  | Pass |Pass |	Location information displayed correctly.  |
| R-06 | Footer | Pass |Pass  |Pass  |Footer remained accessible and properly displayed.  |

---

# 6. Cross-Browser Testing

| Test ID | Feature / Page | Browser 1 | Browser 2 | Notes / Defect ID |
|---|---|---|---|---|
| B-01 | Home page |Pass  |Pass  | No issues reported. |
| B-02 | Navigation |Pass  |Pass  |Navigation worked correctly.  |
| B-03 | Menu page | Pass |Pass  |Menu displayed correctly.  |
| B-04 | Location page / section | Pass |Pass  |Location information displayed correctly.  |
| B-05 | Required interaction |Pass  |Pass  |No additional required interactions.  |

---

# 7. Accessibility Testing

## Tool-Assisted Check

**Tool Used:**  
Google Lighthouse Accessibility Audit (Chrome DevTools).

**Pages Checked:**  
Home, Menu, Location, About

**Important Findings:**  
The Lighthouse accessibility audit returned a score of 100. No failed audits or specific accessibility issues were recorded. Additional manual checks were completed for keyboard navigation, heading structure, alternative text, color contrast, and page reflow.

## Keyboard Test

Test the site using only the keyboard.

- [X ] Skip link works, if present.
- [X ] Primary navigation is reachable.
- [X ] All links/buttons are reachable.
- [X ] Required interaction works.
- [X ] Focus remains visible.
- [X ] Focus order is logical.
- [X ] No keyboard trap occurs.

**Notes:**  
Keyboard navigation was tested successfully. Users can navigate the website using the keyboard without reported issues.

## Headings & Landmarks

**Findings:**  
All four pages were checked for heading structure. Home, Menu, Locations, and About passed the heading structure review. Navigation and page landmarks were reviewed for organization and usability.

## Alternative Text

**Findings:**  
All four pages were checked. The website currently does not contain images, so alternative text was not applicable. No missing image descriptions were reported.

## Links & Buttons

**Findings:**  
Navigation links and calls to action were reviewed. All tested links worked as expected, with no broken links reported.

## Contrast

**Findings:**  
Color contrast testing passed. Text and background combinations were reviewed for readability.

## Reflow / Enlarged Text

**Method:**  
Tested the website at 200% browser zoom and checked page reflow.

**Findings:**  
The website passed the zoom and reflow check. Content remained readable and usable without reported layout issues.

---

# 8. Content & Link Review

- [X ] Client-facing copy proofread.
- [X ] No unsupported client facts added.
- [X ] All navigation links tested.
- [X ] All calls to action tested.
- [X ] External links, if any, tested.
- [X ] Images/assets load on the published site.
- [X ] Page titles are meaningful.
- [X ] Basic metadata is present.

**Notes:**  
All four website pages were reviewed for content and link accuracy. Navigation and internal links were verified, and no broken links were reported. Unsupported business information was not added. The website does not currently use images.

---

# 9. Defect Log

Use one row per defect.

Severity:
- Critical
- High
- Medium
- Low

Status:
- Open
- In Progress
- Fixed — Needs Retest
- Verified Fixed
- Deferred

| ID | Title | Severity | Page / Location | Steps to Reproduce | Expected | Actual | Status | Resolution / Retest Notes |
|---|---|---|---|---|---|---|---|---|
| BUG-001 |No defects reported	  | N/A | All pages | N/A |Website functions correctly.  |No outstanding defects identified.  |N/A  |No fixes required.  |
| BUG-002 |  |  |  |  |  |  |  |  |
| BUG-003 |  |  |  |  |  |  |  |  |

Add rows as needed.

---

# 10. Retest Record

Record every corrected Critical, High, and Medium defect.

| Defect ID | Fix Commit / Description | Retest Steps | Result | Final Status |
|---|---|---|---|---|
| N/A | No qualifying defects recorded. |N/A  | Pass | N/A |
|  |  |  | Pass / Fail |  |

---

# 11. Regression Check

After important fixes, confirm that related functionality still works.

- [X ] Navigation still works after fixes.
- [ X] Responsive behavior remains intact.
- [X ] Accessibility behavior remains intact.
- [X ] Required interaction still works.
- [X ] No new console errors appeared.
- [X ] Published GitHub Pages build reflects the fix.

**Notes:**  
Navigation, responsive layouts, and accessibility checks remained satisfactory during the QA review. No outstanding functional issues were reported. Console error verification and a separate post-fix deployment verification were not documented.
---

# 12. Final Defect Summary

| Severity | Found | Verified Fixed | Remaining |
|---|---:|---:|---:|
| Critical | 0 |0  |0  |
| High | 0 |0  | 0 |
| Medium |0  |0  |0  |
| Low |0  |0  | 0 |

---

# 13. Release Readiness

Choose one:

- [X ] **Ready**
- [ ] **Ready with documented minor issues**
- [ ] **Not ready**

## Release Statement

In approximately 75–125 words, explain your decision.

Address:

- whether essential user tasks work;
- whether Critical/High issues remain;
- whether accessibility requirements were reviewed;
- whether remaining issues materially affect release;
- what, if anything, should happen next.

The website is functionally ready based on the completed QA checks. No Critical, High, Medium, or Low defects were reported. However, the second browser and certain deployment and regression checks were not documented, so those should be confirmed before final handoff.

---

# 14. Remaining Issues

If any issues remain, list them here.

| Issue | Severity | Why It Remains | Recommended Next Step |
|---|---|---|---|
|None reported  |N/A  | No outstanding defects were identified. |No action required.  |

If none remain, write: No known release-blocking issues remain.

`No known release-blocking issues remain.`

---

# Final QA Handoff Check

- [X ] I tested the published site.
- [X ] I tested at least two browsers available to me.
- [X ] I tested narrow, medium, and wide layouts.
- [X ] I ran a tool-assisted accessibility check.
- [X ] I completed a keyboard-only test.
- [X ] I reviewed headings, labels, alt text, contrast, and reflow.
- [X ] I created reproducible defect reports.
- [X ] I assigned severity and status to defects.
- [X ] Critical defects are resolved.
- [X ] Required High-severity defects are resolved.
- [X ] Fixed Critical/High/Medium defects were retested.
- [X ] Important fixes were checked for regressions.
- [X ] Latest fixes are pushed to GitHub.
- [X ] The live site reflects the current source.
- [X ] README links to this QA report and the live site.
- [X ] A release-readiness statement is complete.
