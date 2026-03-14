<!-- docs/skills/pull-requests.md -->
# Pull Requests Review Rules

REJECT if:
- PR title doesn't follow conventional commits format (`type: description`)
- PR title type not in allowed list (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`)
- PR title type is uppercase or capitalized
- PR title description starts with uppercase or ends with period
- PR has no body/description
- Body is missing any of the 3 required sections (`Summary`, `Changes`, `Testing`)

PREFER:
- Branch naming: `type/short-description` (e.g., `feat/user-auth`, `fix/race-condition`)
- Small, focused PRs (one logical change)
- Draft PRs for work in progress

## Body Template

```
## Summary
<!-- 1-3 bullet points. What changes and why -->

## Changes
<!-- List of relevant technical changes -->

## Testing
<!-- How it was verified: tests, manual, etc. -->
```
