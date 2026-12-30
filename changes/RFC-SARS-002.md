# RFC-SARS-002: Clarify VAT and personal income tax labels

**Date:** 30 December 2026 (Africa/Johannesburg).
**Environment:** DEV.
**Previous commit:** `91579889097c940f7bf36d2e88985fdb1b619751` on `main`.
**Branch:** `rfc/sars-002-labels`.

## Purpose

Identify R604.0 billion as total domestic VAT. Describe the personal income tax shares as shares of the 8 337 861 registered individuals above the tax threshold in Budget Review 2026, Table 4.5. All figures remain unchanged.

## Scope

public/index.html and public/tax-base/index.html, rebuilt from the site generator.

## Unchanged

The shared header, footer and privacy block remain unchanged. Website hosting remains disabled.

## Tests

Run the repository checks and the read-only pull-request workflow, and compare generated pages with the site repository.

## Rollback

Make a forward revert commit through a pull request, preserving `changes/`. The previous content is at commit `91579889097c940f7bf36d2e88985fdb1b619751`. Any rollback must never restore deleted or protected X posts.
