# RFC-SARS-001: Initial draft pages for SARS Watch SA

**Date:** 29 December 2026 (Africa/Johannesburg).

## Purpose

Add the initial draft static pages for SARS Watch SA in `public/`, with the shared Watch network header and footer, pinned shared privacy block, site-specific privacy notice, and no-JavaScript GoatCounter pixel on every page.

## Files added or updated

- `public/robots.txt` — `User-agent: *` and `Disallow: /`.
- `public/assets/site.css` — shared Watch network stylesheet.
- `public/index.html` — draft dashboard.
- `public/tax-base/index.html` — PIT/PAYE Table 4.5 brackets, CIT and VAT concentration.
- `public/enforcement/index.html` — compliance programme, illicit-economy estimate, Parliamentary replies, and explicitly blank unpublished breakdowns.
- `public/headlines/index.html` — direct categorisation of 55 official SARS media releases and inactive X register notice.
- `public/governance/index.html` — revenue vs Budget, cost of collection, Office of the Tax Ombud, and Nugent Commission tracker.
- `public/where-it-goes/index.html` — link-out hub to sister Watch sites (including PublicFunds Fuel Price Checker) and AGSA.
- `public/method/index.html` — methodology, TAA ss 67–69 small-cell policy, standard vs normal change model, and pinned primary source SHA-256 register.
- `public/privacy/index.html` — pinned shared Watch network privacy block followed by the site-specific privacy section.
- `public/corrections/index.html` — SARS Watch corrections note and Office of the Tax Ombud link.
- `templates/watch-privacy-shared-pre-go.html` — pinned shared privacy block verified by SHA-256 in the pull-request check.
- `.github/workflows/pr-check.yml` — verifies Watch site style, noindex, DRAFT banner, shared privacy block byte-identity, CSP, and GoatCounter pixels.
- `STATUS.md` — updated with this change record.

## What stays unchanged

- `main` is unchanged; work is on branch `rfc/sars-001-site`.
- GitHub Pages remains disabled and no custom domain is attached.
- Every page remains `noindex, nofollow` with the visible DRAFT banner.
- No private X post register or individual taxpayer records are included.

## Rollback

Revert the merge commit on `main` with a forward commit through a pull request, preserving `changes/`. Any rollback must never restore deleted or protected X posts.
