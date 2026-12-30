# RFC-SARS-009: Correct personal income tax contribution wording

**Date:** 30 December 2026 (Africa/Johannesburg).
**Environment:** DEV.
**Previous commit:** `05a5011d32b8dd9b4e99e0730e55123def6a2336` on `rfc/sars-002-labels`.
**Branch:** `rfc/sars-002-labels`.

## Purpose

Rebuild the tax-base page so that the 39.5% personal income tax figure refers to tax revenue. Generated from sarswatch-sa commit `f492ebd88921f91cbd688cc41cb993f8f7d61e7f`.

## Unchanged

All figures, the shared header, footer and privacy block remain unchanged. Website hosting remains disabled.

## Rollback

Make a forward revert commit through a pull request, preserving `changes/`. The previous content is at commit `05a5011d32b8dd9b4e99e0730e55123def6a2336`. Any rollback must never restore deleted or protected X posts.
