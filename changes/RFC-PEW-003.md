# RFC PEW-003: Gate checks and publishing exclusion

- Environment: DEV (working branch)
- Commit on main before this change: 19a996b96e2bdd2dbfbc9f57cdd72fe75104c60c
- Site repository commit on main before this change: c83c7457ea0f63cf2aa46dcc552105f3cbe3c58e

## Goal
Tighten the privacy and repository checks, remove the Treasury PFMA schedule PDF from the repository, exclude repository licence and commercial files from publishing, add a page for a missing address, and pin the site repository check to the data commit from this change.

## Declared scope: data repository
- this change record: this change record.
- README.md: describes the publishing exclusion, and writes the test without a short option.
- data/sources/pfma-schedules-2025-11-21.pdf: removed from the repository. The pinned SHA-256 c0580a3841b37de866cc6a294383c27c8f6738a2f9441c6b2814c9fead38a4a0, the Treasury source URL and the list of 21 Schedule 2 entries stay in the data.
- pipeline/build_register.py: builds the register only from a supplied PDF whose SHA-256 matches the pinned value.
- pipeline/build_site.py: writes 404.html with the shared header, footer, content security policy, noindex and DRAFT banner, and can copy a built site into the site repository and retain .github/CODEOWNERS and .github/workflows/pr-check.yml.
- pipeline/popia_gate.py: rejects initials written with [ ], ( ) or _ _; does not reject "Stage 6 load shedding", "e.g." and "R 5 billion"; checks vocabulary and initials on ordinary repository files outside changes/; does not reject names of entities listed in the initials file; rejects the hyphenated form of email in change records unless the whole word is listed; excludes LICENSE, DATA-LICENSE and COMMERCIAL.md from publishing; and builds the check rules when the check runs.
- pipeline/site_gate.py: rejects a changed copy of the shared privacy section, and builds the check rules when the check runs.
- pipeline/entity_initials.txt: names of entities with initials, including O.R. Tambo.
- pipeline/repo_vocabulary.txt: ordinary words used in repository documentation outside changes/.
- pipeline/public_vocabulary.txt: adds the hyphenated form of email, load and shedding.
- pipeline/changes_vocabulary.txt: adds load and shedding.
- tests/test_chg003.py: tests for these checks, including negative cases.
- tests/test_build_register.py, tests/test_popia_gate.py, tests/test_site.py: update the schedule PDF check, the publishing exclusion and check cases.

## Declared scope: site repository
- .github/workflows/pr-check.yml: pins the data repository to the data commit from this change.
- _config.yml: excludes LICENSE, DATA-LICENSE, COMMERCIAL.md and README.md, and the existing exclusion stay.
- 404.html: generated page for a missing address.
- generated pages: built again from the data commit.
- this change record: this change record.

## The hyphenated form of email
A hyphenated word is no longer allowed only because one part is a single letter and the other part is listed. The hyphenated form of email is listed in the public vocabulary, so the published privacy notice still passes. It is not listed in the change-record vocabulary, so that form in a change record is rejected. This makes the change-record check more limited and the published notice is unchanged.

## Squash merge
A squash merge records GrokForum as the name that made the commit, and records GitHub as the name that added the commit. A separate exception in the review check covers that case. This change does not add another way to pass it.

## Known limits
- A name of an entity is allowed only when it matches a listed name.
- The schedule PDF remains in earlier repository history. This change removes it from the current tree only.
- Section labels such as section 55(2)(b), and the ordinary letters A, I, a and i, are not treated as initials in [ ].

## Unchanged
The draft safeguards stay: noindex, the DRAFT banner and robots.txt disallowing all crawling. Pages stays off. No domain is added. The ruleset is not changed.

## Rollback
Revert the commits on this branch. The commits before this change are 19a996b96e2bdd2dbfbc9f57cdd72fe75104c60c and c83c7457ea0f63cf2aa46dcc552105f3cbe3c58e.
