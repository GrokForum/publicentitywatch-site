# RFC PEW-001: Initial release of the draft site

- Environment: DEV (working branch)
- Pre-change commit on main: 13d9951a136b23297660fefd2542d6fff27aa7bd

## Declared scope
- index.html, soe/index.html, method/index.html, privacy/index.html, entities/*/index.html, assets/site.css, manifest.json: the 31 generated draft pages, stylesheet and manifest for the initial release of 27 public entities.
- _config.yml: excludes repository documentation from publishing.
- README.md: explains which files are served and which are excluded.
- COMMERCIAL.md: added because line 50 of DATA-LICENSE refers to COMMERCIAL.md, which was missing.
- DATA-LICENSE: removes the grokforum.site attribution URL because that URL returned 404; the attribution name remains.
- This change record file: declares the scope of the changes in this repository.

The corresponding data repository record is in GrokForum/publicentitywatch-sa.

## Unchanged
The code licence (LICENSE) and robots.txt, which excludes all crawling. The remaining licence terms are unchanged.

## Rollback
Revert the commits that made these changes.
