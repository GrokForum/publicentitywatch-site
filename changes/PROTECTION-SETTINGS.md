# Protection settings

Recorded on 29 December 2026. This change does not alter these settings.

## Data repository
- Ruleset id: 30825668
- Name: Protect main
- Enforcement: active
- Target: branch
- Conditions: default branch
- Rules: block force pushes; block deletion
- Bypass: repository admin role, pull requests only
- Fork pull-request workflow approval: all external contributors
- Default workflow token: read; cannot approve pull-request reviews
- Merge method: squash only
- Squash commit title: pull request title
- Squash commit message: pull request body
- Delete branch on merge: false
- Pages: off
- Homepage: none

## Site repository
- Ruleset id: 30797539
- Name: Protect main
- Enforcement: active
- Target: branch
- Conditions: default branch
- Rules: block force pushes; block deletion
- Bypass: repository admin role, pull requests only
- Fork pull-request workflow approval: all external contributors
- Default workflow token: read; cannot approve pull-request reviews
- Merge method: squash only
- Squash commit title: pull request title
- Squash commit message: pull request body
- Delete branch on merge: false
- Pages: off
- Homepage: none

The required status check is not part of these rulesets yet. It is added after the pull-request check has run on main.
