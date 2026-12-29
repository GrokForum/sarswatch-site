# RFC-SARS-001: Error page, licensing information and page checks

**Date:** 29 December 2026 (Africa/Johannesburg).
**Environment:** DEV.
**Previous commit:** `154c8c0fb60c9309e0cecaa6cb1d9576598eebb6` on branch `rfc/sars-001-site`.

## Purpose

Give readers a consistent page when an address does not exist, show when source data was last retrieved, document licensing options and describe X account selection accurately.

## Scope

- Include the generated `public/404.html`, with the shared header and footer, draft notice, noindex and counter.
- Update all generated pages with the latest source retrieval time in SAST.
- Add `COMMERCIAL.md` describing separate licensing for closed or proprietary use.
- Describe X accounts as allowlisted, identity-checked accounts and add the Headlines link to MediaWatch SA.
- Extend the pull-request checks to cover the error page, shared page elements, links, licences and exclusion of repository documents from site output.

## Unchanged

`main`, the shared privacy block, the pinned source data and the shared four-part footer remain unchanged. Website hosting remains disabled and no custom domain is attached.

## Tests

Run the read-only pull-request workflow. Expect ten HTML pages, including `404.html`, with identical shared headers and footers.

## Rollback

Make a forward revert commit through a pull request, preserving `changes/`, and rerun the checks. The previous content is available at commit `154c8c0fb60c9309e0cecaa6cb1d9576598eebb6`. Any rollback must never restore deleted or protected X posts.
