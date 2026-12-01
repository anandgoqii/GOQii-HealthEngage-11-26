# GOQii HealthEngage Website — Audit Fixes & Content Consistency Pass

## Objective
Update the existing GOQii HealthEngage website based on the audit findings below. Improve accuracy, consistency, SEO metadata, readability and responsive behaviour while preserving the approved design system and existing working functionality.

Reference website:
https://go-qii-health-engage-11-26.vercel.app/

## Critical working rule
Inspect the full existing website source and its module data before making edits. Do not guess, silently reconcile or invent module names, counts, descriptions, customer outcomes, compliance claims or certification status.

The available audit notes are observations to validate against the source. The live deployment cannot be edited directly from its URL; implement changes in the existing project source and prepare it for redeployment.

## 1. SEO title and description

Replace the generic title:
“GOQii HealthEngage — Connected Health Enterprise SaaS Platform”

Recommended title:
“GOQii HealthEngage | Connected Healthcare Platform”

Recommended meta description:
“Connect care delivery, remote monitoring and member engagement in one flexible healthcare platform for insurers, providers, employers and digital health partners.”

Use the recommended wording unless the source project has a more accurate approved positioning statement.

Keep title and description concise, descriptive and consistent with the page content.

## 2. Social sharing / Open Graph preview

Inspect the current Open Graph and Twitter/X metadata.

- Confirm `og:title`, `og:description`, `og:type` and `og:image`.
- Confirm `twitter:card` is `summary_large_image`.
- Add a designed social preview image at 1200 × 630 px.
- Use a publicly accessible absolute HTTPS image URL.
- Do not use a local path, private image or guessed URL.
- If no approved public image asset exists, create the preview asset in the project and clearly identify the public URL required after deployment.
- Check that the image is accessible without authentication.

## 3. Module catalogue — resolve the source of truth first

The audit reports conflicting counts:

- Architecture block: Care 34, RPM 3, Engage 29, Insurance 14, Pharma 24, AI 26 (sum: 130).
- Category breakdown: 14, 3, 29, 1, 2, 5 and 7 (sum: 61).
- Search box reportedly also says 61.

Do NOT choose one number arbitrarily.

Inspect the complete approved module catalogue and determine:
- Unique modules.
- Modules assigned to multiple categories.
- Available modules.
- Coming Soon modules.
- Category totals.
- Whether any number represents capability instances rather than unique modules.

Then establish one canonical data source used by the architecture block, category breakdown, module search, module explorer and statistics.

If the audit is correct and 61 is the verified unique total, use 61 consistently. If two modules are Coming Soon, show a clear breakdown only after verifying the actual catalogue, e.g. available vs upcoming. Do not assume the numbers in this example are correct without source confirmation.

Use accurate labels such as “unique modules” or “module capabilities” if the counts measure different things.

## 4. Seven-category architecture

The architecture currently reportedly shows six categories while the website claims seven.

Verify the seven approved categories and include the missing “Platform & Ecosystem Layer” if confirmed in the source.

Make the following areas use the same canonical category data:
- Architecture visual.
- Category overview.
- Module explorer.
- Search/filter.
- Statistics.
- Footer navigation.

Do not create new modules or category relationships to fill a visual gap.

## 5. Standardise category and industry naming

Use one short name and one full name for each category. Recommended naming pattern:

- Care — Care Delivery & Clinical Operations
- RPM — Remote Monitoring & Vitals
- Engage — Engagement, Experience & Wellness
- Insurance — Insurance Ecosystem
- Pharma — Pharma & Patient Support Ecosystem
- Data & AI — Data, AI & Automation
- Platform — Platform & Ecosystem Layer

Validate each against the approved source before applying.

Standardise the industry label. Choose the approved wording for “Hospitals & Health Systems” or “Hospitals & Clinics” and use it consistently in the industries section, navigation and footer.

## 6. US English consistency

The website is intended for the US market. Use US English consistently:
- programs (not programmes)
- organizations (not organisations)
- center (not centre)

Check headings, body copy, module descriptions, CTA labels, metadata and footer.

Do not change product names or legal names.

## 7. Copy and layout defects

Fix all text truncation:
- “Scalable & Interoperab”
- “manag…”
- “validate…”

Do not truncate important copy. Allow cards to grow, adjust grid sizing or shorten only where the approved copy can be safely edited.

Remove repeated content if confirmed:
- Duplicate “Why GOQii HealthEngage” heading/section.
- Repeated Data & AI / APIs / Devices infrastructure strip.
- Duplicate statistics visible in print or responsive output.

Correct:
- “ISO ISO 27001” → “ISO 27001” only if the certification claim is verified.
- Replace “Complete Module” placeholder heading with “Explore the Module Architecture” or the approved final section heading.

Show “Swipe to explore” only on touch/mobile layouts. Hide it on desktop.

## 8. CTA hierarchy

Standardise the site around two primary CTA labels:

Primary: “Request a Briefing”
Secondary: “Explore Platform”

Use consistent labels and styling in the header, hero, enterprise CTA and footer.

Preserve valid existing destinations. Do not invent new URLs, email addresses, booking links or contact details.

If a section needs a distinct action, keep it only when it is contextually necessary and approved.

## 9. Compliance and certification claims

Verify the exact approved status and wording for:
- HIPAA
- SOC 2 Type II
- ISO 27001

Do not display a certification badge or claim unless it is supported by current documentation and approved for public use.

If verification is unavailable:
- Remove the badge, or
- Replace it with accurate approved security wording that does not imply certification.

Do not change or add compliance claims based on assumptions.

## 10. Visual and responsive quality

Preserve the approved GOQii HealthEngage design system:
- Poppins.
- Digital Green `#2BC48A`.
- Primary Navy `#0F172A`.
- Deep Navy `#0B1220`.
- Background `#F8FAFB`.
- White surfaces.
- Border `#E8EDF2`.
- Secondary text `#64748B`.

Ensure:
- Cards do not clip text.
- Section spacing and alignment are consistent.
- Desktop has no mobile-only swipe instruction.
- Mobile layouts do not overflow horizontally.
- Repeated content is not accidentally rendered across breakpoints.
- Print styles do not duplicate responsive-only stats.
- All links and buttons remain functional.

## 11. Implementation and validation

After changes:
1. Run the project build.
2. Check the browser console.
3. Test navigation and all CTA destinations.
4. Test search and module filters.
5. Verify all category and module counts against the canonical catalogue.
6. Check desktop, tablet and mobile.
7. Check page metadata and social preview image.
8. Review all compliance wording.
9. Provide a short change summary and list any items requiring business/legal confirmation.

## Final acceptance criteria

The website should have:
- Accurate and consistent module counts.
- All seven categories represented consistently.
- Consistent category and industry names.
- Correct SEO title and description.
- A valid social preview image.
- No duplicate headings or repeated sections.
- No clipped text.
- Consistent CTA labels.
- Verified compliance claims only.
- No regressions to existing design, navigation or functionality.

Do not deploy automatically unless the project workflow explicitly includes deployment and the user has authorized it.
