# RFC PEW-002: Pull-request check and content hardening

- Environment: DEV (working branch)
- Pre-change commit on main: 6a52cd660107e852e8f5d536c4fe18e86501e48f

## Declared scope
- this change record: this change record.
- changes/PROTECTION-SETTINGS.md: records the protection settings already active. No setting is changed by this change.
- .github/workflows/pr-check.yml: checks this repository from a fresh checkout, with read-only permissions and pinned actions. It never deploys. The data repository checkout is pinned to commit 160c0821b119b1f7ebf9a3ef7ad9d10b78a9a978. A follow-up switches that pin to the data repository main branch after the data pull request is merged.
- .github/CODEOWNERS: names @GrokForum as owner of /.github/.
- entities/schedule-2-denel/index.html: regenerated page with the Denel department source on PDF page 505 of the 2026 Estimates of National Expenditure.
- privacy/index.html: regenerated page with the shared privacy section and About this site.

## Publishing
COMMERCIAL.md is served: the publishing configuration does not exclude it, and the data licence refers to it.

## Rollback
Revert the commits on this branch. The pre-change commit is 6a52cd660107e852e8f5d536c4fe18e86501e48f.
