# RFC-SARS-001: Create the SARS Watch SA repository

**Date:** 29 December 2026 (Africa/Johannesburg).

## Purpose

Create this public repository for SARS Watch SA. It contains the website pages. Individual taxpayer records and stored social media post data are not kept here.

## Files

- `README.md`
- `LICENSE`
- `LICENSE-DATA`
- `.github/CODEOWNERS`
- `.github/workflows/pr-check.yml`
- `STATUS.md`
- `changes/RFC-SARS-001.md`

Software is licensed under AGPL-3.0. Data and text originated by this project are licensed under CC BY-SA 4.0, excluding third-party material and quotations.

## Repository protection

- `main` requires the `pr-check / build-and-test` status check from GitHub Actions. Force-pushing and deletion of `main` are blocked.
- The repository administrator can bypass this ruleset only through a pull request.
- `.github/CODEOWNERS` assigns `/.github/` and `/.github/workflows/` to `@GrokForum`. The ruleset does not require an approving review, so the sole maintaining account can merge a pull request.
- Workflow runs from all external contributors require approval.
- The default workflow token has read-only permissions and cannot approve pull requests.
- The pull-request workflow checks out a fresh copy, rejects restricted files, builds and runs the tests. It has read-only permissions, never deploys and uploads no artifacts.
- GitHub Pages is disabled and no custom domain is attached.

## Rollback

This is the first commit of a new repository, so there is no earlier commit. The initial commit is preserved in Git history and in a separate backup copy. To undo a later change, make a forward revert commit through a pull request and rerun the checks, preserving `changes/`. If this initial setup must be withdrawn, the administrator can change the repository to private through GitHub settings. Removing the repository or its protection requires a separate decision. Restoring earlier content must not restore social media posts that were deleted or made private.
