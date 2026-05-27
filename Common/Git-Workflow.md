# Git Workflow

---

## Branching Strategy

Use **Trunk-Based Development** for teams with mature CI/CD, or **GitHub Flow** for standard teams.

### GitHub Flow (Recommended)

```
main  ──────●──────────────────●──────────────────●──── (always deployable)
             \                /  \                /
              feature/xyz────    fix/abc──────────
```

| Branch | Purpose | Merges Into |
|--------|---------|------------|
| `main` | Production-ready at all times | — |
| `feature/<ticket-id>-short-description` | New feature | `main` |
| `fix/<ticket-id>-short-description` | Bug fix | `main` |
| `chore/<description>` | Tooling, dependency update, config | `main` |
| `docs/<description>` | Documentation only | `main` |

### Rules
- `main` is **protected** — no direct pushes; PRs only.
- Feature branches are short-lived (days, not weeks).
- Delete branch after merge.
- Never commit directly to `main`.

---

## Commit Message Format

Follow **Conventional Commits** (`https://www.conventionalcommits.org`).

```
<type>(<scope>): <subject>

[optional body]

[optional footer(s)]
```

### Types

| Type | When to Use |
|------|-------------|
| `feat` | New feature (triggers minor version bump in semver) |
| `fix` | Bug fix (triggers patch version bump) |
| `chore` | Maintenance — deps, tooling, build scripts |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or updating tests |
| `docs` | Documentation only |
| `style` | Formatting, white-space (no logic change) |
| `perf` | Performance improvement |
| `ci` | CI/CD pipeline changes |
| `revert` | Reverts a previous commit |

### Rules for the Subject Line
- Lowercase first letter.
- Imperative mood: "add feature" not "added feature" or "adds feature".
- No trailing period.
- Max 72 characters.

### Examples

```
feat(orders): add discount calculation for premium users

fix(auth): prevent token refresh on already-expired sessions

Closes #142

chore(deps): upgrade Spring Boot to 3.3.1

refactor(payment): extract card validation into ValueObject

BREAKING CHANGE: PaymentRequest.cardNumber is now a CardNumber value object
```

### Breaking Changes
- Add `!` after type/scope: `feat(api)!: remove deprecated /v1/users endpoint`
- OR add `BREAKING CHANGE:` footer with description.

---

## Pull Request Guidelines

### PR Size
- Aim for < 400 lines changed per PR.
- One logical change per PR — don't mix feature + refactor + bug fix.
- If a PR is large, split it into stacked PRs.

### PR Title
- Follow the same Conventional Commits format: `feat(orders): add bulk cancel endpoint`

### PR Description Template

```markdown
## What
Brief description of what changed and why.

## How
Key implementation decisions, notable trade-offs.

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manually tested the happy path
- [ ] Manually tested edge cases

## Checklist
- [ ] No secrets or credentials committed
- [ ] No TODO/FIXME left untracked
- [ ] API spec updated (if applicable)
- [ ] Migration script added (if applicable)
```

### Review Requirements
- Minimum **1 approval** from a team member before merging.
- Author resolves all comments before merging.
- CI must be green (lint, test, build).
- Use **Squash and Merge** for feature branches to keep `main` history clean.

---

## Code Review Etiquette

### For Reviewers
- Review within 1 business day.
- Be specific: point to the exact line and explain why.
- Distinguish blocking (`must fix`) from advisory (`nit:` or `consider:`).
- Approve when all blockers are resolved — don't re-review nits.

### For Authors
- Respond to every comment (resolve or reply with reasoning).
- Don't push force-pushes while someone is reviewing.
- Keep PR description updated if implementation changes significantly.

---

## Tags & Releases

```
v<major>.<minor>.<patch>   # semantic versioning
v1.4.2
v2.0.0                     # major — breaking change
```

- Tag releases from `main` after merge.
- Write a changelog entry per release (auto-generated from Conventional Commits with `standard-version` or `release-please`).

---

## Git Hygiene

```bash
# Rebase feature branch on latest main (preferred over merge)
git fetch origin
git rebase origin/main

# Interactive rebase to clean up commits before PR
git rebase -i origin/main

# Never force-push to main
# Never rewrite public history on shared branches
```

- Keep commits atomic — each commit should pass tests.
- Prefer rebase over merge for updating feature branches.
- Never commit `.env`, secrets, or build artifacts — use `.gitignore`.

---

## .gitignore Essentials

```gitignore
# Secrets
.env
.env.*
*.pem
*.key

# Build output
target/
build/
dist/
*.class
*.jar

# IDE
.idea/
.vscode/
*.iml

# OS
.DS_Store
Thumbs.db
```

---

## Related
- [[Testing-Standard|Testing Standard]]
- [[../Security/Secure-API|Secure API — Secret Management]]
