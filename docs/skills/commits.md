<!-- docs/skills/commits.md -->
# Commits Review Rules

REJECT if:
- Commit type not in allowed list (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`)
- Type is uppercase or capitalized (`Fix:` instead of `fix:`)
- Missing space after colon (`fix:msg` instead of `fix: msg`)
- Description starts with uppercase
- Description ends with period
- Subject line exceeds 72 characters
- Contains "Co-Authored-By" or any AI attribution lines
- Uses `--no-verify` or skips hooks
- Amends commits that have been pushed to remote

PREFER:
- Imperative mood in description ("add" not "added" or "adding")
- Atomic commits (one logical change per commit)
- Body explaining WHY, not WHAT (the diff shows the what)
- Body separated by blank line from subject
