# RFC-SARS-001: Build validation and income tax description

**Date:** 29 December 2026 (Africa/Johannesburg).
**Environment:** DEV.
**Previous commit:** `0668fef5142ff66f28b49424667e8d4ecad7fee7` on branch `rfc/sars-001-site`.

## Purpose and scope

Update the generated pages with the corrected denominator of the 7.7% personal income tax figure, and check that description in the pull-request workflow.

## Unchanged

`main` and the shared privacy block remain unchanged. Website hosting remains disabled.

## Tests

Run the unit tests and the read-only pull-request workflow, and rebuild all ten pages.

## Rollback

Make a forward revert commit through a pull request, preserving `changes/`. The previous content is at commit `0668fef5142ff66f28b49424667e8d4ecad7fee7`. Any rollback must never restore deleted or protected X posts.
