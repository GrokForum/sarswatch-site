# RFC-SARS-001: Source attribution and wording

**Date:** 29 December 2026 (Africa/Johannesburg).
**Environment:** DEV.
**Previous commit:** `e9548b1d3f8f7032ea9868f21db597feb327322d` on branch `rfc/sars-001-site`.

## Purpose

Give every figure a source and publication date, explain the distinction between legal confidentiality and the site's own precautions, and describe figures and missing values accurately in plain language.

## Scope

Add source links to the home-page cards, publication dates to source links, and the interpretation notice to six pages. Correct the description of R22.2 billion, add the published 2024/25 Tax Ombud query count from its recorded source, distinguish unavailable and uncollected figures, and update the confidentiality and X-register wording. Add checks for these items.

## Unchanged

`main`, the shared header and footer, and the shared privacy block remain unchanged. Website hosting remains disabled.

## Tests

Run the unit tests and the read-only pull-request workflow, and rebuild all ten pages.

## Rollback

Make a forward revert commit through a pull request, preserving `changes/`. The previous content is at commit `e9548b1d3f8f7032ea9868f21db597feb327322d`. Any rollback must never restore deleted or protected X posts.
