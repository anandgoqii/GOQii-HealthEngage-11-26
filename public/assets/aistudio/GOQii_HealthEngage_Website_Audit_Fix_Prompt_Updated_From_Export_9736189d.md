# GOQii HealthEngage Website — Audit Corrections Based on Shared Website Export

Reference deployment:
https://go-qii-health-engage-11-26.vercel.app/

Source files reviewed:
- Shared PDF export: “GOQii HealthEngage - Connected Health Enterprise SaaS Platform.pdf” (11 pages, dated 30 Nov 2026)
- Shared HTML design/export files: HealthEngage Platform.dc.html and v2/v3 variants
- Shared screenshot: 30 Nov 2026

Important limitation:
The ZIP contains website exports/prototype HTML and a PDF/screenshot, not the complete React/Next.js/Vercel application source. Use this prompt with the actual website source project in AI Studio or the development environment. Do not assume the exported HTML is the full production source.

## Objective
Fix the audited content, count consistency, metadata and layout issues. Preserve the approved GOQii HealthEngage design direction, existing functionality and approved brand system. Do not invent product details, modules, counts, certifications, claims, URLs or contact details.

## A. Confirmed findings from the shared export

The 30 Nov PDF export visibly contains:

1. Page 3 “Platform Application Layer” shows:
   - Care: 34 modules
   - RPM: 3 modules
   - Engage: 29 modules
   - Insurance: 14 modules
   - Pharma: 24 modules
   - AI: 26 modules
   These values total 130.

2. Page 5 “A Complete, End-to-End Health Platform” shows category totals:
   - Care Delivery & Clinical Operations: 14
   - Remote Monitoring & Vitals: 3
   - Engagement, Experience & Wellness: 29
   - Insurance Ecosystem: 1
   - Pharma & Patient Support Ecosystem: 2
   - Data, AI & Automation: 5
   These values total 54.

3. Page 6 separately shows “Platform & Ecosystem Layer” with 7 modules. Adding that to the page 5 category totals gives 61.

4. The page 6 module explorer says “Search all 61 modules…”. The PDF also states 61 modules in the architecture and module catalogue.

5. Two “Coming Soon” items are visible in the catalogue:
   - AI Clinical Assistant
   - Provider Network Directory
   Do not automatically subtract them from the 61 count unless the canonical catalogue confirms that 61 includes them and the business owner agrees how to label availability.

6. Page 7 repeats the heading “Why GOQii HealthEngage” twice.

7. The “Platform Services & Infrastructure” strip appears on page 3, page 5 and page 7.

8. Page 7 displays “Swipe to explore →” in the PDF/desktop export.

9. Page 8 truncates “Scalable & Interoperab”.

10. Page 6 truncates module descriptions such as “manag…” and page 7 truncates “validate…”.

11. Page 5 uses the placeholder-like heading “Complete Module”.

12. Page 8 industry labels include “Employers” and “Hospitals & Health Systems”; page 9 includes “Insurers”, “Pharma” and “Digital Health Partners”.

13. Page 10 CTA labels include “Talk to Our Enterprise Team” and “Explore Partnership Opportunities”. Page 1 uses “Talk to Us”, while other variants use “Request a briefing” or “Request an executive briefing”.

14. The export displays HIPAA, SOC 2 Type II and ISO 27001 badges/claims. These require verification before public use.

## B. Resolve module counts — do not silently replace values

There is a confirmed discrepancy between the six application-layer counts (130 total) and the seven category catalogue counts (61 total).

Do not assume either set is correct, and do not simply replace 130 with 61 or vice versa.

Inspect the complete source module catalogue and establish:
- The canonical list of unique modules.
- The six application-layer values and what they measure.
- The seven category values.
- Whether application-layer values count capabilities, submodules, cross-category placements or something else.
- Whether shared modules are counted more than once.
- Whether Coming Soon modules are included.
- The correct category/module availability labels.

Create one canonical data structure and use it to power:
- Architecture/app-layer counts.
- Category count cards.
- Module explorer and search.
- Module totals and statistics.
- Any related footer or CTA summaries.

If the six application-layer numbers represent a different metric, rename the metric clearly and add a brief explanatory label. If they are erroneous, correct them only after checking the source catalogue/business-approved data.

The seven catalogue category totals shown in the export are 14 + 3 + 29 + 1 + 2 + 5 + 7 = 61. Validate them against the source before retaining them.

## C. Ensure all seven categories are shown consistently

The shared export includes:
1. Care Delivery & Clinical Operations — 14
2. Remote Monitoring & Vitals — 3
3. Engagement, Experience & Wellness — 29
4. Insurance Ecosystem — 1
5. Pharma & Patient Support Ecosystem — 2
6. Data, AI & Automation — 5
7. Platform & Ecosystem Layer — 7

Ensure the architecture, category cards, module catalogue, search filters and section copy all include the same seven approved categories and category totals.

Use short labels consistently:
- Care
- RPM
- Engage
- Insurance
- Pharma
- Data & AI
- Platform

Use the full approved category name in supporting text. Do not create categories or modules that are not in the canonical source.

## D. SEO and social preview metadata

Replace the generic title:
“GOQii HealthEngage — Connected Health Enterprise SaaS Platform”

Recommended title:
“GOQii HealthEngage | Connected Healthcare Platform”

Recommended meta description:
“Connect care delivery, remote monitoring and member engagement in one flexible healthcare platform for insurers, providers, employers and digital health partners.”

Use only if consistent with approved positioning. Keep the description focused on audience, outcomes and two or three primary capabilities.

Check:
- `og:title`
- `og:description`
- `og:type`
- `og:image`
- `twitter:card` = `summary_large_image`

Create/use an approved 1200 × 630 social preview image. `og:image` must be an absolute, public HTTPS URL that is accessible without authentication. Do not invent a URL; note the exact public asset path needed after deployment if it is not yet hosted.

## E. Naming and copy consistency

Standardise category names throughout the site and all metadata.

Use the approved industry name consistently. The export uses “Hospitals & Health Systems”; retain this unless the business owner approves “Hospitals & Clinics”.

For a US-facing page, standardise US English:
- programs
- organizations
- center

Do not change legal names or product names.

Review “MediCareManage” for potential confusion with the US government Medicare program. Do not rename it without product/business approval; flag it for legal/brand review and use its exact product name consistently.

## F. Remove duplicate/repeated elements

After inspecting actual component rendering, remove unintended duplicates:
- Repeated “Why GOQii HealthEngage” heading.
- Repeated Platform Services & Infrastructure strip (keep it in the most useful location only, unless the design intentionally requires a compact summary elsewhere).
- Duplicated stats that appear because desktop/mobile variants are both rendered or because print styles show both.

Do not remove intentional responsive versions unless they are simultaneously visible or duplicated in the exported/printed page.

## G. Fix text truncation and placeholder copy

Ensure full text is readable:
- “Scalable & Interoperab” → display the complete approved “Scalable & Interoperable”.
- “manag…” → show the full approved module description.
- “validate…” → show the full approved module description.

Allow cards and rows to grow or wrap. Do not use line-clamping on essential descriptions unless the full text is available through a clear, accessible interaction.

Replace “Complete Module” with:
“Explore the Module Architecture”
or the approved final heading.

Show “Swipe to explore” only on touch/mobile devices, not desktop or print.

## H. CTA hierarchy

Standardise around:
- Primary: “Request a Briefing”
- Secondary: “Explore Platform”

Use these labels consistently in the header, hero, enterprise CTA and footer where applicable.

Preserve existing working destinations. Do not invent links, email addresses or booking flows.

If a context-specific CTA is retained, use it only where the action is genuinely different and approved. Avoid six competing labels for the same conversion action.

## I. Security and certification wording

Verify documentation and approved public language for:
- HIPAA
- SOC 2 Type II
- ISO 27001

Do not claim certification or compliance status unless it is verified and approved. If verification is unavailable, remove the badge or replace it with accurate, non-certification security wording approved by the business/legal team.

Do not use “ISO ISO 27001”.

## J. Visual, responsive and technical QA

Preserve the approved GOQii HealthEngage visual system:
- Poppins
- Digital Green `#2BC48A`
- Primary Navy `#0F172A`
- Deep Navy `#0B1220`
- Page background `#F8FAFB`
- White surfaces
- Border `#E8EDF2`
- Secondary text `#64748B`

Check desktop, tablet, mobile and print:
- No clipped text or horizontal overflow.
- No mobile-only instructions on desktop.
- No duplicated content across breakpoints or print.
- All seven category cards and totals match.
- Search and filters use the canonical catalogue.
- All navigation and CTA links work.
- Social preview image resolves.
- No browser console errors.

## K. Final report required

After implementation, provide:
1. Changes completed.
2. Canonical module count and the source used to verify it.
3. Explanation of the 130 vs 61 discrepancy.
4. Any items requiring business/legal confirmation.
5. Build and responsive QA results.
6. Any asset URL that still needs to be made public.

Do not deploy automatically unless deployment is explicitly part of the project workflow and authorised.
