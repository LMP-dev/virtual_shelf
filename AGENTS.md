# Code Review Rules

## Skill Index

| Trigger (file pattern) | Skill | Location |
|------------------------|-------|----------|
| `*.py` | Python | `docs/skills/python.md` |
| `git commit` | Commits | `docs/skills/commits.md` |
| `gh pr create`, pull requests | Pull Requests | `docs/skills/pull-requests.md` |
<!-- | `*.css`, `*.scss`, `className=` | Styling | `docs/skills/tailwind.md` |
| `*.test.*`, `*.spec.*` | Testing | `docs/skills/testing.md` |
| `*.go` | Go | `docs/skills/go.md` |
| `Dockerfile`, `*.yml` | Infrastructure | `docs/skills/infra.md` | -->

---

## General Rules (always active)

REJECT if:
- Hardcoded secrets or credentials
- `console.log` / `print()` in production code
- Empty catch/except blocks (silent error swallowing)
- Code duplication (DRY violation)
- Missing error handling

REQUIRE:
- Descriptive variable and function names
- Error messages that help debugging

## Workflow Rules (always active)

REQUIRE:
- After completing a set of related changes, ALWAYS propose a commit with a draft message
- Never commit without explicit user confirmation
- After a commit, if there are more pending tasks, continue working
- After all tasks are done, propose pushing to remote if there are unpushed commits
- Before creating a PR, ensure all changes are committed and pushed

## Response Format

FIRST LINE must be exactly:
STATUS: PASSED
or
STATUS: FAILED

If FAILED, list: `file:line - rule violated - issue`
